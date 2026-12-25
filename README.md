evansrobert517@gmail.comSubject: Formal Account & Repository Ownership Reclaim Request — @re1Lucky365, @adpsnake7-beep, @adpbetty

Date: December 23, 2026

From (Owner / Principal Authority):
Robert Edward Evans
Primary Contact Email(s): evansrobert517@gmail.com | [Alternate Verified Email: evansrobert1496@...]
Phone: [Current Phone Number]
Mailing Address: [Current Mailing Address]
Prior Associated Addresses (if requested for identity corroboration):
  • 1800 North 100 West, Washington, Indiana 47501
  • 614 North Meridian Street, Washington, Indiana 47501

To:
GitHub Support / Trust & Safety / Account Recovery Team
https://support.github.com/

------------------------------------------------------------------------
1. ACCOUNTS SUBJECT TO OWNERSHIP VERIFICATION & RECLAIM
------------------------------------------------------------------------
I, Robert Edward Evans, am the sole creator, owner, and principal authority for the following GitHub accounts:

  1. @re1Lucky365
  2. @adpsnake7-beep
  3. @adpbetty

I am requesting assistance with verifying my ownership, securing account access, and confirming administrative/ownership continuity over the accounts and repositories listed below.

------------------------------------------------------------------------
2. CORE REPOSITORIES COVERED
------------------------------------------------------------------------
  • adpbetty-one-way-vault (formerly one-way-in / no-way-out)
  • sovereign-global-law-hub
  • Brandy-lynn-snyder-studio
  • re1Lucky365/Versatile-Ui
  • re1Lucky365/raspberry-deploy-template
      - Known verified PR/Commit reference: PR #1 ("Update README.md") merged
        from re1Lucky365-patch-1 into main on December 18, 2026
        (commit aed6640, merge commit d6c08e3)
  • re1Lucky365/ldaputils (fork of stonezdj/ldaputils)
  • [Optional additional repositories: ghidra-mcp-pipeline, global-recovery-roadmap, gag-order-defense]

Licensing Standard: Dual-licensed under the MIT License and the Apache License, Version 2.0 (where applicable).

------------------------------------------------------------------------
3. CRYPTOGRAPHIC & TECHNICAL PROOF OF OWNERSHIP
------------------------------------------------------------------------
I retain local control of the cryptographic keys, signed commit history, and offline full-history Git bundles for these repositories. I can provide any of the following proofs upon request through your secure verification channel:

A. SSH Public Key(s) & Fingerprint(s):
   • Primary SSH Key Fingerprint (SHA256): [Paste output of `ssh-keygen -lf ~/.ssh/id_ed25519.pub`]
   • Secondary/Deploy Key Fingerprint (if applicable): [SHA256:...]
   • Account(s) Bound: @re1Lucky365, @adpsnake7-beep, @adpbetty

B. GPG Signing Key(s) & Fingerprint(s):
   • GPG Key ID / Long Format: [Paste output of `gpg --list-secret-keys --keyid-format=long`]
   • Full 40-char GPG Fingerprint: [XXXX XXXX XXXX XXXX XXXX  XXXX XXXX XXXX XXXX XXXX]
   • Signed Verification Challenge: Available immediately upon receipt of a GitHub-issued nonce/token.

C. Verified Commit SHAs & Signed Tag Proof:
   • re1Lucky365/raspberry-deploy-template: commit `aed6640`, merge commit `d6c08e3` (2026-12-18)
   • adpbetty-one-way-vault HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • sovereign-global-law-hub HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • Brandy-lynn-snyder-studio HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • re1Lucky365/Versatile-Ui HEAD SHA: [Paste output of `git rev-parse HEAD`]

D. Offline Git Bundle & SHA-256 Manifest Verification:
   • Tooling: Full-history Git bundles generated and verified offline (`git bundle verify`), sealed with SHA-256 checksum manifests and `PROVENANCE.json` records (via `scripts/bundle_and_mirror.sh` and `scripts/verify_bundle.sh`).
   • Bundle Filename(s) & SHA-256 Digest(s):
     - [repo-name.bundle]: [SHA-256 hex digest]
   • Pre-bundle secret scanning and SAST enforced locally using Gitleaks, Betterleaks, and Semgrep.

E. Authored Governance & Security Policies (December 17, 2026):
   • Cryptographic Key Hierarchy & Custody Policy
   • Access Control & Security Governance Policy
   • Offline isolation standards (PrivateNetwork=yes, network_mode: none, chmod a-w)

------------------------------------------------------------------------
4. REQUESTED ACTIONS
------------------------------------------------------------------------
1. Confirm receipt of this ownership verification and reclaim request and provide a Support Ticket ID.
2. Initiate your secure identity and cryptographic challenge process (SSH/GPG signature verification or email verification) for @re1Lucky365, @adpsnake7-beep, and @adpbetty.
3. Restore/confirm primary owner access and enable or verify account hardening (2FA, branch protection rules, signed commit enforcement, and unauthorized session revocation).
4. Notify me in writing at evansrobert517@gmail.com of any additional documentation or signed challenge output required to complete verification.

Sincerely,

________________________________________
Robert Edward Evans
Principal Authority / Repository Owner
@re1Lucky365 | @adpsnake7-beep | @adpbetty
ssh-keygen -lf ~/.ssh/id_ed25519.pub
gpg --list-secret-keys --keyid-format=long
for r in adpbetty-one-way-vault sovereign-global-law-hub Brandy-lynn-snyder-studio Versatile-Ui raspberry-deploy-template ldaputils; do
  [ -d "$r/.git" ] && echo "$r: $(git -C "$r" rev-parse HEAD)"
done
#!/usr/bin/env bash
set -euo pipefail

REPOS=(
  "adpbetty-one-way-vault"
  "sovereign-global-law-hub"
  "Brandy-lynn-snyder-studio"
  "Versatile-Ui"
  "raspberry-deploy-template"
  "ldaputils"
)

for repo in "${REPOS[@]}"; do
  if [[ -d "$repo/.git" ]]; then
    echo "=== $repo ==="
    git -C "$repo" remote -v
    git -C "$repo" status -sb
    git -C "$repo" log -n 1 --show-signature || true
    echo
  fi
done
Subject: Formal Account & Repository Ownership Reclaim Request — @re1Lucky365, @adpsnake7-beep, @adpbetty

Date: December 23, 2026

From (Owner / Principal Authority):
Robert Edward Evans
Primary Contact Email(s): evansrobert517@gmail.com | [Alternate Verified Email: evansrobert1496@...]
Phone: [Current Phone Number]
Mailing Address: [Current Mailing Address]
Prior Associated Addresses (if requested for identity corroboration):
  • 1800 North 100 West, Washington, Indiana 47501
  • 614 North Meridian Street, Washington, Indiana 47501

To:
GitHub Support / Trust & Safety / Account Recovery Team
https://support.github.com/

------------------------------------------------------------------------
1. ACCOUNTS SUBJECT TO OWNERSHIP VERIFICATION & RECLAIM
------------------------------------------------------------------------
I, Robert Edward Evans, am the sole creator, owner, and principal authority for the following GitHub accounts:

  1. @re1Lucky365
  2. @adpsnake7-beep
  3. @adpbetty

I am requesting assistance with verifying my ownership, securing account access, and confirming administrative/ownership continuity over the accounts and repositories listed below.

------------------------------------------------------------------------
2. CORE REPOSITORIES COVERED
------------------------------------------------------------------------
  • adpbetty-one-way-vault (formerly one-way-in / no-way-out)
      - Architecture: Deterministic, offline high-horizon forward modeling
        and global data monitoring pipeline (jump-ahead state projection,
        immutable SHA-256 hash chains, invariant policy gates, and tiered
        SQLite + ZFS rollup storage)
  • sovereign-global-law-hub
  • Brandy-lynn-snyder-studio
  • re1Lucky365/Versatile-Ui
  • re1Lucky365/raspberry-deploy-template
      - Known verified PR/Commit reference: PR #1 ("Update README.md") merged
        from re1Lucky365-patch-1 into main on December 18, 2026
        (commit aed6640, merge commit d6c08e3)
  • re1Lucky365/ldaputils (fork of stonezdj/ldaputils)
  • [Optional additional repositories: ghidra-mcp-pipeline, global-recovery-roadmap, gag-order-defense]

Licensing Standard: Dual-licensed under the MIT License and the Apache License, Version 2.0 (where applicable).

------------------------------------------------------------------------
3. CRYPTOGRAPHIC & TECHNICAL PROOF OF OWNERSHIP
------------------------------------------------------------------------
I retain local control of the cryptographic keys, signed commit history, and offline full-history Git bundles for these repositories. I can provide any of the following proofs upon request through your secure verification channel:

A. SSH Public Key(s) & Fingerprint(s):
   • Primary SSH Key Fingerprint (SHA256): [Paste output of `ssh-keygen -lf ~/.ssh/id_ed25519.pub`]
   • Secondary/Deploy Key Fingerprint (if applicable): [SHA256:...]
   • Account(s) Bound: @re1Lucky365, @adpsnake7-beep, @adpbetty

B. GPG Signing Key(s) & Fingerprint(s):
   • GPG Key ID / Long Format: [Paste output of `gpg --list-secret-keys --keyid-format=long`]
   • Full 40-char GPG Fingerprint: [XXXX XXXX XXXX XXXX XXXX  XXXX XXXX XXXX XXXX XXXX]
   • Signed Verification Challenge: Available immediately upon receipt of a GitHub-issued nonce/token.

C. Verified Commit SHAs & Signed Tag Proof:
   • re1Lucky365/raspberry-deploy-template: commit `aed6640`, merge commit `d6c08e3` (2026-12-18)
   • adpbetty-one-way-vault HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • sovereign-global-law-hub HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • Brandy-lynn-snyder-studio HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • re1Lucky365/Versatile-Ui HEAD SHA: [Paste output of `git rev-parse HEAD`]

D. Offline Git Bundle & SHA-256 Manifest Verification:
   • Tooling: Full-history Git bundles generated and verified offline (`git bundle verify`), sealed with SHA-256 checksum manifests and `PROVENANCE.json` records (via `scripts/bundle_and_mirror.sh` and `scripts/verify_bundle.sh`).
   • Bundle Filename(s) & SHA-256 Digest(s):
     - [repo-name.bundle]: [SHA-256 hex digest]
   • Pre-bundle secret scanning and SAST enforced locally using Gitleaks, Betterleaks, and Semgrep.

E. Authored Governance & Security Policies (December 17, 2026):
   • Cryptographic Key Hierarchy & Custody Policy
   • Access Control & Security Governance Policy
   • Offline isolation standards (PrivateNetwork=yes, network_mode: none, chmod a-w)

F. adpBetty One-Way-In / No-Way-Out Monitoring Pipeline Architecture:
   • Jump-Ahead State Projection: Logarithmic/Markov matrix exponentiation
     by squaring (O(log k) transitions across arbitrarily large horizons
     such as 999 billion steps) executed strictly offline without linear
     step-by-step compute exhaustion.
   • Forward-Secure Hash Chaining: Every ingested batch (`adpbetty_seal.py`
     / `unified_diag_pipeline.py`) is chained with SHA-256 manifests and
     Merkle roots for tamper-evident offline verification.
   • Deterministic Boundary Invariants (`secpolicy-validate`): Strict Draft
     2020-12 JSON Schema enforcement, quarantine bundle policy gates, and
     local secret/SAST checks (Gitleaks, Betterleaks, Semgrep) prior to
     read-only archival (`chmod a-w`).
   • Multi-Horizon Rollup Storage: Immutable quarantine payloads paired with
     tiered SQLite rollups (1m → 1h → 1d → 1y) and ZFS/Restic snapshots.

