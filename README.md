# EPS for MyBill

Easy Payment System: cards, mobile banking and internet banking in Bangladesh.

This is the official EPS payment gateway for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- EPS website: https://eps.com.bd
- EPS API documentation: https://github.com/EPS-PG

## Supported currencies

BDT

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **EPS** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the EPS credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| Username | text | Yes |
| Password | password | Yes |
| Hash Key | password | Yes |
| Merchant ID | text | Yes |
| Store ID | text | Yes |

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-eps/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
