# Copycat

A memecoin copy-trading bot for Solana that runs on your own Mac.

**Download:** see [Releases](../../releases/latest). Apple-chip Macs (M1 or newer).

## What it does
- Watches the live trades of top FOMO traders (via StalkChain) and copies their Solana memecoin buys.
- Checks each coin first: LarpCheck verdict, on-chain safety (holders, liquidity, mint/freeze authority, real vs bot volume), coin age, a buy-and-sell-back quote, and Froth's market mood.
- Trades through Jupiter with small sizes, quick exits and a hard loss limit you choose.
- Shows everything on a dashboard, with Mac notifications for every buy and sell.

## Setup
1. Download the `.dmg`, drag **Copycat** to Applications, then right-click it → **Open** → **Open** (the app is not signed by Apple).
2. On first launch, enter your keys. Each field links to where to get it:
   - a Solana wallet private key: use a wallet that holds only what the bot may trade;
   - a StalkChain API key: your plan must include the live trade feed;
   - a LarpCheck API key (free).
3. Keys stay on your Mac, encrypted in your Keychain.
4. It starts in **practice mode**. Turn on "Trade with real money" in Settings when you are ready.

The bot runs only while the app is open and the Mac is awake. Closing the lid pauses it until the Mac wakes.

## Warning
Memecoins are extremely risky and can go to zero in minutes. The bot can and will lose money. Nothing here is financial advice. Use only money you can afford to lose.
