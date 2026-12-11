# AGB 1.2: notice to existing users (§ 15 Abs. 2 AGB), not yet sent

**Not reviewed by counsel.** Prepared on 2026-11-21 by an AI assistant, which is not a lawyer; nothing here is legal advice.
**Version 1.2 of `agb.html` / `terms.html` has been published since 2026-12-11 at the owner's instruction, and nothing has been sent to
existing users.** The three points that were marked for counsel in the pages until then are: whether the contract and the consents of
persons under 16 are valid (§§ 107 ff. BGB, Art. 8 GDPR), Apple's role when selling in the App Store, and whether a separate withdrawal
instruction by the provider is required for the Premium subscription. Updated on 2026-12-07: § 4 no longer sets a minimum age of 16
(use under 16 is possible, public features are from 16, persons under 18 need their guardians' consent to subscribe), § 5 names the
prices in the German App Store (7,99 EUR a month, 59,99 EUR a year) and Apple's 16-day grace period, and the notice quotes both.

Version 1.2 of the AGB / Terms of Service describes the paid Premium subscription that the iOS app sells through Apple's In-App
Purchase (Premium Monthly and Premium Yearly, auto-renewing, one subscription group, no trial), the new product name Baseline, and
the statutory rules for paid digital products (§§ 327 ff., § 327r BGB). The product facts come from the Pulse repository
(`billing/README.md`, `billing/docs/app-store-connect.md`, `billing/docs/store-policy.md`,
`billing/ios/PulseBillingKit/Sources/PulseBillingCore/BillingStrings.swift`, `ios/HealthCoach/Core/Onboarding/OnboardingStore.swift`).

| File | What it is |
| --- | --- |
| `notice.de.txt` | E-mail text in German. The legally binding version. |
| `notice.en.txt` | English translation for convenience. |
| `in-app.de.txt`, `in-app.en.txt` | Short in-app notice (title, text, three button labels: read, **agree**, object). |
| `render_notice.py` | The 1.1 script, parameterised (`OLD_VERSION`, `NEW_VERSION`, `OLD_COMMIT = ccafdd3`, the last commit with 1.1); it also skips `<title>`. |

```sh
cd legal-notices/agb-1-2
python3 render_notice.py --check                  # every changed provision quoted, quotes match the pages, pages are 1.2
python3 render_notice.py --send-date 2026-12-07   # check, then fill in the dates -> rendered/ (git-ignored)
```

## Why a version 1.2 and not separate Premium terms

The option of leaving 1.1 untouched and adding separate Premium terms concluded at checkout was considered and rejected, because
the iOS app no longer offers a free service after onboarding: `OnboardingStore.updateGateState()` sends a signed-in person who has
finished onboarding and has no active Premium access to the payment page only (`gateState = .needsPremium`). AGB 1.1 says
"Der Dienst wird derzeit unentgeltlich bereitgestellt" (§ 5 Abs. 1), "für den unentgeltlichen Dienst" (§ 9 Abs. 1) and "Da der Dienst
derzeit unentgeltlich bereitgestellt wird" (§ 14). A new user who accepted those sentences at onboarding and then met a paywall would
have been told something untrue. The core terms themselves therefore have to change, and new users have to accept the new version
actively at onboarding (§ 1 Abs. 4, § 3 Abs. 2).

## What the notice can and cannot do

* **Silence cannot introduce a fee or change a main obligation.** § 15 Abs. 3 already says so, and the BGH line (XI ZR 26/20) makes
  even the remaining deemed-consent route fragile (see `../agb-1-1/README.md`). The notice therefore asks for **express consent**
  (an "Agree" button in the app) to the change of § 5 Abs. 1, and uses § 15 Abs. 2 only for the other changes. A subscription comes
  into existence only through the person's own purchase in the App Store.
* **Recommended instead of relying on silence:** active acceptance of version 1.2 in the app (version and timestamp stored per user)
  for everyone who signed up before 1.2 goes live. That needs an app and database change; it is not part of this folder.
* **Two groups of existing users.** People who signed up before 2026-10-14 09:51 UTC are still on **1.0**, because the 1.1 notice
  (`../agb-1-1/`) was never sent; people who signed up after that accepted 1.1. This notice quotes the changes **1.1 → 1.2**. For the
  1.0 group either send the 1.1 notice and this one together (and have counsel confirm that the combination is clear enough), or rely
  on the active acceptance above.

## Before the iOS release with Premium

1. Counsel reviews `agb.html` / `terms.html` 1.2 (the three open points are listed above; the markers were taken out of the pages on
   2026-12-11) and this notice.
2. ~~Publish 1.2 on the website before the first build that sells Premium reaches users, so that new sign-ups accept 1.2.~~ Done on 2026-12-11.
3. Decide with counsel how to treat existing users without Premium access: the current iOS build already shows them only the Premium
   page after onboarding, independent of any AGB change (`OnboardingStore.updateGateState()`).
4. Then send this notice (one e-mail per person, full text in the body, Reply-To the provider's address, send log kept) and show the
   in-app notice from the same day, as described in `../agb-1-1/README.md` ("Before sending"), which applies unchanged.
