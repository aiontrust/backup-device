# Backups: when the deck is the only computer

There's no home computer to fall back on. If the deck is lost, stolen, dropped in a river or
its drive dies, everything on it goes too unless a copy lives somewhere else: SATI's memory
and library, your files, and the identities your devices know the deck by.

Not built yet; this is the plan.

## Three copies, in three places

1. **The deck itself,** with snapshots: the disk is Btrfs (inside the LUKS encryption), and
   a snapshot every hour keeps the last day or so of changes. That's for "I deleted the
   wrong file", not for losing the deck.
2. **The travel drive:** a small USB-C SSD that travels with you but **never in the same bag
   as the deck**. The deck backs up to it every time it's plugged in. If the deck is
   stolen, the drive isn't.
3. **The Apache NAS,** whenever the deck can reach it (on the same network or over
   Tailscale): a nightly copy. That's the copy that survives losing both the deck and the bag.

Optional, when there's internet: a fourth copy to a cloud storage bucket, encrypted before it
leaves the deck. Not needed for anything to work offline.

**Every copy is encrypted** (`restic`, which also skips data it already has, so later
backups are quick). A lost travel drive gives away nothing.

## What gets backed up

| What | Why it matters |
|---|---|
| SATI's SQLite database, memory and library | SATI's whole history with you. Copied with SQLite's own backup command, never mid-write |
| SATI's `.env` (keys) | So a new deck works straight away. Safe because the backup is encrypted |
| Reticulum identities: the deck's, SATI's, the deck's network identity | **Lose these and every device has to learn new addresses.** Small, and the most important thing here |
| Approved lists and the names file | Who SATI answers, and who "A13" and "camp" are |
| The Meshtastic radio's settings and keys | Exported with `meshtastic --export-config` (check that the keys are included) |
| Configs: Reticulum, the hotspot, the firewall, the Security Hub's levels and protections, Tailscale's settings | So the rebuilt deck behaves the same |
| Your files (home folder) | Everything you work on |
| Security Hub evidence | Saved snapshots from attacks, and The Shining's photographs |

**Not backed up:** models, Kiwix `.zim` files and map tiles. They're big and can be
downloaded again. But a rebuild might happen somewhere with no internet, so the travel drive
also carries **a rebuild kit** if there's room: the setup script, the current model and the
most-used `.zim` file. Enough to bring SATI back up offline.

## Two things that must live outside the deck

Without these, the backups can't be opened:

- **The backup password** (restic's).
- **The disk's recovery key** (LUKS).

Keep both on paper, away from the deck (in your wallet, or with someone you trust), and in
the password manager on your iPhone. Never only on the deck.

## When it runs

- **Travel drive plugged in:** a backup starts by itself; the status OLED shows it running
  and done.
- **NAS reachable:** nightly, by itself.
- **Snapshots:** hourly, kept for a day; daily, kept for a week.
- The deck stays usable while a backup runs.

The [Security Hub](SECURITY-HUB.md) shows how old each copy is and raises an alert when one
gets stale: the travel drive older than 3 days, the NAS older than 2 weeks (both
adjustable). A backup that failed is an alert straight away.

## Checking they work

A backup that's never been restored is a guess.

- **Monthly:** restore a few random files from each copy and compare them.
- **Before a long trip:** a full restore onto a spare SSD and boot from it. That's the real
  test: a working deck from nothing but the backup and the two things above.

## Rebuilding after losing the deck

1. New board and drive (or the spare SSD from the last full test).
2. Install Linux with the setup script, from the rebuild kit if offline.
3. Restore the latest backup from the travel drive or the NAS.
4. SATI, the radios' identities, the hotspot and Tailscale come back as they were; your
   devices find the deck at the same addresses.
5. Rotate the keys anyway (see Security in DESIGN): the old deck is out there somewhere.

## How it's built

- **`restic`** for the backups, scripts in this repo (`software/backup/`), run by systemd:
  when the travel drive appears, nightly for the NAS, and on demand from the Hub.
- **Btrfs snapshots** on the deck, with an automatic snapshot tool (e.g. `snapper`).
- **On the NAS:** somewhere for restic to write, such as a restic REST server container.
  That's a change for the apache-nas repo, made there, not from here.

## Order of work

1. **Phase 1:** Btrfs, snapshots, the travel drive and the restore test, before SATI holds
   anything that matters.
2. **With the NAS:** the nightly copy once apache-nas has a place for it.
3. **With the Security Hub:** backup ages and failures as alerts.
