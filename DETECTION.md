# CVE-2026-111182 detection notes

The post reports no known exploitation in the wild and says this flaw was not in CISA's Known Exploited Vulnerabilities catalog when checked on December 10, 2026. This is not evidence that an installation is safe.

## What to review

- **Installed and indirect dependencies:** run `python3 -m pip show orjson` and review its `Required-by` field. For uv projects, inspect `uv tree --frozen --invert --package orjson`.
- **Parser use:** locate services that call `orjson.loads()` on attacker-influenced JSON, especially long-lived processes.
- **Authentication and authorization decisions:** review code paths where parsed JSON fields inform these decisions, including signed-token handling. The writeup explains that a signature can still verify even when the parsed result differs.
- **Other orjson flaws:** the post describes four additional flaws. Track them by mechanism and version range because the CVE numbering for two serializer flaws is inconsistent between CERT/CC and the published record.

Writeup: https://hol.org/blog/orjson-unpatched-rce