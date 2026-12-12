# Sample data

- Use RFC 5737 documentation ranges for sample IPv4 addresses.
- Use RFC 2606/6761 reserved domains, such as `.example`, for sample domains.
- Do not use real IP addresses, domains, hashes, or personal information in sample data.
- `python scripts/test.py` checks all Git-tracked files for real public IPv4 addresses at every level. It skips the check with a warning when git cannot list tracked files and ignores four-part version strings such as `"contentVersion": "1.0.0.0"` or `pkg==1.2.3.4`.
