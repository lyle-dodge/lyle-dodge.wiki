```bash
ssh-keygen -t ed25519 -C "your-email@accenture.com" -f ~/.ssh/id_ed25519_signing
```

Add at GitHub → Profile → Settings → SSH and GPG Keys → New SSH Key

```bash
git config [--global] gpg.format ssh
git config [--global] user.signingkey ~/.ssh/id_ed25519_signing.pub
git config [--global] commit.gpgsign true
```