# Password Vault

> A local-first, cross-platform workflow for managing and backing up a KeePassXC database with Tencent Cloud COS.

Password Vault is a small CLI that orchestrates existing, well-understood tools. It does not implement password storage, encryption, browser integration, or object-storage protocols itself. KeePassXC remains the password manager; rclone remains the transport layer; COS remains the remote object store. The CLI coordinates these components and protects the workflow with hashes, snapshots, and conservative conflict handling.

## Design goals

- **Local-first:** the KDBX database is usable on a computer without an Internet connection.
- **PC-independent:** macOS and Windows can each use the vault without a phone being present.
- **Manual synchronization:** no background daemon, real-time sync, or mobile authorization is required.
- **Portable:** the same KDBX file is used on macOS and Windows.
- **Recoverable:** every successful push creates an immutable remote snapshot before updating the current object.
- **Conservative:** the tool refuses to overwrite a remote version that has changed since the local device last synchronized.
- **Small surface area:** no server, database, Docker, or subscription service is required.

## Architecture

```text
                    +-------------------------+
                    |      KeePassXC           |
                    |  KDBX / passwords /      |
                    |  passkeys / TOTP / SSH   |
                    +------------+------------+
                                 |
                                 | vault.kdbx
                                 v
                    +-------------------------+
                    |      vault CLI           |
                    | pull / push / status /   |
                    | history / restore       |
                    +------------+------------+
                                 |
                       local checks + rclone
                                 |
                                 v
                    +-------------------------+
                    |     Tencent Cloud COS    |
                    | current + snapshots      |
                    +-------------------------+
```

### Responsibilities

| Component | Responsibility |
|---|---|
| KeePassXC | Encrypts and edits the KDBX database; generates passwords; integrates with supported browsers and the local SSH agent. |
| `vault` | Coordinates local state, remote checks, snapshots, uploads, downloads, verification, and conflict handling. |
| rclone | Transfers objects between the local filesystem and COS. |
| Tencent COS | Stores the encrypted current database and immutable snapshots. |
| OS credential store | Protects the local COS/rclone credentials independently of the KDBX database. |

The CLI never receives or stores the KeePassXC master password. It treats the KDBX file as an opaque encrypted object.

## Requirements

- macOS (Apple Silicon or Intel) or Windows 10/11.
- KeePassXC.
- rclone configured with a remote named `cos`.
- A private Tencent COS bucket.
- A local KDBX database created and managed by KeePassXC.

The same bucket can be accessed from multiple computers, but each computer must have its own rclone configuration and appropriately scoped COS credentials.

## Installation

Install KeePassXC and rclone separately. Install the `vault` executable for the relevant platform and place it on `PATH`.

The CLI does not install browser extensions or change KeePassXC settings. Those remain explicit user-controlled setup steps.

## Configuration

The configuration defines the local database path and the remote object prefix. A typical configuration is:

```toml
[vault]
local_database = "~/PasswordVault/vault.kdbx"
state_directory = "~/.local/state/password-vault"

[ remote ]
rclone_remote = "cos"
bucket = "vault-1251745940"
prefix = "password-vault"
current_object = "current/vault.kdbx"
snapshot_prefix = "snapshots"
```

The exact configuration file location is platform-specific:

- macOS: `~/Library/Application Support/PasswordVault/config.toml`
- Windows: `%APPDATA%\PasswordVault\config.toml`

The rclone configuration contains storage credentials. It is not part of the KDBX database and must not be committed to source control or copied into the remote vault. Protect it with the operating system account, full-disk encryption, and restrictive file permissions. Use a dedicated COS identity with access limited to the vault bucket.

## Remote layout

```text
<bucket>/<prefix>/
├── current/
│   └── vault.kdbx
└── snapshots/
    ├── 20261224T041500Z-<sha256>.kdbx
    ├── 20261225T093000Z-<sha256>.kdbx
    └── ...
```

- `current/vault.kdbx` is the canonical remote database.
- Every successful `push` creates a timestamped snapshot of the previous current database.
- Snapshot object names are immutable; a later push never overwrites an earlier snapshot.
- Local synchronization state is stored outside the KDBX file and is specific to each device.

The bucket must remain private. Public bucket access and public object ACLs are not supported.

## Commands

### `vault init`

Creates the local working directory and configuration, verifies the rclone remote, and initializes local device state. It does not create or replace a KDBX database unless explicitly requested.

```shell
vault init
```

### `vault status`

Compares the local database, the local last-synchronized hash, and the current remote object. It reports one of the following states:

- `clean`: local and remote content match the last synchronized version.
- `local-ahead`: local database changed; remote still matches the baseline.
- `remote-ahead`: remote database changed; local still matches the baseline.
- `diverged`: local and remote both changed relative to the baseline.
- `uninitialized`: no local baseline exists yet.
- `unavailable`: remote cannot be reached or verified.

```shell
vault status
```

### `vault pull`

Downloads the current remote database only when doing so cannot overwrite local unsynchronized work. The CLI downloads to a temporary file, verifies its SHA-256 digest, creates a local backup when replacing an existing database, and then safely replaces the working file.

