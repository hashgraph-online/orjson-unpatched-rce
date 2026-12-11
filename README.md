# CVE-2026-111182: orjson parser key-cache flaw

**Product:** orjson 2.0.10 through 3.13.0 are affected by the key-cache flaw in `loads()`; Trail of Bits warns older releases may also be affected
**Fix:** migrate untrusted-data parsing to the Python standard library `json` module or `pydantic_core`; Trail of Bits' `meteorjson` fork is a bridge
**Full writeup:** [Five orjson flaws (CVE-2026-111182, VU#691395) have no upstream patch](https://hol.org/blog/orjson-unpatched-rce) on hol.org

This is a defensive companion to the HOL writeup. It covers the exposure check, migration options and what to review afterwards. It contains no exploit code.

## Summary

CVE-2026-111182 is a flaw in orjson's `loads()` parser. The parser caches object keys by their 64-bit hash and, on a hash collision, reuses a cached key string without comparing the strings. In the conditions described in the writeup, attacker-influenced JSON can therefore be interpreted with a value assigned to a different field. The writeup describes a signed-token example where the signature still verifies but the parsed result differs.

The affected range given for this flaw is orjson 2.0.10 through 3.13.0. Trail of Bits warns that older releases may also be affected. There is no patched upstream release. No source reports exploitation in the wild, and the post says the flaw was not in CISA's Known Exploited Vulnerabilities catalog when checked on December 10, 2026.

The post covers four other orjson flaws as well: CVE-2026-111186, CVE-2026-111189, CVE-2026-120505 and CVE-2026-120506. The records and CERT/CC's assignments for the last two do not line up, so track those issues by mechanism and version range as described in the writeup.

## Are you exposed?

Check installed environments and dependency trees, including indirect dependencies:

```sh
python3 -m pip show orjson
uv tree --frozen --invert --package orjson
```

The `Required-by` field from `pip show` identifies packages that require orjson. Review whether long-lived services use `orjson.loads()` on attacker-influenced JSON. The writeup identifies this as the parser flaw's relevant service condition.

## Fix

There is no fixed upstream orjson release to upgrade to. Move paths that handle untrusted data to Python's standard library `json` module, or to `pydantic_core` where its API fits. Trail of Bits' `meteorjson` fork keeps the orjson 3.13 API and carries fixes for these flaws; treat it as a bridge, not a guaranteed long-term replacement.

See [MITIGATION.md](MITIGATION.md) and [DETECTION.md](DETECTION.md).

## HOL Guard

HOL Guard is free and open source. The post says Guard Desktop is available for macOS 13 or later on Apple silicon, Windows x64 and Linux x86_64, and that a one-command terminal install is also available. After installing, `hol-guard doctor` confirms the daemon is running and the intercept layer is active.

For a migration, package additions and removals are changes to review. The post points to guidance for making a coding agent ask before npm or pip installs, so package changes can be kept behind approval.

## Sources

- HOL: [Five orjson flaws (CVE-2026-111182, VU#691395) have no upstream patch](https://hol.org/blog/orjson-unpatched-rce)
- CERT/CC vulnerability note VU#691395: https://kb.cert.org/vuls/id/691395
- CVE record CVE-2026-111182: https://www.cve.org/CVERecord?id=CVE-2026-111182
- Trail of Bits meteorjson fork: https://github.com/trailofbits/meteorjson