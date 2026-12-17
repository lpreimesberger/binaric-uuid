# binaric-uuid

A pure-[Binaric](https://github.com/lpreimesberger/binaric-uuid) library of
128-bit identifier codecs: **UUID v4**, **UUID v7**, canonical UUID
**parse/format**, **ULID**, and **Crockford Base32**.

Everything is authored as Binaric `.sexpr` RVSDG graphs. The corpus value is in
the **bit-packing** (shifts, masks, `select` decision trees, `buf`-based byte
assembly) and the **capability threading** of `(cap public_rng)` and
`(cap clock)`.

## Representation

A UUID or ULID is a 128-bit value, represented throughout the library as a
16-byte `bytes` value in **big-endian** order. Canonical UUID strings are
lowercase, hyphenated `8-4-4-4-12` form. ULID strings are 26 characters of
Crockford Base32 (48-bit millisecond timestamp, then 80 bits of randomness).

## Public API

| Root | Signature | Effects | Entry caps |
| --- | --- | --- | --- |
| `uuid_v4` | `(cap public_rng) -> (cap public_rng) bytes` | `crypto` | `public_rng` |
| `uuid_v7` | `(cap public_rng) (cap clock) -> (cap public_rng) (cap clock) bytes` | `crypto clock` | `public_rng clock` |
| `uuid_format` | `bytes -> str` | — | — |
| `uuid_parse` | `str -> bool bytes` | — | — |
| `uuid_version` | `bytes -> i64` | — | — |
| `uuid_variant` | `bytes -> i64` | — | — |
| `ulid_generate` | `(cap public_rng) (cap clock) -> (cap public_rng) (cap clock) str` | `crypto clock` | `public_rng clock` |
| `ulid_parse` | `str -> bool bytes` | — | — |
| `ulid_timestamp` | `str -> bool i64` | — | — |
| `crockford_encode` | `bytes -> str` | — | — |
| `crockford_decode` | `str -> bool bytes` | — | — |

### UUID

- **`uuid_v4`** draws 16 random bytes from `(cap public_rng)` and sets the
  version nibble to `4` and the variant to RFC `10`.
- **`uuid_v7`** lays out the RFC 9562 bit fields: 48-bit `unix_ts_ms`
  (big-endian, from `(cap clock)`), 4-bit version `7`, 12-bit `rand_a`,
  2-bit variant `10`, and 62-bit `rand_b`. The timestamp is masked to 48 bits;
  randomness comes from `(cap public_rng)`.
- **`uuid_format`** renders 16 bytes as the canonical `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`
  lowercase string.
- **`uuid_parse`** parses the canonical form (also accepting uppercase hex),
  validating length and hyphen positions, and returns `(ok, 16 bytes)`.
- **`uuid_version`** extracts the 4-bit version nibble (e.g. `4`, `7`).
- **`uuid_variant`** extracts the 2-bit variant field as `0..3` (RFC `10` → `2`).

### ULID & Crockford Base32

- **`crockford_encode`** encodes a 128-bit value (16 bytes) into 26 characters
  using Crockford Base32 (`0123456789ABCDEFGHJKMNPQRSTVWXYZ`). The top 48 bits
  are encoded as 10 characters (2 leading zero bits), the low 80 bits as 16
  characters. This is exactly the ULID string encoding.
- **`crockford_decode`** decodes 26 characters back to 16 bytes, rejecting
  non-canonical input (wrong length, characters outside the alphabet, or a
  leading timestamp character `> 7`).
- **`ulid_generate`** composes a 48-bit millisecond timestamp from
  `(cap clock)` with 80 random bits from `(cap public_rng)` and encodes the
  result. It is not guaranteed monotonic within the same millisecond (no
  monotonic counter capability is consumed).
- **`ulid_timestamp`** decodes a ULID and returns its 48-bit millisecond
  timestamp.
- **`ulid_parse`** is a thin alias of `crockford_decode`.

## Usage

Author / check / test / build from this repo:

```sh
binaric project import-dir lib        # (and test/, if using test wrappers)
binaric project check --strict
binaric project test                  # pure roots only, interp + BIRC
binaric project build --all           # -> dist/binaric-uuid.bnr
```

Run the effectful roots from the built bundle (caps supplied by type):

```sh
binaric run dist/binaric-uuid.bnr --root uuid_v4      --allow-crypto
binaric run dist/binaric-uuid.bnr --root uuid_v7      --allow-crypto
binaric run dist/binaric-uuid.bnr --root ulid_generate --allow-crypto
binaric run dist/binaric-uuid.bnr --root uuid_format  '#x"00112233445566778899aabbccddeeff"'
```

Pure roots can also be exercised straight from a `.sexpr` source or the store:

```sh
binaric store run uuid_format '#x"00112233445566778899aabbccddeeff"'
binaric store run crockford_decode 01ARZ3NDEKTSV4RRFFQ69G5FAV
```

## Layout

```text
binaric-uuid/
├── README.md
├── LICENSE                 # MIT
├── binaric.json            # manifest: roots, bundle target, tests
├── lib/                    # library .sexpr sources (one file per subgraph)
├── test/                   # pure roundtrip / known-vector test wrappers
├── keys/                   # committed *.bpub.json only (never *.bkey.json)
├── .binaric/               # git-native object store (`binaric git init`)
└── dist/                   # (gitignored) built .bnr artifacts
```

Internal subgraphs (`u48_to_be6`, `u40_from_be5`, `hex_encode16`,
`crockford_encode_u48`, …) are swept into the bundle automatically as the
transitive call closure of the public roots.

## License

MIT — see [LICENSE](LICENSE).
