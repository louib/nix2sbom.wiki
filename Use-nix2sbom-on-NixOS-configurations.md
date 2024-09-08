NixOS configurations are just a special case of Nix configurations, so `nix2sbom` can be
used to generate SBOM manifests in this case as well.

## From a NixOS system
The SBOM for the current NixOS system can be obtained with the following command:
```bash
nix2sbom --current-system
```

## From a NixOS Nix flake
Assuming that the NixOS host that you want to generate a SBOM manifest for is called `hostname`,
run the following command:
```bash
nix2sbom .#nixosConfigurations.hostname.config.system.build.toplevel
```
