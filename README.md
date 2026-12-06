# btrseal

Encrypted vaults for single directories on btrfs. Each vault has its own key,
opens with a passphrase, and closes automatically when the machine suspends
or you log out. A closed vault cannot be read by anyone, root included.

*[Italiano](README.it.md)*

> **Status: in development.** This document describes version 1 as designed.

## Why

Full-disk encryption (LUKS) protects a machine that is switched off. Once the
disk is unlocked, every file is readable by whoever reaches the running
system: root, malware running as you, or someone who picks up a suspended
laptop.

btrseal adds a second layer for the directories that matter most. A vault is
a directory whose files are stored encrypted with a key of its own. You open
it when you need it; it closes when you are done, when the machine suspends,
or when you log out. While it is closed, its contents are only ciphertext,
and the key is nowhere on the machine.

btrseal complements LUKS; it does not replace it.

## How it works

- A vault is a **btrfs subvolume**. It holds your files encrypted, under
  their real names, and a header file, `.btrseal`, with the vault's key
  wrapped by your passphrase.
- `btrseal open` asks for the passphrase and starts a small daemon that shows
  the decrypted files **at the same path**, through FUSE. Programs use them
  like any other files.
- `btrseal close` cuts access at once, wipes the keys from memory and leaves
  the ciphertext behind.
- No kernel code. The only privileged component is the system's standard
  `fusermount3`.

## Principles

- **No home-made cryptography.** Only primitives from libsodium. The default
  suite is XChaCha20-Poly1305 for data, Argon2id for the passphrase,
  HKDF-SHA256 for subkeys and HMAC-SHA256 for authentication.
- **Everything is authenticated.** There is no unauthenticated mode, not even
  as a fallback. Tampered data gives an error, never wrong data.
- **Fail closed.** An unknown format, an unknown cipher suite or a vault
  changed while closed is refused, not guessed.