```shell
vault pull
```

If both local and remote copies have diverged, `pull` refuses to overwrite either copy. The user can preserve both files and merge them in KeePassXC.

### `vault push`

Uploads local changes only when the remote object still matches the local device's last-synchronized baseline.

```shell
vault push
```

The operation:

1. Checks that KeePassXC is no longer editing the database.
2. Calculates the local SHA-256 digest.
3. Downloads and hashes the current remote object.
4. Refuses to continue if the remote digest differs from the local baseline.
5. Saves the previous remote object as a timestamped immutable snapshot.
6. Uploads the local database to the current object.
7. Downloads the uploaded object and verifies its SHA-256 digest.
8. Updates local synchronization state only after verification succeeds.

A failed verification never advances the local baseline.

### `vault history`

Lists available remote snapshots, including timestamp, size, and digest.

```shell
vault history
```

### `vault restore`

Restores a selected snapshot into a new local file. It does not silently overwrite the current database. After inspection, the user can explicitly promote the recovered file to the working database or merge it in KeePassXC.

```shell
vault restore --snapshot 20261224T041500Z-<sha256>
```

### `vault doctor`

Checks local prerequisites, rclone configuration, remote reachability, bucket permissions, local file access, and basic read/write verification without opening or decrypting the KDBX database.

```shell
vault doctor
```

## Synchronization model

Password Vault uses a per-device **last-synchronized SHA-256 baseline**. It does not attempt to merge encrypted KDBX files itself.

| Local file vs baseline | Remote file vs baseline | Result | Action |
|---|---|---|---|
| Same | Same | `clean` | No action required. |
| Changed | Same | `local-ahead` | Push is allowed after snapshot and verification. |
| Same | Changed | `remote-ahead` | Pull is allowed after download and verification. |
| Changed | Changed, same digest | `clean` after reconciliation | Update the local baseline. |
| Changed | Changed, different digests | `diverged` | Stop; preserve both versions and merge deliberately. |

**Single-writer rule:** only one computer may edit and push the database at a time. Complete `push` on one computer before opening the database for editing on another. The baseline check detects stale devices, but it is not a distributed lock and cannot make simultaneous writes safe.

## Manual workflow

The CLI is designed to orchestrate a workflow that can also be performed manually:

1. On the active computer, pull the latest database (or create it for the first time).
2. Open and edit the local KDBX file with KeePassXC.
3. Save and close the database.
4. Push the database; the previous remote version is snapshotted before replacement.
5. On another computer, pull before opening the database for editing.

Never edit the same logical database concurrently on two computers.

## KeePassXC and browser integration

KeePassXC remains the authority for credentials. The official KeePassXC-Browser extension supports Chrome and Microsoft Edge. Browser integration requires KeePassXC to be running with the database unlocked and the browser connection explicitly approved.

Passkeys are supported through the KeePassXC-Browser integration when passkey support is enabled in the extension and the database is connected. Safari is not part of the supported browser workflow; passwords can be copied manually when needed.

For high-value accounts, keep recovery paths independent of the KDBX database. Do not store the only second factor or the only account-recovery method inside the vault it is intended to recover.

## Security and recovery

- Use a new, unique, high-entropy KeePassXC master passphrase. Do not reuse any password previously shared across websites.
- Keep the master passphrase recoverable through a separately protected offline procedure. Losing it can make the KDBX contents unrecoverable.
- Keep COS credentials outside the KDBX file. The database must not be required to obtain the credentials needed to download itself.
- Use a private bucket and a dedicated least-privilege COS identity.
- Protect the local rclone configuration; it contains storage credentials.
- Keep at least one independent offline backup and periodically test restoration on a clean device.
- Treat historical snapshots as sensitive encrypted database copies. Deleting an entry from the latest database does not erase that entry from older snapshots.
- Do not export the database to CSV or JSON except for a controlled migration. Such exports are plaintext and must be securely handled and removed after use.

## Non-goals

- Real-time or background synchronization.
- Simultaneous multi-writer editing.
- Hosting or implementing a password manager.
- Replacing KeePassXC encryption or rclone's storage protocol.
- Managing enterprise secrets or production credentials for teams.
- Requiring a mobile phone to unlock or synchronize a PC.

## Troubleshooting

### `rclone lsf` returns no output with exit code 0

The request succeeded and the bucket/prefix is empty. An empty listing is not an error.

### Remote is unreachable

Run `vault doctor`, then test the configured rclone remote independently. Do not change the KDBX database while the remote state is unknown.

### `diverged` state

Do not push either version over the other. Make separate copies of both KDBX files, open a working copy in KeePassXC, and use **Database → Merge From Database** if a merge is appropriate. Verify the resulting entries before pushing.

### A push fails after upload

Do not update or manually edit the local baseline. Run `vault status`, download the remote object to a temporary path, and compare hashes. Retry only after identifying which version is authoritative.

## License

The project license is selected by its maintainer. KeePassXC, rclone, and other third-party components retain their own licenses.
