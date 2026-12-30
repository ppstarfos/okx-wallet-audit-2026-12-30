# OKX Submission Draft — go-wallet-sdk BIP322 verification bypass

> Draft prepared 2026-12-30 for submission via OKX's official channel
> (HackerOne OKG). Not yet submitted. The audit notes and PoC were
> published in a public GitHub repository on 2026-12-30 at the
> reporter's decision; this is disclosed here for transparency.

## Title

go-wallet-sdk: BIP322 message verification accepts forged signatures —
P2PKH branch returns success unconditionally, SegWit/Taproot branches
never bind the public key to the address

## Severity

High (Critical in deployments that release assets based on this check).
Authentication / ownership-proof bypass for any integrator using
`VerifyMessage(..., signType="bip322", ...)` or
`VerifySimpleForBip0322` for sign-in, ownership proof, or withdrawal
confirmation.

## Affected asset

- Repository: `okx/go-wallet-sdk`
- Commit tested: `89c5153f4669b0d81658b37bae902b62d495d574`
- File: `coins/bitcoin/message.go`, `VerifySimpleForBip0322`
  (lines 878–986), exposed via `VerifyMessage` (line 631)

## Summary

Three related defects in the same function:

1. **P2PKH (legacy `1...`) branch returns `nil` unconditionally**
   (lines 957–959, marked `// todo`). Before reaching it, the code only
   checks that the address decodes, the supplied public key is valid
   hex, and the signature is valid base64. The signature is never
   verified and the key is never bound to the address. Any base64
   garbage (e.g. `AAAA`) plus any valid public key "verifies" for any
   legacy address — even if the integrator passes a trusted public key.
2. **SegWit/P2SH branch never binds the public key to the address**
   (lines 960–985). The sighash scriptCode is derived from the
   caller-supplied public key and the witness key is only compared
   against that same supplied key. The existing `CheckAddr` helper
   (line 757, used by the legacy `VerifyMessage` path) is never called.
   An attacker signs with their own key for a victim address (sighash
   obtainable from the SDK's own public `MPCUnsignedBip0322`) and
   verification passes.
3. **Taproot branch has the same missing binding** (lines 936–956):
   the tweaked key is derived from the supplied public key without
   checking it against the address's output key.

The same missing-binding pattern also exists in
`coins/cardano/message.go` (`VerifyMessage` never checks the public
key's credential hash against the address) and `coins/ton/connect.go`
(`VerifySignProof` never checks that the key derives the claimed
address; no timestamp/domain parameters either). These are included as
supporting evidence of one sign-message design flaw.

Additionally, malformed signatures make the SegWit/Taproot branches
panic (`index out of range [0] with length 0`, witness access) instead
of returning an error — a panic-based DoS for integrators.

## Proof of concept (executed 2026-12-30)

Environment: Go 1.23.12, sandboxed run, repository test vectors only,
no real funds or keys. PoC test file: `poc/poc_bip322_test.go` in the
accompanying repository; place it in `coins/bitcoin/` and run
`go test -run TestPoCBip322Verification -v -count=1 .`

Output:

```text
CASE1 p2pkh garbage-sig err=<nil>
CASE1b p2pkh garbage-sig attacker-pub err=<nil>
CASE2 segwit garbage-sig PANIC runtime error: index out of range [0] with length 0
CASE3 taproot garbage-sig PANIC runtime error: index out of range [0] with length 0
CASE4 segwit attacker-key victim-addr err=<nil>
CASE5 taproot attacker-key victim-addr err=<nil>
--- PASS: TestPoCBip322Verification (0.01s)
```

- CASE1/1b: garbage signature `AAAA` verifies for a legacy address,
  with either the address's test public key or an unrelated attacker key.
- CASE2/3 (controls): garbage signatures do not verify for
  SegWit/Taproot, but panic instead of returning an error.
- CASE4/5: attacker-key signatures verify against victim
  SegWit/Taproot addresses.

Minimal reproducer for the P2PKH branch:

```go
err := bitcoin.VerifyMessage(
    "AAAA", "", "Hello World",
    "024f1bd355a61ec33cabdb7251f050fcbd922bbd0fae48743fe925b0b324493c77", // repo test pubkey
    "1LrCJN5FVSNinDvqYtRHeEVnf6Dt5e8HUz",                                  // repo test legacy address
    "bip322", &chaincfg.MainNetParams)
// err == nil  (forgery accepted)
```

## Impact

Any service that treats a successful return from these functions as
proof of address ownership can be impersonated: legacy addresses with
no key at all, SegWit/Taproot/Cardano/TON addresses with the
attacker's own key. Depending on the integrator, this means account
takeover of sign-in-with-wallet flows or unauthorized withdrawal
confirmation.

## Suggested fix

- Remove the unconditional P2PKH success branch; verify per BIP322 or
  return an explicit unsupported error.
- Bind public key to address before verifying, for every address type
  (Bitcoin: reuse `CheckAddr`; Cardano: credential hash; TON: derived
  address), and add timestamp/domain checks to the TON proof API.
- Validate witness length before indexing; return errors, never panic,
  on malformed input.
- Add regression tests: garbage signature and attacker-key
  impersonation for each address type must be rejected.

## Separate candidate (not part of this report)

A second, still-unverified candidate from the same audit — exported
debug activities in the Android production package (6.190.0 sample) —
needs on-device verification and should be filed separately if
confirmed. Details: `findings/02-android-exported-debug-activities.md`.
