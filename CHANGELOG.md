# Changelog

All notable changes to this project are documented in this file. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [7.1.0] - 2026-12-09

- PHP 8.2 is no longer supported; the plugin requires PHP 8.3 or newer
- PayPal: checkout with the PayPal JS SDK; the PayPal button replaces the order button, with the live PayPal merchant ID and a Pay Later switch in the payment profile
- Google Pay: Google Pay button in the checkout, replaces the order button like Apple Pay
- Webhooks: new "Webhooks" page next to Profiles and Logs and a "Webhooks" tab in the payment profile, showing the webhook URL, the received events and the last rejection
- Apple Pay: the payment profile accepts the merchant certificate only as .pem and the private key only as .key; supported card networks are Visa, Mastercard and girocard
- Merchant reference: the order number can be sent as merchant reference, with an optional prefix in the plugin configuration
- Order tab: logs are loaded per type; plugin icon added
- Tested with Shopware 6.7.17.0

## [7.0.0]

- [#86cavp9v0] Initial release