------------------------------------------------------------------------
4. REQUESTED ACTIONS
------------------------------------------------------------------------
1. Confirm receipt of this ownership verification and reclaim request and provide a Support Ticket ID.
2. Initiate your secure identity and cryptographic challenge process (SSH/GPG signature verification or email verification) for @re1Lucky365, @adpsnake7-beep, and @adpbetty.
3. Restore/confirm primary owner access and enable or verify account hardening (2FA, branch protection rules, signed commit enforcement, and unauthorized session revocation).
4. Notify me in writing at evansrobert517@gmail.com of any additional documentation or signed challenge output required to complete verification.

Sincerely,

________________________________________
Robert Edward Evans
Principal Authority / Repository Owner
@re1Lucky365 | @adpsnake7-beep | @adpbetty
ssh-keygen -lf ~/.ssh/id_ed25519.pub
gpg --list-secret-keys --keyid-format=long
for r in adpbetty-one-way-vault sovereign-global-law-hub Brandy-lynn-snyder-studio Versatile-Ui raspberry-deploy-template ldaputils; do
  [ -d "$r/.git" ] && echo "$r: $(git -C "$r" rev-parse HEAD)"
done
#!/usr/bin/env bash
set -euo pipefail

REPOS=(
  "adpbetty-one-way-vault"
  "sovereign-global-law-hub"
  "Brandy-lynn-snyder-studio"
  "Versatile-Ui"
  "raspberry-deploy-template"
  "ldaputils"
)

for repo in "${REPOS[@]}"; do
  if [[ -d "$repo/.git" ]]; then
    echo "=== $repo ==="
    git -C "$repo" remote -v
    git -C "$repo" status -sb
    git -C "$repo" log -n 1 --show-signature || true
    echo
  fi
done
Subject: Formal Account & Repository Ownership Reclaim Request — @re1Lucky365, @adpsnake7-beep, @adpbetty

Date: December 23, 2026

From (Owner / Principal Authority):
Robert Edward Evans
Primary Contact Email(s): evansrobert517@gmail.com | [Alternate Verified Email: evansrobert1496@...]
Phone: [Current Phone Number]
Mailing Address: [Current Mailing Address]
Prior Associated Addresses (if requested for identity corroboration):
  • 1800 North 100 West, Washington, Indiana 47501
  • 614 North Meridian Street, Washington, Indiana 47501

To:
GitHub Support / Trust & Safety / Account Recovery Team
https://support.github.com/

------------------------------------------------------------------------
1. ACCOUNTS SUBJECT TO OWNERSHIP VERIFICATION & RECLAIM
------------------------------------------------------------------------
I, Robert Edward Evans, am the sole creator, owner, and principal authority for the following GitHub accounts:

  1. @re1Lucky365
  2. @adpsnake7-beep
  3. @adpbetty

I am requesting assistance with verifying my ownership, securing account access, and confirming administrative/ownership continuity over the accounts and repositories listed below.

------------------------------------------------------------------------
2. CORE REPOSITORIES COVERED
------------------------------------------------------------------------
  • adpbetty-one-way-vault (formerly one-way-in / no-way-out)
      - Architecture: Deterministic, offline high-horizon forward modeling
        and global data monitoring pipeline (45,000-step deterministic
        horizon simulation, O(log k) jump-ahead state projection across
        up to 999 billion steps, immutable SHA-256 hash chains, invariant
        policy gates, and tiered SQLite + ZFS rollup storage)
  • sovereign-global-law-hub
  • Brandy-lynn-snyder-studio
  • re1Lucky365/Versatile-Ui
  • re1Lucky365/raspberry-deploy-template
      - Known verified PR/Commit reference: PR #1 ("Update README.md") merged
        from re1Lucky365-patch-1 into main on December 18, 2026
        (commit aed6640, merge commit d6c08e3)
  • re1Lucky365/ldaputils (fork of stonezdj/ldaputils)
  • [Optional additional repositories: ghidra-mcp-pipeline, global-recovery-roadmap, gag-order-defense]

------------------------------------------------------------------------
3. IDENTITY, LEGAL OWNERSHIP RIGHTS & LICENSING
------------------------------------------------------------------------
A. Identity & Principal Authority:
   • Legal Owner / Principal Authority: Robert Edward Evans
   • Associated Handles: @re1Lucky365, @adpsnake7-beep, @adpbetty
   • Identity Corroboration: Available via primary email verification
     (evansrobert517@gmail.com), prior associated Indiana addresses listed
     above, and cryptographic challenge signing upon request.

B. Intellectual Property & Legal Ownership Rights:
   • All original source code, scripts, policies, documentation, schemas,
     and digital assets within the listed repositories are authored by
     and belong exclusively to Robert Edward Evans (except third-party
     upstream code explicitly attributed in forks such as
     re1Lucky365/ldaputils).
   • All rights regarding copyright, trademark, distribution, and
     attribution are reserved by the owner. Unauthorized cloning,
     impersonation, credential hijacking, or transfer of these accounts
     and repositories is strictly prohibited.
   • Supporting governance and enforcement artifacts include
     `DO-NOT-SELL.md`, `COPYRIGHT-ENFORCEMENT.md`, and
     `rights_enforcement_ledger.py` (SHA-256 hashed SQLite/JSONL logging).

C. Licensing Standard:
   • Dual-licensed under the MIT License and the Apache License, Version
     2.0 (where applicable).

------------------------------------------------------------------------
4. CRYPTOGRAPHIC & TECHNICAL PROOF OF OWNERSHIP
------------------------------------------------------------------------
I retain local control of the cryptographic keys, signed commit history, and offline full-history Git bundles for these repositories. I can provide any of the following proofs upon request through your secure verification channel:

A. SSH Public Key(s) & Fingerprint(s):
   • Primary SSH Key Fingerprint (SHA256): [Paste output of `ssh-keygen -lf ~/.ssh/id_ed25519.pub`]
   • Secondary/Deploy Key Fingerprint (if applicable): [SHA256:...]
   • Account(s) Bound: @re1Lucky365, @adpsnake7-beep, @adpbetty

B. GPG Signing Key(s) & Fingerprint(s):
   • GPG Key ID / Long Format: [Paste output of `gpg --list-secret-keys --keyid-format=long`]
   • Full 40-char GPG Fingerprint: [XXXX XXXX XXXX XXXX XXXX  XXXX XXXX XXXX XXXX XXXX]
   • Signed Verification Challenge: Available immediately upon receipt of a GitHub-issued nonce/token.

C. Verified Commit SHAs & Signed Tag Proof:
   • re1Lucky365/raspberry-deploy-template: commit `aed6640`, merge commit `d6c08e3` (2026-12-18)
   • adpbetty-one-way-vault HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • sovereign-global-law-hub HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • Brandy-lynn-snyder-studio HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • re1Lucky365/Versatile-Ui HEAD SHA: [Paste output of `git rev-parse HEAD`]

D. Offline Git Bundle & SHA-256 Manifest Verification:
   • Tooling: Full-history Git bundles generated and verified offline
     (`git bundle verify`), sealed with SHA-256 checksum manifests and
     `PROVENANCE.json` records (via `scripts/bundle_and_mirror.sh` and
     `scripts/verify_bundle.sh`).
   • Bundle Filename(s) & SHA-256 Digest(s):
     - [repo-name.bundle]: [SHA-256 hex digest]

E. Authored Governance & Security Policies (December 17, 2026):
   • Cryptographic Key Hierarchy & Custody Policy
   • Access Control & Security Governance Policy
   • Offline isolation standards (PrivateNetwork=yes, network_mode: none, chmod a-w)

F. adpBetty One-Way-In / No-Way-Out Monitoring Pipeline Architecture:
   • 45,000-Step Deterministic Horizon & Jump-Ahead State Projection:
     - Direct linear simulation for 45,000-step deterministic transition
       checks where intermediate states or rule-drift auditing matter.
     - Logarithmic/Markov matrix exponentiation by squaring (O(log k)
       transitions across arbitrarily large horizons, including 999
       billion steps) executed strictly offline without linear compute
       exhaustion.
   • Forward-Secure Hash Chaining: Every ingested batch (`adpbetty_seal.py`
     / `unified_diag_pipeline.py`) is chained with SHA-256 manifests and
     Merkle roots for tamper-evident offline verification.
   • Deterministic Boundary Invariants (`secpolicy-validate`): Strict Draft
     2020-12 JSON Schema enforcement, quarantine bundle policy gates, and
     local secret/SAST checks (Gitleaks, Betterleaks, Semgrep) prior to
     read-only archival (`chmod a-w`).
   • Multi-Horizon Rollup Storage: Immutable quarantine payloads paired with
     tiered SQLite rollups (1m → 1h → 1d → 1y) and ZFS/Restic snapshots.

