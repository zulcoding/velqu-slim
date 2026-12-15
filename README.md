# Velqu Slim (AI Studio experiment)

Slim subset of [ther12k/velqu](https://github.com/ther12k/velqu) master `2b4a8f41`, created because AI Studio import caps at 1000 files and the full repo (Rust workspace, 14 crates) does not fit / has no cargo there.

Included: `examples/proof` app + `packages/{core,schema,contract,treaty}` TypeScript sources only.
Not included: Rust runtime, other packages, benchmarks, CI. This is for AI Studio experimentation only — canonical development stays in ther12k/velqu via PR + review gates. Changes here are not merged automatically.
