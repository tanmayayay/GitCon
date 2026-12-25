        # TIL: PostgreSQL EXPLAIN ANALYZE tips
        > **Date:** 2026-12-25 | **Category:** TIL | Quick note

        Ran into this today and wanted to jot it down before I forget.


```python
from functools import wraps
import time

def rate_limit(calls, period):
    min_interval = period / calls
    last_call = [0.0]
    def decorator(fn):
        @wraps(fn)
        def wrapper(*args, **kwargs):
            elapsed = time.monotonic() - last_call[0]
            if elapsed < min_interval:
                time.sleep(min_interval - elapsed)
            last_call[0] = time.monotonic()
            return fn(*args, **kwargs)
        return wrapper
    return decorator
```


        ## Why It Matters
        Small things like this compound — knowing the right tool for the job
        saves hours over the course of a project.

        ## Try It Yourself
        ```bash
        # Quick test in a throw-away environment
        npx degit tanmayayay/starter-template test-project
        cd test-project && npm install && npm run dev
        ```

        ---
        *Part of my ongoing effort to document everything I learn, however small.*
