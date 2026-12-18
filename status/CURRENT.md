# Current state

2026-12-18 · portfolio active · dependency maintenance complete.

The library and standalone triage app now use refreshed lockfiles. Both passed
the strict dependency audits at the [recorded revision](VALIDATION.md).
Image support uses base64 0.23 and CI pins setup-python 7.1.0. These changes
are unreleased. Applications using this library resolve their own dependencies.

**semantic-operators 0.1.0-alpha.2 is public on crates.io**, with an annotated tag
and published GitHub prerelease. The release contains the flow cancellation fix,
CPython attribution and combined MIT AND Python-2.0 metadata, public error contracts,
examples and docs.rs feature labels. M1–M7 remain implemented and verified.

Published source: `291c8cca0264ed341089af39001d52469e4dd1c9`. All ten hosted jobs
passed on that exact revision. Registry/download/local archive checksums match;
fresh default and optional-feature registry consumers passed. docs.rs serves the
main, TypeSafe, image, blocking and timeout APIs. See [RELEASE](../docs/RELEASE.md)
and [VALIDATION](VALIDATION.md) for immutable receipts.

No release blocker remains. Owner/governance follow-ups from the readiness review
and Unicode diagnostic parity (issue #3) remain tracked. Publication does not
establish unverified rights/account facts or model quality/performance. No live
model calls occurred. Next work is a selected product issue or governance follow-up.
