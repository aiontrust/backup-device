# Security Hub: who's poking at the deck

The deck carries SATI's keys, your files and every link to your devices, and it joins
networks you don't control: hotel Wi-Fi, café Wi-Fi, other people's Reticulum interfaces.
The Security Hub watches all of that and tells you, in plain language, when something looks
wrong: what happened, where it came from, and what you can do about it.

The idea came from TryHackMe's security dashboard (Alerts, Investigate, Respond). Same
three steps here, for one deck instead of a company.

Not built yet; this is the plan.

## What it looks like

A second view in the same app as [Netmap](NETMAP.md). Netmap shows what's connected; the
Security Hub shows what's trying to get in. They share the collector and the names file.

**Three tabs:**

1. **Alerts.** The newest first, each with a level (critical, high, medium, info), a
   one-line title in plain words ("Someone is trying lots of addresses on SATI's HUD"),
   where it came from (an IP and network, a device on the hotspot, a Reticulum or
   Meshtastic identity) and when. Up top: how many alerts need you, and how many things are
   watched and healthy.
2. **Investigate.** One alert opened up: what was seen, the log lines behind it, the device
   on Netmap if it's one, anything else from the same source, and SATI's explanation (below).
3. **Respond.** The few things you can do about it, one tap each, always asking first
   (below).

The status OLED and the NeoPixel on the top panel show when a high or critical alert is
waiting, so you see it with the screen off.

## What it watches

**Outside networks** (the client ALFA on hotel or café Wi-Fi). This is where most trouble
comes from.

- **A firewall that says no:** nothing on the deck answers from an outside network. Every
  attempt to reach the deck from there is dropped and logged. Many attempts from one place
  in a short time is a scan: an alert.
- **A network intrusion detector** (Suricata) on the outside card, for known attack
  patterns.
- **The network itself changing under you:** the router's hardware address changing
  mid-session (someone pretending to be the router), or DNS answers that don't match.

**The deck's own hotspot.**

- **A new device joins** that isn't in the names file: an alert, with a "kick it off"
  button.
- **Someone probing SATI's HUD:** lots of addresses that don't exist, like the TryHackMe
  example (a "dirbuster" run). Read from SATI's web logs and the intrusion detector on the
  hotspot side.
- **SATI's device gate saying no:** a phone without a valid device key trying to use SATI.
  Once is a mistake; many times is an alert.

**Reticulum and Meshtastic.**

- **Unknown identities asking SATI for something:** SATI ignores them (only approved ones
  get answers); the Hub counts them.
- **A newly discovered interface the deck connected to,** and the bootstrap link going up or
  down (info, with what Netmap knows about it).
- **Direct messages to SATI from unapproved Meshtastic nodes.**

**The deck itself.**

- **Logins and `sudo`:** every one, and failed ones as alerts. SSH is off, or tailnet-only
  if ever needed.
- **USB devices** plugged in that aren't known (a stranger's stick, a "keyboard" that
  types by itself): blocked until you allow them (USBGuard).
- **Unexpected programs listening** on a port, or Docker containers that aren't SATI's.
- **System files changed** outside updates (a file-integrity check, run daily).
- **The kill switches:** where each one is, and a critical alert if a device shows up while
  its switch is off.
- **Updates waiting,** and whether disk encryption is on (it always should be).
- **Backups:** how old each copy is, and any that failed ([BACKUP.md](BACKUP.md)).

**The case** (from the ESP32 watchdog, which stays on with the computer off):

- **Lid or top panel opened while the deck is locked:** two small magnet switches. The ESP32
  remembers it even with the computer off and reports at the next boot.
- **The deck moved while locked:** the GNSS position changes by more than about 100 m (less
  than that is normal GNSS drift).
- **Power cut or battery pulled** while locked.

"Locked" is a mode you set when leaving the deck (or it sets itself when the screen locks).
It puts the deck at Stand To (see Readiness, below).

