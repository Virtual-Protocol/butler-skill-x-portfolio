# Contributing

## Secret scan

Every commit is checked for secrets before it is made, and again on every push and pull request
(`.github/workflows/secret-scan.yml`). It blocks wallet private keys for any chain (hex, base58,
WIF, xprv, Sui, Aptos), seed phrases, `.env`/keystore/key files and provider tokens. Public test
keys (Hardhat/Anvil defaults, docs examples) are blocked too: generate keys at test time.

One-time setup after cloning:

```bash
brew install gitleaks
git config core.hooksPath .githooks
```

Run it by hand on a range: `sh .githooks/secret-scan.sh --range origin/main HEAD`.

A real key that reached a commit is leaked even if it is removed later: move funds off it and
replace it. A genuine false positive goes in `.gitleaksignore` with a comment saying why (the
fingerprint gitleaks prints, `<path>:secret-file:0` or `<path>:seed-phrase:0`). Never weaken a rule
in `.gitleaks.toml` to get past one hit.
