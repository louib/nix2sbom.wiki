This section covers the various options that `nix2sbom` provides when working with generic Nix Flakes.
If you are looking to generate a SBOM manifest for NixOS systems, have a look at
[the NixOS section](https://github.com/louib/nix2sbom/wiki/Use-nix2sbom-on-NixOS-configurations).

## Basic usage

The nix reference format used by `nix2sbom` is the same as for nix flakes. For example, run the following
command to generate a SBOM for the default package of the flake in the current directory:

```bash
nix2sbom .#
```

## Change the SBOM format
You can select the SBOM format with the `-f` option:
```
nix2sbom .# -f spdx
```

## Change the serialization format
You can select the serialization format with the `-s`:
```
nix2sbom .# -s yaml
```

## Filter out build-time dependencies
The `--runtime` option will filter out the build dependencies from the output.
```
nix2sbom .# --runtime-only
```

## Disable pretty-printing
The `--no-pretty` option can be used to disable pretty printing. This option has no effect when
using YAML as a serialization format.
```
nix2sbom .# --no-pretty
```

## Change the logging level
The `NIX2SBOM_LOG_LEVEL` environment variable can be used to tune the logging level. The accepted values are `DEBUG`, `INFO`, `WARN` and `ERROR`. The default log level is `INFO`.
