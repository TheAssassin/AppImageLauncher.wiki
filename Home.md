# AppImageLauncher Wiki

      [![AppImageLauncher logo](https://github.com/TheAssassin/AppImageLauncher/blob/master/resources/icons/hicolor/192x192/apps/AppImageLauncher.png?raw=true "Repository Home Page")](https://github.com/TheAssassin/AppImageLauncher)

Welcome! 🎉 This is an open wiki intended for easy sharing of helpful information from the userbase of AppImageLauncher, where everyone is welcome to add and edit pages.

## Installation

| 🗒️ **NOTE:** 🗒️ |
|:-----------------|
| _Some Linux and BSD distributions have begun including AppImageLauncher among their sets of preinstalled packages. Look and see if yours is one of them before continuing with the manual installation instructions below._ | 

## DEB package (Debian and derivatives such as Ubuntu, Linux Mint, et al.)

Please visit the [Installing on Ubuntu/Debian](https://github.com/TheAssassin/AppImageLauncher/wiki/Install-on-Ubuntu-or-Debian) page.

## RPM package (RHEL/Fedora, SUSE, et al.)

We provide official RPM packages for download and installation of every tagged release on the repository's [Releases](https://github.com/TheAssassin/AppImageLauncher/releases/latest) page.

## AUR package (Arch Linux and derivatives such as EndeavourOS, KaOS, et al.)

AppImageLauncher is available as two community-maintained (unofficial) packages in the Arch User Repository (AUR).

- [appimagelauncher](https://aur.archlinux.org/packages/appimagelauncher) – Tagged, stable releases
- [appimagelauncher-git](https://aur.archlinux.org/packages/appimagelauncher-git) – Nightly builds

Commands to install them using pacman and some of the more popular AUR helpers are:

### Stable release

- [Pacman](https://archlinux.org/pacman/)
  ```sh
  sudo pacman -S appimagelauncher
  ```
- [Yay](https://github.com/Jguer/yay)
  ```sh
  yay -S appimagelauncher
  ```
- [Paru](https://github.com/morganamilo/paru)
  ```sh
  paru -S appimagelauncher
  ```

### Nightly release

- Pacman
  ```sh
  sudo pacman -S appimagelauncher-git
  ```
- Yay 
  ```sh
  yay -S appimagelauncher-git
  ```
- Paru
  ```sh
  paru -S appimagelauncher-git
  ```

### Manjaro 

AppImageLauncher comes preinstalled on most editions of Manjaro. If it doesn't appear to be functioning, try a manual installation with [Pamac](https://wiki.manjaro.org/index.php/Pamac) using the following commands:

- Stable release
  ```sh
  pamac build appimagelauncher
  ```
- Nightly release
  ```sh
  pamac build appimagelauncher-git
  ```

## Other package repositories

   [![Packaging status](https://repology.org/badge/vertical-allrepos/appimagelauncher.svg)](https://repology.org/project/appimagelauncher/versions)

## Unsupported distributions

Regrettably, with limited developer resources, AppImageLauncher cannot be natively packaged for every Linux distribution. We are aware of a lack of support for the following distributions and would gladly welcome [pull requests](https://github.com/TheAssassin/AppImageLauncher/pulls) that provide the packaging toolchain and configuration for:

- Elementary OS
