# Voxxy CLI releases

Release archives of the Voxxy command line for macOS, consumed by the Homebrew formula
[`delorenj/tap/voxxy`](https://github.com/delorenj/homebrew-tap). Each release holds one
`voxxy-cli_<version>_macos.tar.gz`: a Python 3.13 wheelhouse for `arm64/` and `x86_64/`, the
CLI's own wheel included. `brew install` installs only these wheels and never reaches PyPI.

```bash
brew install delorenj/tap/voxxy
voxxy join 'https://<voxxy server>/join#<code>'   # the one-time link you were sent
voxxy speak "hello"
```

`voxxy join` keeps this computer's key in the login Keychain and writes only a reference to it
in `~/.config/voxxy/config.toml`.
