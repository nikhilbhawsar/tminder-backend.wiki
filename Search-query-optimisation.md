<hr><h1>🚀 Search Optimization Guide</h1><h3>PostgreSQL + Spring Boot (12M+ Records)</h3><hr><h2>📖 Overview</h2><p>This document explains how we optimized search performance for the <code inline="">media</code> table containing ~12 million IMDB records.</p><p>It covers:</p><ul><li><p>Why naive search was slow</p></li><li><p>How we optimized it using PostgreSQL <code inline="">pg_trgm</code></p></li><li><p>How partial indexes improved filtering</p></li><li><p>How Flyway migrations must be handled</p></li><li><p>How to debug performance issues safely</p></li></ul><p>This guide is mandatory reading before modifying search logic or database migrations.</p><hr><h1>🧩 The Problem</h1><p>Initial search implementation:</p><pre><code class="language-java">findByTitleContainingIgnoreCase(text);
</code></pre><p>Generated SQL:</p><pre><code class="language-sql">WHERE LOWER(title) LIKE LOWER('%batman%');
</code></pre><h3>❌ Why This Is Bad</h3><ul><li><p><code inline="">%text%</code> forces full table scan</p></li><li><p><code inline="">LOWER()</code> prevents index usage</p></li><li><p>12M rows → 2–5 seconds response time</p></li><li><p>Not production scalable</p></li></ul><hr><h1>✅ The Final Optimized Solution</h1><hr><h1>1️⃣ Enabled PostgreSQL Trigram Extension</h1><p>We enabled the <code inline="">pg_trgm</code> extension for fast pattern matching.</p><pre><code class="language-sql">CREATE EXTENSION IF NOT EXISTS pg_trgm;
</code></pre><h3>Why?</h3><p><code inline="">pg_trgm</code> allows PostgreSQL to index and search <code inline="">ILIKE '%text%'</code> efficiently.</p><hr><h1>2️⃣ Created GIN Trigram Index on <code inline="">title</code></h1><pre><code class="language-sql">CREATE INDEX idx_media_title_trgm
ON media
USING GIN (title gin_trgm_ops);
</code></pre><h3>What This Does</h3><ul><li><p>Allows fast substring search</p></li><li><p>Avoids sequential scans</p></li><li><p>Enables bitmap index scan</p></li><li><p>Reduced query time from seconds → ~100ms</p></li></ul><hr><h1>3️⃣ Added Partial Index for <code inline="">tvSeries</code></h1><p>Since many searches filter by:</p><pre><code class="language-sql">WHERE title_type = 'tvSeries'
</code></pre><p>We created a partial index:</p><pre><code class="language-sql">CREATE INDEX idx_media_tvseries_title_trgm
ON media
USING GIN (title gin_trgm_ops)
WHERE title_type = 'tvSeries';
</code></pre><h3>Why Partial Index?</h3><ul><li><p>Smaller index size</p></li><li><p>Faster search for filtered queries</p></li><li><p>Avoids post-filtering after index scan</p></li><li><p>Better query planner optimization</p></li></ul><hr><h1>4️⃣ Always Use Pagination</h1><p>Never return full result sets.</p><pre><code class="language-java">Pageable pageable = PageRequest.of(0, 10);
</code></pre><p>Repository:</p><pre><code class="language-java">Page&lt;JpaMediaEntity&gt;
findByTitleTypeAndTitleContainingIgnoreCase(
    String titleType,
    String title,
    Pageable pageable
);
</code></pre><h3>Why?</h3><ul><li><p>Prevents memory overload</p></li><li><p>Reduces DB and serialization cost</p></li><li><p>Protects API performance</p></li></ul><hr><h1>5️⃣ Avoid Using LOWER() in Query</h1><p>❌ Wrong:</p><pre><code class="language-sql">LOWER(title) LIKE LOWER('%batman%')
</code></pre><p>This prevents index usage.</p><p>✅ Correct:</p><pre><code class="language-sql">title ILIKE '%batman%'
</code></pre><p>PostgreSQL handles case-insensitive search using <code inline="">ILIKE</code>.</p><hr><h1>6️⃣ Verifying Performance (Mandatory Step)</h1><p>Whenever changing search logic, run:</p><pre><code class="language-sql">EXPLAIN ANALYZE
SELECT id, title
FROM media
WHERE title_type = 'tvSeries'
AND title ILIKE '%batman%'
LIMIT 10;
</code></pre><h3>Expected Output Should Contain:</h3><pre><code>Bitmap Index Scan on idx_media_tvseries_title_trgm
</code></pre><h3>If You See:</h3><pre><code>Seq Scan on media
</code></pre><p>🚨 STOP — Index is not being used.</p><hr><h1>🛠 Flyway Migration Discipline (CRITICAL)</h1><p>We encountered this error:</p><pre><code>Migration checksum mismatch for migration version 8
</code></pre><h3>Root Cause</h3><p>An existing migration file (<code inline="">V8__create_title_episodes_table.sql</code>) was modified after being applied.</p><p>Flyway stores checksums. Any change → validation failure.</p><hr><h2>🚫 Never Do This</h2><ul><li><p>Do not modify applied migration files</p></li><li><p>Do not rename migration files</p></li><li><p>Do not reuse version numbers</p></li></ul><hr><h2>✅ Correct Process</h2><ol><li><p>Restore original migration from Git.</p></li><li><p>Create new migration file for new changes.</p></li></ol><p>Example:</p><pre><code>V8__create_title_episodes_table.sql  (unchanged)
V9__create_tvseries_trgm_partial_index.sql
</code></pre><hr><h2>Example V9 Migration</h2><pre><code class="language-sql">CREATE INDEX IF NOT EXISTS idx_media_tvseries_title_trgm
ON media
USING GIN (title gin_trgm_ops)
WHERE title_type = 'tvSeries';
</code></pre><hr><h1>🧠 Key Principles for New Developers</h1><h3>1. Database performance matters at scale</h3><p>12M rows is not small.</p><h3>2. Always use EXPLAIN ANALYZE</h3><p>Never assume an index is being used.</p><h3>3. Avoid <code inline="">%text%</code> without trigram index</h3><p>It causes full table scan.</p><h3>4. Pagination is mandatory</h3><p>Never return unbounded results.</p><h3>5. Migrations are immutable</h3><p>Treat them like Git commits.</p><hr><h1>📊 Final Performance</h1>
Scenario | Time
-- | --
No Index | 2–5 seconds
With Trigram Index | ~115ms
With Partial Index | Even faster for filtered search

