# Inversal

Pay the machine, not the middleman.

[inversal.xyz](https://inversal.xyz) · [Docs](https://docs.inversal.xyz) · [@inversalxyz](https://x.com/inversalxyz)

## Why we built it

Most AI requests today go through a handful of companies. They pick the models, set the prices, and sit between you and the hardware doing the work. Meanwhile there are plenty of capable GPUs whose owners would happily serve open models, and no simple way for them to get paid for it.

Inversal cuts out the middle. A small program on your computer sends each request straight to an independent machine serving the model you asked for, and pays its owner in USDC on Solana. We don't run the GPUs, we don't relay your traffic, and the protocol fee is 0%.

## How it works

There are two pieces of software, and you only need the one for your side.

The **router** runs on your computer and gives you an OpenAI-compatible address at `http://127.0.0.1:4480/v1`. Anything that already talks to the OpenAI API can use it by changing the base URL. For each request it compares the nodes serving that model on price, speed and track record, picks one, and connects to it directly. It also stops at the daily spending limit you give it.

The **node** sits in front of the model server a GPU owner already runs: vLLM, SGLang, Ollama or llama.cpp. The owner chooses which models to list and what to charge per million tokens, and keeps everything they earn.

Payment uses **tabs**. When your router first uses a node, your wallet deposits some USDC into a Solana program, not with the node and not with us. After every answer your computer signs the new running total, which costs nothing and touches no chain. The node redeems the latest total whenever it likes, and anything you didn't spend comes back to you when the tab closes. You can lose at most what you deposited, and a node can lose at most one unpaid answer.

On a normal route the node has to read your prompt to answer it, so it's worth choosing nodes you're comfortable with. What it never gets is your name or email, and Inversal never sees the prompt at all. Prompts and answers never go on-chain; the chain only records tabs opening, being redeemed and closing.

## Try it

```bash
npm install -g inversal
inversal router --daily-limit 5
```

The first run asks which wallet to pay from. After that, point your tools at the router:

```python
from openai import OpenAI

client = OpenAI(base_url="http://127.0.0.1:4480/v1", api_key="local")

reply = client.chat.completions.create(
    model="llama-3.3-70b",
    messages=[{"role": "user", "content": "Explain payment channels in two sentences."}],
)
print(reply.choices[0].message.content)
```

Streaming, tool calls and the usual parameters work the way you'd expect. The [quickstart](https://docs.inversal.xyz/quickstart) goes through wallets, limits and closing tabs.

## Run a node

If you have a GPU and a model server, you can be on the network in a few minutes:

```bash
inversal node init    # creates the node's own key, so your main wallet stays offline
inversal node list    # publishes your models and prices
inversal node start
```

There's no approval step, no minimum stake and no revenue share. Customers' routers find you on price and track record, and a steady record brings more traffic over time. [Running a node](https://docs.inversal.xyz/nodes/running-a-node) covers TLS, pricing and payouts.

## Repositories

- **[inversal-smart-contracts](https://github.com/inversalxyz/inversal-smart-contracts)** is the `inversal` Solana program, written in Rust with Anchor. It holds each tab's USDC in a vault of its own, pays nodes against the totals customers sign, and returns whatever is left. Node listings, $INVERSAL bonds and burn pledges live here too. It takes no fee and has no admin account, so nobody can move a deposit anywhere except to the node that earned it or back to the customer.
- **[inversal-platform](https://github.com/inversalxyz/inversal-platform)** is the website and the web app at inversal.xyz, where you can chat with models, see your jobs and set up a node.
- **[inversal-docs](https://github.com/inversalxyz/inversal-docs)** is the source for docs.inversal.xyz. If something in the docs is wrong or unclear, an issue or a pull request there is the quickest way to get it fixed.

## Getting in touch

For bugs and ideas, open an issue on the repository it relates to. If you think you've found a security problem, please email contact@inversal.xyz instead of posting it publicly, and we'll get back to you. For everything else, find us on X at [@inversalxyz](https://x.com/inversalxyz).