## Investigate: SATI explains

Open an alert and ask SATI about it. SATI reads the alert and the log lines and explains in
plain words what it probably is, how worried to be, and what it would do. This uses whichever
model is active, so it works offline with the local model too.

When you're away from the deck, SATI tells you about high and critical alerts on your phone
over Reticulum (Sideband on the A13) or Meshtastic (the iPhone): "Someone opened the deck's
lid 2 minutes ago, GNSS shows it hasn't moved."

## Respond: a few actions, always asked first

Each action asks you to confirm, is logged, and can be undone from the same screen:

| Action | What it does |
|---|---|
| Block this address | Drops everything from that IP in the firewall |
| Slow them down | Limits how fast that address (or every address on that network) can reach SATI's HUD and the deck's other services, so a scan crawls instead of running |
| Quicksand | Sends that address into the deck's quicksand (below): it never reaches anything real again, and every move it makes is logged |
| Kick off the hotspot | Disconnects that device and refuses it until you allow it again |
| Leave this network | Turns off the client ALFA's outside Wi-Fi (the WI-FI OUT kill switch does it by hand) |
| Drop this interface | Disconnects a discovered Reticulum interface and ignores it |
| Allow this USB device | Lets a blocked USB device in |
| Protocol 237 | Lets that address "break in" to the quicksand's fake login, into a maze with no bottom (below) |
| **Blitz** | Everything at once against one attacker, while your own devices keep working (below) |
| **Lockdown** | Outside Wi-Fi off, hotspot off, bridging off; only LoRa to your approved devices and SATI keep working |

