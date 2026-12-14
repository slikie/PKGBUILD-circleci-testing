# Arch Linux AUR Package Builder

Automated GitHub Actions workflow that builds AUR packages listed in `packages.txt` and publishes them as a custom `pacman` repository via GitHub Releases.

## Managing Packages

Edit [`packages.txt`](packages.txt) (one AUR package name per line; `#` comments and blank lines are ignored) and push to trigger a build.

## Usage in Arch Linux

Add the following to `/etc/pacman.conf`:

```ini
[myrepo]
SigLevel = Optional TrustAll
Server = https://github.com/slikie/PKGBUILD-circleci-testing/releases/download/repo-latest
```

Then sync and install:

```bash
sudo pacman -Syu
sudo pacman -S videoduplicatefinder-webui mailspring-bin command-code-desktop dotool
```
