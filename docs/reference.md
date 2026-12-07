# EPS integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: payment gateway
- Slug: `eps`
- Class: `Modules\PaymentGateways\Eps\EpsGateway`
- Installed path: `modules/payment-gateways/eps/EpsGateway.php`

## Settings

- `username` (text), required — Username
- `password` (password), required — Password
- `hash_key` (password), required — Hash Key
- `merchant_id` (text), required — Merchant ID
- `store_id` (text), required — Store ID

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