**Protections: standing rules you switch on.** Blocking stops one attacker; a protection
stops the same kind of attack next time. Each shows as on or off in Respond (like "2 of 5
active"), and once you switch one on, it acts by itself within its own limits:

| Protection | What it does |
|---|---|
| Stop probing | An address asking for many pages that don't exist (the dirbuster pattern) is blocked for an hour |
| Rate limit | Caps requests per address to SATI's HUD, the TAK server and Reticulum's tailnet port |
| Guard the login | After a few wrong device keys or passwords, that device or address waits before it can try again |
| Strangers wait | A new device on the hotspot reaches nothing until you allow it from the Hub |
| Quicksand for scanners | An address caught probing goes into the quicksand instead of being blocked |

All five are firewall and web rules on the deck, so they work offline. The Hub suggests one
when an alert shows it would have helped ("Stop probing would have blocked this. Switch it
on?").

Apart from protections you've switched on, nothing happens by itself: the Hub suggests, you
decide. SATI can suggest an action too, but
never takes one without your OK, from the deck or from your phone over Reticulum.

### Quicksand: slow, fake and watched

A block tells an attacker they've been caught, so they move on and try something else.
Quicksand doesn't: it lets them think they're getting somewhere while they sink. Three
things working together:

1. **A tarpit.** The firewall quietly sends the attacker's traffic to a decoy instead of the
   real service. The decoy accepts the connection and then answers very slowly, a few bytes
   every few seconds, so each request takes minutes. Their scanner, built to try thousands of
   addresses quickly, gets through a handful an hour. Holding a connection open like this
   costs the deck almost nothing, and the decoy caps how many it holds at once.
2. **A honeypot.** What the decoy slowly serves looks like the real thing: login pages,
   admin pages, a folder listing. None of it is real. Nothing in it connects to SATI, your
   files or your keys.
3. **Watching.** Every page they ask for, every password they type into a fake login, every
   tool they use is logged on the Security Hub. Investigate shows it as a timeline, and SATI
   can tell you what they were after.

**Tripwires.** The honeypot includes a few fake "keys" and device keys that exist nowhere
else. If one ever shows up at SATI's real device gate, or anywhere on the deck, it can only
have come from the honeypot: a critical alert, and that source goes straight into the
quicksand. Checked on the deck, so it works offline.

**Limits:**

- Only for traffic reaching the deck over IP: outside networks, the hotspot, the tailnet.
  Never over LoRa, where airtime is too precious to waste on an attacker.
- The quicksand is a decoy on your own machine. It never reaches out to the attacker.
- The real services stay behind the firewall: an address in the quicksand can't reach them
  at all, however long it waits.

### Protocol 237: the abyss

Quicksand shows an attacker a fake login page. Protocol 237 is what's behind it: let them
"get in", and every room they reach has another locked door leading deeper. Each level
looks more secret than the last (an admin page, then a server console, then a backups
folder, then a keys vault), and each has its own login to crack. There's no bottom. The
deeper they go, the more of their time, tools and methods the deck records.

**How a login "works":** the fake login refuses the first few tries, then accepts one, so it
feels like they guessed it. Every password they try is logged. Some levels need a key found
on the level above, so they feel like they're solving it.

**The maze is generated, not written.** A small program builds each page the moment it's
asked for, from a seed made for that attacker:

- **The same for them, every time.** Going back to a page shows the same page, with the same
  files and links, so it holds up when they take notes or run their tools twice.
- **Different for everyone.** Each attacker gets their own maze, so two of them comparing
  notes (or one coming back from a new address) find nothing that matches.
- **No way out, by design.** There's no goal anywhere in it. Each page has a few doors:
  most lead deeper, some loop quietly back to a level they've already been through, a few
  are dead ends. The loops make it a maze rather than a tunnel, and the generator never
  creates an exit, so it can't be solved, only walked. The only way "out" is a door the
  deck opens on purpose, and it leads to The Shining (below).
- **Always one more door.** Every level hints at the next ("the real backups are on the
  archive server"), so there's always a reason to keep going.

**What they find inside:** generated file names, folder listings, logs and configs that look
plausible and mean nothing, all served through the tarpit, so every page and "download"
crawls. Scattered through it are the quicksand's tripwire keys: if one ever turns up at the
real deck, it's a critical alert. The fake pages imitate a generic server, never a real
company or service.

**What you see:** the Hub shows each visitor's depth and time inside ("level 14, 2 hours 31
minutes, 312 passwords tried"), a map of the path they took, and every password and command
they used. SATI reads the trail and tells you what they were after.

**Limits, on top of Quicksand's:**

- **Cheap to run.** Pages come from templates and the generator, not from SATI's model, so
  an attacker can never make the deck think hard or drain the battery. Any model-written
  text is made ahead of time, while plugged in, and reused. It caps how many visitors it
  holds at once and how much it logs.
- **Walled off.** The maze runs as its own small service in a locked-down container, with no
  access to your files, SATI or the network outside the deck. Anything an attacker uploads
  is kept as evidence and never opened or run.
- **Never harmful.** Nothing in the maze runs on the attacker's machine: no scripts that
  attack back, no booby-trapped files, no decompression bombs. It only wastes their time.
- Web only for now. If SSH is ever opened, a ready-made fake shell (such as Cowrie) could do
  the same job there.

### The Shining: the last room

Nobody solves the maze, but a patient attacker eventually gives up and leaves, taking what
they know with them. The Shining keeps them instead. After enough depth and time in Protocol
237 (you set how much), the deck opens one door on purpose: the way out. They've made it.

**The calm.** Past the door is the Gold Room: everything they came for, laid out in radiant
light. A console that answers as the most powerful account on the machine. A vault of keys.
Backups, passwords, the lot. And it's fast: the tarpit lets go, pages snap back instantly,
nothing refuses them. After hours in the maze, it feels like real success, and that's the
point. Someone who thinks they've won stops being careful, and shows what they really
wanted:

- what they look for first (keys, files, other machines, a way to stay);
- what they try to take, and where they try to send it;
- the tools they bring in, kept as evidence, never run.

**Then The Shining takes over.** The moment they reach for the prize (download the keys,
copy the backups, set up a way back in, try to send anything out):

1. **Everything slows again,** harder than before. Downloads crawl to a stop partway.
2. **What they took is poison to them, not to anyone else:** every "key" and password in the
   Gold Room is a tripwire. If any ever shows up at the real deck, it's a critical alert and
   that source goes straight back into the quicksand.
3. **Nothing leaves.** The Gold Room has no way to the outside: every attempt to send data out
   is recorded (where to, how much) and goes nowhere.
4. **The light goes out.** The room goes quiet and still. Pages stop answering but the
   connection stays open, so their tools wait. When they finally reconnect, they're back at
   the first fake login, as if none of it happened. The address stays in the quicksand for
   good.
5. **The deck goes to Stand To** by itself, raises a critical alert, and tells your phones.
   The Hub suggests a Blitz; you decide.

**What you get:** the whole visit as one story on the Hub, from the first probe through the
maze to the Gold Room: every password, command, file they wanted and place they tried to
send it. SATI writes it up in plain words: who it looked like, what they were after, how
careful they were, and what to change, if anything, on the real deck. That report is worth
more than a block ever is.

**The photograph.** When the light goes out, the Hub freezes the whole visit into one
record, stamped with the date and time, and files it under **The photograph**: the story,
the evidence (every request, password, command and upload, untouched) and SATI's write-up,
together. Each attacker who reached the Gold Room gets one, and they hang side by side in
the Hub like the photos on the Overlook's wall. Photographs are kept until you delete them,
unlike the ordinary 30-day logs, and they go into the backups.

**The gallery** is styled as a grand old mountain hotel: a long wood-panelled wall in warm,
faded light, each photograph in an old frame, sepia-toned, with a small brass plaque under
it (the date, how deep they got, how long they stayed). A bold geometric carpet runs along
the bottom in deep red and orange. Tap a photograph to open the visit. All original art,
drawn for the Hub: the film's look as the inspiration, never its stills or images.

**The same rules as the maze, all of them:** it lives in the same locked-down container with
no real data in it, never reaches the attacker's machine, never runs what they bring, and
runs from templates, not SATI's model. The Gold Room is a generic server, never a real
company's. The Shining only ever happens inside the decoy; a real break-in on the real deck
is a job for the Blitz and Lockdown.

### Blitz: everything at once

Lockdown retreats. Blitz goes after one attacker with more moves than they can answer, in a
split second, while everything else keeps working. One tap (asked first, like every action):

1. **Block and slow:** that address goes into the quicksand, with Protocol 237 behind its
   login; the rest of that network is slowed down.
2. **Every protection on:** all five, if they weren't already.
3. **Evidence saved:** a snapshot of the logs, the connections and Netmap at that moment, on
   the encrypted disk, so nothing is lost if it gets busy.
4. **Your phones told:** over Reticulum or Meshtastic, wherever you are.
5. **SATI watches the rest of the field:** a loud attack can be a decoy to draw your eye from
   a quiet one, so SATI keeps watching every other alert while the Blitz is on and tells you
   about anything new.

Your own devices keep working throughout: SATI, the A13, the A16s, the radios. A Blitz puts
the deck at **Attention** (below) and it stays there until you step it back down. The Hub
reminds you every few hours while it's at Attention.

**The one hard line:** a Blitz never attacks back. No scanning the attacker, no sending
anything to their machine. The address is often someone else's hacked computer, on hotel
Wi-Fi it could be another guest, and attacking back is illegal in most places. Everything
stays on the deck's side of the line.

## Readiness: At ease to Attention

Instead of on or off, the deck has four levels of readiness, borrowed from drill and field
exercises. The level shows at the top of the Hub, on the status OLED, and on the NeoPixel
at Stand To and Attention, so you can see it with the screen off.

| Level | When | What's on |
|---|---|---|
| **At ease** | Normal: the hotspot, your own devices, nothing odd going on | The firewall and the protections you've chosen for At ease; alerts on the Hub, high and critical ones to your phone |
| **Parade rest** | On an outside network (hotel, café), or cooling off after Attention | Adds Strangers wait, Rate limit and Stop probing; the deck stays still and watchful |
| **Stand To** | The early warning. Like Stand To at dawn and dusk in the field, when an attack is most likely: the first half hour on a new network, arriving somewhere new, the deck locked while you're away, or a few small alerts adding up | Every protection on, Quicksand for scanners included, with Protocol 237 behind it; medium alerts reach your phone too; SATI reviews every new alert as it comes in |
| **Attention** | An attack is on: you've called a Blitz | Everything in the Blitz; SATI watches the rest of the field |

**Going up:**

- **To Stand To,** by itself, only on the triggers you've switched on (a new network, the
  deck locked, small alerts adding up). Stand To only watches harder and switches on
  protections; it never takes a one-off action against anyone.
- **To Attention,** only by you, with a Blitz. The Hub can suggest it ("This looks like an
  attack. Blitz?"), and so can SATI, but neither calls it.

**Coming down, one step at a time,** so the deck doesn't drop its guard all at once:

- **Attention → Parade rest** when you say so: the Blitz ends (the attacker stays in the
  quicksand or blocked, your choice), the extra protections go back to Parade rest's, and the
  saved evidence is kept.
- **Stand To → Parade rest** by itself after a quiet half hour (you choose how long), or when
  you come back and unlock the deck.
- **Parade rest → At ease** when you leave the outside network, or when you say so.

**Locked** is Stand To: locking the deck when you walk away puts it at Stand To, with the case
switches and the GNSS watching too. Unlocking brings it back down.

You set which protections each level has once, in the Hub; after that, changing level is one
tap.

## How it's built

All on the deck, in this repo (`software/security-hub/`), since it's about this machine:

- **The firewall** (nftables): set up by the deck's setup script in phase 1, before the deck
  ever joins an outside network. Default deny from outside; the hotspot and the tailnet
  reach only what they need (SATI's HUD, Reticulum, the TAK server).
- **Watchers:** Suricata (network), USBGuard (USB), a file-integrity check, and the system
  log (logins, `sudo`, the firewall's drops). All standard Debian/Ubuntu packages, all
  offline.
- **The Hub service:** reads the watchers, the Netmap collector, SATI's logs and the ESP32,
  turns them into alerts with plain titles, and keeps them for 30 days on the encrypted
  disk.
- **Responses** go through a small helper that can do only the actions in the table above,
  nothing else, so the app itself doesn't run as root.
- **Protocol 237 and The Shining:** the maze generator and the Gold Room, part of the same
  decoy service, in its own locked-down container.
- **The quicksand:** a small decoy service in this repo for the tarpit and honeypot pages
  (and a ready-made SSH tarpit, such as `endlessh`, if SSH is ever exposed), behind firewall
  rules that send only the chosen addresses to it.
- **The app** is a view in Netmap's window, on `127.0.0.1` only, like Netmap.

**From SATI (in its own repo, later):** writing its device-gate refusals, unknown
Reticulum and Meshtastic requests and web errors where the Hub can read them; explaining an
alert; sending high and critical alerts to your phone. See [INTEGRATION.md](INTEGRATION.md).

## Privacy

- Alerts never leave the deck except to your own approved devices.
- Logs are kept on the encrypted disk, 30 days, then deleted. The photographs from The
  Shining are the exception: kept until you delete them.
- No cloud security service: everything works offline.

## Order of work

1. **Phase 1:** the firewall, USBGuard and disk encryption, before the deck joins any
   outside network.
2. **Phase 2:** the case switches and the "moved while locked" check on the ESP32.
3. **Phase 5, with Netmap:** the Hub service and its view, then Suricata, then the
   quicksand and the Blitz, then SATI's part.
