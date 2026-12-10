# 🗳️ BallotBox — on-chain polls on Gno.land

> **Polls the tavern can trust, because nobody can vote twice.**

**🔴 Live now on the Onyx testnet:**
https://onyx.testnets.gno.land/r/g1cyauqdt983xpgjeg3hjxrc957dpwc9y4e80zl7/ballotbox
· Code: https://github.com/12Linli/ballotbox
· Built for the [Gnome Tavern Hackathon](https://dorahacks.io/hackathon/gnome-tavern)


BallotBox is a small, complete **realm** (smart contract) for the
Gnome Tavern Hackathon on DoraHacks. It is a public poll board that
lives entirely on-chain:

- **Anyone** can open a poll.
- The **creator** adds 2–6 options (only before the first vote).
- **Every address votes exactly once** per poll — enforced by the realm.
- The creator can **close** a poll, freezing the result forever.
- Results render as a public web page via the realm's `Render`
  function (gnoweb): **no frontend, no server, no wallet needed to read**.

It is deliberately coin-free: no deposits, no transfers, nothing to
rug. The whole project is one Gno package with zero external
dependencies, plus a full unit-test suite.

## Layout

| File | What it is |
| --- | --- |
| `ballotbox.gno` | The realm: poll state, rules, and `Render` board |
| `ballotbox_test.gno` | 7 unit tests covering the full flow and every rule |
| `gnomod.toml` | Module `gno.land/r/oyolo/ballotbox` (Gno 0.9) |
| `DEMO.md` | Script for the demo video |

## Quick start (local)

You need the Gno toolchain (tested with **v1.8.1**):

```sh
# Precompiled binaries: https://github.com/gnolang/gno/releases
export PATH="$HOME/.gno/bin:$PATH"
# The release binary needs the source tree for its standard library:
export GNOROOT=/path/to/gno-1.8.1   # unpacked source of the same release

gno lint .
gno test -v .
```

Expected: `ok` with all 7 tests passing.

## Using the realm

```sh
# Create a poll (returns its id)
gnokey maketx call <you> \
  --pkgpath gno.land/r/<namespace>/ballotbox \
  --func CreatePoll --args "Best night to visit the tavern?" \
  --gas-fee 1000000ugnot --gas-wanted 2000000 \
  --remote https://rpc.onyx.testnets.gno.land --broadcast

# Add options (creator only, before the first vote)
gnokey maketx call <you> --pkgpath ... --func AddOption --args 0 --args "Friday" ...
gnokey maketx call <you> --pkgpath ... --func AddOption --args 0 --args "Saturday" ...

# Vote (once per address)
gnokey maketx call <you> --pkgpath ... --func Vote --args 0 --args 1 ...

# Close the poll (creator only)
gnokey maketx call <you> --pkgpath ... --func ClosePoll --args 0 ...
```

Then open the realm in a browser — gnoweb renders the board and each
poll's live results with vote bars, straight from chain state.

## Deploy (testnet)

```sh
gnokey maketx addpkg <you> \
  --pkgpath gno.land/r/<namespace>/ballotbox \
  --pkgdir . \
  --gas-fee 60000000ugnot --gas-wanted 40000000 \
  --broadcast --remote https://rpc.onyx.testnets.gno.land
```

Notes learned from the testnet: fees must be denominated in `ugnot`,
and a realm of this size needs roughly 20M+ gas, so ask for 40M.

## Live deployment (Onyx testnet, chain onyx-1)

- Realm: `gno.land/r/g1cyauqdt983xpgjeg3hjxrc957dpwc9y4e80zl7/ballotbox`
- Browse it: https://onyx.testnets.gno.land/r/g1cyauqdt983xpgjeg3hjxrc957dpwc9y4e80zl7/ballotbox
- Deploy tx: `hjtUyh3raF2TgLb9oxwAEDlUK+tTEBrZee55YTQV1po=` (block 1750502)
- A demo poll ("Best night to visit the tavern?") is open with its first vote cast.


## Why BallotBox

- **Finished, not a mockup** — deployed, activated, and seeded with a live
  poll on Onyx; anyone can open the link and read real chain state.
- **Rules in code** — one-address-one-vote, creator-only management, and
  frozen results are enforced by the realm itself, not by a server admin.
- **Zero infrastructure** — no backend, no database, no hosted frontend.
  `Render` draws the board and live result bars straight from chain state.
- **Fully tested** — 7 unit tests cover the full flow and every rule
  (double votes panic; non-creators cannot add options or close).

## Roadmap

- Optional poll deadlines (auto-close at a block height)
- Multiple polls per board view with pagination in `Render`
- A `ballotbox/v2` with per-poll voter receipts

## Status

- [x] Realm written, `gno lint` clean
- [x] All 7 unit tests green (Gno v1.8.1)
- [x] Testnet deployment — live on Onyx (2026-12-10)
- [x] Demo poll seeded on-chain (poll #0, 3 options, first vote cast)
- [ ] Demo video (script in `DEMO.md`)

Built for the [Gnome Tavern Hackathon](https://dorahacks.io/hackathon/gnome-tavern)
($40,000 prize pool in GNOT, submissions close 2026-12-18 01:00 UTC).
Entrant: OYOLO (DoraHacks @oyolo).
