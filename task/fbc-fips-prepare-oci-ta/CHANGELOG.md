# Changelog

## Unreleased

### Added

- Binaryless FBC support: when the `dev.konflux-ci.fbc.openshift.versions` label is present on the FBC fragment, the task processes multiple OCP versions and emits version-prefixed bucket indices (e.g. `["4.15-0","4.16-0"]`). Base-image FBC (no label) continues to work unchanged with plain integer indices.
- `createdAt`-based FIPS exemption: bundles created before 2025-01-31 with qualifying subscriptions but without `fips-compliant=true` are skipped.
- Improved `fetch_size` reliability: non-numeric skopeo output is normalised to 0 instead of causing an arithmetic error.
- Sentinel bucket (`none-0`) is emitted in binaryless mode when there are no images to scan, ensuring the check task always runs and can propagate any prepare-step error.

### Changed

- Set step `computeResources` from analyzer MAX+5% (2026-11-05; short retention): `use-trusted-artifact` 3Gi/50m (no observability → match TA default); `get-unique-related-images` 12Gi+`limits.cpu` → 6Gi/1000m (no `limits.cpu`); `split-into-buckets` 192Mi/350m; `create-buckets-artifact` 64Mi/50m (KONFLUX-14672).

### Fixed

- Bumped the `konflux-test` image to `v1.5.13` using the `latest` digest.
- Bumped the `konflux-test` image to `v1.5.11` using the `latest` digest.
- Bumped the `konflux-test` image to `v1.5.9`.
- Bumped the `konflux-test` image to `v1.5.7`.
- Replace the ad-hoc 4-line minor-version arithmetic with a call to the shared `get_prev_ocp_version()` helper now available in `utils.sh` (`konflux-test:v1.5.0`). The helper correctly handles the v5.0 → v4.22 cross-major boundary.

## 0.1

### Added

- Initial version of `fbc-fips-prepare-oci-ta` task
- Extracts unique relatedImages from unreleased FBC operator bundles
- Size-based load balancing across configurable number of buckets
- Parallel image size fetching with mirror support
- Creates OCI artifact with bucket files for matrix expansion
- Error propagation via `test_output.txt` in bucket artifact

### Note

This task is designed to work with `fbc-fips-check-matrix-based-oci-ta` for parallel FIPS checking.
