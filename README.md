# Synthetiq Module Testing

Private opt-in QA workspace, separate from the production Synthetiq Modules 2 feed. Shared discovery design copied from production commit `434c79b9ebc9b1825e1879485324e500bea4c8f7`.

## Candidate packages

- [AniZone 0.1.0-beta.5](modules/anizone/anizone-0.1.0-beta.5.zip)
- [Anime-Dunya 0.1.0-beta.7](modules/animedunya/animedunya-0.1.0-beta.7.zip)

Exact package bytes recovered from the owner's development archive and verified against the QA handoff hashes. Download the ZIPs individually while signed in to GitHub. Standalone import, native playback, and physical-device acceptance remain unverified. Test only media explicitly cleared for the integration. Provisional module identities are not registered publication identities.

The repository.json feed is intentionally disabled and empty pending identity assignment, signing and acceptance. A private GitHub URL is not an anonymous Player import URL. No production signing credentials, CI workflows, or release automation are copied.

See [catalogue design](docs/CATALOGUE_DESIGN.md) and [checksums](SHA256SUMS).
