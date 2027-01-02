# 017 — iCloud sync through SwiftData's CloudKit mirroring, with deterministic merging

- **Status:** Proposed
- **Date:** 2026-12-20

## Context

v1.1's theme is that nothing the user logs can be lost, and that it follows them to every iPhone they own ([roadmap](../ROADMAP.md#v11--your-data-safe-on-every-device)). v1.0 prepared for it:

- the models follow CloudKit's rules: no unique attributes, optional relationships, a default for every property ([ADR 007](007-persistence-and-widget-data.md));
- the iCloud container `iCloud.com.argudev.guldr` is reserved but not added ([ADR 002](002-identifiers.md));
- duplicate `LoggedDay` and `EarnedAchievement` records are already harmless, since they're read as a set or collapse to the highest tier ([ADR 012](012-logging-streak.md), [ADR 013](013-achievements.md)).

Turning sync on is one line in `PersistenceController`. What a second device brings is the real work:

- **Duplicate seeds.** Each device seeds the default categories before the first import arrives, so after sync every default exists twice, each copy with its own transactions and budgets.
- **Duplicate budgets.** Two devices can set a limit for the same category and month.
- **Settings don't sync.** They live in the App Group's `UserDefaults` ([ADR 010](010-app-settings-storage.md)), including the active currency and the starting balances ([ADR 016](016-starting-balance.md)), which change what every total means.
- **Dependents go stale.** The widget, budget alerts, the streak and achievements refresh after local saves (`DataChangeNotifier`), not after a remote change.
- **iCloud can fail.** It can be signed out, full, restricted or switched to another account, and the user must understand what that means for their data.
- **The schema becomes permanent.** Once the CloudKit schema is deployed to production, record types and fields can't be deleted or renamed and a field's type can't change; only additions are allowed. v1.2 adds accounts, credit cards and transfers ([ADR 015](015-gold-accounts-cards-receipts.md)).

## Decision

**Sync the existing SwiftData store with the CloudKit private database through SwiftData's built-in mirroring. Settings that change what the numbers mean follow the iCloud account through the key-value store. After every import, a deterministic, idempotent merge in `GuldrCore` removes the duplicates a second device creates.**

