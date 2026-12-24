+++
title = "Contributing"
weight = 9
sort_by = "weight"
+++

The names are the heart of the project, and every name helps everyone with that ECU. There are three ways to
contribute:

- **A few lines in a `names\<ECU>.tsv` file.** Best for names you found yourself, or to fix or fill in anything the
  untrimmed names lack. See [The names format](@/contributing/names-format.md).
- **Untrimmed names.** For decrypted CAFDs from a psdzdata old enough to still carry BMW's own names (PSdZData 54.1 and
  older), run `OpenLauncher.exe untrimmed pack-caf <folder>` (v3: `python ocm\untrimmed.py pack-caf <folder>`). They go
  into `definitions\untrimmed\bmw\<CAFD id>.tsv.gz`, by layout, and never remove existing names. Open a pull request
  with the changed `.tsv.gz` files.
- **Whole files in `definitions\`:** definition XMLs (`<CafdDefinition>`) or FDL cheat sheets (`<FDL>`) you already
  have. Their names are merged automatically, and a definition XML also covers people whose psdzdata lacks that CAFD
  version.

Names go to the `main` branch, for every OpenLauncher version at once.

**Code** is welcome too, on a branch of its own:

- **v4:** [`rust-test`](https://github.com/shamair28/OpenCAFDMap/tree/rust-test) (Rust, and Java for the part inside
  E-Sys). Start with
  [docs/RUST_PORT.md](https://github.com/shamair28/OpenCAFDMap/blob/rust-test/docs/RUST_PORT.md) and
  [docs/AGENT.md](https://github.com/shamair28/OpenCAFDMap/blob/rust-test/docs/AGENT.md).
- **v3:** [`v3-testing`](https://github.com/shamair28/OpenCAFDMap/tree/v3-testing) (Python, and the scripts inside
  E-Sys).

Keep the launcher-only rule: nothing may be installed into, patched into or written to the E-Sys folder.

- [The names format](@/contributing/names-format.md)
- [Finding names](@/contributing/finding-names.md)
- [Before you open a pull request](@/contributing/pull-requests.md)
