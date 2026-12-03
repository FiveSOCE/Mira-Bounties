# ValkyriaBounties

ValkyriaBounties is a persistent Vault-backed bounty system for player targets. It supports pooled bounty contributions, confirmation before increasing existing bounties, valid-kill payouts, refunds, hunter rankings, history, and integrations across the Mira ecosystem.

## Downloads and compatibility

| Server target | Java | Final JAR name | Download |
| --- | --- | --- | --- |
| **Paper 1.18.2** | 17 | `MiraBounties_1.18.2.jar` | [Download 1.18.2 JAR](https://github.com/FiveSOCE/Valkyria-Bounties/releases/download/dev-1.18.2/MiraBounties_1.18.2.jar) |
| **Paper 1.21.11–26.3** | Java 21 baseline; Paper 26.3 requires Java 25 | `ValkyriaBounties_1.21.11-26.3.jar` | [Download modern JAR](https://github.com/FiveSOCE/Valkyria-Bounties/releases/download/valkyria-modern-1.21.11-26.3/ValkyriaBounties_1.21.11-26.3.jar) |

**Build status:** Modern build passed ([CI run 47095317019](https://github.com/FiveSOCE/Valkyria-Bounties/actions/runs/47095317019), source `6beb00f`). Published JAR SHA-256: `057a5679857493cb08388a7b1cb042f8d84ba5d669dd6278c05f097d190c0da5`. Live integration testing remains outstanding.

[Legacy source](https://github.com/FiveSOCE/Valkyria-Bounties/tree/compat/1.18.2) · [Modern source](https://github.com/FiveSOCE/Valkyria-Bounties) · [All releases](https://github.com/FiveSOCE/Valkyria-Bounties/releases)

## Dependencies and installation

**Version compatibility:** Paper **1.18.2** uses Java **17** and the legacy release. The modern line targets **Paper 1.21.11–26.3** with Java 21 as its baseline; the actual modern server may require Java 25. Use only a verified build for your server.

**Safe upgrade:** Never install both builds simultaneously. Back up plugin data before replacing the JAR.

- **Required:** The matching Paper and Java runtime, **Vault**, **MiraCore**, and a Vault-compatible economy provider. The plugin descriptor declares Vault and MiraCore as hard dependencies.
- **Optional integrations:** PlaceholderAPI, MiraLeaderboards, MiraNPC and MiraCosmetics.
- **Installation:** Use the MiraCore build matching your server version, back up `plugins/MiraBounties/`, remove old plugin JARs and restart after installing one matching release.

## Permissions

| Permission | Default | Purpose |
| --- | --- | --- |
| `mirabounties.use` | Everyone | View bounties, rankings and hunter history. |
| `mirabounties.post` | Everyone | Post bounties and confirm contributions. |
| `mirabounties.admin` | OP | Set or clear bounties administratively. |

## How ValkyriaBounties Works

Bounties are persistent money rewards attached to player targets. Multiple players can contribute to the same bounty, with configurable minimum/maximum contribution limits and optional contribution expiry/refunds. When a valid player kill occurs, the accumulated bounty is paid to the killer and removed from the target. High-value posts and claims can be broadcast server-wide. Bounty data is stored in `plugins/MiraBounties/bounties.yml`.

v0.1.1 makes ValkyriaBounties the single bounty authority for the Mira suite. Claims are written to persistent history, hunters accumulate claim counts and money-claimed totals, and `/bounty hunters` plus `/bounty history [player]` expose that data directly. MiraCore records bounty posts/claims/admin changes in the audit trail and awards first-claim/high-value-claim milestones. Expired contribution refunds are now retained for retry if the economy refund fails instead of silently discarding money.

PlaceholderAPI exposes player bounty/hunter stats, active Top 10 bounty rankings, Top 10 bounty hunters, global posted/claimed totals and the latest claim. The public API exposes active bounty rankings plus hunter claim totals for MiraLeaderboards/MiraNPC integration.

## Commands

| Command | Permission | What it does |
| --- | --- | --- |
| `/bounty` | `mirabounties.use` | Opens/views normal bounty information. |
| `/bounty <player>` | `mirabounties.use` | Shows the selected player's current bounty. |
| `/bounty <player> <amount>` | `mirabounties.post` | Posts a normal bounty contribution immediately. |
| `/bounty add <player> <amount>` | `mirabounties.post` | Previews an increase to an existing bounty without charging yet. |
| `/bounty confirm` | `mirabounties.post` | Confirms the pending increase and performs the Vault withdrawal. |
| `/bounty top` | `mirabounties.use` | Displays the highest active bounties. |
| `/bounty hunters` | `mirabounties.use` | Displays the top bounty hunters by total money claimed. |
| `/bounty history [player]` | `mirabounties.use` | Displays recent bounty claims globally or filtered to one player. |
| `/bounty admin set <player> <amount>` | `mirabounties.admin` | Force-sets a player's bounty value. |
| `/bounty admin clear <player>` | `mirabounties.admin` | Clears a player's active bounty. |

Aliases: `/bounties`

## PlaceholderAPI

Player-context:

- `%mirabounties_bounty%`
- `%mirabounties_bounty_formatted%`
- `%mirabounties_claims%`
- `%mirabounties_claimed_total%`
- `%mirabounties_claimed_total_formatted%`

Ranked/global:

- `%mirabounties_top_1_name%` / `value` / `formatted` through rank 10
- `%mirabounties_hunter_top_1_name%` / `value` / `formatted` through rank 10
- `%mirabounties_total_posted%`
- `%mirabounties_total_claimed%`
- `%mirabounties_last_claim_killer%`
- `%mirabounties_last_claim_victim%`
- `%mirabounties_last_claim_value%`
- `%mirabounties_last_claim_formatted%`

## MiraCosmetics Audio Integration (0.1.2)

MiraCosmetics audio hooks warn an online bounty target when a bounty is posted and play claim audio, with high-value claims using the stronger nearby celebration.

## Confirmed Bounty Increases (0.1.3)

Players can explicitly increase an already-active bounty with `/bounty add <player> <amount>`.

Before any money moves, ValkyriaBounties shows the target, existing bounty, amount being added and resulting new total. `/bounty confirm` must be used within the configured confirmation window before Vault is asked to withdraw the contribution.

If the bounty disappears, the confirmation expires, or the player's balance is insufficient, nothing is charged.

## Bounty Audio Audiences (0.1.5)

- the player placing/increasing a bounty hears `bounty_placed`
- the online target receiving that bounty hears `bounty_received`
- when a bounty is claimed, every online player who contributed funds to that bounty hears `bounty_claimed`
- large bounty claims use `bounty_claimed_large` server-wide **instead of** the normal contributor claim sound

The bounty hunter is still paid normally, but the standard claim-confirmation sound belongs to the bounty contributors rather than the hunter.

## Large Claim Audio Finalization (0.1.5)

Normal and large bounty claim sounds are mutually exclusive. Normal claims notify online bounty contributors; large claims replace that sound with the single server-wide End Portal celebration so contributors do not hear two claim sounds at once.

## Migration compatibility

Legacy API, permissions, placeholders, milestone IDs and bounty records remain supported. Back up both data directories before migration. Existing data is copied without overwriting files; do not run both JARs.

## Seasons integration (modern build)

Clears active bounties and pending increases; claim history and lifetime totals retained.

Use only on a disposable staging server until full integration testing passes.
