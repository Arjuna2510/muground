# 🍻 MugRound — split the bill, escrow does the chasing

**MugRound** is a group bill-splitting realm on [Gno.land](https://gno.land),
built for the **Gnome Tavern hackathon** (DoraHacks, Dec 2026).

A host opens a *round* for a shared bill — dinner, a trip, team lunch — with a
total amount and how many people split it. Everyone chips in their share
directly to the realm, where it sits in escrow. The instant the round is fully
funded, the realm pays the host automatically. If plans fall through, the host
cancels and every contributor is refunded in full, automatically. No chasing
people, no trust-me spreadsheet, no "I'll pay you back Friday".

## Why it's neat

- **Escrow-native**: contributions are held by the realm itself
  (`banker.BankerTypeRealmSend` can only spend the realm's own balance).
- **Atomic settlement**: the contribution that completes a round pays the host
  in the *same transaction*.
- **Overpay-safe**: contributions are capped at the remaining amount; excess is
  refunded immediately, so a round can never over-collect.
- **Cancel = full refunds** to every contributor, exact amounts.
- **Agent/script friendly**: `RoundInfo(id)` and `Stats()` return one-line
  machine-readable summaries; the gnoweb board renders every round as Markdown.
- **Safe entry points**: coin-moving calls only accept direct user calls
  (`maketx call`), so `unsafe.OriginSend()` always reflects real coins from an
  EOA — an intermediate realm can't fake a payment.

## How it works

| Function | Who | What |
|---|---|---|
| `CreateRound(title, totalUgnot, people)` | host | Open a round, returns its id |
| `Contribute(id)` + `-send <amt>ugnot` | anyone | Chip in; settles + pays host when full |
| `CancelRound(id)` | host | Abort; refund everyone |
| `RoundInfo(id)` / `Stats()` | anyone | One-line summaries |
| `Render(path)` | gnoweb | Board of all rounds, or one round by id |

Equal share is ceil-divided (`total ÷ people`), so shares always cover the
bill; because contributions cap at the remaining amount, the last payer simply
pays what's left.

## Try it (testnet Onyx, chain `onyx-1`)

```bash
# open a round: 0.3 GNOT dinner split 3 ways
gnokey maketx call -pkgpath "gno.land/r/<deployer>/muground" -func CreateRound \
  -args "Team dinner" -args 300000 -args 3 \
  -gas-fee 10000ugnot -gas-wanted 10000000 -chainid onyx-1 \
  -remote https://rpc.onyx.testnets.gno.land:443 <your-key>

# chip in your share
gnokey maketx call -pkgpath "gno.land/r/<deployer>/muground" -func Contribute \
  -args 1 -send 100000ugnot \
  -gas-fee 10000ugnot -gas-wanted 10000000 -chainid onyx-1 \
  -remote https://rpc.onyx.testnets.gno.land:443 <your-key>
```

Get testnet GNOT from the [faucet](https://faucet.gno.land). Testnet GNOT has
no monetary value.

## Develop

Requires the Gno toolchain (v1.8.x, Go ≥ 1.25.9):

```bash
cd muground
gno test .        # unit tests: settle, overpay cap/refund, cancel refunds,
                  # validation, Render
gno lint .
```

## Layout

```
muground/
  muground.gno        the realm (state, escrow logic, Render board)
  muground_test.gno   tests
  gnomod.toml
```

## Roadmap (retention phase)

- Mainnet deployment + named rounds with shareable links
- Deadline/auto-cancel after N blocks, partial-share reminders
- Multi-denom rounds and GRC20 support
- A tiny web UI on top of gnoweb for non-CLI friends
