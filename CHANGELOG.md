# Changelog

## [Unreleased] — from 42101b4 to 4e3bf7e (2026-11-29)

### Added
- Dynamic content rules can now set or remove HTML attributes on matching elements (an `attrs` option; a `null` value removes the attribute).
- Automatic CSRF token (SecurityID) injection for forms: forms with the class `enable-after-adding-security-id` and an empty `SecurityID` input get a real token after the page loads, and are then enabled. This lets forms work on fully cached pages. Documented in the docs.
- Dynamic content is re-applied to partially updated page areas: when a `SSU:DOMContentUpdated` event fires with an `updatedElement`, the personalised data is applied again within that element only.

### Changed
- Upgraded for Silverstripe 5 compatibility.
- The personalised data response now disables HTTP caching, so per-user tokens are never cached.
- The JavaScript is now served inline from the `ApplyJS.ss` template (wrapped in a `<script>` tag), and template values are JS-escaped. The separate `ApplyJS.js` template was removed.
- Small code tidy-ups (strict types on the provider interface, cleaner imports and string handling).
- The dev dependency `sunnysideup/sswebpack_engine_only` moved from `dev-master` to `5.x-dev`.

### Removed
- `templates/Sunnysideup/DynamicCacheContent/ApplyJS.js`, a duplicate of the template script.

### Dependencies
- Updated (dev): `sunnysideup/sswebpack_engine_only` `dev-master` -> `5.x-dev`.

### ⚠️ Review carefully
- Security-related: the personalised GraphQL endpoint now outputs the session's SecurityID token and forces caching off for that response. Check that no CDN or proxy caches it.
- The `ApplyJS.js` template was deleted and `ApplyJS.ss` now includes its own `<script>` tags. Projects including it inside their own `<script>` tag will break (nested tags), and anything referencing the `.js` file will fail. The docs example may need adjusting.
- The `applyData` JS function signature changed (a root element is now the first argument), which affects any custom code calling it.
- The Silverstripe 5 upgrade may require changes in consuming projects.
