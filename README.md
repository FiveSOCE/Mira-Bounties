
## Version-specific source branches

- **Modern Paper 1.21.11 and newer:** [main](https://github.com/FiveSOCE/Mira-Bounties/tree/main) (existing implementation, retained unchanged).
- **Legacy Paper 1.18.2 / Java 17:** [compat/1.18.2](https://github.com/FiveSOCE/Mira-Bounties/tree/compat/1.18.2) (migration branch, with an automated compile check).

**Important:** The legacy branch explicitly targets the Paper 1.18.2 API, but runtime support and working release downloads are **not yet verified**. Do not substitute the modern JAR for the legacy version. The build workflow must pass and 1.18.2 server testing must be completed before this can be marked a supported release.

# MiraBounties

## Download

**Latest compatibility release: v0.1.6**

[**Download MiraBounties-0.1.6.jar**](https://github.com/FiveSOCE/Mira-Bounties/releases/download/v0.1.6/MiraBounties-0.1.6.jar)

[View all releases](https://github.com/FiveSOCE/Mira-Bounties/releases)

## Requirements / Dependencies

- Paper 1.21.11
- Java 21
- Vault
- A Vault-compatible economy provider
- PlaceholderAPI optional
- MiraCore 0.2.0 or newer
- MiraLeaderboards optional integration
- MiraNPC optional integration
- MiraCosmetics optional for centralized audio effects

## How MiraBounties Works

Bounties are persistent money rewards attached to player targets. Multiple players can contribute to the same bounty, with configurable minimum/maximum contribution limits and optional contribution expiry/refunds. When a valid player kill occurs, the accumulated bounty is paid to the killer and removed from the target. High-value posts and claims can be broadcast server-wide. Bounty data is stored in `plugins/MiraBounties/bounties.yml`.

v0.1.1 makes MiraBounties the single bounty authority for the Mira suite. Claims are written to persistent history, hunters accumulate claim counts and money-claimed totals, and `/bounty hunters` plus `/bounty history [player]` expose that data directly. MiraCore records bounty posts/claims/admin changes in the audit trail and awards first-claim/high-value-claim milestones. Expired contribution refunds are now retained for retry if the economy refund fails instead of silently discarding money.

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

## Permissions

| Permission | Default | What it does |
| --- | --- | --- |
| `mirabounties.use` | Everyone | Allows normal bounty viewing and use. |
| `mirabounties.post` | Everyone | Allows posting/contributing money to bounties. |
| `mirabounties.admin` | OP | Allows administrative bounty management. |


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

Before any money moves, MiraBounties shows the target, existing bounty, amount being added and resulting new total. `/bounty confirm` must be used within the configured confirmation window before Vault is asked to withdraw the contribution.

If the bounty disappears, the confirmation expires, or the player's balance is insufficient, nothing is charged.


## Bounty Audio Audiences (0.1.5)

- the player placing/increasing a bounty hears `bounty_placed`
- the online target receiving that bounty hears `bounty_received`
- when a bounty is claimed, every online player who contributed funds to that bounty hears `bounty_claimed`
- large bounty claims use `bounty_claimed_large` server-wide **instead of** the normal contributor claim sound

The bounty hunter is still paid normally, but the standard claim-confirmation sound belongs to the bounty contributors rather than the hunter.


## Large Claim Audio Finalization (0.1.5)

Normal and large bounty claim sounds are mutually exclusive. Normal claims notify online bounty contributors; large claims replace that sound with the single server-wide End Portal celebration so contributors do not hear two claim sounds at once.
