# TXBFI Mobile App — UX Bounty Submission

**Test Account Email:** [INSERT YOUR TEST ACCOUNT EMAIL]
**Device:** Mobile
**Environment:** Testnet (per bounty scope) — **no testnet option actually exists in the app** (see Critical Finding below)
**Scenarios Completed:** Onboarding & Registration, Dashboard, Deposit (blocked before completion), Profile / My Account. Withdraw and Transaction History **not tested** — blocked by the deposit issue below (no funds could safely be deposited to exercise either flow).

---

## Screen Recording

🎥 **Full recording:** https://drive.google.com/file/d/1sGr7_DgkX_wHGQ7JSYt1Bc9lqbcH2jm7/view?usp=sharing

---

## Screenshots & Findings

### 1 — Registration: Username Not Validated Until Final Step
<img src="./usernamenotavailable.PNG" width="300"/>

**Steps:** Entered a username on the first registration screen → proceeded to the password screen → entered password → submitted.
**Expected:** Username availability should be checked as soon as it's entered (inline validation or on "Next"), before the user moves on and fills out more of the form.
**Actual:** The error "The username has already been taken" only appeared after the password screen was also filled in and submitted — combined with a second, unrelated error ("The password format is invalid") in the same message.
**Assessment:** Bundling two unrelated validation failures into one message, surfaced only at the very end, forces the user to redo work blindly (they don't know if fixing the username will also fix the password field, or which error to address first). Validate username availability immediately, and validate password format live as the user types.
**Severity:** Medium-High

---

### 2 — Password Format Never Communicated
<img src="./passwordformatinvalid.PNG" width="300"/>

**Steps:** Re-entered a new password on the password screen and submitted.
**Expected:** The required password format (min length, characters required, etc.) should be visible on the field itself — as helper text, a rules checklist, or a tooltip — before the user attempts to submit.
**Actual:** Nowhere on the screen is the password format stated. The only feedback is a rejection after submission: "The password format is invalid," with no explanation of what "invalid" means.
**Assessment:** This is a pure guessing game for the user. This is one of the most basic, well-established password UX patterns (show requirements up front, validate live) and its absence here is a significant flow blocker.
**Severity:** High

---

### 3 — Dashboard
<img src="./dashboard.png" width="300"/>

Clean layout — balance, Deposit/Withdraw/Cards actions, card carousel (Gold/Metal/Plastic), and an assets list (BTC/ETH/XLM) are all clearly presented with no visual clutter. No issues found here.

---

### 4 — Deposit: No Testnet Network Option ⚠️ CRITICAL BUG
<img src="./deposithasnotestnet.png" width="300"/>

**Steps:**
1. Dashboard → Deposit → Crypto tab
2. Selected Ethereum
3. Opened the network selector

**Expected:** Per the bounty scope (Environment: testnet, Mainnet transactions explicitly Out of Scope), the network selector should offer a testnet option (e.g. Sepolia/Goerli) so the deposit flow can be tested end-to-end with test funds.
**Actual:** The "Select Network" dropdown for Ethereum offers exactly two options: **MAINNET** and **KRAKEN**. There is no testnet network anywhere in the app. "MAINNET" is pre-selected by default, and a real deposit address is generated (`0x58a71096a9255a...9b0ebe7e0c63446a`). This matches what happened earlier when a Stellar deposit also returned a live mainnet address (`GDOHGBLACV66L7NVUTD3W5BCUKQRNDV7SEP5R7NVTEDGSF64XXCROAJV`) instead of a test one.
**Additional issue:** Listing **"KRAKEN"** as a "network" alongside "MAINNET" is a mislabeling bug in its own right — Kraken is a centralized exchange, not a blockchain network, and showing it in a network selector is confusing regardless of the testnet issue.
**Impact:** There is no way to fund the wallet without sending real crypto. This is not just a missing nice-to-have — it fully blocked testing of Deposit, and by extension Withdraw and Transaction History, since there was no safe way to get a test balance into the account. No real funds were sent.
**Severity:** Critical
**Recovery:** None available in-app.

---

### 5 — Profile / My Account: Fields Not Pre-filled
<img src="./informationneedstobeprefilled.png" width="300"/>

**Steps:** Navigated to My Account → Basic Information after completing registration.
**Expected:** Any information already captured during onboarding (e.g. phone number, if collected at signup) should be pre-filled here. Previously entered/saved profile data should persist and display when returning to the screen.
**Actual:** First Name, Last Name, Phone, Country, State, City, and Address all appear blank, forcing the user to re-enter information from scratch, with no confirmation that previously saved data is actually being stored/shown.
**Assessment:** This creates duplicate data entry and undermines confidence that the app is saving user data correctly.
**Severity:** Medium

---

## Answers to Required Questions

**1. What was the most confusing part?**
The Deposit flow — after selecting a crypto asset, the only network options offered were "MAINNET" and "KRAKEN." There was no testnet option anywhere, despite the bounty stating the environment is testnet and mainnet transactions are out of scope. This made it unclear whether to proceed (at risk of using real funds) or stop, and ultimately blocked Deposit, Withdraw, and Transaction History from being tested at all.

**2. What would you improve first?**
Add an actual testnet/sandbox network option to the Deposit flow so testers (and presumably new real users trying the app risk-free) can fund an account with test tokens. Right now there is no way to use the app at all without real crypto, which is a critical adoption blocker, not just a testing inconvenience.

**3. Did you notice any UI inconsistencies?**
- Password requirements are never shown anywhere in the UI, only revealed as a rejection after submission.
- Registration surfaces multiple unrelated validation errors (username + password) in a single message at the end of the flow instead of validating each field as it's completed.
- "KRAKEN" is listed as a "network" option in the same list as "MAINNET," conflating an exchange with a blockchain network.
- Profile/My Account fields are not pre-filled or don't visibly persist previously entered data.

---

## Bugs and Blockers Summary

| # | Screen | Steps to reproduce | Expected | Actual | Severity |
|---|--------|--------------------|----------|--------|----------|
| 1 | Registration — Username | Enter taken username → proceed to password → submit | Username availability checked immediately | Error only shown after password step, bundled with unrelated password error | Medium-High |
| 2 | Registration — Password | Enter a password and submit | Password requirements shown before submission | "Password format is invalid" shown with no stated requirements anywhere in the UI | High |
| 3 | Deposit — Network Selector | Deposit → Crypto → Ethereum → Select Network | Testnet option available per bounty scope | Only "MAINNET" and "KRAKEN" offered; no testnet exists | **Critical** |
| 4 | Deposit — Network Selector | Same as above | Network list contains only blockchain networks | "KRAKEN" (an exchange) listed as a network option | Medium |
| 5 | My Account | Open My Account → Basic Information | Previously entered info pre-filled | All fields blank / not visibly persisted | Medium |
| — | Withdraw | Not testable | — | Blocked — no way to safely fund the account first | Untested |
| — | Transaction History | Not testable | — | Blocked — no transactions existed to review | Untested |

---

## Overall Assessment

The app is visually clean and the dashboard/asset layout is polished, but it is **not production-ready** in its current state. The most significant gap is the complete absence of a testnet environment — this isn't just a testing inconvenience, it means there is no safe way for anyone (tester or curious new user) to try deposits, withdrawals, or trading without using real money. Combined with the registration validation issues (no password requirements shown, late/bundled error messages) and the profile data not persisting, there's meaningful work needed on both onboarding polish and core testability before this is ready for a wider audience.

---

## Risk / Abuse Signals (for Grantfox submission form)

- **Risk / abuse signals:** Scam-like Prompts
- **Primary blocker to adoption:** Trust / Safety — no testnet option; deposit requires real funds outside stated scope
- **Any friction with access:** Yes — mainnet-only deposit blocked safe completion of Deposit, Withdraw, and Transaction History testing
- **Would you use this product again:** No, until a real testnet environment and clearer registration validation are added
