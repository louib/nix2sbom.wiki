## With flakes

The nix reference format used by `nix2sbom` is the same as for nix flakes. For example, run the following
command to generate a SBOM for the default package of the flake in the current directory:

```bash
nix2sbom .#
```

## On NixOS
The SBOM for the current NixOS system can be obtained with the following command:
```bash
nix2sbom --current-system
```

## SBOM Formats
You can select the SBOM format with the `-f` option:
```
nix2sbom .# -f spdx
```

## Serialization Formats
You can select the serialization format with the `-s`:
```
nix2sbom .# -s yaml
```

## Runtime dependencies only
The `--runtime` option will filter out the build dependencies from the output.
```
nix2sbom .# --runtime-only
```

## Logging

The `NIX2SBOM_LOG_LEVEL` environment variable can be used to tune the logging level. The accepted values are `DEBUG`, `INFO`, `WARN` and `ERROR`. The default log level is `INFO`.
