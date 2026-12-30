# MAZIMA PEWOSA — Recovery and installation notes

## Current working baseline
- Repository: https://github.com/mazimapewosa/MAZIMA-CBS-PEWOSA-SSAMBWE-GROUP
- Branch: main
- Existing application: V22 single-page system in index.html.
- Preserve the existing application structure, Supabase authentication, member records, financial data, and all existing modules. Do not replace the system.
- Netlify is intentionally not part of this work.

## Phone installation preparation — 30 December 2026
- The existing index.html already contains mobile-responsive layout rules, a manifest link to manifest.webmanifest, iOS web-app metadata, an install prompt, and service-worker registration.
- Added the missing PWA manifest and app icons referenced by index.html.
- Added service-worker.js for the local application shell and installation assets.
- The service worker deliberately does not cache cross-origin requests, Supabase traffic, authentication responses, or member/financial data. The live system remains online-backed; offline mode is not represented as supporting financial transactions.
- Android installation: open the deployed HTTPS app in Chrome and use the install prompt or browser menu > Install app.
- iPhone installation: open the HTTPS app in Safari > Share > Add to Home Screen.
- PWA assets require HTTPS and must be served from the same application directory as index.html.

## Verification still required
- Test installation and launch on a real Android phone and iPhone.
- Confirm manifest and icon requests return successfully from the deployed HTTPS origin.
- Confirm Supabase sign-in and existing app workflows continue to operate after installation.
- Confirm that a new service-worker version updates without trapping users on stale application code.
- GitHub is the working/version-control location. Do not deploy or modify Netlify unless separately requested.
