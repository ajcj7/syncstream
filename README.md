# syncstream
Python data pipeline that pulls data from a SaaS REST API (Basic Auth, pagination, 429 retries), cleans it, and loads it into SQLite with incremental sync and idempotent upserts. Includes sequential and multithreaded extractors and pytest tests.
