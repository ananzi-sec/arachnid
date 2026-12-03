# arachnid

Signed release binaries for `arachnid`, the ANANZI local detection daemon and CLI. It detects; it does not prevent.

This repository holds releases only. The source is not public.

## Install (Linux)

Download the tarball for your machine from [Releases](https://github.com/ananzi-sec/arachnid/releases/latest), then verify and install it:

```sh
minisign -Vm arachnid-0.1.0-x86_64-unknown-linux-musl.tar.gz -p arachnid-minisign.pub
minisign -Vm SHA256SUMS -p arachnid-minisign.pub
sha256sum -c SHA256SUMS
tar -xzf arachnid-0.1.0-x86_64-unknown-linux-musl.tar.gz
install -m 755 arachnid ~/.local/bin/arachnid
arachnid --version
```

macOS builds and a Homebrew tap are coming.

## Verify

Releases are signed with minisign key `7EB17761B396180E`. The public key is [`arachnid-minisign.pub`](arachnid-minisign.pub) in this repository. Check the key ID against the Security page on ananzi.dev, which publishes it separately from this download.

A valid signature shows the file was signed by the holder of that key. It does not show the build is free of bugs.
