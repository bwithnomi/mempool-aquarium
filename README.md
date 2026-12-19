# Mempool Aquarium

Pending Ethereum transactions swim across a tank as fish, sized by the ETH they move. Transfers of 10 ETH or more are whales, and a fish gets eaten when its transaction lands in a block.

It only reads public data: there is no wallet, no contract and nothing to sign.

## How it works

- The page opens a WebSocket to an Ethereum node and subscribes to `newPendingTransactions` (full transaction objects) and `newHeads`.
- Each pending transaction becomes a fish. Size follows the ETH value; colour follows the priority fee, from silver-blue (small tip) to gold (big tip).
- On each new block the page fetches the block's transaction hashes and eats every matching fish.
- The default node is the free public endpoint `wss://ethereum-rpc.publicnode.com`. Any node that supports `eth_subscribe` with `newPendingTransactions` works; set it in the "Water supply" box (it's remembered in the browser).
- If no node can be reached, the tank fills with simulated fish, says so on the placard, and retries the node every 30 seconds.

A public node sees only part of the mempool, so many transactions in each block were never in the tank. The feeding log shows that share per block.

## Run locally

It's a single static file with no build step. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8765
```

## Deploy on Vercel

Import this repository in Vercel as a new project. Leave the framework preset on **Other**, with no build command and no output directory. Every push to the main branch redeploys.

`vercel.json` sets security headers. Its Content-Security-Policy allows WebSocket connections to any `wss:` host so a custom node works; tighten `connect-src` if you only ever use one node.
