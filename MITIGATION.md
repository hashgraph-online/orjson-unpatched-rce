# CVE-2026-111182 mitigation

1. **Migrate untrusted-data parsing away from orjson.** Use Python's standard library `json` module, or `pydantic_core` where its API fits. There is no patched upstream orjson release.
2. **Inventory indirect dependencies** with `python3 -m pip show orjson` and, for uv projects, `uv tree --frozen --invert --package orjson`.
3. **Consider meteorjson only as a bridge** where the orjson API is too deep to replace quickly. Trail of Bits says it carries fixes and commits to fixing confirmed vulnerabilities through May 31, 2027, but continued support or a handoff after that is not guaranteed.
4. **Do not rely on downgrading.** The writeup warns older releases may also be affected, and the key-cache flaw's stated range begins at 2.0.10.

Migration can affect speed and built-in handling for NumPy types, dataclasses and datetimes, so review and test the conversion work needed by your application.

Writeup: https://hol.org/blog/orjson-unpatched-rce