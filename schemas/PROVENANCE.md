# Pinned schema provenance

## `spec@1`

- Source repository: `orin-dx/wisp-plugins`
- Source path: `shared/schemas/spec@1.json`
- Source revision: `b5e2db19cfd2358fe9dcecfce019eab936817e23`
- Schema identifier: `spec@1`
- SHA-256: `4bd715c2623a5ede39e787d3c90f972c5a9e760f84275705048ca54664aeaf3e`

`spec@1.json` is copied byte-for-byte from the recorded source revision. Any
schema update must be added as a new, versioned contract with its own provenance
record; it must not silently alter this file.

## Phase 2 workflow contracts

All four files below are copied byte-for-byte from `orin-dx/wisp-plugins`,
`shared/schemas/`, at `b5e2db19cfd2358fe9dcecfce019eab936817e23`.

| Contract | SHA-256 |
| --- | --- |
| `requirement@1` | `6adf79f1461745ec09962864af09c085a754f887f7a41117bd5afe9d7ebac3d6` |
| `research-report@1` | `44211ff96f73bd8635af8f2067f971f1e6c35c6b53e3b3909833c763b6f86385` |
| `plan@1` | `0ee8f25daca98cd8ae9ed36abf63b9e0c98d354436239c567e9bc3ba8c53079a` |
| `arch-model@1` | `09753f777fb89dbdc954cce7da604d55a0b2ec9e5b520d55d63445efd5388a1d` |

### `arch-model@2`

- Source repository: `orin-dx/wisp-plugins`
- Source path: `shared/schemas/arch-model@2.json`
- Source revision: `9c396140b972ee5a220ab8ae4c9790967d4cca95`
- Schema identifier: `arch-model@2`
- SHA-256: `9a2412cb088a2a43ac5caa35a853de59e163d939c579cf6929c00b3efa1c7da5`

`arch-model@2.json` is copied byte-for-byte from the recorded source revision. It is additive to `arch-model@1`; Wisp retains the version-one validator and does not migrate canonical model documents.

### `implementation-context@1`

- Source repository: `orin-dx/wisp-plugins`
- Source path: `shared/schemas/implementation-context@1.json`
- Source revision: `9c396140b972ee5a220ab8ae4c9790967d4cca95`
- Schema identifier: `implementation-context@1`
- SHA-256: `6918c30fedc871adc9bbf91ef115fbb35669939b606adff2abbf80da7e2cfd54`

The vendored bytes match the schema at the recorded source revision. The recorded revision is on the `main` history of `orin-dx/wisp-plugins`; keep it there before merging or releasing a consumer that depends on it.
