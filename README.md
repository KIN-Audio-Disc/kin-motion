# kin-motion

The motion family repository: one engine, **nautilus** (input, animation and
HID models — wheel cursor, ring decode, polar menu, scroll staging and motion
samplers). Its source, headers, tests and docs live under `nautilus/`.

Migrated from `kin-engines` at commit `34a44cdd` (34a44cdd51ae10f39dd3c4fbb1e5a448641e6a25), per `KIN-AGENTS/docs/ADR/0003-family-repos.md`.

## License

AGPL-3.0 — original code is licensed under the GNU Affero General Public
License v3.0 (see [LICENSE](LICENSE) and [NOTICE](NOTICE)). Third-party
components keep their own terms.

## Build and test

From the repository root (the family root gate, also run in
`.github/workflows/gates.yml`):

```sh
cmake --preset host-debug
cmake --build --preset host-debug
ctest --preset host-tests --output-on-failure --no-tests=error
```

The root is not a superbuild: it configures, builds and tests nautilus in its
own CMake root and build tree.

## Consumers

Consumer pins are updated separately by the consumers themselves; this
repository does not push or rewrite pins in leafOS, branchOS or the website.
