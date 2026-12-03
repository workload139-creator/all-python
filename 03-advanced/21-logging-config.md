# 21 — Logging and configuration

```python
import logging
logging.basicConfig(level=logging.INFO,
                    format="%(asctime)s %(levelname)s %(name)s: %(message)s")
logger = logging.getLogger(__name__)
logger.info("Application started")
```

Use logging levels instead of scattered debug prints. Read settings from environment variables and validate them at startup. Keep local .env files out of Git; production secrets belong in the hosting provider's secret settings. Rotate exposed secrets and never log passwords/tokens.

**Practice:** replace debug prints; validate PORT env var; separate dev/prod config; ensure secrets are not logged.

**Mini project:** configurable CLI service with structured logs.
