# hang-editor Homebrew tap

[Homebrew](https://brew.sh) packages for
[hang](https://github.com/hang-editor/hang), a modal editor for the
terminal.

## Install

```bash
brew install --cask hang-editor/tap/hang
```

Or tap once and install by name:

```bash
brew tap hang-editor/tap
brew install --cask hang
```

`brew upgrade --cask hang` updates it to the latest release.

## How this tap is updated

Don't edit `Casks/` by hand. GoReleaser rewrites `Casks/hang.rb` on
every release of hang (see `homebrew_casks` in hang's
[`.goreleaser.yaml`](https://github.com/hang-editor/hang/blob/main/.goreleaser.yaml)).