<hr><h1>🔍 How to Debug Slow Queries</h1><p>If search becomes slow:</p><ol><li><p>Run <code inline="">EXPLAIN ANALYZE</code></p></li><li><p>Check if <code inline="">Seq Scan</code> appears</p></li><li><p>Verify correct index exists</p></li><li><p>Confirm <code inline="">ILIKE</code> is used (not <code inline="">LOWER()</code>)</p></li><li><p>Confirm correct filter case (<code inline="">tvSeries</code> vs <code inline="">tvseries</code>)</p></li><li><p>Check pagination is applied</p></li></ol><hr><h1>📂 Relevant Files</h1><pre><code>src/main/resources/db/migration/
  V8__create_title_episodes_table.sql
  V9__create_tvseries_trgm_partial_index.sql
</code></pre><p>Repository:</p><pre><code>JpaMediaRepository.java
</code></pre><hr><h1>🚀 Future Improvements (Optional)</h1><ul><li><p>DTO projection instead of full entity loading</p></li><li><p>Add ranking using <code inline="">similarity(title, :text)</code></p></li><li><p>Add caching (Redis)</p></li><li><p>Move to Elasticsearch if search grows complex</p></li></ul><hr><h1>🏁 Summary</h1><p>We successfully optimized search over 12M records by:</p><ul><li><p>Enabling pg_trgm</p></li><li><p>Adding GIN trigram index</p></li><li><p>Adding partial index</p></li><li><p>Using pagination</p></li><li><p>Maintaining proper Flyway discipline</p></li></ul><p>This reduced search time from multiple seconds to ~100ms.</p><hr><p><strong>If you plan to modify search or schema, read this document first.</strong></p><hr><p>If you want, I can now:</p><ul><li><p>Refactor this into a more polished GitHub-style README version</p></li><li><p>Or create a separate “Database Best Practices” document for the repo 🚀</p></li></ul></body></html>