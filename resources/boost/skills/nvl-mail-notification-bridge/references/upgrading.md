# Upgrading

## Major 8

Major 8 targets Laravel 13 and PHP 8.4+ alongside the `^8.0` NVL package family. Upgrade `nvl/mail-notification-bridge:^8.0` together with `nvl/core:^8.0`.

- Webhook receipt storage writes and compares timestamps in UTC, and retry claims allow 1 second of clock/scheduling skew against queue backoff.
- `nvl:mail-notification-bridge:doctor --strict` fails on warnings (such as a plain HTTP `base_url`).

## Migrating from `nvl/mail-notifications-client`

When adopting from `nvl/mail-notifications-client`, update import namespace prefixes from `Nvl\MailNotificationsClient\` to `Nvl\MailNotificationBridge\`, and configuration to `nvl-mail-notification-bridge`. The provider is under `Providers`. HTTP API payloads and responses and the Laravel `mail-notifications` routing channel stay unchanged. Existing environment variable names remain supported.

The old SDK is not automatically removed or aliased. Install one SDK in a consumer, update queued notification classes intentionally, and drain old jobs before removing the old namespace. Do not overwrite old release artifacts.

Callback storage is optional and fresh-install only. The one alpha schema defaults to `nvl_mail_notification_bridge_webhook_receipts`. Existing consumers must retain their old inbox while draining callbacks; no destructive automatic migration is supplied. Database/table names are configurable.