- **Replaceable cryptography.** All cryptography goes through
  interchangeable *suites*. If an algorithm is ever broken, a new suite
  replaces it without touching the rest of the program (see
  [Changing the encryption](#changing-the-encryption)).
- **Keys stay in memory only.** The daemon keeps its keys in locked memory,
  cannot be traced or dumped, and never writes plaintext to disk.
- **Least privilege.** btrseal runs as your user.
- **btrfs only, on purpose.** btrseal uses btrfs features to protect your
  vaults better: every vault is a subvolume, read-only while closed, and
  btrfs's own bookkeeping reveals any change made to it in the meantime.

## What it protects, and what it does not

**Protected**
- **The contents of a closed vault**, against anyone, root included: the key
  is not on the machine until you type the passphrase.
- **Tampering with file contents.** Every 64 KiB block of every file is
  authenticated and tied to its file and position. Changed, swapped or
  truncated blocks give an I/O error (`EIO`) when read.
- **Any change made while the vault was closed**: modified, added, deleted,
  renamed or older copies of files, or the whole vault replaced. btrfs
  records every change to a subvolume; btrseal notes its state when it closes
  the vault and compares it when you open the vault again. On a mismatch it
  refuses to open and tells you.
- **An open vault against other users.** Only your user account can access
  the decrypted files.

**Not protected**
- **Names, directory structure, approximate sizes and dates** stay visible,
  by design. Do not put secrets in file names.
- **A compromised account or system.** Someone who controls your account, or
  root, while the vault is closed can wait for you to type the passphrase
  next time (with a keylogger or a modified program). btrseal protects data
  at rest, not a machine that is already compromised.
- **An open vault against root, or against your own processes.** While a
  vault is open, root can read the daemon's memory, and any program running
  as you can read the files.
- **Root writing straight to the disk** can forge btrfs's bookkeeping and get
  past the change check. File contents stay protected by encryption.
- **Copies made by applications outside the vault**: file manager
  thumbnails, recent-file lists, editor backups in other directories, the
  clipboard, swap. See [Recommended settings](#recommended-system-settings).
- **Which file changed.** The change check says that the vault changed while
  closed, not what changed.
- **Old ciphertext after a change of encryption.** Switching to a new suite
  protects data from then on; copies already taken (backups, snapshots, an
  attacker's copy, old blocks left on the disk) stay as they were.
- **Data that was in the directory before it became a vault.** On btrfs and
  SSDs, old data cannot be securely erased. That is why a vault can only be
  created on an empty directory.

**Good to know**
- A crash while a block is being rewritten can make that block unreadable,
  never wrong. Programs that save by writing a new file and renaming it are
  not affected.
- A vault is a separate subvolume, so **snapshots of the parent subvolume do
  not include it**. Back your vaults up on their own.
- Vaults cannot be nested in version 1.

## Requirements

- Linux with a **btrfs** filesystem.
- FUSE 3 (`fusermount3`) and libsodium.
- For automatic closing: a logind implementation (elogind or systemd-logind).

## Usage

### Create a vault

```bash
btrseal init ~/Private
```

The directory must be on btrfs, empty or not yet existing, and not inside
another vault. You are asked for the passphrase twice. btrseal creates the
subvolume and leaves the vault **closed**.

To bring existing files into a vault, open it and copy them in. Then remember
that the originals cannot be securely erased on btrfs or on an SSD.

### Open a vault

```bash
btrseal open ~/Private
```

You are asked for the passphrase on the terminal. The decrypted files appear
at `~/Private`. Only your user can access them.

Before opening, btrseal checks that nothing changed while the vault was
closed:

- **Changed or replaced vault:** btrseal refuses to open, with exit code 3.
  If you know why (for example you changed it yourself), open it anyway with
  `btrseal open --accept-changes ~/Private`. You are asked to confirm, and the
  current state becomes the new reference.
- **The vault was not closed cleanly** (for example after a crash): changes
  made after it was last opened cannot be verified. btrseal says so and asks
  for confirmation.
- **No record of the last closing** (for example the vault comes from
  another installation): btrseal says so and asks for confirmation.

### Use it

Work with the files as usual. A few things differ from an ordinary directory:

- Moving a file out of the vault is a copy followed by a deletion: `mv` and
  file managers do this on their own.
- The name `.btrseal` at the top of the vault is reserved.
- While the vault is closed its directory is read-only: nothing can be
  written into it by mistake.

### Close a vault

```bash
btrseal close ~/Private          # asks for confirmation if files are open
btrseal close --force ~/Private  # no question
btrseal close --all              # every open vault
```

Closing takes effect immediately. If files are open, btrseal lists them and
asks for confirmation; the programs that hold them get errors from then on
(`EKEYREVOKED`, or `SIGBUS` for files mapped in memory). Save your work
before closing.

Vaults also close **on their own, without asking**:
- when the machine suspends;
- when you log out;
- when the vault is unmounted from outside, for example with your file
  manager's "eject" button.

### See your vaults

```bash
btrseal status
btrseal status --json
```

Shows every vault you have created or opened on this machine: path, open or
closed, open files, and the result of the last change check. The JSON output is stable and
versioned, for scripts and graphical front-ends.

### Change the passphrase

```bash
btrseal passwd ~/Private
```

The vault must be closed. You are asked for the old passphrase and for the
new one twice. The change is instant: only the header is rewritten, and the
default Argon2id parameters of the current version are applied.

The vault's master key does not change. If someone copied the old header
**and** knows the old passphrase, changing the passphrase is not enough: you
need a full re-encryption (next section).

### Changing the encryption

All cryptography goes through cipher *suites*. Every vault, every file
and the state record carry the identifier of their suite, and a suite
btrseal does not know is refused.

- If an algorithm of the suite is ever compromised, a new version of btrseal
  adds a new suite.
- `btrseal migrate ~/Private --suite N` (**planned for version 2**)
  re-encrypts the whole vault with new keys and the new suite. It builds the
  new vault next to the old one and swaps the two atomically: a crash at any
  point leaves either the old vault or the new one, never a mix. It needs
  free space for a second copy while it runs.

### Exit codes

Stable, for scripts and graphical front-ends:

| Code | Meaning                                                                    |
| ---- | -------------------------------------------------------------------------- |
| 0    | done                                                                       |
| 1    | usage error (options, arguments)                                           |
| 2    | wrong passphrase                                                           |
| 3    | the vault was changed or replaced while closed                             |
| 4    | vault refused: not btrfs, not a subvolume, invalid header or unknown suite, nested vault |
| 5    | confirmation declined (open files, detected changes, unclean closing)      |
| 6    | system error                                                               |

## Recommended system settings

btrseal never writes plaintext to disk itself, but other parts of the system
can:

- **Swap:** use swap encrypted with a random key at every boot, or zram.
  Otherwise memory pages holding open files can end up on disk.
- **Freed memory:** boot with `init_on_free=1`, so that memory released after
  closing a vault is cleared.
- **Thumbnails:** disable thumbnails for your vault directories in your file
  manager, or they will be stored in `~/.cache/thumbnails`.

## Roadmap

- `btrseal migrate`, to re-encrypt a vault with a new suite.
- A separate graphical interface for managing vaults.
- File manager integration: open and close from the context menu, status
  emblems.
- Nested vaults: a vault with its own key inside another vault.

## On-disk format

Every format btrseal writes is described byte by byte in `FORMAT.md`, with
test vectors.

## Acknowledgements

btrseal was inspired by [vaultfs](https://git.keinpfusch.net/loweel/vaultfs),
which implements per-directory vaults as a kernel module over a dedicated XFS
volume. btrseal brings a similar model to ordinary btrfs directories, in
userspace. The two projects share no code and no format.

## License

To be decided.
