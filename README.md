# schema-bridge

Converts [mise](https://mise.jdx.dev) settings (`mise.toml`) to [Trunk](https://trunk.io) settings (`.trunk/trunk.yaml`). Runs on Deno.

## Commands

```sh
deno task generate   # write generated/generated_transformers.ts
deno task apply      # apply the generated transformers
```

Set `TRUNK_YAML_PATH` to the template `trunk.yaml`. The result is written to the project's `.trunk/trunk.yaml`, or to the path in `PUSHD_ROOT_TRUNK_YAML` if that is set. The code expects to sit inside a larger project and reads that project's `mise.toml`, so it does not run from a clone on its own.

The tests are placeholders.

## Licence

[MIT](./LICENSE)
