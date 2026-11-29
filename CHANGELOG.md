# Changelog

## [Unreleased] — from 82c4ffb to 11cbada (2026-11-29)

### Changed
- The security check now treats orders placed with a member's email address, without verifying ownership of that email (`Order.EmailNotVerified`), as untrusted. Such orders no longer benefit from the member's whitelist status, and no longer count towards earning whitelist trust.
- When a security check is failed on an unverified-email order, the member whose email was used is no longer marked as a security risk, since they may not have placed the order.
- The "similar orders" email check now looks for recent orders matching either the billing email or the member's email (including guest orders), instead of only orders linked to the member.
- The customer details shown on a security check log now use the richer HTML customer summary from the order.
- Marking a member as a security risk now reuses an existing email security record where there is one (tidier code, same behaviour).
- The module now requires `sunnysideup/ecommerce` at `5.x-dev` instead of `*`.
- The legacy class-name mappings (`.upgrade.yml` and the `classname_value_remapping` database config) have been commented out.

### Fixed
- The "member is a security risk" check shared a cache with the whitelist check, so it could return the wrong answer. It now has its own cache.
- Fixed null reference errors in the security check (e.g. when there is no billing address or member).
- General cleanup and customer details display fixes.

### Dependencies
- `sunnysideup/ecommerce`: constraint changed from `*` to `5.x-dev`. (No lock file delta supplied.)

### ⚠️ Review carefully
- Security logic changes: whitelist and security-risk decisions now differ for unverified-email orders, and the similar-order email matching is broader. This could change which orders get flagged or held.
- Fixing the security-risk cache bug may change which members are treated as risks in practice.
- This relies on the `EmailNotVerified` field on `Order`, which comes from the ecommerce module; a matching version must be installed, and a `dev/build` may be needed.
- Commenting out the legacy class-name remapping means sites upgrading from very old class names will no longer get automatic remapping.
- The `sunnysideup/ecommerce` constraint is now `5.x-dev`, which may affect installs on other versions or stability settings.


To save time and speed up development, we do not maintain a change log.

Please see commit log on github for changes or contact Sunny Side Up for more information.
