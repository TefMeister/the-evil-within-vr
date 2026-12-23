# the-evil-within-vr — `mod/`

> ### ⏸️ Paused (2026-10-27)
>
> **A VR mod for The Evil Within is being worked on** by someone else.
>
> Work on this project is paused. Everything here stays as it was for anyone who wants to read it.

A work-in-progress VR mod for **The Evil Within** (2014, Tango Gameworks /
Bethesda), a game built on a heavily modified id Tech 5 engine with no existing
VR modding framework.

> ## ⚠️ This is NOT playable in VR yet
>
> **Do not install this expecting to play The Evil Within in a headset — it will
> not do that right now.** There is currently no VR output, no stereo rendering,
> no head tracking, and nothing shows up in a headset. This repository is an
> in-progress reverse-engineering effort, published in the open so the work is
> visible and backed up — not a released VR mod.
>
> **This notice will be changed only when the mod genuinely renders the game in a
> VR headset.** Until you see that update here, treat this as developer
> work-in-progress, not something to play.

**Status when paused: not playable in VR yet.** A first VR build, 0.1.0 (2026-10-11), is on
the [Releases page](https://github.com/TefMeister/the-evil-within-vr/releases) as a milestone, not for playing: it reaches
the headset, but the 3D picture and head tracking still need fixing. The groundwork below is the *stereo 6DOF core* — rendering the
game from two eye viewpoints per frame and presenting it side-by-side on a flat
monitor, as the foundation for full VR support (head tracking and headset output
come after that): a proxy DLL that loads into the game, Direct3D 11 hooks, and
locating the camera matrices.

This folder holds **only files we create** for the mod. No game files are
included, and none ever will be — the mod requires you to own a legitimate copy
of the game and redistributes no original assets.

For development history and reverse-engineering findings, see
[`dev-archive/`](../dev-archive/).
For readable field notes, see
[`modding-notes/`](../modding-notes/).

## The folders for The Evil Within VR

Everything for this game lives in one repository, one folder per job — so you
always know where to look. You are in **`mod/`**.

| Folder | What lives here |
| --- | --- |
| **`mod/`** ← you are here | The mod itself — a `winmm.dll` proxy driving stereo via D3D11 hooks (pre-release; source). |
| [`dev-archive/`](../dev-archive/) | Full development history — snapshots, probes, dead ends, raw recon. |
| [`modding-notes/`](../modding-notes/) | Readable field notes / progress ledger. |
| [staging/the-evil-within-vr](https://github.com/TefMeister/staging/tree/main/the-evil-within-vr) 🔒 | **Private** — unverified WIP builds, cross-machine handoff. |
| [`engine-research/`](../engine-research/) | Distilled engine reference (dossier) + reusable VR RE playbook. |
| [`external-research/`](../external-research/) | Ongoing public-research leads, gathered separately from hands-on modding work. |

## Layout

- `proxy-winmm/` — the mod itself: a `winmm.dll` proxy that loads into the game
  and drives stereo rendering via MinHook-based Direct3D 11 hooks. See
  `proxy-winmm/USAGE.md` for install and usage once a build exists.

## Credits

See [CREDITS.md](CREDITS.md) — every source, tool, and prior work this project
builds on, credited by name, plus a standing notice on getting credited and on
respecting creators' wishes.

## Contributing & policy

See [CONTRIBUTING.md](CONTRIBUTING.md) — how we credit and link sources, our
**study-everything-public but write-our-own-code** rule (we copy no one else's
source code or files, any license or price), the terms for reusing our work
(free, with credit), and how to request a correction or removal.
