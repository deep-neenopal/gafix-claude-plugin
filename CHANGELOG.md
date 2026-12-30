# Changelog

## 1.2.0

- Shopify stores: the skill uses GAfix's `get_shopify_store` (requires gafix-mcp 1.9.0) to answer whether GA4 is recording a store's Shopify orders, how much revenue is missing and whether there are tracking alerts, even when a Shopify connector is also connected. It handles each `content.state` (`ok`, `not_linked`, `app_uninstalled`, `no_check_yet`, `monitoring_off`) and the `not-available` error, and reports figures only as returned, from the app's last check.
- README: new "Shopify stores" section.

## 1.1.1

- README: support contact, plan details. `privacyPolicyUrl` added to the manifest.

## 1.1.0

- The monitoring tag and expert fixes are added only after the user says yes.

## 1.0.0

- First release.
