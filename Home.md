Welcome to the journix wiki!

## 0. Setup Nix
1. [Get Nix running on your system (recommended for macOS)](https://zero-to-nix.com/start/install)    
2. [Uninstall Nix (for installations via the Determinate Systems installer)](https://zero-to-nix.com/start/uninstall)   
3. [Add Xcode to the nix store](https://github.com/ianacaburian/journix/wiki/Add-Xcode-to-nix-store)

## 1. Learn Flakes
**Tutorials**
1. [Nix Flakes: first steps](https://blog.kubukoz.com/flakes-first-steps/)
2. [Practical Nix Flakes](https://github.com/ianacaburian/journix/wiki/Practical-Nix-Flakes)
3. [NIX FLAKES, PART 1: AN INTRODUCTION AND TUTORIAL](https://www.tweag.io/blog/2020-05-25-flakes/)
4. [Nix Flakes by Example, Part 1](https://www.breakds.org/post/flake-part-1-packaging/)
5. [Nix Flakes in Production: What, Why and How](https://www.youtube.com/watch?v=o1Y7rWrPEO8)
6. [Nix flakes, and how to convert to them](https://garnix.io/blog/converting-to-flakes)
7. [Nix Based C++ Workflow From Scratch](https://www.breakds.org/post/nix-based-c++-workflow/)

**References**
- [`nix flake` Reference](https://nixos.org/manual/nix/unstable/command-ref/new-cli/nix3-flake.html)
- [flake.nix Reference](https://github.com/NixOS/nix/blob/master/src/nix/flake.md)
- [Nix Flakes Original Proposal - TWEAG RFC0049 flakes.md](https://github.com/tweag/rfcs/blob/flakes/rfcs/0049-flakes.md)
- [numtide / flake-utils](https://github.com/numtide/flake-utils)

## 2. Learn Derivations
**Tutorials**
1. [Derivations](https://nix.dev/tutorials/first-steps/nix-language#derivations)
2. [Our First Derivation](https://github.com/ianacaburian/journix/wiki/Our-First-Derivation)
3. [Working Derivation](https://nixos.org/guides/nix-pills/working-derivation)
4. [Declarative App Builds and Environments: How to create Nix Derivations](https://lambdablob.com/posts/program-declarative-nix-package-derivations/)
5. [nix derivations](https://fasterthanli.me/series/building-a-rust-service-with-nix/part-9#nix-derivations)
6. [A flake with mkDerivation](https://fasterthanli.me/series/building-a-rust-service-with-nix/part-10#a-flake-with-mkderivation)
7. [How to Write a Nix Derivation](https://www.youtube.com/watch?v=bbW6kgB5F2M)


**References**
- [Nix Derivations Reference](https://nixos.org/manual/nix/stable/language/derivations.html)
- [`stdenv.mkDerivation` Source](https://github.com/NixOS/nixpkgs/blob/master/pkgs/stdenv/generic/make-derivation.nix)
- [Example: hello/default.nix](https://github.com/NixOS/nixpkgs/blob/master/pkgs/applications/misc/hello/default.nix)

## 3. Create Packages
**Tutorials**
1. [Packaging Existing Software With Nix](https://nix.dev/tutorials/learning-journey/packaging-existing-software)
2. [Nixpkgs/Create and debug packages](https://nixos.wiki/wiki/Nixpkgs/Create_and_debug_packages)