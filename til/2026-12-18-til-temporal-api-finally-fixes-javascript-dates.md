        # TIL: Temporal API finally fixes JavaScript dates
        > **Date:** 2026-12-18 | **Category:** TIL | Quick note

        Ran into this today and wanted to jot it down before I forget.


```python
import hashlib, hmac

def verify_webhook(payload: bytes, signature: str, secret: str) -> bool:
    expected = hmac.new(secret.encode(), payload, hashlib.sha256).hexdigest()
    return hmac.compare_digest(f'sha256={expected}', signature)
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
