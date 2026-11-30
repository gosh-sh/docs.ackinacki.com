# How to Buy AI Inference on DEX.DO

Sign up for [markets.dex.do](https://markets.dex.do/), fund your **Funding Account** with [SHELL](../../glossary.md#shell), buy access to a model, and configure a Codex CLI profile. This guide uses the `gpt-6.1-sol` model.

{% embed url="https://drive.google.com/file/d/1Av1Kq2u_XTRCrOr5ecpfoEmyNWNQr-aH/view" %}

{% stepper %}
{% step %}
## Sign up for DEX.DO

Go to [markets.dex.do](https://markets.dex.do/), click **Sign in**, and choose a sign-up method.

<figure><img src="../../.gitbook/assets/.gitbookassetsdex-do-sign-in.png" alt="Sign in button on DEX.DO"><figcaption><p>Sign in from the Markets page.</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/.gitbookassetsdex-do-sign-in-options.png" alt="DEX.DO sign-in options" width="188"><figcaption><p>Choose a DEX.DO sign-in method.</p></figcaption></figure>
{% endstep %}

{% step %}
## Choose a model and an offer

In the left sidebar, open **Markets**. Look for a model whose **Status** shows an amount such as **5M on offer**. This means 5 million tokens are listed for sale. **No offers now** means there are currently no offers to buy. **No trades yet** means the market has no recorded trades. If you see **Reading…**, wait for the order book to load. If it shows **Could not read the book**, refresh the list.

<figure><img src="../../.gitbook/assets/dex-do-buy-markets.png" alt="Markets list with gpt-6.1-sol highlighted"><figcaption><p>The gpt-6.1-sol market highlighted in the model list.</p></figcaption></figure>
{% endstep %}

{% step %}
### Review the order price and top-up amount

After you enter the number of tokens and the maximum price per tick, review the **Order price breakdown**. \
In this example, you’re buying **10 million tokens (10 ticks)** at a maximum price of **2 SHELL per tick**. Check the current offer’s price when placing your order.

<table data-header-hidden><thead><tr><th width="166.75006103515625"></th><th width="136.29998779296875" align="center"></th><th></th></tr></thead><tbody><tr><td>Item</td><td align="center">Amount (SHELL)</td><td>What it covers</td></tr><tr><td><strong>Order budget</strong></td><td align="center">20 </td><td>The budget for inference, calculated as 10 ticks × 2 SHELL.</td></tr><tr><td><strong>Taker fee reserve</strong></td><td align="center">0.5 </td><td>2.5% of the order budget, set aside to cover the marketplace fee when you buy from an existing sell order.</td></tr><tr><td><strong>Buyer bond</strong></td><td align="center">4 </td><td>A deposit equal to the price of two ticks, held for the duration of the deal.</td></tr><tr><td><strong>Order total</strong></td><td align="center"><strong>24.5</strong> </td><td>The order budget, fee reserve, and buyer bond combined.</td></tr></tbody></table>

When the deal settles, any unused portion of the fee reserve returns to your **Trading Wallet**. If the deal settles normally, the full buyer bond also returns to your wallet. If a dispute arises or the deal terms are breached, part of the bond may be withheld.

#### Review the top-up amount for your first purchase

To make your first purchase on DEX.DO, you’ll need to create a **Funding Account** and deploy a **Trading Wallet**. \
The **Buy** panel shows the **Required credits to deploy wallet and buy tokens** section.

{% hint style="info" %}
**Funding Account -** a SHELL account linked to your [**gosh.ai** ](https://gosh.ai/)account that you use to pay for model access on **markets.dex.do**. It covers the cost of inference, any required **Trading Wallet** top-up, and the wallet setup fee if needed.

**Trading Wallet -** a wallet funded from your **Funding Account** that pays for inference across all your models on DEX.DO. DEX.DO creates it automatically on your first purchase. It holds separate balances for inference payments (**Trading Balance**) and blockchain transaction fees (**Fuel Balance**).
{% endhint %}

Expand **Spendable top-up** and **Fuel reserve** to see how the funds are allocated.

* **Spendable top-up — 142 SHELL.** Of this amount, **24.5 SHELL** covers the current order and **117.5 SHELL** remains available for future purchases. The minimum top-up for your **Trading Wallet**’s spendable balance is **100 SHELL**.
* **Fuel reserve — 258 SHELL.** Of this amount, **250 SHELL** is reserved for **Trading Wallet** network operations and **8 SHELL** goes toward setting up your **Funding Account**.
* **Total credits required amount — 400 SHELL ($4.00).** This is the total amount you need to add. The dollar amount is rounded up to a whole dollar, with a minimum top-up of **$4.00**.

Click **Add credits to deploy wallet and buy** to continue.

<figure><img src="../../.gitbook/assets/dex-do-buy-first-estimate.png" alt="Order price breakdown and the credits a first purchase requires" width="375"><figcaption><p>First purchase estimate with a required top-up of 400 SHELL.</p></figcaption></figure>
{% endstep %}

{% step %}
## Add credits

The **Add credits** dialog opens with the required top-up amount prefilled. Choose how to fund your first purchase.

* **Buy by Card** — buy SHELL by card through Stripe.
* **Crypto payment** — buy SHELL with a supported cryptocurrency through NOWPayments.
* **Deposit from Wallet** — transfer SHELL you already hold in your [Acki Nacki Wallet](https://ackinacki.com/wallet).

### Buy by card

{% stepper %}
{% step %}
Check the amount: **400 SHELL ($4)**, what you get, and the total. VAT is added at checkout. Click **Pay** under the total.

<figure><img src="../../.gitbook/assets/dex-do-buy-add-credits-card.png" alt="Add credits: buy 400 SHELL by card" width="560"><figcaption><p>Buy 400 SHELL by card.</p></figcaption></figure>
{% endstep %}

{% step %}
While the panel shows **Waiting for your payment**, complete the payment in Stripe Checkout. If you see **Checkout closed** after submitting a payment, refresh the purchase status before starting another checkout.

<figure><img src="../../.gitbook/assets/.gitbookassetscard-checkout.png" alt="Example card checkout form"><figcaption><p>Stripe Checkout with card details, billing address, and VAT.</p></figcaption></figure>
{% endstep %}

{% step %}
Follow the progress in the dashboard. After payment on Stripe, DEX.DO delivers the SHELL to your gosh.ai account, creates your Funding Account if needed, and transfers the available SHELL to it. This can take a few minutes. If the panel shows **Purchase needs attention**, follow the action it offers. For example, **Retry the transfer** resumes a transfer after payment. If the panel asks you to contact support, include the **Purchase ID**.

{% hint style="info" %}
The default name for your **Funding Account** is `dexdo-buy`
{% endhint %}

<figure><img src="../../.gitbook/assets/dex-do-buy-buying-shell.png" alt="Progress of a SHELL purchase by card" width="560"><figcaption><p>SHELL delivery in progress after card payment.</p></figcaption></figure>
{% endstep %}

{% step %}
When **SHELL added** appears, your Funding Account **dexdo-buy** holds the SHELL: 400 SHELL minus the 8 SHELL setup. \
Click **Back to buying ticks**.

<figure><img src="../../.gitbook/assets/dex-do-buy-shell-added.png" alt="SHELL added to the dexdo-buy Funding Account" width="560"><figcaption><p>392 SHELL added to the dexdo-buy Funding Account.</p></figcaption></figure>
{% endstep %}
{% endstepper %}

### Crypto payment

{% stepper %}
{% step %}
Select **Crypto payment** and check the prefilled top-up amount. Under **Country of residence**, select your country so the dashboard can show the total including VAT.
{% endstep %}

{% step %}
Under **Cryptocurrency**, choose an available currency. If the list shows several networks for the same currency, select the one you will use for the transfer. If your order is below the minimum for that currency, choose another currency or increase the top-up amount. You can also switch to **Buy by Card**.
{% endstep %}

{% step %}
Review **Total including VAT** in euros. **You pay** shows an estimate in the selected cryptocurrency when one is available.

<figure><img src="../../.gitbook/assets/dex-do-buy-add-credits-crypto.png" alt="Crypto payment form showing the selected currency, total including VAT, and estimated amount to pay" width="560"><figcaption><p>Crypto payment estimate for 400 SHELL using USDC on Ethereum.</p></figcaption></figure>

Select **Continue to crypto payment**. On the NOWPayments page, check the exact amount including fees, the network, the payment details, and the time remaining. Send the exact amount in one transfer before the timer expires. Use the details shown for this payment attempt.
{% endstep %}

{% step %}
Return to the dashboard to follow the payment and SHELL delivery. The status updates automatically. When **SHELL added** appears, check the amount credited to your Funding Account and select **Back to buying ticks** to resume your order.
{% endstep %}
{% endstepper %}

### Deposit from your Acki Nacki Wallet

{% stepper %}
{% step %}
Choose **Deposit from Wallet**. The page asks you to **Send 400 SHELL** and shows a QR code and an address.

* Scan the QR code with the [**Acki Nacki Wallet app**](https://ackinacki.com/wallet): the amount is already filled in.
* Or click **Copy** next to the address and paste it into the recipient field in your wallet.
* On a phone, tap **Pay with AN Wallet** — or the QR code itself — to open the wallet with the amount filled in.

<figure><img src="../../.gitbook/assets/dex-do-buy-deposit-send.png" alt="Deposit from Wallet: QR code, address, and the amount to send" width="560"><figcaption><p>QR code and address for a 400 SHELL deposit.</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/dex-do-buy-deposit-phone.png" alt="Deposit from Wallet on a phone with the Pay with AN Wallet button" width="300"><figcaption><p>Mobile deposit screen with the Pay with AN Wallet button.</p></figcaption></figure>
{% endstep %}

{% step %}
Send the whole amount from your wallet.

At this stage, the **Funding Account** has not yet been deployed, so its address will have the status **`NonExist`**. \
**This is expected behavior.** Once the SHELL transfer is received, the system will automatically deploy the Funding Account and all required contracts.

{% hint style="warning" %}
**If DEV mode** is enabled in your Acki Nacki Wallet, \
**DO NOT** **check the box** to `Auto-convert to VMSHELL`
{% endhint %}

<figure><img src="../../.gitbook/assets/Example transfer of 400 SHELL in the Acki Nacki Wallet app.jpg" alt="Acki Nacki Wallet showing a 400 SHELL transfer to an undeployed address with NonExist status." width="286"><figcaption><p>Acki Nacki Wallet showing NonExist status for the deposit address.</p></figcaption></figure>
{% endstep %}

{% step %}
If setup is waiting for more SHELL, click **Refresh balance** and check the amount still due before sending more. Once the full amount arrives, DEX.DO sets up your main wallet, creates your Funding Account **dexdo-buy**, and transfers the available balance to it.

<figure><img src="../../.gitbook/assets/dex-do-buy-deposit-setup.png" alt="Setting up the main wallet and the Funding Account" width="560"><figcaption><p>Main wallet setup after the SHELL deposit.</p></figcaption></figure>
{% endstep %}

{% step %}
When **Ready** appears, click **Back to buying ticks**.

<figure><img src="../../.gitbook/assets/dex-do-buy-deposit-ready.png" alt="Funding Account ready after the deposit" width="560"><figcaption><p>Deposit complete and ready to return to buying ticks.</p></figcaption></figure>
{% endstep %}
{% endstepper %}

Your Funding Account balance is shown in **Spendable balance** in the lower-left corner. Open it to see your Trading Wallet and Funding Accounts.

In **All funding accounts**, an active account is available for payment and normally has no status badge. During **Setting up**, **Adding funds**, or **Withdrawing**, wait for the operation to finish. If the account shows **Unreachable** or **On hold**, refresh the list and check the account on gosh.ai before using it to pay.

{% hint style="info" %}
To add funds later, select **All funding accounts**.\
To manage your account on gosh.ai, click **Manage on** [gosh.ai](https://gosh.ai/).
{% endhint %}

<figure><img src="../../.gitbook/assets/dex-do-buy-balance-menu.png" alt="Spendable balance menu with the Funding Account, Manage on gosh.ai, and All funding accounts" width="375"><figcaption><p>The dexdo-buy Funding Account in the Spendable balance menu.</p></figcaption></figure>
{% endstep %}

{% step %}
## Buy access to the model

**Back to buying ticks** returns you to the same model with the same order.

Under **Order total**, the line **+ Wallet deploy** shows what deploying your Trading Wallet adds to this first order: 325.5 SHELL — the rest of the 100 SHELL minimum (75.5 SHELL, which stays on your Trading Wallet for future orders) and 250 SHELL of fuel. DEX.DO pays for both from your Funding Account.

Click **Create request**. DEX.DO creates a Trading Wallet when you make your first purchase.

<figure><img src="../../.gitbook/assets/dex-do-buy-create-request.png" alt="Purchase request showing the amount, the price, the order total, and the wallet deploy line" width="375"><figcaption><p>Buy 10 million gpt-6.1-sol tokens at up to 2 SHELL per tick.</p></figcaption></figure>

The purchase continues if you close the panel. **Payment pending** means the transfer is awaiting confirmation. During **Queued for the model**, **Funding the purchase**, or **Setting up the model**, you can follow progress in **Payment History**.

<figure><img src="../../.gitbook/assets/dex-do-buy-buying-ticks.png" alt="Progress of a tick purchase" width="375"><figcaption><p>Model purchase progress from payment to setup.</p></figcaption></figure>

When **Ticks bought** appears, select **Continue to API keys**, or wait for the 10-second countdown. The dashboard opens **Inference keys**. Select an active key that can access the model you bought. If you see **Some slots are ready**, you can already send requests through the ready slots. Open **Pools** and expand the model to see which slots are **Ready**.

<figure><img src="../../.gitbook/assets/dex-do-buy-ticks-bought.png" alt="Ticks bought with the Continue to API keys button and countdown" width="375"><figcaption><p>Ticks bought and ready to continue to API keys.</p></figcaption></figure>

In **Payment History**, a successful purchase shows **Successfully paid**. If it shows **On hold**, open it and check the reason. Under **Transfer**, **confirming** means the transfer is awaiting confirmation, **confirmed** means it went through, and **Not needed** means this purchase required no transfer. If the transfer shows **On hold**, check **Transfer reason**. If you need help, share the **Request ID** with [support](https://t.me/c/3819653418/3477).

<figure><img src="../../.gitbook/assets/dex-do-payment-history-example.png" alt="Payment History showing Successfully paid for a 10-tick gpt-6.1-sol purchase" width="760"><figcaption><p>Payment History showing Successfully paid (test data).</p></figcaption></figure>

{% hint style="info" %}
DEX.DO uses funds from your Funding Account to top up the **Trading balance** and **Fuel balance**. DEX.DO deducts the funds for model access immediately. You can check your balances in **Spendable balance**.
{% endhint %}

<figure><img src="../../.gitbook/assets/dex-do-buy-trading-wallet.png" alt="Trading balance and Fuel balance in the Trading Wallet" width="320"><figcaption><p>Trading Wallet balances for inference and transaction fees.</p></figcaption></figure>
{% endstep %}

{% step %}
## Get an API key

On [markets.dex.do](https://markets.dex.do/), open **Inference keys**. On a new account, your first purchase creates a shared key labeled **All current and future models**. You can keep using that key as more purchased models become ready. Select the key and click **Copy** next to **API key**.

<figure><img src="../../.gitbook/assets/изображение.png" alt="Active shared key labeled All current and future models" width="420"><figcaption><p>An active API key for all current and future models.</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/изображение (1).png" alt="Shared key details with the Copy button next to the masked API key" width="375"><figcaption><p>Copy the shared API key from its details panel.</p></figcaption></figure>

For a key limited to specific models, select **Create API key** → **Selected models**, choose the ready models you want to include, and select **Create API key**. You can also reuse an existing active key that includes your model.

Later purchases keep your existing keys and their permissions. If you deleted your shared key and need another one, select **Create API key** → **Any**. To change which models an existing key can access, open it and select **Edit models**.

Use this key to configure Codex CLI and Codex Desktop.
{% endstep %}

{% step %}
## Configure Codex CLI or Desktop

To start using your purchased model, configure **Codex CLI or Codex Desktop** to connect to DEX.DO.

For step-by-step instructions, see [How to Set Up Codex CLI](how-to-set-up-codex-cli.md) or [How to Set Up Codex Desktop](how-to-set-up-codex-desktop.md)
{% endstep %}

{% step %}
## **View Token Usage**

Open **Inference keys** in the dashboard and select the active API key you want to check. Below the list of models in the API key details, you will find the **Usage** section. It displays your account's usage statistics for the models accessible through the selected API key.

**Total tokens** includes all four token counts shown in **Usage**.

* **Uncached input tokens** — input tokens processed without using the cache.
* **Output tokens** — tokens generated by the model.
* **Cache read tokens** — input tokens read from the cache.
* **Cache write tokens** — input tokens written to the cache.

Open **All activity** to compare **Today** and **All time**, **By model** for a breakdown by model over the last 30 days, or **Daily usage** for a day-by-day breakdown over the last 7 days.
{% endstep %}
{% endstepper %}

## How do I check the connection to a Seller?

After you purchase access to a model, the dashboard automatically tests each new seller connection once the slot is ready. \
You can view the result or run another test from the **Pools** page.

1. Open **Pools**, expand the model, and find the slot you want to check. **Max concurrency** shows how many inference requests this slot can handle at the same time. Under **Seller status**, select **Connection details**.

<figure><img src="../../.gitbook/assets/Open Connection details on the Pools page.jpg" alt="Expanded pool showing Max concurrency and the Connection details button for a ready slot" width="420"><figcaption><p>A ready model slot with Connection details and Max concurrency.</p></figcaption></figure>

2. In **Seller connection**, you can also see the slot’s **Max concurrency**. **Last checked** shows when the last test finished. To run a new test, select **Test connection**.

<figure><img src="../../.gitbook/assets/2 (6).jpg" alt="Seller connection showing the same slot’s Max concurrency and the Test connection button" width="500"><figcaption><p>Seller connection before testing, with Not tested status.</p></figcaption></figure>

3. The slot must be **Ready** and have an active deal. Once the test starts, it can take up to five minutes.

<figure><img src="../../.gitbook/assets/3 (6).jpg" alt="Successful seller connection test with an OK response for the same slot" width="500"><figcaption><p>Seller connection test completed with an OK response.</p></figcaption></figure>

<table data-header-hidden data-search="false"><thead><tr><th width="163.8499755859375"></th><th></th></tr></thead><tbody><tr><td>Seller status</td><td>What it means</td></tr><tr><td><strong>Not tested</strong></td><td>The connection has not been tested yet.</td></tr><tr><td><strong>Queued</strong></td><td>The test is waiting to start.</td></tr><tr><td><strong>Checking…</strong></td><td>The test is in progress.</td></tr><tr><td><strong>OK</strong></td><td>The model returned the expected <code>OK</code> response during the last test.</td></tr><tr><td><strong>Check failed</strong></td><td>The test encountered an error or received an unexpected response. Open <strong>Connection details</strong> to see what happened.</td></tr><tr><td><strong>Result unknown</strong></td><td>The test ended without a confirmed result. You can try again when the slot is ready.</td></tr></tbody></table>

{% hint style="info" %}
**Test connection** sends a request to the model, consuming a small number of tokens purchased for the slot.\
**Refresh** reloads the displayed status without sending a request to the model or consuming tokens.
{% endhint %}

## How can a buyer close an order?

If a seller stops responding, you can stop the deal for the affected slot.

1. Open **Pools**, expand the model, and find the slot you want to stop.
2. Click **Stop deal**. Review the settlement message and click **Stop deal** again to confirm. The button appears for slots with a deal eligible to be stopped.

<figure><img src="../../.gitbook/assets/dex-do-stop-deal-example.png" alt="Pools showing the Stop deal confirmation message and Cancel button for a ready gpt-6.1-sol slot" width="460"><figcaption><p>Stop deal confirmation and settlement message (test data).</p></figcaption></figure>

3. When **Stop requested** appears, refresh **Pools** to follow the closure. The slot shows **Closing** while its deal is closing and **Deal closed** once it has finished.

If the whole purchase is closing, its progress card shows **Closing purchase**. Once all its deals have closed, the card shows **Purchase closed** and **Payment History** shows **Filled**. After settlement and applicable deductions, any remaining funds return to your **Trading Wallet**. To see the refund, open **Spendable balance → Trading wallet → Activity**.
