# Crypto Boost Bot — Bot specification

**Archetype:** custom

**Voice:** professional and concise — write every user-facing message, button label, error, and empty state in this voice.

A Telegram bot that pools user crypto funds, executes automated daily trading, tracks real-time balances and profits, and enables instant withdrawals with a 5% profit fee. Users can link wallets and save withdrawal addresses without KYC requirements.

> This is the complete contract for the bot. Implement EVERY entry point, flow, feature, integration, and edge case below. The completeness review checks the bot against this document after each build pass.

## Primary audience

- cryptocurrency traders
- decentralized finance users
- Telegram bot users

## Success criteria

- User can contribute funds to boost pool
- Bot displays real-time earnings and balances
- Withdrawals execute with 5% fee calculation
- Users can save up to 10 favorite withdrawal addresses

## Entry points

Every feature must be reachable from the bot's command/button surface (button-first; only /start and /help are slash commands).

- **/start** (command, actor: user, command: /start) — Open main menu with balance and earnings summary
- **Link Wallet** (button, actor: user, callback: wallet:link) — Add external wallet identifier to account
  - inputs: wallet identifier
  - outputs: wallet confirmation
- **Boost** (button, actor: user, callback: boost:start) — Initiate fund contribution to boost pool
  - inputs: amount, source selection
  - outputs: deposit address, transaction confirmation
- **Withdraw** (button, actor: user, callback: withdraw:start) — Request withdrawal from boost pool
  - inputs: withdrawal address, amount
  - outputs: fee breakdown, net payout calculation

## Flows

### onboarding
_Trigger:_ /start

1. Display balance and earnings
2. Prompt to link wallets
3. Prompt to save withdrawal addresses

_Data touched:_ User, WalletLink, FavoriteAddress

### boost_contribution
_Trigger:_ boost:start

1. Request contribution amount
2. Generate deposit address
3. Confirm funds received

_Data touched:_ BoostPool, Transaction

### withdrawal_request
_Trigger:_ withdraw:start

1. Select withdrawal address
2. Calculate available amount
3. Show fee breakdown
4. Confirm and execute transfer

_Data touched:_ BoostPool, Transaction, FavoriteAddress

### daily_reporting
_Trigger:_ daily:report

1. Generate 24h trading summary
2. Display profit/loss metrics

_Data touched:_ EarningsReport

## Data entities

Durable data (must survive a restart) uses the toolkit's persistent store, never in-memory maps.

- **User** _(retention: persistent)_ — Telegram user account metadata
  - fields: telegram_id, linked_wallets, favorite_addresses
- **WalletLink** _(retention: session)_ — Reference to user's external wallet
  - fields: user_id, wallet_id, timestamp
- **BoostPool** _(retention: persistent)_ — Aggregated funds available for trading
  - fields: user_id, total_balance, available_balance
- **FavoriteAddress** _(retention: persistent)_ — Saved withdrawal addresses with labels
  - fields: user_id, label, address
- **Transaction** _(retention: persistent)_ — Record of fund movements and trades
  - fields: user_id, type, amount, timestamp, status
- **EarningsReport** _(retention: persistent)_ — Daily/weekly profit tracking
  - fields: user_id, period, profit_amount, fee_amount

## Integrations

- **Telegram** (required) — Bot API messaging
- **Crypto Exchange API** (required) — Automated trading execution
Call external APIs against their real contract (correct endpoints, ids, params); credentials from env. Do not fake responses.

## Owner controls

- Adjust fee rates
- View withdrawal queue
- Generate invite links

## Notifications

- Deposit confirmation with amount
- Daily trading summary with performance metrics
- Withdrawal completion with net amount

## Permissions & privacy

- No KYC data stored
- User wallets remain under their control
- Bot only stores address references and transaction metadata

## Edge cases

- Multiple simultaneous withdrawal requests
- Failed trade execution during market volatility
- Withdrawal address selection when favorites exceed 10

## Required tests

- End-to-end withdrawal flow with fee calculation
- Daily earnings report display accuracy
- Wallet linking and reference validation

## Assumptions

- Bot uses platform-generated deposit addresses instead of direct wallet transfers
- Fee rate remains fixed at 5% unless owner updates it
- Invite link access is public by default
