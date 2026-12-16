# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.2.2] - 2026-12-16

### Security

- `User.bx` now excludes `password`, `isActive`, `isPasswordReset`, and `is2FactorAuth` from generic population (`populate(rc)`), closing a mass-assignment hole where a `users:write` caller could write a plaintext password or flip those flags through `Users.bx:update()`'s form body. Password changes continue to go only through `UserService.save()`'s bcrypt hashing, which `Users.bx:update()` now calls instead of the entity's raw `.save()`.
- `SettingService.bulkSave()` now drops a fixed list of security-sensitive keys (`cbSaltingKey`, `cbEncryptionKey`, `cbServerCeilingPerMinute`, `cbServerCeilingLockdown`, `cbTrustProxyHeaders`) unless the caller is a `settings:admin`, closing a privilege-escalation hole where a `settings:write`-only user could overwrite them through `Settings.bx:save()`.
- The password-reset token is now a CSPRNG value (`SecurityService.generatePasswordResetToken()`), not a hash of the salting key, the user's email, their id, and the current second. The old token was forgeable by anyone who could read `cbSaltingKey` back (see the next entry) plus a few hundred guesses of the request's timestamp.
- `SettingService.redactSecrets()` masks `cbSaltingKey`, `cbEncryptionKey`, and `cbMailPassword` wherever settings reach a view or an API response: `Settings.bx:index()` (the settings page) and `SettingService.search()` (the registry search API, `Settings.bx:registrySearch()`). A `settings:read` caller could previously read these back in page HTML or JSON. `bulkSave()` ignores the masked placeholder value so saving the settings form back unchanged no longer overwrites a real secret with the mask.
- Settings-driven values (`cbAppname`, `cbDefaultTheme`, `cbAppLogo`) are now HTML-escaped wherever they render into a layout or the shared `<title>`/description. An admin who can edit settings (`settings:write`) could previously inject script into every page.
- Email bodies now HTML-escape every `bodyTokens` value before `cbmailservices`' `@token@` substitution, closing a stored-XSS path through user-controlled names in registration, invitation, email-change, and password-reset emails.
- Remember-me cookies now set `secure` from a real request-scheme check (`SecurityService.isRequestSecure()`) instead of `cgi.https == "on"`, which was always false on this engine.
- Sessions are rotated (`sessionRotate()`, preserving existing session data) on every successful local or SSO login, closing a session-fixation window.
- `doRegister()` and `doActivateInvitation()` in `Auth.bx` now enforce `settingService.isValidPassword()`, matching `doResetPassword()`.

### Added

- Added agent upgrade guides in `.agents/upgrades/` (1.1.0, 1.2.0, 1.2.1, and 1.2.2) for upgrading older CB Genesis apps, and an `AGENTS.md` rule that owner-facing changes must update them.

### Fixed

- `UserService.linkSSOIdentity()`/`unlinkSSOIdentity()` now check `.isEmpty()` instead of `isNull()` after a `qb` `.first()` call, which returns `{}`, never `null`, when no row matches - the old checks never triggered.
- `UserService.updateFromSSO()` now calls `user.getIsActive()` instead of the nonexistent `user.isActive()`, which threw on every SSO sign-in.
- `Passkey.storeCredentialForUser()` now populates `clientDataJSONString` (the real property name) instead of `clientDataJSON` (the DB column name), which silently never persisted.
- `Permissions.bx:update()`'s catch block no longer references an undefined local variable, which itself threw and masked the real error.
- An unknown event now returns 404 and a disallowed HTTP method now returns 405 (`main.onInvalidEvent`/`main.onInvalidHTTPMethod`), instead of both falling through to a raw 500.
- `SettingService` is now annotated `@singleton`/`@threadSafe` directly (BoxLang does not inherit class-level annotations from a parent class), and its environment-variable lookup uses `createObject("java","java.lang.System")` instead of a file-level import, which hit a classloader race under concurrent first-time resolution.
- `user_passkeys.backupEligible`/`backupState` are now `boolean` columns instead of `bit`, matching every other boolean flag in the schema. Postgres rejected a boolean value into a `bit` column outright, so storing a passkey on Postgres has always failed.
- `APITokenService.validateToken` now rejects API tokens whose owner has been deactivated, matching `RememberTokenService`.
- Removed a stale `@throws APIToken.NotFound` from the `revokeToken` documentation, since the method returns a boolean.
- `AppThrottle` and `SSORateLimiter` count each attempt under a lock of their own. In cbSecurity 3.9, `RateLimiter.hit()` reads the count it returns after its lock ends, so simultaneous requests could get the same count: a request within the limit could be refused, and the first block of a window could be audited and counted toward automatic blocking twice, or not at all.
- `AppThrottle` and `SSORateLimiter` wait at most 2 seconds for a counter's lock, and refuse a request that cannot get it in time instead of failing with an error. The automatic block counter in `RateLimitBlockService.recordThrottledWindow()` now counts under the same kind of lock, so simultaneous throttled windows block an IP exactly once.

### Changed

- The rate limit history tally lock waits at most 2 seconds, down from 5.
- Upgraded `cborm` to `^6.0.0` and pinned `bx-orm` to `^2` in `server.json` (Hibernate 7).
- The `SettingService` search spec stubs the criteria object instead of mocking the removed `cborm.models.criterion.CriteriaBuilder` class.
- The unverified user spec in `SecurityServiceTest` now populates with `ignoreTargetLists: true`, as the shared test helper does, so the protected `email` property is set.

## [1.1.0] - 2026-11-14

### Added

- Added a rate limiting administration page with live counters, traffic history, settings, and controls for blocking and excluding IP addresses, CIDR ranges, and users.
- Added automatic blocking for repeatedly throttled IPs and a bounded, configurable history of blocked requests.
- Added an emergency pause for attempt limits, an environment-variable break-glass override, and a server-wide per-IP ceiling with an emergency lockdown mode.
- Added a honeypot to the registration form to discourage automated submissions.

### Changed

- A rate limit window of `0` no longer disables attempt throttling: the window must be 1 to 86400 seconds, a stored `0` falls back to 300, and the emergency pause or `RATE_LIMITING_ENABLED` is the way to switch it off.
- Replaced the previous rate limiter with fixed-window `AppThrottle` middleware for authentication and profile SSO routes, including convention URLs; SSO callbacks are also throttled.
- Raised the minimum dependency versions to ColdBox 8.3 and cbSecurity 3.9, and corrected the framework and TestBox install paths.
- Updated the documentation theme, database initialization instructions, and rate limiting documentation.

### Fixed

- Made rate-limit counting atomic for concurrent requests and limited audit entries to the first blocked request per window.
- Corrected the login form submission to use the throttled route.
- Improved CI dependency installation and test reporting.

## [1.0.0] - 2026-10-01

- First Release

[unreleased]: https://github.com/coldbox-templates/cbGenesis/compare/v1.2.2...HEAD
[1.2.2]: https://github.com/coldbox-templates/cbGenesis/compare/v1.1.0...v1.2.2
[1.1.0]: https://github.com/coldbox-templates/cbGenesis/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/coldbox-templates/cbGenesis/compare/66b7421f9c17dc56fa58fb365216b3bc6f81bce0...v1.0.0
