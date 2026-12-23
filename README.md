# rattle-ed25519

Standalone RFC 8032 `Ed25519` twisted Edwards curve signing & strict verification (RFC 8032 §7.1 verified) — part of the `PraxisGrove` Pure-Rattle extended standard library (`rattle-stdx`).

## Targets

- `//rattle_ed25519`: Pure-Rattle library targeting `x86_64-linux`.
- `//rattle_ed25519_test`: Unit test suite.
- `formal/src/Lib.antt`: Mechanized AnTT formal verification suite (checked by both `antt` fast kernel and `antt-core` Aeneas-proved kernel).

## License

Apache-2.0
