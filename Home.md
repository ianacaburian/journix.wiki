Welcome to the journix wiki!

## 0. Setup Nix
1. [Get Nix running on your system (recommended for macOS)](https://zero-to-nix.com/start/install)    
2. [Uninstall Nix (for installations via the Determinate Systems installer)](https://zero-to-nix.com/start/uninstall)   
3. [Add Xcode to the nix store](https://github.com/ianacaburian/journix/wiki/Add-Xcode-to-nix-store)

## 1. Learn Flakes
**Introduction**
- [Nix Flakes: first steps](https://blog.kubukoz.com/flakes-first-steps/)
- [Nix Flakes in Production: What, Why and How](https://www.youtube.com/watch?v=o1Y7rWrPEO8)

**Tutorials**
1. [Practical Nix Flakes](https://github.com/ianacaburian/journix/wiki/1.1-Practical-Nix-Flakes)
2. [NIX FLAKES, PART 1: AN INTRODUCTION AND TUTORIAL](https://www.tweag.io/blog/2020-05-25-flakes/)
3. [Nix Flakes by Example, Part 1](https://www.breakds.org/post/flake-part-1-packaging/)
4. [Nix flakes, and how to convert to them](https://garnix.io/blog/converting-to-flakes)
5. [Nix Based C++ Workflow From Scratch](https://www.breakds.org/post/nix-based-c++-workflow/)

**References**
- [`nix flake` Reference](https://nixos.org/manual/nix/unstable/command-ref/new-cli/nix3-flake.html)
- [flake.nix Reference](https://github.com/NixOS/nix/blob/master/src/nix/flake.md)
- [Nix Flakes Original Proposal - TWEAG RFC0049 flakes.md](https://github.com/tweag/rfcs/blob/flakes/rfcs/0049-flakes.md)
- [numtide / flake-utils](https://github.com/numtide/flake-utils)

## 2. Learn Derivations
**Introduction**
- [Derivations](https://nix.dev/tutorials/first-steps/nix-language#derivations)
- [How to Write a Nix Derivation](https://www.youtube.com/watch?v=bbW6kgB5F2M)

**Tutorials**
1. [Our First Derivation](https://github.com/ianacaburian/journix/wiki/2.1-Our-First-Derivation)
2. [Working Derivation](https://github.com/ianacaburian/journix/wiki/2.2-Working-Derivation)
3. [Declarative App Builds and Environments: How to create Nix Derivations](https://lambdablob.com/posts/program-declarative-nix-package-derivations/)
4. [nix derivations](https://fasterthanli.me/series/building-a-rust-service-with-nix/part-9#nix-derivations)
5. [A flake with mkDerivation](https://fasterthanli.me/series/building-a-rust-service-with-nix/part-10#a-flake-with-mkderivation)

**References**
- [Nix Derivations Reference](https://nixos.org/manual/nix/stable/language/derivations.html)
- [`stdenv.mkDerivation` Source](https://github.com/NixOS/nixpkgs/blob/master/pkgs/stdenv/generic/make-derivation.nix)
- [Example: hello/default.nix](https://github.com/NixOS/nixpkgs/blob/master/pkgs/applications/misc/hello/default.nix)

## 3. Create Packages
**Introduction**
- [Nixpkgs/Create and debug packages](https://nixos.wiki/wiki/Nixpkgs/Create_and_debug_packages)

**Tutorials**
1. [Packaging Existing Software With Nix](https://github.com/ianacaburian/journix/wiki/3.1-Packaging-Existing-Software-With-Nix)
2. [Nixing Juce](https://github.com/ianacaburian/journix/wiki/3.2-Nixing-Juce)
3. TODO: juce-flakes tutorial