Points marked **D1**–**D7** are the author's calls of 2026-12-20, from the [v1.1 plan's decisions](../plan/v1.1.md#decisions-for-the-author). Points still marked **Proposed** are Claude Code's recommendation and wait for the author's call. Points marked **Spike result** were checked between 2026-12-27 and 2027-01-01 in two simulators signed in to the same iCloud account, never on a physical device.

### Store and container

- **Configuration:** the app opens the store with `cloudKitDatabase: .private("iCloud.com.argudev.guldr")`. Same file, same App Group, same migration plan. There is no data migration: existing records upload on the first sync. **Spike result:** confirmed; a store with 5,000 transactions uploaded in about 42 seconds.
- **The widget doesn't sync.** It keeps opening the same file read-only with `cloudKitDatabase: .none`. Only the app mirrors, so there's one writer and one CloudKit client. **Spike result:** confirmed; the widget read the store, with the same transaction count as the app, while the app synced it.
- **Capabilities (author, in Xcode):** iCloud with CloudKit and the `iCloud.com.argudev.guldr` container, iCloud key-value storage, and Background Modes › Remote notifications, so CloudKit's silent pushes can wake the app to import.
- **Tests and previews:** `.inMemory` keeps `cloudKitDatabase: .none`. Nothing in `swift test` touches CloudKit.

### Turning sync on and off

- **D1:** sync is on whenever an iCloud account is available and the user hasn't turned it off, with a **Settings › iCloud sync** switch.
  - New users read one line about it in onboarding.
  - Existing v1.0 users see a one-time card on Home, like the starting balance card, before their data starts uploading.
- **Turning it off** reopens the container without CloudKit. Data stays on the device and in iCloud. Removing the copy in iCloud is a separate, explicit action. **Proposed:** keep that action out of v1.1 and point to Settings › Apple Account › iCloud › Manage Storage.
- **The account:** the app checks `CKContainer.accountStatus()` before opening the store, and again on `CKAccountChanged`.
  - **Spike result (2027-01-01, simulator):** the mirroring deletes local data. After signing out of iCloud, a store with 8,651 transactions was still complete; opening it with CloudKit and no account emptied it in under a second, categories and budgets included, and Home looked like a new install. While the account was only *temporarily unavailable*, nothing was deleted.
  - **No account:** the app opens the store with `cloudKitDatabase: .none`, so the mirroring never runs without an account and the data should stay on the device. The spike saw the data intact until the store was opened with CloudKit; it didn't run this check itself.
  - **Telling the user:** Guldr says that sync stopped and where the data is: on this iPhone, in iCloud, or both. It's shown as soon as the app notices, without waiting for D5's day.
  - **Accepted risk (author, 2027-01-01):** the check can't protect a store that is already open with CloudKit when the account signs out, or one opened after switching to another account. The mirroring may empty it, and a change that hadn't uploaded yet would be lost. What had uploaded stays in the iCloud account it came from. The spike tested neither case; the v1.1 plan's test matrix covers both.

### Merging what two devices create

A `SyncMerge` type in `GuldrCore` runs after every remote import, and once at launch. It is pure logic over a `ModelContext`, so it's tested with in-memory stores that simulate two devices. Two rules make it safe to run on several devices at the same time:

- **Deterministic:** every device picks the same survivor, so two devices merging at once converge instead of deleting each other's choice.
- **Idempotent:** running it twice changes nothing the second time.

| Duplicate | Rule |
|---|---|
| **Default categories** (same `systemKey`) | The survivor is the copy with the smallest `id`. Transactions and budgets move to it, then the other copies are deleted. If a losing copy was customized (renamed, new symbol or color, archived) and the survivor wasn't, the customization moves to the survivor. **D2:** when both were customized, the most recently edited one wins, which needs `updatedAt` (below). |
| **Custom categories** with the same name and kind | **D3:** detected, never merged on their own; Guldr asks the user. Two people can create "Coffee" on purpose, and merging can't be undone. Names match ignoring case, accents and surrounding spaces; archived categories are left out. If the user merges, the same rules as for defaults apply: the smallest `id` survives, the most recently edited customization wins, transactions and budgets move, then budgets merge. **Not now** is remembered for that pair and follows the iCloud account, so no device asks again. |
| **Budgets** (same category, month and currency, after merging categories) | **D2:** the most recently edited limit wins, ties broken by the smallest `id`. |
| **Logged days** (same `dayKey`) | Already harmless. Extra copies are deleted to keep the store small, keeping the earliest `loggedAt`. |
| **Earned achievements** (same achievement) | Already collapse to the highest tier. Extra records are deleted, keeping the highest tier and its earliest `earnedAt`. |
| **Transactions** | Never merged. Two identical expenses on the same day can both be real. |

**D2: `SchemaV4` adds `updatedAt` to `Category` and `Budget`,** a lightweight stage with a default, so "most recently edited" has data behind it. `Transaction` already has one.

### Settings that follow the account

`AppSettings` stays the one place the app and the widget read settings from. A `SettingsSync` service in the app mirrors chosen keys between it and `NSUbiquitousKeyValueStore`: local changes are written to both, and `didChangeExternallyNotification` writes remote changes back into the App Group's defaults. The widget never touches the key-value store, since an extension doesn't share the app's store by default.

| Follows the iCloud account | Stays on each device |
|---|---|
| Active currency | First launch completed |
| Starting balances per currency | Face ID lock and grace period |
| Show streak | Hide amounts in widgets |
| Streak milestones already celebrated | Daily reminder on/off and time |
| Dismissed recap month | Budget alerts on/off and which ones were sent |
| Category pairs the user chose not to merge (D3) | |

- **Starting balances** sync well as stored today: the stored value is the typed amount minus the net of the transactions in that currency ([ADR 016](016-starting-balance.md)), so once the transactions have synced every device shows the same balance. The key-value store is last-writer-wins per key, which is the behavior wanted when the user adjusts the balance on two phones.
- **D4:** budget alerts stay per device, so each phone can notify. Syncing which alerts were sent would stop the second phone from repeating them, but it would also stop it from alerting at all if the first phone is in a drawer.
- **A second device:** first launch is still per device, but when iCloud already has Guldr data, onboarding skips the currency and starting balance screens and says the data is on its way. **Spike result:** the first import of 8,601 transactions took about 60 seconds, so the message has to hold for a minute or more.
- **The first download blocks the screen (author, 2027-01-01).** While a device without transactions downloads what iCloud already has, a full-screen message says "Your data is on its way", so Guldr never looks empty or shows duplicates halfway.
  - It closes when the import has ended and `SyncMerge` has run.
  - **Only the first download blocks (author, 2027-01-01).** Later imports run on every return to the app, one took 30 seconds in the spike without bringing anything new, and the device already has data to show. They update the screens in place, and Settings › iCloud sync shows that it's syncing.
  - **Proposed:** it never traps the user. If the import fails or there's no connection, it says so and lets them continue; after a minute it also offers **Continue**, and the download goes on in the background.
  - **Delete all data** also clears the mark that says iCloud has data, so a new device doesn't wait for a download that won't come.

### Keeping dependents fresh

- When an import ends, the app runs `SyncMerge` once and then the same refresh as a local save: `DataChangeNotifier.dataDidChange()`, which reloads the widget and re-evaluates budget alerts, plus the streak and achievements. **Spike result:** one import posts dozens of remote change notifications, so the trigger is the end of the import event, not each notification. An import can also end with nothing new, so a merge with nothing to do must return fast.
- **Records can arrive incomplete.** **Spike result:** 3,600 transactions arrived without a category, most likely from an upload that was interrupted when the app was deleted. They show as uncategorized; nothing may assume a synced transaction has a category.
- **When changes arrive.** **Spike result:** bringing the app back to the foreground imported a change in about 2 seconds. With both apps open, a change hadn't arrived after 80 seconds and no push was seen. That was one attempt in simulators, so live updates are checked on two devices in the v1.1 plan's test matrix, and nothing in the app promises them.
- The screens read the main context through SwiftData queries, so they update on their own.

### Sync state and failures

- **Settings › iCloud sync** shows the state: on, syncing, last synced, off, or a problem with the reason, such as iCloud signed out, iCloud full or Guldr turned off in the iPhone's iCloud settings. **Spike result:** `NSPersistentCloudKitContainer.eventChangedNotification` is posted for a SwiftData container, with setup, import and export events, their dates and their errors, so the screen reads its state from them.
- No alerts or banners while sync works. A problem is shown in Settings, and once on Home if it lasts more than a day (**D5**).
- **Delete all data** says that it erases every device signed in to the same iCloud account, because deletions sync.

### The CloudKit schema

- During development, records sync to CloudKit's development environment, which creates the record types. **Spike result:** syncing real records isn't enough. It creates only the fields that had a value to upload; `initializeCloudKitSchema()` on an equivalent `NSPersistentCloudKitContainer` added the rest:

  | Record type | Fields after syncing | After `initializeCloudKitSchema()` |
  |---|---|---|
  | `CD_Budget` | 12 | 15 |
  | `CD_Category` | 15 | 22 |
  | `CD_EarnedAchievement` | 11 | 14 |
  | `CD_LoggedDay` | 11 | 14 |
  | `CD_Transaction` | 17 | 23 |

  Each type gained one field per text property plus two. That matches the asset field the mirroring keeps for a text too long for a record, such as a long note, and its two move receipt fields; the names weren't checked in the console. Production accepts only deployed fields, so a schema deployed without them would reject those records.
- **The app keeps a debug-only call to `initializeCloudKitSchema()`.** It runs after the last model change and before every deploy to production.
- **Before the v1.1 submission,** the author deploys the schema to production in the CloudKit Console. That's a step in the release phase, not something code can do.
- **Before deploying,** every model and field is reviewed against v1.2 ([ADR 015](015-gold-accounts-cards-receipts.md)): accounts, credit cards and transfers can be added later as new types and fields, but nothing deployed can be renamed, removed or retyped. The review looks for fields that v1.2 would want to change, not for v1.2's models themselves.

## Alternatives considered

- **`NSPersistentCloudKitContainer` with Core Data.** More control and documented events, but it means rewriting the persistence layer and the models that v1.0 built in SwiftData. SwiftData mirrors through the same machinery, so what it lacks can be read from that machinery where needed.
- **Hand-written CloudKit sync with `CKSyncEngine`.** Full control over conflicts and record names, so no duplicate seeds, but it's a second model layer to keep in step with SwiftData, plus change tracking, retries and tests for all of it. Too much for one person in one release.
- **Deterministic IDs for the default categories, instead of merging.** CloudKit's record names come from Core Data's object IDs, not from the `id` property, so two devices still create two records. Merging is needed anyway.
- **Waiting for the first import before seeding.** Fragile: a new device offline, or with iCloud off, would have no categories to log with.
- **Settings in a synced SwiftData model.** The single-row model problem from ADR 010: each device creates its own row before syncing, so it needs a merge of its own, and every new setting needs a migration.
- **Syncing every setting.** Face ID, reminders and widget privacy belong to the phone in the user's hand: a lock wanted on one phone may not be wanted on another, and a synced reminder would ring on both at once.
- **A local safety copy of the store before the mirroring can empty it.** It would also cover signing out with the app open and switching accounts. Claude Code recommended it; the author decided against it on 2027-01-01. The trade-off: no second copy of the user's finances to keep fresh, restore and delete, in exchange for the accepted risk above.
- **Backup only (CSV, or a file in iCloud Drive), no sync.** Simpler, and it covers losing the phone, but not the second device. CSV import ships in v1.1 anyway, as the backup that doesn't depend on iCloud.

## Consequences

- **Privacy:** data stays on the device and in the user's own iCloud private database, which the developer can't read. The App Store label stays **Data Not Collected**. The privacy policy, the README and the App Store text say where data lives.
- **Merging is the riskiest code in v1.1.** It deletes records, so it's covered by tests for every row of the table above, including two devices merging at the same time, and it never touches transactions.
- **Signing out of iCloud can empty the device.** Guldr prevents it when it opens without an account, not while the store is already open with CloudKit (see *The account*).
- **Two-device testing is manual.** CloudKit can't run in `swift test`. The plan has a test matrix on two physical devices, or a device and a simulator signed in to a test iCloud account.
- **The schema deploy is a release step for the author,** and from then on every model change is additive.
- **Notification budget:** nothing new; budget alerts, the daily reminder and v1.1's subscription reminders still share iOS's 64 pending local notifications.
- **v1.2:** the starting balances move from the key-value store into the first account's opening balance in a one-time migration, which runs on every device and has to be idempotent as well.
