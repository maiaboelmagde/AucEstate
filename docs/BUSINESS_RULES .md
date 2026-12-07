# AucEstate: Business Rules (Real-Estate Online Auction Platform)

> Status: **v1.0 (Day 1 closed)**. Every rule has an ID so code, tests and PRs can reference it (e.g. `// BR-B3`).
> Items marked **DECISION** were resolved on Day 1 by accepting the default written beside each one.

## 1. Purpose and scope

An online platform where licensed partner companies publish real-estate assets for auction, registered bidders place live bids, and the winner continues to a deed-transfer step.

This is a **learning project** inspired by an existing auction website. It does not integrate with any government service. Identity, payments and deed transfer are simulated.

**In scope (MVP):** auth, auction listing and filters, live bidding, deposits (simulated), auction lifecycle, winner and deed-transfer submission, partner onboarding, admin management. Arabic and English UI with light and dark mode.

**Out of scope (later):** real payments, real national-identity integration, map of land parcels, invoices, withdrawals, PDF/XLS export.

## 2. Glossary

| Term | Meaning |
|---|---|
| Asset | A property being sold (villa, land plot, ...). |
| Auction | A time-boxed sale of one asset (or a group of assets, see Decision D1). |
| Bid | An offer of an amount by a bidder on an auction. |
| Bidder | A registered user who may bid. |
| Partner | A licensed company that creates auctions. |
| Entry deposit | An amount held from the bidder's wallet to join one auction. |
| Minimum increment | The smallest amount a new bid must add to the current price. |
| Deed transfer | The post-auction step where the winner submits their capacity and documents. |

## 3. Roles and permissions

| Action | Visitor | Bidder | Partner | Employee | Admin |
|---|:-:|:-:|:-:|:-:|:-:|
| Browse auctions | yes | yes | yes | yes | yes |
| Register for an auction (deposit) | no | yes | no | no | no |
| Place a bid | no | yes | no | no | no |
| Create / edit own auctions | no | no | yes | no | yes |
| Review partner requests | no | no | no | yes | yes |
| Manage users and all auctions | no | no | no | no | yes |

- **BR-R1** A user has exactly one role.
- **BR-R2** Authorization is enforced on the server. The UI only hides things for convenience.

## 4. Auction lifecycle

```
draft -> upcoming -> live -> ended -> awarded
                         \-> no_bids
draft/upcoming/live -> cancelled
```

| From | To | Trigger | Condition |
|---|---|---|---|
| draft | upcoming | Partner/Admin publishes | Required fields complete, `start_at` in the future |
| upcoming | live | System at `start_at` | none |
| live | ended | System at `end_at` | none |
| ended | awarded | System | At least one valid bid |
| ended | no_bids | System | Zero bids |
| draft/upcoming/live | cancelled | Admin | A reason is required |

- **BR-A1** `start_at < end_at`, and the minimum duration is **DECISION D2** (default: 1 hour).
- **BR-A2** Only `draft` auctions can be edited freely. After publishing, only description and images can change.
- **BR-A3** Status transitions are done by the system clock, never by the client.
- **BR-A4** Cancelling releases every held deposit.

## 5. Bidding rules

- **BR-B1** A bid is accepted only while the auction is `live`.
- **BR-B2** The bidder must be registered for this auction (deposit held).
- **BR-B3** A bid must be at least `current_price + minimum_increment`. The first bid must be at least `starting_price`.
- **BR-B4** The partner that owns the auction, and its staff, cannot bid on it.
- **BR-B5** Two bids at the same moment must never both succeed against the same price. The accepted one is decided atomically in the database.
- **BR-B6** Bids cannot be edited or withdrawn.
- **BR-B7** A user may outbid themselves: **DECISION D3** (default: not allowed, because it is pointless and inflates the price).
- **BR-B8** Anti-sniping: a bid placed in the last `N` minutes extends `end_at` by `M` minutes, up to `K` extensions: **DECISION D4** (default: N=3, M=3, K=10).
- **BR-B9** Bid rate limit per user per auction: **DECISION D5** (default: 1 bid per 2 seconds).
- **BR-B10** Other bidders see each bidder under an alias (e.g. `Bidder #4821`), never their real name or ID. Real identities are visible to Admin only.

## 6. Wallet and deposits (simulated)

- **BR-D1** Each auction has a fixed entry deposit set by its creator.
- **BR-D2** Registering holds the deposit from the bidder's wallet balance. Insufficient balance means no registration.
- **BR-D3** When an auction ends, deposits of non-winners are released.
- **BR-D4** The winner's deposit is counted toward the final price.
- **BR-D5** If the winner does not complete deed transfer within `X` days the deposit is forfeited: **DECISION D6** (default: 7 days).
- **BR-D6** Wallet top-up is a fake button for demo purposes.

## 7. Money and fees

- **BR-F1** Store money as **integers in the smallest unit** (halalas), never floats. Format only in the UI.
- **BR-F2** Brokerage fee and tax percentages are **configuration**, not hard-coded. Defaults are placeholders, not real rates.
- **BR-F3** `total = final_price + brokerage_fee + tax`. Rounding rule: round half up, per line item.
- **BR-F4** The UI always states that the displayed price excludes fees where applicable.

## 8. Winner and deed transfer

| Status | Meaning |
|---|---|
| pending_submission | Winner has not submitted yet |
| submitted | Capacity and documents sent |
| approved | Admin/Employee accepted |
| rejected | Rejected with reason, winner may resubmit until the deadline |
| expired | Deadline passed, deposit forfeited (D6) |

- **BR-W1** The winner is the highest valid bid at close. Ties are impossible because of BR-B3 and BR-B5.
- **BR-W2** Capacity is either `principal` or `agent`.
- **BR-W3** An agent must attach at least one document (power of attorney). Allowed types and max size: **DECISION D7** (default: PDF/JPG/PNG, 5 MB each, max 3 files).

## 9. Partner onboarding

`new -> under_review -> accepted | rejected | cancelled`

- **BR-P1** A request must be assigned to a supervisor (Employee) before a decision.
- **BR-P2** Rejection needs a reason.
- **BR-P3** Accepted request creates the Partner account, which can then create auctions.

## 10. Identity and sessions (simulated)

- **BR-I1** Registration uses a national ID (10 digits, mock validation) plus an OTP.
- **BR-I2** OTP is a fixed code in development, expires in 5 minutes, max 3 attempts.
- **BR-I3** Access token is short-lived. Refresh token is rotated and stored in an httpOnly cookie.
- **BR-I4** Session expiry shows a dedicated screen and returns the user to where they were.

## 11. Non-functional rules

- **BR-N1** Arabic (RTL) and English (LTR), switchable at any time, preference persisted.
- **BR-N2** Light and dark themes, following system preference by default, persisted.
- **BR-N3** All timestamps stored in UTC, displayed in the user's locale.
- **BR-N4** The countdown shown to the user is based on **server time**, not the device clock.