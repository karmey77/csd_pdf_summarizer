# Security status: orjson (December 2026)

This repository is a portfolio prototype, not a production service. Its previous direct requirement `orjson==3.10.16` is affected by both reported advisories.

## Partial mitigation

- Pin `orjson==3.10.5` to avoid the affected version range 3.10.6–3.13.0 of CVE-2026-120506 (heap buffer overflow). This is a targeted **partial mitigation**, not a complete security fix.
- **CVE-2026-111182 remains**: hash-collision-based incorrect JSON key decoding affects orjson 2.0.10–3.13.0, including 3.10.5. At the time of this change no fixed upstream release has been verified.
- Do **not** claim either Dependabot alert is fully resolved or dismiss the remaining alert without evidence.

## Operational precautions until a fixed release exists

1. Avoid exposing the prototype to untrusted input or running it as a public service. Keep it restricted to trusted operators and trusted documents.
2. Avoid using `orjson.loads` for security-sensitive JSON (authentication, access control, signed payloads or cross-user data). Use the standard library `json` for such data when directly controlled by the application.
3. Check dependencies that import orjson transitively: removing the direct requirement **alone** does not guarantee the package is removed from the environment.
4. In a clean, disposable Python environment, run `python -m pip install -r requirements.txt`, inspect `python -m pip check` and `python -m pip show orjson`, then run application smoke tests before merging or deploying. CI compatibility has not yet been validated.
5. Revisit both advisories when a patched upstream release becomes available; replace the temporary pin and rerun dependency auditing.

References:
- https://github.com/advisories/GHSA-x24x-6cph-g679
- https://github.com/advisories/GHSA-8w9h-qcf8-jg86
