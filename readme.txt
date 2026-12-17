=== TradeSafe Payment Gateway for WooCommerce ===
Contributors: richardnbanks, tradesafeops
Tags: woocommerce, dokan, payment gateway, escrow, credit card
Requires at least: 6.0
Tested up to: 7.2
Requires PHP: 8.0
Stable tag: 3.0.2
License: GPLv3
License URI: https://www.gnu.org/licenses/gpl-3.0.html

The official TradeSafe plugin for WooCommerce

== Description ==
TradeSafe provides an escrow payments-based solution that integrates seamlessly with your existing WordPress store.

With an average documented cart abandonment rate of 70%, it’s reported that many South Africans are becoming fearful when buying online. TradeSafe bridges this trust gap by ensuring customers only release funds once they’ve received what they paid for, increasing purchase confidence and improving conversion rates.

What sets TradeSafe apart is that we sit between payment and delivery — securing funds until the transaction is successfully completed, while still providing a seamless checkout experience.

Merchants have the flexibility to choose between escrow-secured payments or express payments, depending on their operational requirements and risk appetite.
At checkout, customers will see either the TradeSafe or Relay branding, depending on whether escrow-secured or express payment flow is selected.

The TradeSafe plugin includes payment gateways namely Ozow (Instant EFT), Visa/Mastercard, PayJustNow (Buy Now Pay Later), SnapScan, RCS, Diners Club, and normal EFT, with many more to come.

Now incorporating Relay for direct settlement — improving cash flow, speeding up payments, and simplifying reconciliation across supported payment methods.

The plugin also includes support for paying multiple vendors when using the Dokan plugin.

### How it Works

- At checkout, the customer chooses to pay using TradeSafe.
- Based on your configuration, the transaction follows either an escrow-secured flow (TradeSafe) or an express payment flow (Relay).
- The customer is directed to a payment page where they select their preferred payment method (EFT, Instant EFT (Ozow), Card, SnapScan, RCS, Diners Club, or Buy Now Pay Later (PayJustNow)).

- For express payments (Relay):
- Payment is processed and settled directly to you.
- The order is marked as PROCESSING and fulfilment begins immediately.

- For escrow-secured payments (TradeSafe):
- Once payment is successful, the order is marked as PROCESSING and delivery is kicked off.
- When delivery has been completed, the order moves to a DELIVERED state.
- TradeSafe notifies the customer via email and SMS to confirm whether the order was received as expected.
- If confirmed, funds are released to you, and/or your vendors if trading in a multi-vendor setup.
- The customer has 24 hours to respond. If no response is received, funds are automatically released.
- If the customer is unhappy, they can raise a dispute. The transaction is placed on hold, allowing you to resolve the matter in line with your return policies.
- No refund will be processed without your consent. TradeSafe manages refunds on your behalf.
- Customers must submit a material complaint with supporting evidence. Non-material or frivolous complaints will result in funds being released to you.

== Frequently Asked Questions ==

= How does TradeSafe benefit me as a merchant? =

- Boosts sales conversions by removing friction and building trust at checkout.
- More cost-efficient payment processing compared to traditional gateways.
- Flexibility to choose between escrow-secured or express payment flows.
- Faster settlement and improved reconciliation through direct settlement infrastructure.
- We enable split payments for each transaction which allows your digital store to earn a commission for each transaction. No longer do you have to do this manually.
- Refunds. Just hit that button, and we will refund the customer on your behalf.
- Wallet functionality. TradeSafe provides two settlement options whereby we either pay to the beneficiary's bank account, or we credit their escrow wallet where they can manually withdraw the funds in WooCommerce.
- We augment your store's credibility and reputational cred.

= How does TradeSafe benefit my customers? =

- Removes uncertainty and stress. An escrow holding account gives buyers the confidence to make that upfront payment.
- Multiple payment options for convenience within a single checkout experience.
- Customers are never redirected to another site, and they never need to register on a separate platform. We ensure a seamless user journey.

= How and when do I get paid? =

We provide you two options how the funds are to be disbursed to you and/or your vendors.

1. Automatically. TradeSafe will make payment to your bank account. There is an additional small charge per transaction should you choose this option.
2. Wallet withdraw. You can choose to withdrawal your funds from your WooCommerce dashboard.

The payment frequencies can be set at your discretion. We will pay the funds to you either on a daily, weekly, bi-monthly, or monthly basis. Some merchants prefer to be paid at the end of the month, and some immediately. Just tell us what would suit you.

= What is Relay" =

Relay is TradeSafe’s direct settlement infrastructure, enabling payments to be processed and settled directly to you without going through the escrow workflow. It improves cash flow, speeds up payment processing, and simplifies reconciliation, while supporting the same payment methods your customers already know about.

= How do I configure Relay for my customers? =

Relay can be enabled by selecting the express payment option within your TradeSafe merchant or plugin settings. When enabled, transactions are processed via Relay and bypass the escrow workflow, with funds settled directly to you. Customers will see Relay branding at checkout for these transactions.

= Does the plugin support both production mode and sandbox mode for testing? =

Absolutely. You can toggle between production and sandbox easily within your TradeSafe merchant dashboard.

= How do I sign up? =

Simply go to [www.tradesafe.co.za](https://www.tradesafe.co.za) and sign up for a merchant account at the top right of the page. Complete a few wizards, and you will then be granted access to the developer dashboard where you can begin installing and testing the plug-in in a testing environment.

Once you have tested, and everything is working great, then we will perform some verification procedures before taking you live.

= Where can I find documentation? =

For more information on how to install and configure the plugin, please refer to our [guide](https://developer.tradesafe.co.za/docs/1.2/plugins/woocommerce)

= Who do I reach out to if I need technical support or if I have any further queries? =

Please do not hesitate to email [support@tradesafe.co.za](mailto:support@tradesafe.co.za) or phone us on 010 020 3101. We are here to help you every step of the way.

== Screenshots ==

1. Checkout Page
2. Payment Page
2. Mobile Payment Page

== Changelog ==

= 2.0.2 2026-12-17 =

## [3.0.2](https://github.com/tradesafe/woocommerce/compare/v3.0.1...v3.0.2) (2026-12-17)

### Bug Fixes

* Updated supported versions ([7dc419](https://github.com/tradesafe/woocommerce/commit/7dc419ba18df2fdced6034be7abe5cbe0c41aac2))

= 3.0.1 2026-04-24 =

## [3.0.1](https://github.com/tradesafe/woocommerce/compare/v3.0.0...v3.0.1) (2026-04-24)

### Bug Fixes

* Removed deplricated calls to user and order data ([251e4b](https://github.com/tradesafe/woocommerce/commit/251e4b78b2d0c5e2c5499582aa944c9f9765c6a5))

= 3.0.0 2026-03-27 =

### Features

* Added inital work for relay payment method (#54) ([a7a0f4](https://github.com/tradesafe/woocommerce/commit/a7a0f46519dffd5213dc6b20de9a02567097da15))
