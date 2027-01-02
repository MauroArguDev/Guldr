# Architecture decisions

Each file records one decision that shapes the project: the context, what was chosen, the alternatives and the consequences. They explain *why* the code looks the way it does.

## How to add one

1. Copy [`000-template.md`](000-template.md) to `NNN-short-title.md`, using the next free number.
2. Fill it in with status **Proposed** and open it in a PR, alone or with the change it justifies.
3. Set the status to **Accepted** before merging and add it to the index below.
4. Accepted ADRs are not rewritten. If a decision changes, write a new ADR and mark the old one **Superseded by NNN**.

## Index

| # | Decision | Status |
|---|---|---|
| [001](001-ios-26-minimum.md) | iOS 26 as the minimum deployment target | Accepted |
| [002](002-identifiers.md) | App identifiers | Accepted |
| [003](003-concurrency-defaults.md) | Swift concurrency defaults | Accepted |
| [004](004-rewrite-from-fintrack-pro.md) | Rewrite instead of evolving FinTrack Pro | Accepted |
| [005](005-money-representation.md) | Money as integer minor units with a currency code | Accepted |
| [006](006-guldr-core-package.md) | GuldrCore local package tested without a simulator | Accepted |
| [007](007-persistence-and-widget-data.md) | One SwiftData store in the App Group, read-only for the widget | Accepted |
| [008](008-categories-and-month-keys.md) | Categories with SF Symbols and color tokens; year-month keys | Accepted; colors superseded by 009 |
| [009](009-category-color-palette.md) | Category colors from a curated palette, gradient donut slices | Accepted |
| [010](010-app-settings-storage.md) | App settings in the App Group's UserDefaults | Accepted |
| [011](011-lock-policy.md) | Optional Face ID lock with passcode fallback, grace period and privacy cover | Accepted |
| [012](012-logging-streak.md) | Logging streak from stored logged days, with a one-day repair and earned freezes | Accepted |
| [013](013-achievements.md) | Achievements from a fixed catalog; money ones only count complete months; earned tiers are kept | Accepted |
| [014](014-monetization.md) | Monetization from v1.2: a one-time Gold unlock and optional tips, no subscription | Superseded by 015 |
| [015](015-gold-accounts-cards-receipts.md) | Gold adds unlimited accounts, credit cards and receipt scanning; two accounts and subscriptions stay free | Accepted |
| [016](016-starting-balance.md) | Starting balance as a setting per currency, entered as what the user has today | Accepted |
| [017](017-icloud-sync.md) | iCloud sync through SwiftData's CloudKit mirroring, with deterministic merging | Accepted |
