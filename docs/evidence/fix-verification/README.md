# Fix verification on the released SDKs

Checked on 2 December 2026. Eight of the ten findings in
[`docs/findings/README.md`](../../findings/README.md) were confirmed by the
SDK maintainer, fixed and shipped in a release. Each one was then re-run on
the fixed release with the same input and the same check that showed the
defect. The fix counts as verified only if the SDK now returns the network's
hash, re-encodes the original bytes, or parses what it refused before.

## Maintainer

Every confirmation, fix and closure for FND-002 and FND-004 to FND-010 comes
from christian-rogobete. He is a public member of the Soneso organization
(`GET /orgs/Soneso/members/christian-rogobete` returns 204), and GitHub marks
each of his comments on the issues with the `MEMBER` association. He is also
the top contributor to the four Soneso SDKs involved.

## Status by finding

| Finding | Issue | Confirmed | Fix | Release | Verified on the release |
|---|---|---|---|---|---|
| FND-002 | [stellar-php-sdk#252](https://github.com/Soneso/stellar-php-sdk/issues/252) | [20 Nov](https://github.com/Soneso/stellar-php-sdk/issues/252#issuecomment-7041055039) | [#254](https://github.com/Soneso/stellar-php-sdk/pull/254) | [1.19.0](https://github.com/Soneso/stellar-php-sdk/releases/tag/1.19.0), 26 Nov | network hash, identical bytes |
| FND-004 | [stellar_flutter_sdk#305](https://github.com/Soneso/stellar_flutter_sdk/issues/305) | [20 Nov](https://github.com/Soneso/stellar_flutter_sdk/issues/305#issuecomment-7041106002) | [#306](https://github.com/Soneso/stellar_flutter_sdk/pull/306) | [3.13.0](https://github.com/Soneso/stellar_flutter_sdk/releases/tag/3.13.0), 27 Nov | network hash, identical bytes |
| FND-005 | [kmp-stellar-sdk#175](https://github.com/Soneso/kmp-stellar-sdk/issues/175) | [20 Nov](https://github.com/Soneso/kmp-stellar-sdk/issues/175#issuecomment-7042919844) | [#180](https://github.com/Soneso/kmp-stellar-sdk/pull/180) | [v1.19.0](https://github.com/Soneso/kmp-stellar-sdk/releases/tag/v1.19.0), 26 Nov ([comment](https://github.com/Soneso/kmp-stellar-sdk/issues/175#issuecomment-7190733015)) | network hash, 496 identical bytes |
| FND-006 | [kmp-stellar-sdk#176](https://github.com/Soneso/kmp-stellar-sdk/issues/176) | [20 Nov](https://github.com/Soneso/kmp-stellar-sdk/issues/176#issuecomment-7043520353) | [#178](https://github.com/Soneso/kmp-stellar-sdk/pull/178), our pull request, [merged](https://github.com/Soneso/kmp-stellar-sdk/pull/178#issuecomment-7043494782) 20 Nov | v1.19.0 ([comment](https://github.com/Soneso/kmp-stellar-sdk/issues/176#issuecomment-7190733543)) | parsed |
| FND-007 | [kmp-stellar-sdk#177](https://github.com/Soneso/kmp-stellar-sdk/issues/177) | [20 Nov](https://github.com/Soneso/kmp-stellar-sdk/issues/177#issuecomment-7042965212) | [#182](https://github.com/Soneso/kmp-stellar-sdk/pull/182), [#185](https://github.com/Soneso/kmp-stellar-sdk/pull/185) | v1.19.0 ([comment](https://github.com/Soneso/kmp-stellar-sdk/issues/177#issuecomment-7190734024)) | all four parsed |
| FND-008 | [stellar-ios-mac-sdk#330](https://github.com/Soneso/stellar-ios-mac-sdk/issues/330) | [20 Nov](https://github.com/Soneso/stellar-ios-mac-sdk/issues/330#issuecomment-7041347413) | [#333](https://github.com/Soneso/stellar-ios-mac-sdk/pull/333) | [3.17.0](https://github.com/Soneso/stellar-ios-mac-sdk/releases/tag/3.17.0), 26 Nov | network hash, identical bytes |
| FND-009 | [stellar-ios-mac-sdk#331](https://github.com/Soneso/stellar-ios-mac-sdk/issues/331) | [20 Nov](https://github.com/Soneso/stellar-ios-mac-sdk/issues/331#issuecomment-7041514145) | [#334](https://github.com/Soneso/stellar-ios-mac-sdk/pull/334) | 3.17.0 | network inner hash on both fee bumps |
| FND-010 | [stellar-ios-mac-sdk#332](https://github.com/Soneso/stellar-ios-mac-sdk/issues/332) | [20 Nov](https://github.com/Soneso/stellar-ios-mac-sdk/issues/332#issuecomment-7041528425) | [#339](https://github.com/Soneso/stellar-ios-mac-sdk/pull/339), [#340](https://github.com/Soneso/stellar-ios-mac-sdk/pull/340) ([comment](https://github.com/Soneso/stellar-ios-mac-sdk/issues/332#issuecomment-7072275183)) | 3.17.0 | envelope decodes with network hash; both Horizon pages decode |

Not yet answered on 2 December 2026:

- FND-001, [Beans-BV/dotnet-stellar-sdk#281](https://github.com/Beans-BV/dotnet-stellar-sdk/issues/281):
  open, no reply. The latest release is still 17.0.0.
- FND-003, [stellar/go-stellar-sdk#6062](https://github.com/stellar/go-stellar-sdk/issues/6062)
  and its fix pull request [#6063](https://github.com/stellar/go-stellar-sdk/pull/6063):
  both open, no review yet.

## How each fix was checked

The reproductions in [`reproductions/sdk-findings/`](../../../reproductions/sdk-findings/README.md)
pin the affected release. The same scripts were run with only the version
changed.

- **stellar-php-sdk 1.19.0** (git `03082b94`): `php-252/` with
  `"soneso/stellar-php-sdk": "1.19.0"` in `composer.json`.
- **stellar_flutter_sdk 3.13.0** (git `ab927929`): `dart-305/` on the Dart
  SDK, with the package vendored from the tag and its Flutter-only files
  removed, as for 3.12.0. None of them is on the XDR or hash path.
- **kmp-stellar-sdk 1.19.0** (JVM jar SHA-256
  `cac7ca717cd740fbe09255ea41d8e1d30c9ee04e43a23abd4b2e51f2348844e4`):
  `kmp-175/`, `kmp-176/` and `kmp-177/` with that jar in place of 1.18.0 and
  the same runtime dependencies.
- **stellar-ios-mac-sdk 3.17.0** (git `adff2867`): the Swift 6 harness on
  Linux used for FND-008 to FND-010, rebuilt on the 3.17.0 sources with the
  same platform patches (CommonCrypto mapped to OpenSSL). 3.16.0 was re-run
  next to it on the same inputs as a control.

## Outputs

stellar-php-sdk 1.19.0, FND-002:

```
sdk hash     11446413b5a7a95f8bb18e616a5187f19a5a7b146fdef3c5c2c77e5ea87aaadc
network hash 11446413b5a7a95f8bb18e616a5187f19a5a7b146fdef3c5c2c77e5ea87aaadc
re-encoded envelope identical: true
```

stellar_flutter_sdk 3.13.0, FND-004:

```
sdk hash     11446413b5a7a95f8bb18e616a5187f19a5a7b146fdef3c5c2c77e5ea87aaadc
network hash 11446413b5a7a95f8bb18e616a5187f19a5a7b146fdef3c5c2c77e5ea87aaadc
re-encoded envelope identical: true
```

kmp-stellar-sdk 1.19.0, FND-005 to FND-007:

```
== kmp #175
sdk hash     b4a6d6a2dfc62268a5f864f51d761207641e0c72bd8eb277159005f0f3503db9
network hash b4a6d6a2dfc62268a5f864f51d761207641e0c72bd8eb277159005f0f3503db9
re-encoded envelope identical: true (496 vs 496 bytes)
== kmp #176
parsed
== kmp #177
manage-data-space-name: parsed
nested-not-predicate: parsed
precond-max-ledger-u32: parsed
revoke-pool-share-sponsorship: parsed
```

stellar-ios-mac-sdk, FND-008 to FND-010. `hl_hash` is the hash of the
transaction rebuilt by the SDK, and `fbDirect` the inner hash of a fee bump.
Long fields are shortened.

```
3.16.0
core.pubnet.cap21.precond-v2-default-fields.p22  hl_bytes=DIFF hl_hash=DIFF(sdk=8299a5d4…) cond(V2->TIME)
feebump-56500000                                 fbDirect=innerDIFF
sweep.65566583.06bf9c12…                         fbDirect=innerDIFF(inner=7e2fdae0…)
witness.memo-text-not-utf8                       RAW_DECODE_FAIL invalidUTF8([255, 254, 32, 97, 98, 99])
horizon-page-nonutf8                             HORIZON_PAGE decode FAILED: invalidUTF8(…)
receiver-account-page                            HORIZON_PAGE decode FAILED: invalidUTF8(…)

3.17.0
core.pubnet.cap21.precond-v2-default-fields.p22  hl=OK hl_bytes=OK hl_hash=OK
feebump-56500000                                 hl_hash=OK fbDirect=innerOK
sweep.65566583.06bf9c12…                         hl_hash=OK fbDirect=innerOK
witness.memo-text-not-utf8                       raw_reenc=OK raw_hash=OK hl_bytes=OK hl_hash=OK
horizon-page-nonutf8                             HORIZON_PAGE decoded records=3
receiver-account-page                            HORIZON_PAGE decoded records=2
```
