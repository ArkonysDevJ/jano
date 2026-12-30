# Security Policy

Jano is a zero-knowledge password manager. Its whole value depends on
the security design holding up, so vulnerability reports are welcome
and taken seriously.

*Versión en español: [`SECURITY.es.md`](SECURITY.es.md).*

## Supported versions

Jano is in active development and has no released versions yet. There
is no deployed public service: the API is only run locally or in test
environments. Security fixes are applied to the `main` branch only.

| Version            | Supported |
|--------------------|-----------|
| `main` (latest)    | Yes       |
| Any other branch   | No        |

## Reporting a vulnerability

**Do not open a public issue, pull request, or discussion for a
security problem.** Report it privately through one of these channels:

1. **GitHub private vulnerability reporting (preferred):** open a
   report at
   [Security > Report a vulnerability](https://github.com/ArkonysDevJ/jano/security/advisories/new).
2. **Email:** [arkonys.sac@gmail.com](mailto:arkonys.sac@gmail.com),
   with a subject starting with `[SECURITY] Jano`.

Please include, as far as you can:

- The affected component (`apps/api`, `apps/desktop`, the encryption
  engine, the Tauri shell, the database schema, the docs) and the
  commit hash you tested against.
- A description of the issue and its impact: what an attacker can
  read, modify, or bypass, and from which position (network, server
  operator, local user-permission process, etc.).
- Steps to reproduce, or a proof of concept.
- Any suggested fix or mitigation, if you have one.

Do not include real credentials or anyone's personal data in the
report.

## What to expect

- **Acknowledgement:** within 5 business days of receiving the report.
- **Initial assessment:** within 10 business days, including whether
  the report is accepted as a vulnerability and its estimated severity.
- **Updates:** at least every 14 days while the issue is open.
- **Fix and disclosure:** once a fix is available on `main`, a GitHub
  Security Advisory is published. Reporters are credited in the
  advisory unless they ask to stay anonymous.

Please give a reasonable amount of time to fix the issue before any
public disclosure. The default coordinated disclosure window is 90
days from the report, and it can be adjusted by mutual agreement.

There is no bug bounty program.

## Scope

In scope: any way to break the guarantees described in
[`docs/ARCHITECTURE-01.md`](docs/ARCHITECTURE-01.md), in particular:

- The server, or anyone who fully compromises it, being able to
  recover vault plaintext, the master password, the recovery kit, or a
  KEK/DEK.
- Weaknesses in authentication (OPAQUE registration/login, session and
  refresh JWTs) or in the offline key-rotation flow
  (`pending_opaque_rotation`).
- Misuse of cryptographic primitives: Argon2id parameters, AES-256-GCM
  nonce handling, randomness, key wrapping.
- Sync-engine issues that allow data loss, rollback, or tampering that
  goes undetected (reconciliation gate, conflict-fork).
- Bypass of rate limiting on the OPAQUE and rotation endpoints.
- Decrypted keys or credentials leaking outside their intended
  boundary: to disk, to logs, outside the Web Worker, or into the
  clipboard beyond the documented auto-clear behavior.
- Tauri shell configuration problems (CSP, capabilities) that expose
  the engine to injected code.
- Vulnerable dependencies that are actually reachable from Jano's code.

## Known and documented limits

The following are stated limits of the current design, documented in
`docs/ARCHITECTURE-01.md` and `docs/TESTING-01.md`. They are not
treated as new vulnerabilities on their own. A report that shows one of
them is worse than documented, or that a stated mitigation does not
work, is in scope.

- **Process memory dumps by user-permission malware.** The Web Worker
  isolates the engine from main-thread script injection, but it shares
  the OS process with the UI and does not protect against a full RAM
  dump (architecture section 9).
- **Immutable strings in JavaScript.** Keys are handled as
  `Uint8Array` and zeroed after use as a good-faith mitigation, not
  certified secure erasure. A credential revealed in the UI or copied
  to the clipboard necessarily becomes a string the engine cannot
  wipe (sections 9 and 10).
- **Clipboard after a forced exit.** The clipboard is cleared on
  timeout and on a normal window close. A force-kill, crash, or power
  loss cannot run that cleanup.
- **Provisional rotation Factor 2.** Factor 2 of the rotation flow
  currently uses a shared HMAC secret. It is explicitly provisional and
  is planned to be replaced with an asymmetric signature (Ed25519/P-256)
  in the hardening phase.
- **Loss of both secrets.** If a user loses both the master password
  and the recovery kit, the vault cannot be recovered. This is
  intentional (section 3).
- **Browser and OS autofill** are out of scope by design (section 1).

## Out of scope

- Attacks that require an attacker with administrator or root access
  on the user's machine, or physical access to an unlocked session.
- Social engineering, phishing, or attacks on the maintainers'
  accounts.
- Denial of service through traffic volume.
- Reports produced only by automated scanners with no demonstrated
  impact on Jano.
- Misconfiguration of a self-hosted deployment that ignores the setup
  in `docs/TESTING-01.md` (for example, reusing the example
  `JWT_SECRET`).

## Good-faith research

Research done in good faith and within this policy is welcome. Test
only against your own local instance, never against data or accounts
that are not yours, and stop and report as soon as you confirm an
issue. The maintainers will not pursue action against researchers who
follow these rules.
