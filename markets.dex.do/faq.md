# FAQ

## Buying inference

<details>

<summary><strong>What is markets.dex.do for?</strong></summary>

On markets.dex.do, you can buy access to an AI model to use in Codex CLI, Codex Desktop, or your own app. You choose a model, compare offers from sellers, and buy the number of tokens you need. After the purchase, you use an API key from markets.dex.do to send prompts to the model and receive its responses in your app.

</details>

<details>

<summary><strong>Can I buy access to a model without an AI agent?</strong></summary>

Yes. Sign in to [markets.dex.do](https://markets.dex.do/), choose a model and an offer, fund your Funding Account, and place the order in the web app. For a walkthrough, see [How to Buy AI Inference on DEX.DO](documentation/how-to-buy-ai-inference-on-dex.do.md).

</details>

<details>

<summary><strong>How many tokens are in a tick?</strong></summary>

**One tick equals 1 million tokens.** When you buy inference, you choose the quantity and the maximum price per tick. For example, buying 5 million tokens at up to 2 SHELL per tick gives you an order budget of 10 SHELL before fees and the buyer bond.

</details>

<details>

<summary><strong>What do the letters in the order book’s Type column mean?</strong></summary>

| Type | Meaning | Can I buy this offer? |
| --- | --- | --- |
| No letter | Regular limit order | Yes, in full or in part. |
| **A** | All-or-none | Yes, if you buy the full amount in one deal. |
| **P** | Post-only | Yes, once the offer appears in the order book. |
| **T** | Trusted Execution Environment (TEE). The offer specifies a protected environment for inference. | Currently unavailable. |
| **S** | Subscription | Currently unavailable. |
| **?** | Unknown type. The dashboard cannot identify all the rules for this offer. | Unavailable. |

An offer can show more than one letter. For example, **A P** on a 10-tick offer means the seller posted it to the book and you must buy all 10 ticks in one deal.

</details>

<details>

<summary><strong>What are the taker fee reserve and the buyer bond?</strong></summary>

The **taker fee reserve** covers the marketplace fee when you buy from an existing sell order. For an order budget of 20 SHELL, the 2.5% fee reserve is **0.5 SHELL**. Any unused reserve returns to your Trading Wallet when the deal settles.

The **buyer bond** is a deposit equal to twice the price of one tick. At 2 SHELL per tick, the bond is **4 SHELL**. The full bond returns to your Trading Wallet under normal settlement. A dispute or breach of the deal terms can reduce the amount returned.

</details>

<details>

<summary><strong>Can I test the seller’s connection before buying?</strong></summary>

No. The seller’s connection details become available after purchase. Once the slot is **Ready**, you can [check the connection from Pools](documentation/how-to-buy-ai-inference-on-dex.do.md#how-do-i-check-the-connection-to-a-seller). If the seller stops responding, you can [stop the deal for that slot](documentation/how-to-buy-ai-inference-on-dex.do.md#how-can-a-buyer-close-an-order).

</details>

## Wallets and funding

<details>

<summary><strong>What’s the difference between a Funding Account and a Trading Wallet?</strong></summary>

You add SHELL to your **Funding Account** and select it as the payment source when you buy a model. On your first purchase, DEX.DO creates your **Trading Wallet**. Your Funding Account covers the order, any required wallet top-up, and the one-time wallet setup fee.

The same Trading Wallet pays for inference across your purchased models and receives any refunds after a deal settles. It keeps two balances.

* **Trading balance** holds SHELL for payments to inference sellers.
* **Fuel balance** covers blockchain transaction fees.

Your Funding Account is linked to your gosh.ai account. To create another Funding Account, sign in to [gosh.ai](https://gosh.ai/) and click **Create Sub Account**.

</details>

<details>

<summary><strong>Where can I connect my wallet after signing in with Google?</strong></summary>

Open **Spendable balance** in the lower-left corner of the dashboard, or click the wallet icon. Under **Funding account**, click **All funding accounts** to connect your wallet and add funds.

</details>

<details>

<summary><strong>Why is gosh.ai asking me to create a Funding Account when I already have one?</strong></summary>

Check which account you used to sign in to markets.dex.do. Sign in to [gosh.ai](https://gosh.ai/) with that same account to see your existing Funding Account.

</details>

<details>

<summary><strong>Why does Acki Nacki Wallet show <code>NonExist</code> when I send SHELL to my new Funding Account?</strong></summary>

This is expected for a new Funding Account. DEX.DO deploys the account after it receives your deposit.

1. Check that the recipient address and the full SHELL amount match those shown in **Deposit from Wallet**.
2. If **Auto-convert to VMSHELL** appears, leave it unchecked.
3. Click **Continue** to proceed with the transfer.

</details>

<details>

<summary><strong>What should I do if my crypto payment needs review?</strong></summary>

If the dashboard says your crypto payment needs review, select **Contact support** on the purchase screen and share the **Invoice ID** shown there.

</details>

<details>

<summary><strong>Where can I see my Trading Wallet transactions and refunds?</strong></summary>

Open **Spendable balance** in the lower-left corner of the dashboard and click the **Trading wallet** balance. **Activity** shows recent transactions, including deposits, transfers, funds reserved for purchases, collateral, and refunds.

For the full history, click **View full activity** and select the **Trading wallet** filter. Click a transaction to see its amount and details.

**Confirmed** means the movement was recorded and the transaction succeeded. **Recorded** means the movement was recorded even though the transaction failed. Open the transaction and check **Execution** for its outcome (**Succeeded** or **Failed**).

</details>

## Order status, changes, and refunds

<details>

<summary><strong>What does my order status mean?</strong></summary>

Open **Payment History** and select your purchase to see its status and details.

| Status | What it means |
| --- | --- |
| **Payment pending** | Your payment is awaiting confirmation. |
| **Queued** | Your purchase is waiting to be processed. |
| **Funding** | The service is preparing funds in your Trading Wallet for the purchase. |
| **Processing** | The service is setting up your deal. |
| **Successfully paid** | Your purchase succeeded. Open **Pools** and expand the model to see which slots are ready to accept requests. |
| **Partially ready** | Some inference slots in your order are already accepting requests. |
| **Updating** | An inference slot is being updated. |
| **On hold** | Your order needs attention. See [what to check](#my-order-is-on-hold-what-should-i-do). |
| **Closing** | The deal is being closed. |
| **Filled** | The order has ended. This status also appears when an order is stopped or replaced. |

</details>

<a id="my-order-is-on-hold-what-should-i-do"></a>

<details>

<summary><strong>My order is on hold. What should I do?</strong></summary>

Open **Payment History** and select the purchase marked **On hold**. Check **Reason** or **Transfer reason** if shown, and follow the instructions in the panel. If you need help resolving the issue, contact [support](https://t.me/dexdo_ai/3477) and include the **Request ID**.

</details>

<details>

<summary><strong>Does purchased inference expire?</strong></summary>

Regular tick purchases have **no fixed expiration date**. You can use the tokens while the deal is open, until you use up the purchased amount.

Either you or the seller can close the deal early. At settlement, the seller receives the payment owed and the refundable part of their bond. Any remaining buyer funds return to your **Trading Wallet** after usage, fees, and any deductions under the deal terms.

</details>

<a id="what-happens-to-my-unused-tokens-if-i-buy-the-same-model-again"></a>

<details>

<summary><strong>What happens to my unused tokens if I buy the same model again?</strong></summary>

A new order for the same model closes your current deal. Unused tokens do not carry over. If you have **2 million tokens left** and buy **5 million more**, you’ll have **5 million tokens** when the new deal starts. Access may pause briefly during the switch.

After the previous deal settles, any remaining funds return to your **Trading Wallet** in SHELL, minus applicable deductions. You can find the refund under **Spendable balance → Trading wallet → Activity**.

</details>

## Using models and API keys

<details>

<summary><strong>How do I send my first request after buying a model?</strong></summary>

1. Open **Inference keys**. On a new account, select the **All current and future models** key created with your first purchase. If you already have keys, select an active one that includes your model. Click **Copy** next to **API key**.
2. Use the key to configure [Codex CLI](documentation/how-to-set-up-codex-cli.md) or [Codex Desktop](documentation/how-to-set-up-codex-desktop.md).
3. Open **Pools** and expand your model. Once at least one slot shows **Ready**, send a prompt from your configured client.

</details>

<details>

<summary><strong>What does my slot status mean in Pools?</strong></summary>

Each slot is a connection through which DEX.DO can send requests to a seller for your model. The count next to the model shows how many slots are ready. For example, **1/2 Ready** means you can already send requests through one of the two planned slots. Expand the model to see each slot’s status.

| Slot status | What to do |
| --- | --- |
| **Pending** or **Starting** | The slot is waiting for setup or starting up. Wait for **Ready**. |
| **Ready** | You can send requests to this model using an active API key with access to it. |
| **Updating** | Wait for the update to finish. Other ready slots can still accept requests. |
| **Exhausted** | The slot has used up its purchased inference. If you need more, check the available offers in **Markets**. |
| **On hold** or **Unavailable** | Expand the slot’s model and check **Reason / next step** for the cause and any action to take. |
| **Reconciliation required** | Contact [support](https://t.me/dexdo_ai/3477) to check the existing deal. |
| **Closing** or **Deal closed** | The deal for this slot is ending or has ended. Check your Trading Wallet for any funds returned after settlement. |

**Seller status** shows the result of a separate connection test. For example, **Not tested** means the connection has yet to be tested. See [seller connection results](documentation/how-to-buy-ai-inference-on-dex.do.md#how-do-i-check-the-connection-to-a-seller).

</details>

<details>

<summary><strong>My API key is active. Why can’t I use the model?</strong></summary>

1. Open **Inference keys** and select the key your app uses. **Active** means the key can authorize requests. If it shows **Revoked**, configure your app with an active key.
2. Under **Models**, check that the key includes the model you’re calling and that your app uses the exact model ID shown. If the model is missing, select a key that includes it or use **Edit models** to grant access.
3. Check the status beside the model. **Ready** means a slot can accept requests. **No slot available** means the dashboard found no slot for this model. Check the purchase in **Payment History**. **Availability unknown** means the dashboard could not confirm the current state. Open **Pools** and refresh to check again.

</details>

<details>

<summary><strong>Can I use multiple purchased models with one API key?</strong></summary>

Yes. In **Inference keys**, you can use either kind of key with Codex CLI or Codex Desktop.

* **Shared key.** On a new account, your first purchase creates a key labeled **All current and future models**. Use the same key for additional models once they are ready.
* **Restricted key.** To give an application access only to certain models, select **Create API key** → **Selected models** and choose them. Later purchases keep this selection. To update it, open the key and select **Edit models**.

If you already have an order for the model you’re buying, see [what happens when you buy the same model again](#what-happens-to-my-unused-tokens-if-i-buy-the-same-model-again).

</details>

<details>

<summary><strong>Where can I check my token usage and remaining SHELL?</strong></summary>

Open **Inference keys**, select an active API key, and scroll to **Usage**.

* **Remaining** shows the SHELL available for inference requests.
* **Total tokens** includes **Uncached input tokens**, **Output tokens**, **Cache read tokens**, and **Cache write tokens**. Each count is shown separately, so you can see how much of your usage came from reading or writing cached input.
* **Cost** shows the SHELL spent over the selected period.

You can view requests, tokens, and costs for today or for all time, and see a breakdown by model or day. Click **Refresh** to update the statistics.

</details>

<details>

<summary><strong>How can I check my connection to the seller?</strong></summary>

Open **Pools**, expand your model, and click **Connection details** under **Seller status**. **Last checked** shows when the last test finished. A result of **OK** means the model responded successfully.

To run another test, the slot must be **Ready** and have an active deal. Click **Test connection**. The test uses purchased tokens and can take up to five minutes. If it fails, check the **Seller connection** window for details.

</details>

<details>

<summary><strong>How can I give my app’s users access to purchased models?</strong></summary>

Keep your API key on your backend. Have users sign in to your app, then use a backend proxy to check each user’s permissions, forward authorized requests to markets.dex.do with your key, and return the model’s response.

{% hint style="info" %}
To see how many requests a slot can handle at the same time, open **Pools**, expand the model, and read **Max concurrency** for that slot. You can also find it under **Connection details**. \
All users whose requests go through the same slot share this limit. Idle sessions do not count toward it. A streaming request occupies one spot until the response ends.
{% endhint %}

</details>
