# artcraft-nix

Unofficial Nix packaging for the [ArtCraft](https://getartcraft.com/apps) Crafting Apps. Upstream: <https://github.com/storytold>.

The apps are early-stage (alpha) software. Expect bugs and missing features.

## Contents

- [Packages](#packages)
- [Try without installing](#try-without-installing)
- [Use in your own flake](#use-in-your-own-flake)
  - [NixOS: direct package reference](#nixos-direct-package-reference)
  - [NixOS: overlay](#nixos-overlay)
  - [Home Manager](#home-manager)
  - [nix profile](#nix-profile)
  - [Dev shell](#dev-shell)
- [Pinning and updating](#pinning-and-updating)
- [Limitations](#limitations)
- [License](#license)

## Packages

Apps: `photocraft`, `vectorcraft`, `filmcraft`, `lightcraft`, `pdfcraft`, `effectcraft`, `designcraft`, `wordcraft`, `soundcraft`, `deckcraft`, `cadcraft`, `gridcraft`, `figcraft`.

Every app `<name>` provides two outputs:

| Output | Description |
|---|---|
| `<name>-deb` | Upstream release `.deb`, unpacked and patched with autoPatchelf. Includes desktop file, icons and mime data. No compiling. |
| `<name>` | Alias for `<name>-deb`. |

Platform: `x86_64-linux`.

## Try without installing

```sh
nix run github:axioncs/artcraft-nix#vectorcraft
```

## Use in your own flake

Add the input:

```nix
inputs.artcraft.url = "github:axioncs/artcraft-nix";
```

### NixOS: direct package reference

Recommended. Uses the exact builds CI caches.

```nix
{
  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
    artcraft.url = "github:axioncs/artcraft-nix";
  };

  outputs = { nixpkgs, artcraft, ... }: {
    nixosConfigurations.myhost = nixpkgs.lib.nixosSystem {
      system = "x86_64-linux";
      modules = [
        ({ pkgs, ... }: {
          environment.systemPackages = with artcraft.packages.${pkgs.stdenv.hostPlatform.system}; [
            photocraft
            vectorcraft
          ];
        })
      ];
    };
  };
}
```

### NixOS: overlay

Exposes everything as `pkgs.artcraft.<name>`.

```nix
modules = [
  { nixpkgs.overlays = [ artcraft.overlays.default ]; }
  ({ pkgs, ... }: {
    environment.systemPackages = with pkgs.artcraft; [
      photocraft
      vectorcraft
    ];
  })
];
```

With the overlay, packages are built against your `pkgs`, so they differ from the CI builds.

### Home Manager

Standalone or as a NixOS module:

```nix
{ pkgs, inputs, ... }: {
  home.packages = [
    inputs.artcraft.packages.${pkgs.stdenv.hostPlatform.system}.photocraft
  ];
}
```

Pass `inputs` with `extraSpecialArgs = { inherit inputs; };` (standalone) or `home-manager.extraSpecialArgs` (NixOS module). Or add the overlay to `nixpkgs.overlays` and use `pkgs.artcraft.photocraft`.

### nix profile

```sh
nix profile add github:axioncs/artcraft-nix#photocraft
nix profile upgrade --all
```

### Dev shell

```nix
devShells.x86_64-linux.default = pkgs.mkShell {
  packages = [ artcraft.packages.x86_64-linux.pdfcraft ];
};
```

### About `follows`

Do not set `inputs.artcraft.inputs.nixpkgs.follows`. It changes the build inputs and therefore the resulting store paths (the deb builds are cheap either way).

## Pinning and updating

```sh
nix flake update artcraft                 # newest versions
nix flake lock --override-input artcraft github:axioncs/artcraft-nix/<commit>   # pin a commit
```

Versions are recorded in `apps.json`, so a flake lock pins exact app versions and hashes.

## Limitations

- `x86_64-linux` only.
- Not affiliated with ArtCraft or storytold.

## License

Packaging code: MIT (see `LICENSE`). The apps are upstream projects under their own licenses (MIT or Apache-2.0).
