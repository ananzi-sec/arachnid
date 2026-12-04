# arachnid

Signed release binaries for `arachnid`, the ANANZI local detection daemon and CLI. It detects; it does not prevent.

This repository holds releases only. The source is not public.

## Install

On macOS, install with Homebrew:

```sh
brew install ananzi-sec/tap/arachnid
```

The formula ([ananzi-sec/homebrew-tap](https://github.com/ananzi-sec/homebrew-tap)) pins each tarball by its SHA-256 from the signed `SHA256SUMS`.

Or download the tarball for your machine (macOS Apple silicon or Intel, Linux x86_64 or arm64) from [Releases](https://github.com/ananzi-sec/arachnid/releases/latest), then verify and install it:

```sh
minisign -Vm arachnid-0.1.0-x86_64-unknown-linux-musl.tar.gz -p arachnid-minisign.pub
minisign -Vm SHA256SUMS -p arachnid-minisign.pub
sha256sum -c SHA256SUMS
tar -xzf arachnid-0.1.0-x86_64-unknown-linux-musl.tar.gz
install -m 755 arachnid ~/.local/bin/arachnid
arachnid --version
```

On macOS, use the `apple-darwin` tarball and `shasum -a 256 -c SHA256SUMS`. The macOS binaries are not notarized: if a browser download is blocked, clear the quarantine flag after verifying with `xattr -d com.apple.quarantine arachnid`.

## Verify

Releases are signed with minisign key `7EB17761B396180E`. The public key is [`arachnid-minisign.pub`](arachnid-minisign.pub) in this repository. Check the key ID against the Security page on ananzi.dev, which publishes it separately from this download.

A valid signature shows the file was signed by the holder of that key. It does not show the build is free of bugs.
