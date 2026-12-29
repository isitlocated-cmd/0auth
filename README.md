# 0auth — OwnAuth

**Your authenticator codes on your own server, recoverable from paper. No vendor account anywhere in the chain.**

OwnAuth is a self-sovereign TOTP authenticator. The codes live in an encrypted vault on your own device (`ownauth-vault-v1`, AES-256-GCM + PBKDF2-SHA-256), back themselves up — ciphertext only — to a backup service running on your own hardware, and restore with nothing but a recovery code you wrote down on paper plus your vault password. Lose the phone, reload it, replace it: paper and your own server are the whole road back. No Google account, no Microsoft account, no vendor cloud stands between you and your own second factor.

This repository is the canonical home of OwnAuth. The private working repo is elsewhere; what lands here is verified before it ships.

## What's here

- `source/` — the offline authenticator app (a PWA; it works with the network off and talks to nothing but the backup server you point it at). Live app: https://jasethepeople.github.io/ownauth-site/
- `server/` — the backup service. Binds to your tailnet/loopback only, stores ciphertext only (it can never read your codes), and holds a hash of the recovery code — never the code itself. Devices pair with a single-use, 10-minute code issued on the server.
- `SPEC.md` / `TASK.md` — the build documents of record.

## State

This is OwnAuth v3 (FULL PASS, 42/42 test groups, verified Dec 29, 2026), shipped live the same day. On top of the v2 base — 35/35 groups and the Dec 29, 2026 live rescue drill, where a wiped phone-side vault restored from only the paper recovery code + vault password and reproduced the codes exactly — v3 adds: a printable recovery kit with a 2-of-3 Shamir split of the recovery code (any two shares restore; one alone reveals nothing), QR enrollment that fails loudly into paste/manual entry instead of dead-ending, visible backup health with a server test-alert, and add-account buttons that stay on the main screen no matter how many accounts the vault holds. The vault format is unchanged (`ownauth-vault-v1`); v2 vaults open in v3 untouched.

## The law of the design

- The recovery path must be independent of the thing it recovers.
- Sync is not backup. The server holds a locked box; the keys never leave your hands.
- If a step needs a company's account to work, that step is a defect.
