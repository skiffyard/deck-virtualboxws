<!-- SPDX-License-Identifier: LGPL-3.0-only -->
<!-- SPDX-FileCopyrightText: Copyright (C) 2026 mplx <mplx@jennifer-lang.dev> -->

# @skiffyard/virtualboxws

Oracle™ VirtualBox™ 7 from a Jennifer program over VirtualBox's SOAP web
service, `vboxwebsrv`: for a VirtualBox host the program reaches over the
network and cannot run programs on. Where the program can run `VBoxManage`
(locally or over `ssh`), the [`@deckyard/virtualbox`](https://github.com/deckyard/deck-virtualbox)
deck does more; the two decks name their functions and fields alike, so
code moves between them with few changes.

This deck is part of [Skiffyard](https://github.com/skiffyard), small community decks for [Jennifer](https://jennifer-lang.dev/).

- **Machines**: the registered and the running machines, one machine's
  details, its state.
- **Power**: start (headless, with a window, separate), power off, ACPI
  shutdown, pause, resume, reset, save state.
- **Snapshots, clones, appliances**: take, list, restore, delete; full and
  linked clones; OVA / OVF import (renaming the machine) and export.
- **The guest**: guest properties and the IP address it reports.

`virtualboxws.call` reaches every other method of the web service.

## Conventions

Snippets assume this import, and add the `use` lines they need:

```jennifer
import "@skiffyard/virtualboxws/" as virtualboxws;
```

The trailing slash resolves to the entry module. Every call takes the
`Session` that `logon` returns:

```jennifer
use io;
use os;

def s as virtualboxws.Session init virtualboxws.logon(
    virtualboxws.endpoint("https://vmhost:18083/"), "admin", os.getEnv("VBOX_PASSWORD"));
io.printf("VirtualBox %s\n", $s.version);
virtualboxws.logoff($s);
```

A machine is named by its name or its UUID. Paths (appliances) are paths on
the VirtualBox host. The deck needs the `net` capability.

## Guides

| Page | What it covers |
|---|---|
| [Connecting](connecting.md) | the web service, endpoint and TLS, sessions, deadlines |
| [Machines](machines.md) | looking around, power, snapshots and clones, appliances, the guest |
| [Errors](errors.md) | `VirtualboxwsError`, the size cap and an unreachable service |

## Trademarks

Oracle™ and VirtualBox™ are trademarks of Oracle Corporation and/or its
affiliates. VBoxManage™ and other product and company names may be
trademarks of their respective owners. They are used only to identify the
products this deck works with. This deck is an independent project, not
affiliated with, sponsored or endorsed by Oracle Corporation.
