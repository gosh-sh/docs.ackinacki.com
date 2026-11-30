# How to Buy AI Inference on DEX.DO

Sign up for [markets.dex.do](https://markets.dex.do/), fund your **Funding Account** with [SHELL](../../glossary.md#shell), buy access to a model, and configure a Codex CLI profile. This guide uses the `gpt-6.1-sol` model.

{% embed url="https://drive.google.com/file/d/1Av1Kq2u_XTRCrOr5ecpfoEmyNWNQr-aH/view" %}

{% stepper %}
{% step %}
## Sign up for DEX.DO

Go to [markets.dex.do](https://markets.dex.do/), click **Sign in**, and choose a sign-up method.

![Sign in button on DEX.DO](../../.gitbook/assets/.gitbookassetsdex-do-sign-in.png)

<img src="../../.gitbook/assets/.gitbookassetsdex-do-sign-in-options.png" alt="DEX.DO sign-in options" width="188">
{% endstep %}

{% step %}
## Choose a model and an offer

In the left sidebar, open **Markets**. Look for a model whose **Status** shows an amount such as **5M on offer**. This means 5 million tokens are listed for sale. **No offers now** means there are currently no offers to buy. **No trades yet** means the market has no recorded trades. If you see **Reading…**, wait for the order book to load. If it shows **Could not read the book**, refresh the list.

![Markets list on DEX.DO](../../.gitbook/assets/dex-do-buy-markets.png)
{% endstep %}

{% step %}
### Review the order price and top-up amount

After you enter the number of tokens and the maximum price per tick, review the **Order price breakdown**. \
In this example, you’re buying **10 million tokens (10 ticks)** at a maximum price of **2 SHELL per tick**.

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

<img src="../../.gitbook/assets/dex-do-buy-first-estimate.png" alt="Order price breakdown and the credits a first purchase requires" width="375">
{% endstep %}

{% step %}
## Add credits

The **Add credits** dialog opens with the required top-up amount prefilled. Choose **Buy by Card** to pay by card, or select **Deposit from Wallet** if you have SHELL in your [**Acki Nacki Wallet**.](https://ackinacki.com/wallet)

### Buy by card

{% stepper %}
{% step %}
Check the amount: **400 SHELL ($4)**, what you get, and the total. VAT is added at checkout. Click **Pay** under the total.

<img src="../../.gitbook/assets/dex-do-buy-add-credits-card.png" alt="Add credits: buy 400 SHELL by card" width="560">
{% endstep %}

{% step %}
While the panel shows **Waiting for your payment**, complete the payment in Stripe Checkout. If you see **Checkout closed** after submitting a payment, refresh the purchase status before starting another checkout.

![Example card checkout form](../../.gitbook/assets/.gitbookassetscard-checkout.png)
{% endstep %}

{% step %}
After payment, allow a few minutes for **Preparing your gosh.ai account**, **Delivering SHELL to your gosh.ai account**, and **Adding SHELL to dexdo-buy**. On your first purchase, you may also see **Creating your funding account**. If the panel shows **Purchase needs attention**, follow the action it offers. For example, **Retry the transfer** resumes a transfer after payment. If the panel asks you to contact support, include the **Purchase ID**.

{% hint style="info" %}
The default name for your **Funding Account** is `dexdo-buy`
{% endhint %}

<img src="../../.gitbook/assets/dex-do-buy-buying-shell.png" alt="Progress of a SHELL purchase by card" width="560">
{% endstep %}

{% step %}
When **SHELL added** appears, your Funding Account **dexdo-buy** holds the SHELL: 400 SHELL minus the 8 SHELL setup. \
Click **Back to buying ticks**.

<img src="../../.gitbook/assets/dex-do-buy-shell-added.png" alt="SHELL added to the dexdo-buy Funding Account" width="560">
{% endstep %}
{% endstepper %}

### Deposit from your Acki Nacki Wallet

{% stepper %}
{% step %}
Choose **Deposit from Wallet**. The page asks you to **Send 400 SHELL** and shows a QR code and an address.

* Scan the QR code with the [**Acki Nacki Wallet app**](https://ackinacki.com/wallet): the amount is already filled in.
* Or click **Copy** next to the address and paste it into the recipient field in your wallet.
* On a phone, tap **Pay with AN Wallet** — or the QR code itself — to open the wallet with the amount filled in.

<img src="../../.gitbook/assets/dex-do-buy-deposit-send.png" alt="Deposit from Wallet: QR code, address, and the amount to send" width="560">

<img src="../../.gitbook/assets/dex-do-buy-deposit-phone.png" alt="Deposit from Wallet on a phone with the Pay with AN Wallet button" width="188">
{% endstep %}

{% step %}
Send the whole amount from your wallet.

At this stage, the **Funding Account** has not yet been deployed, so its address will have the status **`NonExist`**. \
**This is expected behavior.** Once the SHELL transfer is received, the system will automatically deploy the Funding Account and all required contracts.

{% hint style="warning" %}
**If DEV mode** is enabled in your Acki Nacki Wallet, \
**DO NOT** **check the box** to `Auto-convert to VMSHELL`
{% endhint %}

<figure><img src="../../.gitbook/assets/Example transfer of 400 SHELL in the Acki Nacki Wallet app.jpg" alt="" width="286"><figcaption></figcaption></figure>
{% endstep %}

{% step %}
If setup is waiting for more SHELL, click **Refresh balance** and check the amount still due before sending more. Once the full amount arrives, DEX.DO sets up your main wallet, creates your Funding Account **dexdo-buy**, and transfers the available balance to it.

<img src="../../.gitbook/assets/dex-do-buy-deposit-setup.png" alt="Setting up the main wallet and the Funding Account" width="560">
{% endstep %}

{% step %}
When **Ready** appears, click **Back to buying ticks**.

<img src="../../.gitbook/assets/dex-do-buy-deposit-ready.png" alt="Funding Account ready after the deposit" width="560">
{% endstep %}
{% endstepper %}

Your Funding Account balance is shown in **Spendable balance** in the lower-left corner. Open it to see your Trading Wallet and Funding Accounts.

In **All funding accounts**, an active account is available for payment and normally has no status badge. During **Setting up**, **Adding funds**, or **Withdrawing**, wait for the operation to finish. If the account shows **Unreachable** or **On hold**, refresh the list and check the account on gosh.ai before using it to pay.

{% hint style="info" %}
To add funds later, select **All funding accounts**.\
To manage your account on gosh.ai, click **Manage on** [gosh.ai](https://gosh.ai/).
{% endhint %}

<img src="../../.gitbook/assets/dex-do-buy-balance-menu.png" alt="Spendable balance menu with the Funding Account, Manage on gosh.ai, and All funding accounts" width="375">
{% endstep %}

{% step %}
## Buy access to the model

**Back to buying ticks** returns you to the same model with the same order.

Under **Order total**, the line **+ Wallet deploy** shows what deploying your Trading Wallet adds to this first order: 325.5 SHELL — the rest of the 100 SHELL minimum (75.5 SHELL, which stays on your Trading Wallet for future orders) and 250 SHELL of fuel. DEX.DO pays for both from your Funding Account.

Click **Create request**. DEX.DO creates a Trading Wallet when you make your first purchase.

<img src="../../.gitbook/assets/dex-do-buy-create-request.png" alt="Purchase request showing the amount, the price, the order total, and the wallet deploy line" width="375">

The purchase continues if you close the panel. **Payment pending** means the transfer is awaiting confirmation. During **Queued for the model**, **Funding the purchase**, or **Setting up the model**, you can follow progress in **Payment History**.

<img src="../../.gitbook/assets/dex-do-buy-buying-ticks.png" alt="Progress of a tick purchase" width="375">

When **Ticks bought** appears, click **Continue to API keys**. If you see **Some slots are ready**, you can already use the model through the ready slots. Open **Pools** and expand the model to see them.

<img src="../../.gitbook/assets/dex-do-buy-ticks-bought.png" alt="Ticks bought: the model, the ticks, the price, and what was paid" width="375">

In **Payment History**, a successful purchase shows **Successfully paid**. If it shows **On hold**, open it and check the reason. Under **Transfer**, **confirming** means the transfer is awaiting confirmation, **confirmed** means it went through, and **Not needed** means this purchase required no transfer. If the transfer shows **On hold**, check **Transfer reason**. If you need help, share the **Request ID** with [support](https://t.me/c/3819653418/3477).

{% hint style="info" %}
DEX.DO uses funds from your Funding Account to top up the **Trading balance** and **Fuel balance**. DEX.DO deducts the funds for model access immediately. You can check your balances in **Spendable balance**.
{% endhint %}

<img src="../../.gitbook/assets/dex-do-buy-trading-wallet.png" alt="Trading balance and Fuel balance in the Trading Wallet" width="320">
{% endstep %}

{% step %}
## Get an API key

On [markets.dex.do](https://markets.dex.do/), open **Inference keys**, select **All current and future models**, or choose a key for a specific model, and click **Copy** next to the key in the panel that opens.

<figure><img src="../../.gitbook/assets/изображение.png" alt=""><figcaption><p>List of keys in the Inference keys section</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/изображение (1).png" alt="" width="375"><figcaption><p>Desktop</p></figcaption></figure>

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
{% endstep %}
{% endstepper %}

## How do I check the connection to a Seller?

After you purchase access to a model, the dashboard automatically tests each new seller connection once the slot is ready. \
You can view the result or run another test from the **Pools** page.

1. Open **Pools** and expand the model you purchased access to. Find the slot you want to check. Under **Seller status**, click **Connection details**.

<figure><img src="../../.gitbook/assets/Open Connection details on the Pools page.jpg" alt=""><figcaption><p>Open Connection details on the Pools page</p></figcaption></figure>

2. The **Seller connection** window will open. **Last checked** shows when the last test was completed. To run a new test, click **Test connection**.

<figure><img src="../../.gitbook/assets/2 (6).jpg" alt=""><figcaption></figcaption></figure>

3. The slot must be **Ready** and have an active deal. Once the test starts, it can take up to five minutes.

<figure><img src="../../.gitbook/assets/3 (6).jpg" alt=""><figcaption></figcaption></figure>

<table data-header-hidden data-search="false"><thead><tr><th width="163.8499755859375"></th><th></th></tr></thead><tbody><tr><td>Seller status</td><td>What it means</td></tr><tr><td><strong>Not tested</strong></td><td>The connection has not been tested yet.</td></tr><tr><td><strong>Queued</strong></td><td>The test is waiting to start.</td></tr><tr><td><strong>Checking…</strong></td><td>The test is in progress.</td></tr><tr><td><strong>OK</strong></td><td>The model returned the expected <code>OK</code> response during the last test.</td></tr><tr><td><strong>Check failed</strong></td><td>The test encountered an error or received an unexpected response. Open <strong>Connection details</strong> to see what happened.</td></tr><tr><td><strong>Result unknown</strong></td><td>The test ended without a confirmed result. You can try again when the slot is ready.</td></tr></tbody></table>

{% hint style="info" %}
**Test connection** sends a request to the model, consuming a small number of tokens purchased for the slot.\
**Refresh** reloads the displayed status without sending a request to the model or consuming tokens.
{% endhint %}

## How can a buyer close an order?

If a seller stops responding, you can stop the deal for the affected slot.

1. Open **Pools**, expand the model, and find the slot you want to stop.
2. Click **Stop deal**. Review the settlement message and click **Stop deal** again to confirm. The button appears for slots with a deal eligible to be stopped.
3. When **Stop requested** appears, refresh **Pools** to follow the closure. The slot shows **Closing** while its deal is closing and **Deal closed** once it has finished.

If the whole purchase is closing, its progress card shows **Closing purchase**. Once all its deals have closed, the card shows **Purchase closed** and **Payment History** shows **Filled**. After settlement and applicable deductions, any remaining funds return to your **Trading Wallet**. To see the refund, open **Spendable balance → Trading wallet → Activity**.
