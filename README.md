# Agent-to-agent price negotiation on Shopify

Two AI agents haggle over the price of a product in a real Shopify store. One buys and one sells. The AI only proposes moves: ordinary Python code decides what is allowed, keeps the seller's minimum price secret, and creates the discount. A person always completes the payment.

The repo also includes a comparison of how well Claude, GPT and Gemini negotiate.

A real run, with the messages shortened:

```text
BUYER offer $720    I'm interested in the daybed for a small guest room...
SELLER counter $950 To be upfront, the listing describes it only briefly...
BUYER offer $780    Since the dimensions aren't available...
SELLER counter $920
BUYER offer $830
SELLER counter $900
BUYER offer $860
SELLER counter $885
BUYER offer $872    As a final offer...
SELLER accept $872  $872 it is.

DEAL at $872, code SIMULATED-DAYBED-3E8C7FD5 ($128 off)
```

## How it works

```text
Shopper's request
      │
Buyer agent (Claude) ── searches the store, decides offers, never exceeds the limit
      │  offers over MCP
Seller server ── seller agent (Claude) proposes accept / counter / reject
      │          seller_rules.py checks every move before it is sent
      │          the $850 minimum is never put in any prompt
Discount code ── created by code, only for a price that passed the checks
      │
Shopify checkout link ── a person pays
```

**The AI is never trusted with:**
- **The seller's minimum price.** The seller agent is only told whether it may accept the current offer, never the number itself.
- **The final price.** It is checked again before any discount is made, and the buyer's code refuses any price above the shopper's limit.
- **The discount amount.** Shopify's checkout total is compared with the agreed price, and the link is withheld if they differ.
- **Payment.** It stays with the person.

## Try it

You need Python 3.11 or newer. It was tested on 3.14.

```bash
git clone https://github.com/asusarla/ecomm-agent-negotiations.git
cd ecomm-agent-negotiations
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

Pick a path below. Each one needs more setup than the one before.

### 1. Run the tests (free, no accounts)

```bash
python -m unittest test_negotiation test_evaluation
```

These check the price rules, the scoring and the scripted opponents without calling any AI or Shopify. Run the two modules by name: the other `test_*.py` files are scripts that call a real store.

### 2. Compare the AI models (no Shopify needed)

The comparison is simulated and never touches a store. Add the keys for the models you want to compare to `.env`. For Claude, you can sign in with `ant auth login` instead of using a key.

See how much work a run involves without spending anything:

```bash
python -m evaluation.run --dry-run
```

Then try one model with one repeat:

```bash
python -m evaluation.run --models claude-sonnet-5-5 --repeats 1 --max-cost 1
```

Or all three:

```bash
python -m evaluation.run --repeats 1 --max-cost 3
```

Before starting, it sends one test request per model, so problems with keys or billing show up first. It stops starting new work at `--max-cost` US dollars. A one-repeat run of all three models cost about $2 in December 2026. Results go to `eval_results/<date-time>/report.md`.

Gemini's free tier allows only about 20 requests a day for this model, which isn't enough. Turn on billing first.

### 3. Run the negotiation demo (needs a Shopify store)

You need:
- **A Shopify development store** that answers Shopify's agent shopping (UCP) requests at `https://<store>.myshopify.com/api/ucp/mcp`.
- **A product titled "Nordic Solid Oak Daybed", priced at $1,000 and in stock.** The seller's prices live in `seller_rules.py`, and the demo stops if the store's price differs.
- **Claude access:** run `ant auth login`, or set `ANTHROPIC_API_KEY`.

In `.env`, set `SHOPIFY_SHOP` and `SHOPIFY_PRODUCT_ID`. Then run:

```bash
python run_negotiation.py
```

Discount codes are **simulated** unless you add `--live`, and nothing is bought.

Other options:

```bash
python run_negotiation.py --buyer rules --seller rules
```

```bash
python run_negotiation.py --max-price 880 --request "A solid wood daybed under \$880"
```

The first uses the original fixed rules instead of AI, so no Claude access is needed. The second gives the buyer a different limit and request.

### 4. Create a real discount and checkout (`--live`)

Only use a development store. This creates a real discount code in Shopify and returns a checkout link where you complete a test payment.

1. Create a custom app in the store with the `write_discounts` scope.
2. Set `SHOPIFY_CLIENT_ID` and `SHOPIFY_CLIENT_SECRET` in `.env`.
3. Run:

```bash
python run_negotiation.py --live
```

Each live run leaves a discount code, and possibly an unpaid checkout, in the store. Delete them from the Shopify admin afterwards.

## What's in the repo

| File | Purpose |
|---|---|
| `run_negotiation.py` | Runs one purchase end to end: request, product, negotiation, checkout |
| `buyer_llm.py` | Buyer agent: understands the request, picks the product, makes offers |
| `negotiation_server.py` | The seller's MCP server: sessions, checks, discount creation |
| `seller_llm.py` | Seller agent: proposes accept, counter or reject |
| `seller_rules.py` | Seller prices and move checks. Plain code, no AI |
| `shopify_checkout.py` | Store search, cart and checkout, plus the discount check |
| `seller_mcp.py` | Creates the Shopify discount (used with `--live`) |
| `agent_llm.py` | Shared Claude request code |
| `evaluation/` | The model comparison: prompts, scenarios, scoring, report |
| `test_negotiation.py`, `test_evaluation.py` | Offline tests |
| `seller_agent.py`, `apply_discount.py`, `update_checkout.py`, other `test_*.py` | The original rules-only demo and store connection scripts |

Each demo run is saved in `runs/`, including the seller's private log. Comparison results are saved in `eval_results/`. Neither folder is committed.

## Settings

| Variable | Needed for |
|---|---|
| `ANTHROPIC_API_KEY` | Claude, unless you used `ant auth login` |
| `OPENAI_API_KEY`, `GEMINI_API_KEY` | Comparison only |
| `SHOPIFY_SHOP` | Demo: the store subdomain, without `.myshopify.com` |
| `SHOPIFY_PRODUCT_ID` | Demo: for example `gid://shopify/Product/123` |
| `SHOPIFY_CLIENT_ID`, `SHOPIFY_CLIENT_SECRET` | `--live` only |
| `SHOPIFY_API_VERSION` | `--live` only. Default `2026-10` |
| `BUYER_MODEL`, `SELLER_MODEL` | Optional. Default `claude-opus-5-5` |

## Model comparison

`evaluation/` tests Claude Sonnet 5.5, GPT-6.2 Sol and Gemini 4 Hydrogen with identical instructions and the same scenarios:
- **Single decisions:** 28 moments from a negotiation, with the sensible answers written down beforehand.
- **Full negotiations** against fixed scripted opponents, in four price setups, including one where no deal is possible.
- **Head-to-head** negotiations between the models.

Scores use fixed formulas, not an AI judge. The report covers four questions: is each model effective, consistent, commercially sensible, and practical (speed and cost)? It only names a leader when the models' likely ranges don't overlap.

A one-repeat pilot found no overall leader. Claude did best as a buyer, and all three made sensible decisions almost every time. One repeat can't measure consistency, so treat this as preliminary.

## Known limitations

- **The seller can learn its minimum by trial and error.** When the rules block a counter as too low, the seller agent can try higher until one is accepted. The number is still never shown to the buyer.
- **Simulated by default.** `--live` with a real discount code has had little testing.
- **One product.** The prices and listing are fixed for the demo daybed.
- **Model names and prices** in `evaluation/providers.py` were checked in December 2026. Check them again before a new study.