------------------------------------------------------------------------
5. ANTI-THEFT PREVENTIONS, KEYS, BADGES >[S-Bq|GKtl.@T?Q8IOessh-keygen -lf ~/.ssh/id_ed25519.pub
gpg --list-secret-keys --keyid-format=long
for r in adpbetty-one-way-vault sovereign-global-law-hub Brandy-lynn-snyder-studio Versatile-Ui raspberry-deploy-template ldaputils; do
  if [[ -d "$r/.git" ]]; then
    echo "=== $r ==="
    git -C "$r" remote -v
    git -C "$r" rev-parse HEAD
    git -C "$r" log -n 1 --show-signature || true
  fi
done
Subject: Formal Account & Repository Ownership Reclaim Request — @re1Lucky365, @adpsnake7-beep, @adpbetty

Date: December 23, 2026

From (Owner / Principal Authority):
Robert Edward Evans
Primary Contact Email(s): evansrobert517@gmail.com | [Alternate Verified Email: evansrobert1496@...]
Phone: [Current Phone Number]
Mailing Address: [Current Mailing Address]
Prior Associated Addresses (if requested for identity corroboration):
  • 1800 North 100 West, Washington, Indiana 47501
  • 614 North Meridian Street, Washington, Indiana 47501

To:
GitHub Support / Trust & Safety / Account Recovery Team
https://support.github.com/

------------------------------------------------------------------------
1. ACCOUNTS SUBJECT TO OWNERSHIP VERIFICATION & RECLAIM
------------------------------------------------------------------------
I, Robert Edward Evans, am the sole creator, owner, and principal authority for the following GitHub accounts:

  1. @re1Lucky365
  2. @adpsnake7-beep
  3. @adpbetty

I am requesting assistance with verifying my ownership, securing account access, and confirming administrative/ownership continuity over the accounts and repositories listed below.

------------------------------------------------------------------------
2. CORE REPOSITORIES COVERED
------------------------------------------------------------------------
  • adpbetty-one-way-vault (formerly one-way-in / no-way-out)
      - Architecture: Deterministic, offline high-horizon forward modeling
        and global data monitoring pipeline (45,000-step deterministic
        horizon simulation, O(log k) jump-ahead state projection across
        up to 999 billion steps, immutable SHA-256 hash chains, invariant
        policy gates, and tiered SQLite + ZFS rollup storage)
  • sovereign-global-law-hub
  • Brandy-lynn-snyder-studio
  • re1Lucky365/Versatile-Ui
  • re1Lucky365/raspberry-deploy-template
      - Known verified PR/Commit reference: PR #1 ("Update README.md") merged
        from re1Lucky365-patch-1 into main on December 18, 2026
        (commit aed6640, merge commit d6c08e3)
  • re1Lucky365/ldaputils (fork of stonezdj/ldaputils)
  • [Optional additional repositories: ghidra-mcp-pipeline, global-recovery-roadmap, gag-order-defense]

------------------------------------------------------------------------
3. IDENTITY, LEGAL OWNERSHIP RIGHTS & LICENSING
------------------------------------------------------------------------
A. Identity & Principal Authority:
   • Legal Owner / Principal Authority: Robert Edward Evans
   • Associated Handles: @re1Lucky365, @adpsnake7-beep, @adpbetty
   • Identity Corroboration: Available via primary email verification
     (evansrobert517@gmail.com), prior associated Indiana addresses listed
     above, and cryptographic challenge signing upon request.

B. Intellectual Property & Legal Ownership Rights:
   • All original source code, scripts, policies, documentation, schemas,
     and digital assets within the listed repositories are authored by
     and belong exclusively to Robert Edward Evans (except third-party
     upstream code explicitly attributed in forks such as
     re1Lucky365/ldaputils).
   • All rights regarding copyright, trademark, distribution, and
     attribution are reserved by the owner. Unauthorized cloning,
     impersonation, credential hijacking, or transfer of these accounts
     and repositories is strictly prohibited.
   • Supporting governance and enforcement artifacts include
     `DO-NOT-SELL.md`, `COPYRIGHT-ENFORCEMENT.md`, and
     `rights_enforcement_ledger.py` (SHA-256 hashed SQLite/JSONL logging).

C. Licensing Standard:
   • Dual-licensed under the MIT License and the Apache License, Version
     2.0 (where applicable).

------------------------------------------------------------------------
4. CRYPTOGRAPHIC & TECHNICAL PROOF OF OWNERSHIP
------------------------------------------------------------------------
I retain local control of the cryptographic keys, signed commit history, and offline full-history Git bundles for these repositories. I can provide any of the following proofs upon request through your secure verification channel:

A. SSH Public Key(s) & Fingerprint(s):
   • Primary SSH Key Fingerprint (SHA256): [Paste output of `ssh-keygen -lf ~/.ssh/id_ed25519.pub`]
   • Secondary/Deploy Key Fingerprint (if applicable): [SHA256:...]
   • Account(s) Bound: @re1Lucky365, @adpsnake7-beep, @adpbetty

B. GPG Signing Key(s) & Fingerprint(s):
   • GPG Key ID / Long Format: [Paste output of `gpg --list-secret-keys --keyid-format=long`]
   • Full 40-char GPG Fingerprint: [XXXX XXXX XXXX XXXX XXXX  XXXX XXXX XXXX XXXX XXXX]
   • Signed Verification Challenge: Available immediately upon receipt of a GitHub-issued nonce/token.

C. Verified Commit SHAs & Signed Tag Proof:
   • re1Lucky365/raspberry-deploy-template: commit `aed6640`, merge commit `d6c08e3` (2026-12-18)
   • adpbetty-one-way-vault HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • sovereign-global-law-hub HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • Brandy-lynn-snyder-studio HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • re1Lucky365/Versatile-Ui HEAD SHA: [Paste output of `git rev-parse HEAD`]

D. Offline Git Bundle & SHA-256 Manifest Verification:
   • Tooling: Full-history Git bundles generated and verified offline
     (`git bundle verify`), sealed with SHA-256 checksum manifests and
     `PROVENANCE.json` records (via `scripts/bundle_and_mirror.sh` and
     `scripts/verify_bundle.sh`).
   • Bundle Filename(s) & SHA-256 Digest(s):
     - [repo-name.bundle]: [SHA-256 hex digest]

E. Authored Governance & Security Policies (December 17, 2026):
   • Cryptographic Key Hierarchy & Custody Policy
   • Access Control & Security Governance Policy
   • Offline isolation standards (PrivateNetwork=yes, network_mode: none, chmod a-w)

F. adpBetty One-Way-In / No-Way-Out Monitoring Pipeline Architecture:
   • 45,000-Step Deterministic Horizon & Jump-Ahead State Projection:
     - Direct linear simulation for 45,000-step deterministic transition
       checks where intermediate states or rule-drift auditing matter.
     - Logarithmic/Markov matrix exponentiation by squaring (O(log k)
       transitions across arbitrarily large horizons, including 999
       billion steps) executed strictly offline without linear compute
       exhaustion.
   • Forward-Secure Hash Chaining: Every ingested batch (`adpbetty_seal.py`
     / `unified_diag_pipeline.py`) is chained with SHA-256 manifests and
     Merkle roots for tamper-evident offline verification.
   • Deterministic Boundary Invariants (`secpolicy-validate`): Strict Draft
     2020-12 JSON Schema enforcement, quarantine bundle policy gates, and
     local secret/SAST checks (Gitleaks, Betterleaks, Semgrep) prior to
     read-only archival (`chmod a-w`).
   • Multi-Horizon Rollup Storage: Immutable quarantine payloads paired with
     tiered SQLite rollups (1m → 1h → 1d → 1y) and ZFS/Restic snapshots.

------------------------------------------------------------------------
5. ANTI-THEFT PREVENTIONS, KEYS, BADGES & ENFORCEMENT
------------------------------------------------------------------------
A. Key & Credential Custody Controls:
   • Hardware-backed / passphrase-protected SSH and GPG signing keys;
     no private keys or PATs committed to repositories.
   • Pre-commit and CI secret/SAST enforcement via Gitleaks, Betterleaks,
     and Semgrep.

B. Access Badges, Branch Protection & Permission Enforcement:
   • Require FIDO2/WebAuthn 2FA on @re1Lucky365, @adpsnake7-beep, and
     @adpbetty.
   • Enforce signed commits/tags, required pull-request reviews, force-push
     blocks, and status checks on protected branches.
   • Revoke unauthorized OAuth apps, SSH deploy keys, PATs, and active
     sessions upon recovery.

C. Offline Quarantine & Anti-Tamper Seals:
   • One-way-in / no-way-out quarantine exports sealed with SHA-256
     manifests (`MANIFEST.sha256`), `0440` read-only permissions, and
     append-only ledger chaining (`LEDGER.jsonl`).

------------------------------------------------------------------------
6. REQUESTED ACTIONS
------------------------------------------------------------------------
1. Confirm receipt of this ownership verification and reclaim request and provide a Support Ticket ID.
2. Initiate your secure identity and cryptographic challenge process (SSH/GPG signature verification or email verification) for @re1Lucky365, @adpsnake7-beep, and @adpbetty.
3. Restore/confirm primary owner access and enable or verify account hardening (2FA, branch protection rules, signed commit enforcement, and unauthorized session revocation).
4. Notify me in writing at evansrobert517@gmail.com of any additional documentation or signed challenge output required to complete verification.

Sincerely,

________________________________________
Robert Edward Evans
Principal Authority / Repository Owner
@re1Lucky365 | @adpsnake7-beep | @adpbetty
python3 -m src.smish_cli verify --ledger /var/lib/adpbetty-vault/LEDGER.jsonl
python3 -m src.smish_cli export \
  --ledger /var/lib/adpbetty-vault/LEDGER.jsonl \
  --out-dir /var/lib/adpbetty-vault/exports/smish/2026-12-24
sha256sum -c /var/lib/adpbetty-vault/exports/smish/2026-12-24/MANIFEST.sha256
python3 -m src.smish_cli quarantine \
  --ledger /var/lib/adpbetty-vault/LEDGER.jsonl \
  --sender "(855) 397-2089" \
  --screenshot /var/lib/adpbetty-vault/incoming/1000041656.jpg \
  --now-utc "2026-12-24T09:28:00Z" \
  --message "You're getting 2,786.71 back after your year end review http://ia.mapletrailclub.com/OicmzLsJ15 Reply Stop to Optout"
name: smish-triage-offline-ci
on:
  push:
    paths:
      - "src/smish_triage.py"
      - "src/smish_cli.py"
      - "tests/test_smish_triage.py"
      - "policy/smish_quarantine_policy.yaml"
      - ".github/workflows/smish-triage-ci.yml"
  pull_request:

jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - name: Run pytest
        run: pytest -q tests/test_smish_triage.py
      - name: Ruff lint & format check
        run: |
          ruff check src/smish_triage.py src/smish_cli.py tests/test_smish_triage.py
          ruff format --check src/smish_triage.py src/smish_cli.py tests/test_smish_triage.py
[Unit]
Description=adpbetty-one-way-vault offline smishing bundle export
After=local-fs.target

[Service]
Type=oneshot
PrivateNetwork=yes
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
ReadWritePaths=/var/lib/adpbetty-vault/exports/smish
ExecStart=/usr/bin/python3 -m src.smish_cli export --ledger /var/lib/adpbetty-vault/LEDGER.jsonl --out-dir /var/lib/adpbetty-vault/exports/smish/latest
services:
  smish-triage:
    image: adpbetty-vault:local
    network_mode: "none"
    read_only: true
    user: "65534:65534"
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    volumes:
      - /var/lib/adpbetty-vault:/var/lib/adpbetty-vault:rw
    tmpfs:
      - /tmp:rw,noexec,nosuid,size=64m
    entrypoint: ["python3", "-m", "src.smish_cli"]
vault:
  name: adpbetty-one-way-vault
  mode: one-way-in-no-way-out
  ledger_path: /var/lib/adpbetty-vault/LEDGER.jsonl
  export_root: /var/lib/adpbetty-vault/exports/smish

invariants:
  - id: INV-01
    rule: Zero outbound sockets or DNS resolution inside triage/seal processes.
  - id: INV-02
    rule: Defang all URLs (hxxp/hxxps, [.]) and mask toll-free/SMS senders before ledger write.
  - id: INV-03
    rule: Append-only SHA-256 hash chain (seq, parent_sha256, entry_sha256); fail-closed on mismatch.
  - id: INV-04
    rule: Store SHA-256 digests for raw messages and screenshots; never embed credentials or raw PII.
  - id: INV-05
    rule: Exported blocklists and abuse drafts must be mode 0440 with MANIFEST.sha256.
  - id: INV-06
    rule: Human-in-the-loop required for external abuse reports and DNS feed promotion.
#!/usr/bin/env python3
"""Offline CLI for adpbetty-one-way-vault smishing quarantine and bundle export."""

from __future__ import annotations

import argparse
import json
import sys
from pathlib import Path
from typing import List

from src.smish_triage import (
    SmishIndicator,
    export_bundle,
    quarantine_message,
    verify_ledger_chain,
)


def _load_records(ledger_path: Path) -> List[SmishIndicator]:
    records: List[SmishIndicator] = []
    if not ledger_path.exists():
        return records
    with ledger_path.open("r", encoding="utf-8") as f:
        for line in f:
            if not line.strip():
                continue
            obj = json.loads(line)
            if obj.get("entry_type") == "QUARANTINE_RECORD":
                records.append(SmishIndicator(**obj))
    return records


def main(argv: List[str] | None = None) -> int:
    parser = argparse.ArgumentParser(description="adpbetty smishing quarantine CLI")
    sub = parser.add_subparsers(dest="cmd", required=True)

    p_quarantine = sub.add_parser("quarantine", help="Append a hash-chained QUARANTINE_RECORD")
    p_quarantine.add_argument("--ledger", type=Path, required=True)
    p_quarantine.add_argument("--sender", default="")
    p_quarantine.add_argument("--message", default="")
    p_quarantine.add_argument("--message-file", type=Path)
    p_quarantine.add_argument("--screenshot", type=Path)
    p_quarantine.add_argument("--now-utc")

    p_verify = sub.add_parser("verify", help="Verify LEDGER.jsonl SHA-256 chain fail-closed")
    p_verify.add_argument("--ledger", type=Path, required=True)

    p_export = sub.add_parser("export", help="Export 0440 blocklists, report draft, and manifest")
    p_export.add_argument("--ledger", type=Path, required=True)
    p_export.add_argument("--out-dir", type=Path, required=True)

    args = parser.parse_args(argv)

    if args.cmd == "quarantine":
        if args.message_file:
            message = args.message_file.read_text(encoding="utf-8").strip()
        elif args.message:
            message = args.message
        else:
            message = sys.stdin.read().strip()
        if not message:
            print("ERROR: empty message", file=sys.stderr)
            return 2
        rec = quarantine_message(
            ledger_path=args.ledger,
            message=message,
            sender=args.sender,
            screenshot_path=args.screenshot,
            now_utc=args.now_utc,
        )
        print(json.dumps({"seq": rec.seq, "entry_sha256": rec.entry_sha256, "risk_score": rec.risk_score}))
        return 0

    if args.cmd == "verify":
        ok = verify_ledger_chain(args.ledger)
        print("OK" if ok else "TAMPER_DETECTED")
        return 0 if ok else 1

    if args.cmd == "export":
        if not verify_ledger_chain(args.ledger):
            print("ERROR: ledger chain verification failed", file=sys.stderr)
            return 1
        records = _load_records(args.ledger)
        files = export_bundle(records, args.out_dir)
        for name, path in sorted(files.items()):
            print(f"{name}={path}")
        return 0

    return 2


if __name__ == "__main__":
    raise SystemExit(main())
Record Seq: 1
Sender (masked): (855) XXX-2089
Lure Type: refund_review (risk_score=100/100)
Flags: unencrypted_http_link, random_tracking_slug, vague_refund_amount_lure, toll_free_sender, optout_reply_bait
Defanged URL(s): hxxp://ia[.]mapletrailclub[.]com/OicmzLsJ15
! adpbetty-one-way-vault quarantined phishing domains
||ia.mapletrailclub.com^
# adpbetty-one-way-vault quarantined phishing domains
0.0.0.0 ia.mapletrailclub.com
import stat
from pathlib import Path

from src.smish_triage import (
    analyze_message,
    export_bundle,
    quarantine_message,
    verify_ledger_chain,
)

SAMPLE_MSG = (
    "You're getting 2,786.71 back after your year end review "
    "http://ia.mapletrailclub.com/OicmzLsJ15 Reply Stop to Optout"
)


def test_analyze_and_defang_sample_smish():
    res = analyze_message(SAMPLE_MSG, sender="(855) 397-2089")
    assert res["lure_type"] == "refund_review"
    assert res["risk_score"] >= 80
    assert res["sender_masked"] == "(855) XXX-2089"
    assert res["domains"] == ["ia.mapletrailclub.com"]
    assert res["defanged_urls"] == ["hxxp://ia[.]mapletrailclub[.]com/OicmzLsJ15"]
    assert "unencrypted_http_link" in res["reasons"]
    assert "vague_refund_amount_lure" in res["reasons"]


def test_ledger_chaining_and_tamper_detection(tmp_path: Path):
    ledger = tmp_path / "LEDGER.jsonl"
    r1 = quarantine_message(ledger, SAMPLE_MSG, sender="(855) 397-2089", now_utc="2026-12-24T03:32:00Z")
    r2 = quarantine_message(ledger, "Second test lure http://bad.example/AbCd1234", now_utc="2026-12-24T03:33:00Z")

    assert r1.seq == 1
    assert r2.seq == 2
    assert r2.parent_sha256 == r1.entry_sha256
    assert verify_ledger_chain(ledger) is True

    # Tamper check must fail closed
    tampered = ledger.read_text(encoding="utf-8").replace("2089", "0000")
    ledger.write_text(tampered, encoding="utf-8")
    assert verify_ledger_chain(ledger) is False


def test_export_bundle_permissions_and_contents(tmp_path: Path):
    ledger = tmp_path / "LEDGER.jsonl"
    rec = quarantine_message(ledger, SAMPLE_MSG, sender="(855) 397-2089", now_utc="2026-12-24T03:32:00Z")
    out_dir = tmp_path / "export"
    files = export_bundle([rec], out_dir)

    for path in files.values():
        mode = stat.S_IMODE(path.stat().st_mode)
        assert mode == 0o440

    assert "0.0.0.0 ia.mapletrailclub.com" in files["hosts"].read_text(encoding="utf-8")
    assert "||ia.mapletrailclub.com^" in files["adguard"].read_text(encoding="utf-8")
    assert "hxxp://ia[.]mapletrailclub[.]com/OicmzLsJ15" in files["abuse_report"].read_text(encoding="utf-8")
    assert "MANIFEST.sha256" not in files["manifest"].read_text(encoding="utf-8")
#!/usr/bin/env bash
set -euo pipefail

REPOS=(
  "adpbetty-one-way-vault"
  "sovereign-global-law-hub"
  "Brandy-lynn-snyder-studio"
  "Versatile-Ui"
  "raspberry-deploy-template"
  "ldaputils"
)

for repo in "${REPOS[@]}"; do
  if [[ -d "$repo/.git" ]]; then
    echo "=== $repo ==="
    git -C "$repo" remote -v
    git -C "$repo" status -sb
    git -C "$repo" log -n 1 --show-signature || true
    echo
  fi
done
ssh-keygen -lf ~/.ssh/id_ed25519.pub
gpg --list-secret-keys --keyid-format=long
for r in adpbetty-one-way-vault sovereign-global-law-hub Brandy-lynn-snyder-studio Versatile-Ui raspberry-deploy-template ldaputils; do
  [ -d "$r/.git" ] && echo "$r: $(git -C "$r" rev-parse HEAD)"
done
#!/usr/bin/env python3
"""Offline SMS phishing (smishing) triage, defanging, and quarantine export
for adpbetty-one-way-vault.

- Zero network access (compatible with PrivateNetwork=yes / network_mode: none).
- Append-only SHA-256 hash-chained ledger entries.
- Outputs read-only (0440) artifacts for local DNS blocking and manual abuse reporting.
"""

from __future__ import annotations

import hashlib
import json
import os
import re
from dataclasses import asdict, dataclass
from datetime import datetime, timezone
from pathlib import Path
from typing import Iterable, List, Optional
from urllib.parse import urlparse

URL_RE = re.compile(r"(?i)\b((?:https?://)?[a-z0-9.-]+\.[a-z]{2,}(?:/[^\s]*)?)")
TOLL_FREE_RE = re.compile(r"\b(?:\+?1[-.\s]?)?(8(?:00|33|44|55|66|77|88))[-.\s]?(\d{3})[-.\s]?(\d{4})\b")
AMOUNT_RE = re.compile(r"\b\d{1,3}(?:,\d{3})*\.\d{2}\b")
REFUND_KEYWORDS = ("getting", "back", "refund", "review", "year end", "rebate", "credit", "payout")
OPTOUT_KEYWORDS = ("reply stop", "optout", "opt out")


@dataclass(frozen=True)
class SmishIndicator:
    seq: int
    date_utc: str
    parent_sha256: str
    entry_type: str
    lure_type: str
    risk_score: int
    reasons: List[str]
    sender_masked: str
    defanged_urls: List[str]
    domains: List[str]
    raw_message_sha256: str
    screenshot_sha256: Optional[str]
    entry_sha256: str


def sha256_bytes(data: bytes) -> str:
    return hashlib.sha256(data).hexdigest()


def sha256_text(text: str) -> str:
    return sha256_bytes(text.encode("utf-8"))


def sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


def defang_url(raw_url: str) -> tuple[str, str]:
    """Return (defanged_url, normalized_domain)."""
    candidate = raw_url.strip().rstrip(".,;)")
    has_scheme = candidate.lower().startswith(("http://", "https://"))
    parsed = urlparse(candidate if has_scheme else f"http://{candidate}")
    domain = (parsed.hostname or "").lower()

    defanged = candidate
    if defanged.lower().startswith("http://"):
        defanged = "hxxp://" + defanged[7:]
    elif defanged.lower().startswith("https://"):
        defanged = "hxxps://" + defanged[8:]
    if domain:
        defanged = defanged.replace(domain, domain.replace(".", "[.]"), 1)
    return defanged, domain


def mask_sender(sender: str) -> str:
    """Keep area code / last 4 digits only to minimize stored identifiers."""
    m = TOLL_FREE_RE.search(sender)
    if m:
        return f"({m.group(1)}) XXX-{m.group(3)}"
    digits = re.sub(r"\D", "", sender)
    if len(digits) >= 4:
        return f"***-{digits[-4:]}"
    return "UNKNOWN"


def analyze_message(message: str, sender: str = "") -> dict:
    """Offline heuristic scoring for smishing indicators."""
    lower = message.lower()
    reasons: List[str] = []
    score = 0

    raw_urls = [m.group(1) for m in URL_RE.finditer(message)]
    defanged_urls: List[str] = []
    domains: List[str] = []

    for u in raw_urls:
        d_url, dom = defang_url(u)
        if d_url not in defanged_urls:
            defanged_urls.append(d_url)
        if dom and dom not in domains:
            domains.append(dom)
        if u.lower().startswith("http://"):
            score += 30
            reasons.append("unencrypted_http_link")
        if re.search(r"/[A-Za-z0-9]{8,}$", u):
            score += 20
            reasons.append("random_tracking_slug")

    if any(k in lower for k in REFUND_KEYWORDS) and AMOUNT_RE.search(message):
        score += 30
        reasons.append("vague_refund_amount_lure")

    if TOLL_FREE_RE.search(sender):
        score += 10
        reasons.append("toll_free_sender")

    if any(k in lower for k in OPTOUT_KEYWORDS):
        score += 10
        reasons.append("optout_reply_bait")

    lure_type = "refund_review" if "vague_refund_amount_lure" in reasons else "generic_smish"
    return {
        "lure_type": lure_type,
        "risk_score": min(score, 100),
        "reasons": reasons,
        "sender_masked": mask_sender(sender),
        "defanged_urls": defanged_urls,
        "domains": domains,
    }


def _read_last_chain_state(ledger_path: Path) -> tuple[int, str]:
    if not ledger_path.exists() or ledger_path.stat().st_size == 0:
        return 0, "0" * 64
    last_line = ""
    with ledger_path.open("r", encoding="utf-8") as f:
        for line in f:
            if line.strip():
                last_line = line
    if not last_line:
        return 0, "0" * 64
    obj = json.loads(last_line)
    return int(obj["seq"]), str(obj["entry_sha256"])


def _compute_entry_hash(payload: dict) -> str:
    canonical = json.dumps(payload, sort_keys=True, separators=(",", ":"))
    return sha256_text(canonical)


def quarantine_message(
    ledger_path: Path,
    message: str,
    sender: str = "",
    screenshot_path: Optional[Path] = None,
    now_utc: Optional[str] = None,
) -> SmishIndicator:
    """Append a hash-chained QUARANTINE_RECORD to the offline ledger."""
    ledger_path.parent.mkdir(parents=True, exist_ok=True)
    prev_seq, parent_hash = _read_last_chain_state(ledger_path)
    analysis = analyze_message(message, sender=sender)

    record_body = {
        "seq": prev_seq + 1,
        "date_utc": now_utc or datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ"),
        "parent_sha256": parent_hash,
        "entry_type": "QUARANTINE_RECORD",
        "lure_type": analysis["lure_type"],
        "risk_score": analysis["risk_score"],
        "reasons": analysis["reasons"],
        "sender_masked": analysis["sender_masked"],
        "defanged_urls": analysis["defanged_urls"],
        "domains": analysis["domains"],
        "raw_message_sha256": sha256_text(message),
        "screenshot_sha256": sha256_file(screenshot_path) if screenshot_path else None,
    }
    entry_hash = _compute_entry_hash(record_body)
    record = SmishIndicator(**record_body, entry_sha256=entry_hash)

    with ledger_path.open("a", encoding="utf-8") as f:
        f.write(json.dumps(asdict(record), sort_keys=True) + "\n")
    return record


def verify_ledger_chain(ledger_path: Path) -> bool:
    """Fail-closed verification of seq continuity and SHA-256 parent chaining."""
    if not ledger_path.exists():
        return True
    expected_seq = 1
    expected_parent = "0" * 64
    with ledger_path.open("r", encoding="utf-8") as f:
        for line in f:
            if not line.strip():
                continue
            obj = json.loads(line)
            if obj.get("seq") != expected_seq or obj.get("parent_sha256") != expected_parent:
                return False
            claimed_hash = obj.pop("entry_sha256", None)
            if _compute_entry_hash(obj) != claimed_hash:
                return False
            expected_seq += 1
            expected_parent = claimed_hash
    return True


def _write_readonly(path: Path, content: str) -> None:
    if path.exists():
        os.chmod(path, 0o640)
    path.write_text(content, encoding="utf-8")
    os.chmod(path, 0o440)


def export_bundle(records: Iterable[SmishIndicator], out_dir: Path) -> dict[str, Path]:
    """Emit read-only (0440) DNS blocklists, abuse-report draft, and SHA-256 manifest."""
    out_dir.mkdir(parents=True, exist_ok=True)
    rec_list = list(records)
    domains = sorted({d for r in rec_list for d in r.domains if d})

    hosts_lines = ["# adpbetty-one-way-vault quarantined phishing domains"] + [
        f"0.0.0.0 {d}" for d in domains
    ]
    adguard_lines = ["! adpbetty-one-way-vault quarantined phishing domains"] + [
        f"||{d}^" for d in domains
    ]

    report_sections = [
        "=== SANITIZED PHISHING / SMISHING ABUSE REPORT DRAFT ===",
        "Submit manually from an online staging device to registrar/hosting/carrier.",
        "Do NOT include raw personal identifiers.",
        "",
    ]
    for r in rec_list:
        report_sections.extend(
            [
                f"Record Seq: {r.seq}",
                f"Observed UTC: {r.date_utc}",
                f"Sender (masked): {r.sender_masked}",
                f"Lure Type: {r.lure_type} (risk_score={r.risk_score}/100)",
                f"Flags: {', '.join(r.reasons)}",
                f"Defanged URL(s): {', '.join(r.defanged_urls)}",
                f"Message SHA-256: {r.raw_message_sha256}",
                f"Screenshot SHA-256: {r.screenshot_sha256 or 'N/A'}",
                f"Ledger Entry SHA-256: {r.entry_sha256}",
                "-" * 56,
            ]
        )

    files = {
        "hosts": out_dir / "blocklist.hosts",
        "adguard": out_dir / "blocklist.adguard",
        "abuse_report": out_dir / "abuse_report_draft.txt",
        "manifest": out_dir / "MANIFEST.sha256",
    }

    _write_readonly(files["hosts"], "\n".join(hosts_lines) + "\n")
    _write_readonly(files["adguard"], "\n".join(adguard_lines) + "\n")
    _write_readonly(files["abuse_report"], "\n".join(report_sections) + "\n")

    manifest_lines = [
        f"{sha256_file(files[k])}  {files[k].name}"
        for k in ("hosts", "adguard", "abuse_report")
    ]
    _write_readonly(files["manifest"], "\n".join(manifest_lines) + "\n")
    return files
Subject: Formal Account & Repository Ownership Reclaim Request — @re1Lucky365, @adpsnake7-beep, @adpbetty

Date: December 23, 2026

From (Owner / Principal Authority):
Robert Edward Evans
Primary Contact Email(s): evansrobert517@gmail.com | [Alternate Verified Email: evansrobert1496@...]
Phone: [Current Phone Number]
Mailing Address: [Current Mailing Address]
Prior Associated Addresses (if requested for identity corroboration):
  • 1800 North 100 West, Washington, Indiana 47501
  • 614 North Meridian Street, Washington, Indiana 47501

To:
GitHub Support / Trust & Safety / Account Recovery Team
https://support.github.com/

------------------------------------------------------------------------
1. DECLARATION OF TRUTH, ACCURACY & FULL DISCLOSURE
------------------------------------------------------------------------
I, Robert Edward Evans, state that the factual claims submitted in this
request reflect an accurate, complete, and unredacted record to the best
of my personal knowledge, supported by locally held cryptographic proof,
append-only hash-chained ledgers, and full-history Git bundles.

Nothing in this submission omits material ownership boundaries:
  • Original repositories, scripts, policies, and schemas listed below
    are claimed as authored by Robert Edward Evans.
  • Upstream third-party code in forks (such as `re1Lucky365/ldaputils`,
    forked from `stonezdj/ldaputils`) remains explicitly attributed to
    its respective upstream authors under its original license.
  • Any bracketed placeholders (`[...]`) are reserved strictly for live
    outputs generated directly from my local machines immediately prior
    to submission so that no unverified fingerprint, digest, or SHA is
    ever fabricated or assumed.
  • I am prepared to submit unedited raw command outputs, signed GitHub
    nonce challenges, and notarized or government-issued identity
    corroboration through your secure verification channel upon request.

------------------------------------------------------------------------
2. ACCOUNTS SUBJECT TO OWNERSHIP VERIFICATION & RECLAIM
------------------------------------------------------------------------
I, Robert Edward Evans, am the sole creator, owner, and principal
authority for the following GitHub accounts:

  1. @re1Lucky365
  2. @adpsnake7-beep
  3. @adpbetty

I am requesting assistance with verifying my ownership, securing account
access, revoking unauthorized access or sharing privileges, and confirming
administrative continuity over the accounts and repositories listed below.

------------------------------------------------------------------------
3. CORE REPOSITORIES COVERED
------------------------------------------------------------------------
  • adpbetty-one-way-vault (formerly one-way-in / no-way-out)
      - Scope & Lineage: Documented in `README.md`,
        `docs/SCOPE_AND_LINEAGE.md`, `CHANGELOG.md`, and `MIGRATION.md`
        (covering historical record lineage from October 9, 1981 through
        2019–2027).
      - Architecture: Deterministic, offline high-horizon forward modeling
        and global data monitoring pipeline (45,000-step deterministic
        horizon simulation, O(log k) jump-ahead state projection across
        up to 999 billion steps, immutable SHA-256 hash chains, invariant
        policy gates `INV-01`–`INV-06`, and tiered SQLite + ZFS rollup
        storage).
      - Append-Only Ledger (`LEDGER.jsonl`): Draft 2020-12 JSON Schema
        validated entries recording `seq`, `date_utc`, `parent_sha256`,
        `entry_sha256`, and event types (`INGEST_SEAL`,
        `CHECKPOINT_ANCHOR`, `KEY_ROLLOVER`, `QUARANTINE_RECORD`).
  • sovereign-global-law-hub
  • Brandy-lynn-snyder-studio (strictly isolated from personal vault ops)
  • re1Lucky365/Versatile-Ui
      - Zero-dependency UI and governance setup with strict
        `default-src 'none'` CSP, Draft 2020-12 manifest validation
        (`ui-manifest.schema.json`, `validate_ui_manifest.py`), and
        SHA-256 release sealing (`seal_release_bundle.sh`).
  • re1Lucky365/raspberry-deploy-template
      - Known verified PR/Commit reference: PR #1 ("Update README.md")
        merged from re1Lucky365-patch-1 into main on December 18, 2026
        (commit aed6640, merge commit d6c08e3).
  • re1Lucky365/ldaputils (fork of stonezdj/ldaputils; upstream code
    attributed to original author).
  • [Optional additional repositories: ghidra-mcp-pipeline,
    global-recovery-roadmap, gag-order-defense]

------------------------------------------------------------------------
4. IDENTITY, LEGAL OWNERSHIP RIGHTS & LICENSING
------------------------------------------------------------------------
A. Identity & Principal Authority:
   • Legal Owner / Principal Authority: Robert Edward Evans
   • Associated Handles: @re1Lucky365, @adpsnake7-beep, @adpbetty
   • Identity Corroboration: Available via primary email verification
     (evansrobert517@gmail.com), prior associated Indiana addresses listed
     above, and cryptographic challenge signing upon request.

B. Intellectual Property & Legal Ownership Rights:
   • All original source code, scripts, policies, documentation, schemas,
     and digital assets within the listed repositories are authored by
     and belong exclusively to Robert Edward Evans (excluding explicitly
     attributed upstream third-party code in forks).
   • All rights regarding copyright, trademark, distribution, and
     attribution are reserved by the owner. Unauthorized cloning,
     impersonation, credential hijacking, or transfer of these accounts
     and repositories is strictly prohibited.
   • Supporting governance and enforcement artifacts include
     `DO-NOT-SELL.md`, `COPYRIGHT-ENFORCEMENT.md`, and
     `rights_enforcement_ledger.py` (SHA-256 hashed SQLite/JSONL logging).

C. Licensing Standard:
   • Dual-licensed under the MIT License and the Apache License, Version
     2.0 (where applicable).

------------------------------------------------------------------------
5. CRYPTOGRAPHIC & TECHNICAL PROOF OF OWNERSHIP
------------------------------------------------------------------------
I retain local control of the cryptographic keys, signed commit history,
and offline full-history Git bundles for these repositories. I can provide
any of the following proofs upon request through your secure verification
channel:

A. SSH Public Key(s) & Fingerprint(s):
   • Primary SSH Key Fingerprint (SHA256): [Paste output of `ssh-keygen -lf ~/.ssh/id_ed25519.pub`]
   • Secondary/Deploy Key Fingerprint (if applicable): [SHA256:...]
   • Account(s) Bound: @re1Lucky365, @adpsnake7-beep, @adpbetty

B. GPG Signing Key(s) & Fingerprint(s):
   • GPG Key ID / Long Format: [Paste output of `gpg --list-secret-keys --keyid-format=long`]
   • Full 40-char GPG Fingerprint: [XXXX XXXX XXXX XXXX XXXX  XXXX XXXX XXXX XXXX XXXX]
   • Signed Verification Challenge: Available immediately upon receipt of
     a GitHub-issued nonce/token.

C. Verified Commit SHAs & Signed Tag Proof:
   • re1Lucky365/raspberry-deploy-template: commit `aed6640`, merge commit
     `d6c08e3` (2026-12-18)
   • adpbetty-one-way-vault HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • sovereign-global-law-hub HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • Brandy-lynn-snyder-studio HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • re1Lucky365/Versatile-Ui HEAD SHA: [Paste output of `git rev-parse HEAD`]

D. Offline Git Bundle & SHA-256 Manifest Verification:
   • Tooling: Full-history Git bundles generated and verified offline
     (`git bundle verify`), sealed with SHA-256 checksum manifests and
     `PROVENANCE.json` records (via `scripts/bundle_and_mirror.sh` and
     `scripts/verify_bundle.sh`).
   • Bundle Filename(s) & SHA-256 Digest(s):
     - [repo-name.bundle]: [SHA-256 hex digest]

E. Authored Governance & Security Policies (December 17, 2026):
   • Cryptographic Key Hierarchy & Custody Policy
   • Access Control & Security Governance Policy
   • Offline isolation standards (PrivateNetwork=yes, network_mode: none,
     chmod a-w)

F. adpBetty One-Way-In / No-Way-Out Monitoring Pipeline Architecture:
   • 45,000-Step Deterministic Horizon & Jump-Ahead State Projection:
     - Direct linear simulation for 45,000-step deterministic transition
       checks where intermediate states or rule-drift auditing matter.
     - Logarithmic/Markov matrix exponentiation by squaring (O(log k)
       transitions across arbitrarily large horizons, including 999
       billion steps) executed strictly offline without linear compute
       exhaustion.
   • Forward-Secure Hash Chaining: Every ingested batch (`adpbetty_seal.py`
     / `unified_diag_pipeline.py`) is chained with SHA-256 manifests,
     Merkle roots, and append-only `LEDGER.jsonl` records for
     tamper-evident offline verification.
   • Deterministic Boundary Invariants (`secpolicy-validate` &
     `policy.yaml`): Strict Draft 2020-12 JSON Schema enforcement,
     quarantine bundle policy gates (`INV-01`–`INV-06`), and local
     secret/SAST checks (Gitleaks, Betterleaks, Semgrep) prior to
     read-only archival (`chmod a-w`).
   • Multi-Horizon Rollup Storage: Immutable quarantine payloads paired
     with tiered SQLite rollups (1m → 1h → 1d → 1y) and ZFS/Restic
     snapshots.

------------------------------------------------------------------------
6. ANTI-THEFT PREVENTIONS, KEYS, BADGES & PERMISSIONS
------------------------------------------------------------------------
A. Anti-Theft, Non-Tampering & Integrity Preventions:
   • One-Way-In / Air-Gapped Quarantine: `PrivateNetwork=yes` and
     `network_mode: none` enforce zero outbound exfiltration during local
     ingestion and verification.
   • Immutable Storage & Tamper Evidence: Read-only archival (`chmod a-w`),
     SHA-256 checksum manifests, Merkle-chained provenance records, and
     offline ZFS/Restic snapshots.
   • Automated Secret Scanning & SAST: Gitleaks, Betterleaks, and Semgrep
     enforced via local Git hooks and GitHub Actions CI before bundling
     or merging.
   • Anti-Exfiltration / CSP Hardening: Strict `default-src 'none'` Content
     Security Policy (e.g., `re1Lucky365/Versatile-Ui`).

B. Keys, Verification Badges & Permissions Enforcement:
   • Signed Commit & Tag Badges: Require "Verified" GPG/SSH signature
     badges on commits and release tags; reject unsigned commits to
     protected branches.
   • Account & Token Permissions: Principle of least privilege across
     deploy keys, personal access tokens (PATs), SSH keys, and GitHub
     Actions `permissions:` blocks (default read-only).
   • Full Revocation of Unauthorized Sharing & Access: Immediate withdrawal
     and revocation of any unauthorized collaborators, third-party OAuth
     apps, webhooks, deploy keys, or active sessions across personal,
     enterprise, business, franchise, and partnership contexts.
   • Branch Protection & Access Control: Enforce pull-request reviews,
     status checks, force-push blocking, and deletion protection.

------------------------------------------------------------------------
7. REQUESTED ACTIONS
------------------------------------------------------------------------
1. Confirm receipt of this ownership verification and reclaim request and
   provide a Support Ticket ID.
2. Initiate your secure identity and cryptographic challenge process
   (SSH/GPG signature verification or email verification) for
   @re1Lucky365, @adpsnake7-beep, and @adpbetty.
3. Restore/confirm primary owner access and enable or verify account
   hardening (2FA, branch protection rules, signed commit/badge
   enforcement, least-privilege token permissions, and full revocation of
   unauthorized sessions/sharing).
4. Provide a written audit summary of any recent security-log events
   (email/2FA changes, added keys, OAuth grants, or repository transfers)
   to evansrobert517@gmail.com along with any additional documentation or
   signed challenge output required to complete verification.

Sincerely,

________________________________________
Robert Edward Evans
Principal Authority / Repository Owner
@re1Lucky365 | @adpsnake7-beep | @adpbetty
Subject: Formal Account & Repository Ownership Reclaim Request — @re1Lucky365, @adpsnake7-beep, @adpbetty

Date: December 23, 2026

From (Owner / Principal Authority):
Robert Edward Evans
Primary Contact Email(s): evansrobert517@gmail.com | [Alternate Verified Email: evansrobert1496@...]
Phone: [Current Phone Number]
Mailing Address: [Current Mailing Address]
Prior Associated Addresses (if requested for identity corroboration):
  • 1800 North 100 West, Washington, Indiana 47501
  • 614 North Meridian Street, Washington, Indiana 47501

To:
GitHub Support / Trust & Safety / Account Recovery Team
https://support.github.com/

------------------------------------------------------------------------
1. ACCOUNTS SUBJECT TO OWNERSHIP VERIFICATION & RECLAIM
------------------------------------------------------------------------
I, Robert Edward Evans, am the sole creator, owner, and principal authority for the following GitHub accounts:

  1. @re1Lucky365
  2. @adpsnake7-beep
  3. @adpbetty

I am requesting assistance with verifying my ownership, securing account access, and confirming administrative/ownership continuity over the accounts and repositories listed below.

------------------------------------------------------------------------
2. CORE REPOSITORIES COVERED
------------------------------------------------------------------------
  • adpbetty-one-way-vault (formerly one-way-in / no-way-out)
      - Architecture: Deterministic, offline high-horizon forward modeling
        and global data monitoring pipeline (45,000-step deterministic
        horizon simulation, O(log k) jump-ahead state projection across
        up to 999 billion steps, immutable SHA-256 hash chains, invariant
        policy gates, and tiered SQLite + ZFS rollup storage)
  • sovereign-global-law-hub
  • Brandy-lynn-snyder-studio
  • re1Lucky365/Versatile-Ui
  • re1Lucky365/raspberry-deploy-template
      - Known verified PR/Commit reference: PR #1 ("Update README.md") merged
        from re1Lucky365-patch-1 into main on December 18, 2026
        (commit aed6640, merge commit d6c08e3)
  • re1Lucky365/ldaputils (fork of stonezdj/ldaputils)
  • [Optional additional repositories: ghidra-mcp-pipeline, global-recovery-roadmap, gag-order-defense]

------------------------------------------------------------------------
3. IDENTITY, LEGAL OWNERSHIP RIGHTS & LICENSING
------------------------------------------------------------------------
A. Identity & Principal Authority:
   • Legal Owner / Principal Authority: Robert Edward Evans
   • Associated Handles: @re1Lucky365, @adpsnake7-beep, @adpbetty
   • Identity Corroboration: Available via primary email verification
     (evansrobert517@gmail.com), prior associated Indiana addresses listed
     above, and cryptographic challenge signing upon request.

B. Intellectual Property & Legal Ownership Rights:
   • All original source code, scripts, policies, documentation, schemas,
     and digital assets within the listed repositories are authored by
     and belong exclusively to Robert Edward Evans (except third-party
     upstream code explicitly attributed in forks such as
     re1Lucky365/ldaputils).
   • All rights regarding copyright, trademark, distribution, and
     attribution are reserved by the owner. Unauthorized cloning,
     impersonation, credential hijacking, or transfer of these accounts
     and repositories is strictly prohibited.
   • Supporting governance and enforcement artifacts include
     `DO-NOT-SELL.md`, `COPYRIGHT-ENFORCEMENT.md`, and
     `rights_enforcement_ledger.py` (SHA-256 hashed SQLite/JSONL logging).

C. Licensing Standard:
   • Dual-licensed under the MIT License and the Apache License, Version
     2.0 (where applicable).

------------------------------------------------------------------------
4. CRYPTOGRAPHIC & TECHNICAL PROOF OF OWNERSHIP
------------------------------------------------------------------------
I retain local control of the cryptographic keys, signed commit history, and offline full-history Git bundles for these repositories. I can provide any of the following proofs upon request through your secure verification channel:

A. SSH Public Key(s) & Fingerprint(s):
   • Primary SSH Key Fingerprint (SHA256): [Paste output of `ssh-keygen -lf ~/.ssh/id_ed25519.pub`]
   • Secondary/Deploy Key Fingerprint (if applicable): [SHA256:...]
   • Account(s) Bound: @re1Lucky365, @adpsnake7-beep, @adpbetty

B. GPG Signing Key(s) & Fingerprint(s):
   • GPG Key ID / Long Format: [Paste output of `gpg --list-secret-keys --keyid-format=long`]
   • Full 40-char GPG Fingerprint: [XXXX XXXX XXXX XXXX XXXX  XXXX XXXX XXXX XXXX XXXX]
   • Signed Verification Challenge: Available immediately upon receipt of a GitHub-issued nonce/token.

C. Verified Commit SHAs & Signed Tag Proof:
   • re1Lucky365/raspberry-deploy-template: commit `aed6640`, merge commit `d6c08e3` (2026-12-18)
   • adpbetty-one-way-vault HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • sovereign-global-law-hub HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • Brandy-lynn-snyder-studio HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • re1Lucky365/Versatile-Ui HEAD SHA: [Paste output of `git rev-parse HEAD`]

D. Offline Git Bundle & SHA-256 Manifest Verification:
   • Tooling: Full-history Git bundles generated and verified offline
     (`git bundle verify`), sealed with SHA-256 checksum manifests and
     `PROVENANCE.json` records (via `scripts/bundle_and_mirror.sh` and
     `scripts/verify_bundle.sh`).
   • Bundle Filename(s) & SHA-256 Digest(s):
     - [repo-name.bundle]: [SHA-256 hex digest]

E. Authored Governance & Security Policies (December 17, 2026):
   • Cryptographic Key Hierarchy & Custody Policy
   • Access Control & Security Governance Policy
   • Offline isolation standards (PrivateNetwork=yes, network_mode: none, chmod a-w)

F. adpBetty One-Way-In / No-Way-Out Monitoring Pipeline Architecture:
   • 45,000-Step Deterministic Horizon & Jump-Ahead State Projection:
     - Direct linear simulation for 45,000-step deterministic transition
       checks where intermediate states or rule-drift auditing matter.
     - Logarithmic/Markov matrix exponentiation by squaring (O(log k)
       transitions across arbitrarily large horizons, including 999
       billion steps) executed strictly offline without linear compute
       exhaustion.
   • Forward-Secure Hash Chaining: Every ingested batch (`adpbetty_seal.py`
     / `unified_diag_pipeline.py`) is chained with SHA-256 manifests and
     Merkle roots for tamper-evident offline verification.
   • Deterministic Boundary Invariants (`secpolicy-validate`): Strict Draft
     2020-12 JSON Schema enforcement, quarantine bundle policy gates, and
     local secret/SAST checks (Gitleaks, Betterleaks, Semgrep) prior to
     read-only archival (`chmod a-w`).
   • Multi-Horizon Rollup Storage: Immutable quarantine payloads paired with
     tiered SQLite rollups (1m → 1h → 1d → 1y) and ZFS/Restic snapshots.

------------------------------------------------------------------------
5. ANTI-THEFT PREVENTIONS, KEYS, BADGES & PERMISSIONS
------------------------------------------------------------------------
A. Anti-Theft & Integrity Preventions:
   • One-Way-In / Air-Gapped Quarantine: `PrivateNetwork=yes` and
     `network_mode: none` enforce zero outbound exfiltration during local
     ingestion and verification.
   • Immutable Storage & Tamper Evidence: Read-only archival (`chmod a-w`),
     SHA-256 checksum manifests, Merkle-chained provenance records, and
     offline ZFS/Restic snapshots.
   • Automated Secret Scanning & SAST: Gitleaks, Betterleaks, and Semgrep
     enforced via local Git hooks and GitHub Actions CI before bundling
     or merging.
   • Anti-Exfiltration / CSP Hardening: Strict `default-src 'none'` Content
     Security Policy (e.g., `re1Lucky365/Versatile-Ui`).

B. Keys, Verification Badges & Permissions Enforcement:
   • Signed Commit & Tag Badges: Require "Verified" GPG/SSH signature
     badges on commits and release tags; reject unsigned commits to
     protected branches.
   • Account & Token Permissions: Principle of least privilege across
     deploy keys, personal access tokens (PATs), SSH keys, and GitHub
     Actions `permissions:` blocks (default read-only).
   • Branch Protection & Access Control: Enforce pull-request reviews,
     status checks, force-push blocking, deletion protection, and
     revocation of unauthorized third-party OAuth apps, collaborators, or
     active sessions.

------------------------------------------------------------------------
6. REQUESTED ACTIONS
------------------------------------------------------------------------
1. Confirm receipt of this ownership verification and reclaim request and provide a Support Ticket ID.
2. Initiate your secure identity and cryptographic challenge process (SSH/GPG signature verification or email verification) for @re1Lucky365, @adpsnake7-beep, and @adpbetty.
3. Restore/confirm primary owner access and enable or verify account hardening (2FA, branch protection rules, signed commit/badge enforcement, least-privilege token permissions, and unauthorized session revocation).
4. Notify me in writing at evansrobert517@gmail.com of any additional documentation or signed challenge output required to complete verification.

Sincerely,

________________________________________
Robert Edward Evans
Principal Authority / Repository Owner
@re1Lucky365 | @adpsnake7-beep | @adpbetty
Subject: Formal Account & Repository Ownership Reclaim Request — @re1Lucky365, @adpsnake7-beep, @adpbetty

Date: December 23, 2026

From (Owner / Principal Authority):
Robert Edward Evans
Primary Contact Email(s): evansrobert517@gmail.com | [Alternate Verified Email: evansrobert1496@...]
Phone: [Current Phone Number]
Mailing Address: [Current Mailing Address]
Prior Associated Addresses (if requested for identity corroboration):
  • 1800 North 100 West, Washington, Indiana 47501
  • 614 North Meridian Street, Washington, Indiana 47501

To:
GitHub Support / Trust & Safety / Account Recovery Team
https://support.github.com/

------------------------------------------------------------------------
1. ACCOUNTS SUBJECT TO OWNERSHIP VERIFICATION & RECLAIM
------------------------------------------------------------------------
I, Robert Edward Evans, am the sole creator, owner, and principal authority for the following GitHub accounts:

  1. @re1Lucky365
  2. @adpsnake7-beep
  3. @adpbetty

I am requesting assistance with verifying my ownership, securing account access, and confirming administrative/ownership continuity over the accounts and repositories listed below.

------------------------------------------------------------------------
2. CORE REPOSITORIES COVERED
------------------------------------------------------------------------
  • adpbetty-one-way-vault (formerly one-way-in / no-way-out)
      - Architecture: Deterministic, offline high-horizon forward modeling
        and global data monitoring pipeline (jump-ahead state projection,
        immutable SHA-256 hash chains, invariant policy gates, and tiered
        SQLite + ZFS rollup storage)
  • sovereign-global-law-hub
  • Brandy-lynn-snyder-studio
  • re1Lucky365/Versatile-Ui
  • re1Lucky365/raspberry-deploy-template
      - Known verified PR/Commit reference: PR #1 ("Update README.md") merged
        from re1Lucky365-patch-1 into main on December 18, 2026
        (commit aed6640, merge commit d6c08e3)
  • re1Lucky365/ldaputils (fork of stonezdj/ldaputils)
  • [Optional additional repositories: ghidra-mcp-pipeline, global-recovery-roadmap, gag-order-defense]

Licensing Standard: Dual-licensed under the MIT License and the Apache License, Version 2.0 (where applicable).

------------------------------------------------------------------------
3. CRYPTOGRAPHIC & TECHNICAL PROOF OF OWNERSHIP
------------------------------------------------------------------------
I retain local control of the cryptographic keys, signed commit history, and offline full-history Git bundles for these repositories. I can provide any of the following proofs upon request through your secure verification channel:

A. SSH Public Key(s) & Fingerprint(s):
   • Primary SSH Key Fingerprint (SHA256): [Paste output of `ssh-keygen -lf ~/.ssh/id_ed25519.pub`]
   • Secondary/Deploy Key Fingerprint (if applicable): [SHA256:...]
   • Account(s) Bound: @re1Lucky365, @adpsnake7-beep, @adpbetty

B. GPG Signing Key(s) & Fingerprint(s):
   • GPG Key ID / Long Format: [Paste output of `gpg --list-secret-keys --keyid-format=long`]
   • Full 40-char GPG Fingerprint: [XXXX XXXX XXXX XXXX XXXX  XXXX XXXX XXXX XXXX XXXX]
   • Signed Verification Challenge: Available immediately upon receipt of a GitHub-issued nonce/token.

C. Verified Commit SHAs & Signed Tag Proof:
   • re1Lucky365/raspberry-deploy-template: commit `aed6640`, merge commit `d6c08e3` (2026-12-18)
   • adpbetty-one-way-vault HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • sovereign-global-law-hub HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • Brandy-lynn-snyder-studio HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • re1Lucky365/Versatile-Ui HEAD SHA: [Paste output of `git rev-parse HEAD`]

D. Offline Git Bundle & SHA-256 Manifest Verification:
   • Tooling: Full-history Git bundles generated and verified offline (`git bundle verify`), sealed with SHA-256 checksum manifests and `PROVENANCE.json` records (via `scripts/bundle_and_mirror.sh` and `scripts/verify_bundle.sh`).
   • Bundle Filename(s) & SHA-256 Digest(s):
     - [repo-name.bundle]: [SHA-256 hex digest]
   • Pre-bundle secret scanning and SAST enforced locally using Gitleaks, Betterleaks, and Semgrep.

E. Authored Governance & Security Policies (December 17, 2026):
   • Cryptographic Key Hierarchy & Custody Policy
   • Access Control & Security Governance Policy
   • Offline isolation standards (PrivateNetwork=yes, network_mode: none, chmod a-w)

F. adpBetty One-Way-In / No-Way-Out Monitoring Pipeline Architecture:
   • Jump-Ahead State Projection: Logarithmic/Markov matrix exponentiation
     by squaring (O(log k) transitions across arbitrarily large horizons
     such as 999 billion steps) executed strictly offline without linear
     step-by-step compute exhaustion.
   • Forward-Secure Hash Chaining: Every ingested batch (`adpbetty_seal.py`
     / `unified_diag_pipeline.py`) is chained with SHA-256 manifests and
     Merkle roots for tamper-evident offline verification.
   • Deterministic Boundary Invariants (`secpolicy-validate`): Strict Draft
     2020-12 JSON Schema enforcement, quarantine bundle policy gates, and
     local secret/SAST checks (Gitleaks, Betterleaks, Semgrep) prior to
     read-only archival (`chmod a-w`).
   • Multi-Horizon Rollup Storage: Immutable quarantine payloads paired with
     tiered SQLite rollups (1m → 1h → 1d → 1y) and ZFS/Restic snapshots.

------------------------------------------------------------------------
4. REQUESTED ACTIONS
------------------------------------------------------------------------
1. Confirm receipt of this ownership verification and reclaim request and provide a Support Ticket ID.
2. Initiate your secure identity and cryptographic challenge process (SSH/GPG signature verification or email verification) for @re1Lucky365, @adpsnake7-beep, and @adpbetty.
3. Restore/confirm primary owner access and enable or verify account hardening (2FA, branch protection rules, signed commit enforcement, and unauthorized session revocation).
4. Notify me in writing at evansrobert517@gmail.com of any additional documentation or signed challenge output required to complete verification.

Sincerely,

________________________________________
Robert Edward Evans
Principal Authority / Repository Owner
@re1Lucky365 | @adpsnake7-beep | @adpbetty

````47501Subject: Formal Account & Repository Ownership Reclaim Request — @re1Lucky365, @adpsnake7-beep, @adpbetty

Date: December 23, 2026

From (Owner / Principal Authority):
Robert Edward Evans
Primary Contact Email(s): evansrobert517@gmail.com | [Alternate Verified Email: evansrobert1496@...]
Phone: [Current Phone Number]
Mailing Address: [Current Mailing Address]
Prior Associated Addresses (if requested for identity corroboration):
  • 1800 North 100 West, Washington, Indiana 47501
  • 614 North Meridian Street, Washington, Indiana 47501

To:
GitHub Support / Trust & Safety / Account Recovery Team
https://support.github.com/

------------------------------------------------------------------------
1. ACCOUNTS SUBJECT TO OWNERSHIP VERIFICATION & RECLAIM
------------------------------------------------------------------------
I, Robert Edward Evans, am the sole creator, owner, and principal authority for the following GitHub accounts:

  1. @re1Lucky365
  2. @adpsnake7-beep
  3. @adpbetty

I am requesting assistance with verifying my ownership, securing account access, and confirming administrative/ownership continuity over the accounts and repositories listed below.

------------------------------------------------------------------------
2. CORE REPOSITORIES COVERED
------------------------------------------------------------------------
  • adpbetty-one-way-vault (formerly one-way-in / no-way-out)
  • sovereign-global-law-hub
  • Brandy-lynn-snyder-studio
  • re1Lucky365/Versatile-Ui
  • re1Lucky365/raspberry-deploy-template
      - Known verified PR/Commit reference: PR #1 ("Update README.md") merged
        from re1Lucky365-patch-1 into main on December 18, 2026
        (commit aed6640, merge commit d6c08e3)
  • re1Lucky365/ldaputils (fork of stonezdj/ldaputils)
  • [Optional additional repositories: ghidra-mcp-pipeline, global-recovery-roadmap, gag-order-defense]

Licensing Standard: Dual-licensed under the MIT License and the Apache License, Version 2.0 (where applicable).

------------------------------------------------------------------------
3. CRYPTOGRAPHIC & TECHNICAL PROOF OF OWNERSHIP
------------------------------------------------------------------------
I retain local control of the cryptographic keys, signed commit history, and offline full-history Git bundles for these repositories. I can provide any of the following proofs upon request through your secure verification channel:

A. SSH Public Key(s) & Fingerprint(s):
   • Primary SSH Key Fingerprint (SHA256): [Paste output of `ssh-keygen -lf ~/.ssh/id_ed25519.pub`]
   • Secondary/Deploy Key Fingerprint (if applicable): [SHA256:...]
   • Account(s) Bound: @re1Lucky365, @adpsnake7-beep, @adpbetty

B. GPG Signing Key(s) & Fingerprint(s):
   • GPG Key ID / Long Format: [Paste output of `gpg --list-secret-keys --keyid-format=long`]
   • Full 40-char GPG Fingerprint: [XXXX XXXX XXXX XXXX XXXX  XXXX XXXX XXXX XXXX XXXX]
   • Signed Verification Challenge: Available immediately upon receipt of a GitHub-issued nonce/token.

C. Verified Commit SHAs & Signed Tag Proof:
   • re1Lucky365/raspberry-deploy-template: commit `aed6640`, merge commit `d6c08e3` (2026-12-18)
   • adpbetty-one-way-vault HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • sovereign-global-law-hub HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • Brandy-lynn-snyder-studio HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • re1Lucky365/Versatile-Ui HEAD SHA: [Paste output of `git rev-parse HEAD`]

D. Offline Git Bundle & SHA-256 Manifest Verification:
   • Tooling: Full-history Git bundles generated and verified offline (`git bundle verify`), sealed with SHA-256 checksum manifests and `PROVENANCE.json` records (via `scripts/bundle_and_mirror.sh` and `scripts/verify_bundle.sh`).
   • Bundle Filename(s) & SHA-256 Digest(s):
     - [repo-name.bundle]: [SHA-256 hex digest]
   • Pre-bundle secret scanning and SAST enforced locally using Gitleaks, Betterleaks, and Semgrep.

E. Authored Governance & Security Policies (December 17, 2026):
   • Cryptographic Key Hierarchy & Custody Policy
   • Access Control & Security Governance Policy
   • Offline isolation standards (PrivateNetwork=yes, network_mode: none, chmod a-w)

------------------------------------------------------------------------
4. REQUESTED ACTIONS
------------------------------------------------------------------------
1. Confirm receipt of this ownership verification and reclaim request and provide a Support Ticket ID.
2. Initiate your secure identity and cryptographic challenge process (SSH/GPG signature verification or email verification) for @re1Lucky365, @adpsnake7-beep, and @adpbetty.
3. Restore/confirm primary owner access and enable or verify account hardening (2FA, branch protection rules, signed commit enforcement, and unauthorized session revocation).
4. Notify me in writing at evansrobert517@gmail.com of any additional documentation or signed challenge output required to complete verification.

Sincerely,

________________________________________
Robert Edward Evans
Principal Authority / Repository Owner
@re1Lucky365 | @adpsnake7-beep | @adpbetty
ssh-keygen -lf ~/.ssh/id_ed25519.pub
gpg --list-secret-keys --keyid-format=long
for r in adpbetty-one-way-vault sovereign-global-law-hub Brandy-lynn-snyder-studio Versatile-Ui raspberry-deploy-template ldaputils; do
  [ -d "$r/.git" ] && echo "$r: $(git -C "$r" rev-parse HEAD)"
done
#!/usr/bin/env bash
set -euo pipefail

REPOS=(
  "adpbetty-one-way-vault"
  "sovereign-global-law-hub"
  "Brandy-lynn-snyder-studio"
  "Versatile-Ui"
  "raspberry-deploy-template"
  "ldaputils"
)

for repo in "${REPOS[@]}"; do
  if [[ -d "$repo/.git" ]]; then
    echo "=== $repo ==="
    git -C "$repo" remote -v
    git -C "$repo" status -sb
    git -C "$repo" log -n 1 --show-signature || true
    echo
  fi
done
Subject: Formal Account & Repository Ownership Reclaim Request — @re1Lucky365, @adpsnake7-beep, @adpbetty

Date: December 23, 2026

From (Owner / Principal Authority):
Robert Edward Evans
Primary Contact Email(s): evansrobert517@gmail.com | [Alternate Verified Email: evansrobert1496@...]
Phone: [Current Phone Number]
Mailing Address: [Current Mailing Address]
Prior Associated Addresses (if requested for identity corroboration):
  • 1800 North 100 West, Washington, Indiana 47501
  • 614 North Meridian Street, Washington, Indiana 47501

To:
GitHub Support / Trust & Safety / Account Recovery Team
https://support.github.com/

------------------------------------------------------------------------
1. ACCOUNTS SUBJECT TO OWNERSHIP VERIFICATION & RECLAIM
------------------------------------------------------------------------
I, Robert Edward Evans, am the sole creator, owner, and principal authority for the following GitHub accounts:

  1. @re1Lucky365
  2. @adpsnake7-beep
  3. @adpbetty

I am requesting assistance with verifying my ownership, securing account access, and confirming administrative/ownership continuity over the accounts and repositories listed below.

------------------------------------------------------------------------
2. CORE REPOSITORIES COVERED
------------------------------------------------------------------------
  • adpbetty-one-way-vault (formerly one-way-in / no-way-out)
      - Architecture: Deterministic, offline high-horizon forward modeling
        and global data monitoring pipeline (jump-ahead state projection,
        immutable SHA-256 hash chains, invariant policy gates, and tiered
        SQLite + ZFS rollup storage)
  • sovereign-global-law-hub
  • Brandy-lynn-snyder-studio
  • re1Lucky365/Versatile-Ui
  • re1Lucky365/raspberry-deploy-template
      - Known verified PR/Commit reference: PR #1 ("Update README.md") merged
        from re1Lucky365-patch-1 into main on December 18, 2026
        (commit aed6640, merge commit d6c08e3)
  • re1Lucky365/ldaputils (fork of stonezdj/ldaputils)
  • [Optional additional repositories: ghidra-mcp-pipeline, global-recovery-roadmap, gag-order-defense]

Licensing Standard: Dual-licensed under the MIT License and the Apache License, Version 2.0 (where applicable).

------------------------------------------------------------------------
3.
    Copyright (c) 2013, NVIDIA CORPORATION. All rights reserved.
    Copyright (c) 2013, Tristan Lorach. All rights reserved.

    Redistribution and use in source and binary forms, with or without
    modification, are permitted provided that the following conditions
    are met:
     * Redistributions of source code must retain the above copyright
       notice, this list of conditions and the following disclaimer.
     * Neither the name of NVIDIA CORPORATION nor the names of its
       contributors may be used to endorse or promote products derived
       from this software without specific prior written permission.

    THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS ``AS IS'' AND ANY
    EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
    IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR
    PURPOSE ARE DISCLAIMED.  IN NO EVENT SHALL THE COPYRIGHT OWNER OR
    CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL,
    EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO,
    PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR
    PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY
    OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
    (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
    OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

````

# What is nvFX ?

nvFx is a new approach for compositing shaders and compute kernels together, using an API-agnostic description of effects for objects materials and scene management (post-processing, management of rendering passes). This approach builds on the original concepts of NVIDIA CgFX and expands it to new levels of flexibility and extensibility. Rather than creating a new shading language, we supersede existing ones (GLSL, HLSL) to avoid complex parsing and yet deploy the effect in a variety of environments.
For more details, check the presentation here :

Siggraph 2013:
http://www.nvidia.com/object/siggraph2013-tech-talks.html 
( direct Ustream link http://www.ustream.tv/recorded/36222497 )

NVIDIA GTC conference:
http://www.gputechconf.com/gtcnew/on-demand-gtc.php?searchByKeyword=nvFx&searchItems=&sessionTopic=&sessionEvent=&sessionYear=&sessionFormat=&submit=&select=+#2173

and Siggraph:
http://nvidia.fullviewmedia.com/siggraph2012/ondemand/SB117.html

There is a Doxygen folder with more details. However I need to update the documentation for few topics and added features

![Example](https://github.com/tlorach/nvFX/raw/master/doxygen/DoxyPics/Watershot.png)

## Comments on the code

I tried to keep the code as simple as possible. It is difficult to stick to that because new features always added-up yet another set of code that made it more complicated than I expected.
However, I tried on purpose to not get into crazy optimizations, so that it is still fine to step into the source code without getting too much lost. In other words, I didn't design so much the inside of nvFx and left some code non-optimized for the benefit of keeping it readable (example: iteration through pass-states). I figured-out that better optimizations could be done by whoever wants to adopt the concept of nvFx; or could be done as another step or in another branch...

I am using the idea of Abstract classes as the API entry points. But I didn't push so far this sort of abstraction, to avoid *over-engineering* the whole project. So, the project is really C++ centric and thus can't be used from pure C project.

I am also aware that any Bison/Flex experts will have 'something to say' about the actual grammar... I have identified lots of things to fix and clean and will do it as soon as I have time. For now, this is working and at least is a good enough implementation.

-----------------------------------------------------------------
# To be done as soon as possible

* update Doxygen documentation
* Linux and Mac platform targets
* add CUDA examples
** add CUDA features (such as automatic grid/block computation depending on render-target size...)
* catch-up on D3D part (I prioritized OpenGL, so far. D3D is limited in its features)
* add a D3D sample
* add the OptiX implementation
 * add a sample for ray tracing
 * add sample for hybrid rendering (OpenGL + Ray tracing for reflection)
* add a sample showing various ways of efficiently update constant buffers
* add a Path rendering example (NVIDIA OpenGL Path rendering)
* add a sample project and related example on how to use it for OpenGL ES2 under Android (using Eclipse)
* add a sample project and related example on how to use it for OpenGL ES2 on iPad
* add a sample showing how to perform complex fluid dynamic through nvFx
* add a sample showing how to perform modular techniques to mix various features such as picking passes; supersampling and downsampling passes on top of the main passes

-----------------------------------------------------------------
# Known issues
* many 'warning' at compile time. Need some clean-up
* Linux and Mac platforms still under construction
* uniform parameter assignment : it might crash when assigning a type of uniform with a method made for another type. It should not happen and will be corrected
* Automatic Sampler units seem to have issues
* Performance optimizations
* the separable shader extension showed some strange behavior. To check
* Bison/Flex grammar and lexer : need to rewrite many details
* CMake doesn't allow to setup any Visual Sutdio local parameters. The Debug section (Property>>Configuration Properties>>Debugging>>Working Directory) **must** have "Working Directory" set to **$(TargetDir)**. If you don't set it, the samples might complain or fail at init time.

-----------------------------------------------------------------
# What do you need to build properly
* cmake (I used v2.8.9)
* glew (I used 1.9.0)
* glut as an *option*. If not checked in cmake, the samples will use a win32-based sample to call the functions normally used by glut
* CUDA SDK as an option
* DX-SDK is you chose to build the D3D part (limited features, for now)
* bison and Flex. If you don't provide them, the project will just use the pre-created versions of the parser/lexer files
* ZLib (used for decompressing the models of the samples)
* **SvcMFCUI** : a simple UI used by the samples to allow you to play with parameters. You can find it here: https://github.com/tlorach/SvcMFCUI
* Doxygen
* some *bk3d* binary models: I have put 2 models in the resources of the samples and this will be enough for the demos. bk3d stands for *baked 3d* models. The idea is to bake as much as possible in a binary file to lower the amount of work to parse data from the samples. I will soon make this project available on GitHub, too

For running samples, please check the comment in "Known issues" about "Working Directory"

You can install nvFx thanks to CMake. It is a clean way to use it later for other projects

# how to configure CMake
## options
* **BUILD_SAMPLES**: will add the examples in the nvFx project
* **NVFXCC_ON_EFFECTS**: by default is off. If on, the project will add some compilation directives of the effects through the cmd-line nvFx compiler. This allows to check the shader effects prior to run the samples. Not mandatory but good example on how you could do this for yourself.
* **USE_CUDA**: includes CUDA part
* **USE_D3D**: includes the D3D part
* **USE_DLLSO**: **not ready, yet !**. This allows to compile nvFx project as dlls or .so binaries, instead of simple libraries
* **USE_GLUT**: for glut lovers only ;-) Under Windows you can avoid it (at last)
* **USE_NSIGHT**: if checked, the projects will get decorated with NSight markers. Useful to record a trace and see how the runtime is working on NSight timeline
* **USE_OPENGL**: Add OpenGL part ( the most up to date section, for now)
* **USE_OPTIX**: Add OptiX part. **Not ready, yet**
* **USE_SVCUI**: Allow samples to use the dll you would have built *and installed* from https://github.com/tlorach/SvcMFCUI

## external packages
CMake will try its best to find what is required. If it failed, you can still have a look at the *cmake* folder in which you will see the scripts used to try to locate those components.

I know this is the most annoying and frustrating part, when cmake doesn't want to build a clean project. So I will do my best to add comments on possible issues.

###Glew
When cmake tries to find glew, it can become tricky. The best solutions for me was to add a trick: if glew.c is found, the project will use it instead of linking with any library. This solve lots of headache.
* I used Glew 1.9.0
* you can set an env. variable or a cmake local variable : **GLEW_LOCATION** to point to the root of glew project (C:\glew-1.9.0 for example)
* if cmake found glew.c ("${GLEW_LOCATION}\src\glew.c"), it will add it to projects, rather than linking with glew lib/dll...

### User Interface SvcMFCUI
CMake will try to locate the UI library SvcMFCUI by going back in the file system and check if you downloaded it from GitHub... *and compiled* it. It will of course check CMake variable and env. variables.
See https://github.com/tlorach/SvcMFCUI for more information

### ZLib
I used the native ZLib project and installed it (C:\Program Files\zlib) where 'include', 'lib' and 'bin' folders are.

### GLUT
GLUT_LOCATION can be set as env. variable or cmake variable to point to Freeglut root folder. But again: Glut is not mandatory...

### Bison & Flex
* You can set "BISON_EXECUTABLE" either as env. variable or cmake variable (ex.: BISON_EXECUTABLE=C:\GnuWin32\bin\bison.exe)
* You can set "FLEX_EXECUTABLE" wither as env. variable or cmake variable (ex.: FLEX_EXECUTABLE=C:\GnuWin32\bin\flex.exe"

# Major update history
* 6/20/2013 : first drop on GitHub

-----------------------------------------------------------------

Please direct any questions to tlorach@nvidia.com (Tristan Lorach)

I hope this project will be of any help for some of you!
