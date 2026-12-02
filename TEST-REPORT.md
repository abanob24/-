# Verification — 2 December 2026

## Functional tests

**`npm test`: 48 passed, 0 failed, 0 skipped.** Node.js 22.15.0, Windows, Node test runner plus JSDOM 26.1.0.

- Strict calendar parsing, leap day, year boundary, same-day/reversed/past dates and 1–30-night bounds.
- Integer-only guest counts, room capacity and property-specific room IDs.
- Arabic normalization, combined filters, no-results state, favorites and non-mutating sorting.
- Cheapest eligible room price for the selected guest count, budget consistency and exact nightly/total calculations.
- Valid and invalid guest details, required consent, accessible field errors.
- Complete DOM booking flow: form, review, edit, changed total, finish, close and removal of personal form data.

## Security-focused tests

- Script/HTML payloads remain literal text in hotel cards, details and review content.
- No executable event attributes or injected script elements appear after hostile content rendering.
- Asset URLs reject external origins, protocol-relative URLs, JavaScript/data schemes, traversal, encoded path tricks, backslashes, query strings and fragments.
- Booking validation rejects HTML names, malformed/multiple-at-sign emails, control characters, past dates, foreign room IDs and capacity tampering.
- Regression checks for unsafe DOM sinks, dynamic code execution, accidental network calls/browser storage, CSP directives and labeled controls.
- Assets referenced by the HTML and hotel catalog exist locally.

## Dependency check

**`npm audit`: 0 known vulnerabilities reported** for the locked installed dependencies on the verification date. This is a point-in-time advisory database check, not a source-code security audit or a guarantee about future advisories.

## Local HTTP smoke checks

- `/`, application script, Arabic font, Bootstrap stylesheet and the updated hotel photos returned **200**.
- `/package.json`, `/.git/config` and an encoded parent-directory/backslash request returned **404**.
- `POST /` returned **405**.
- Confirmed the development server sends CSP and `X-Content-Type-Options: nosniff` headers.

## Browser review

Observed the live page and local photos at desktop width **1440 px** and phone width **390 px**. Reviewed the search layout, navigation, destination controls and hotel grid. At desktop width, the document did not overflow horizontally and all image elements reported successful loading. Opened hotel details and reached the real native booking dialog. Corrected the initially thin Arabic type by bundling proper regular and bold font files.

Browser automation lost its tab binding during form entry, so **the final review/finish steps were verified in DOM integration tests, not as a completed real-browser end-to-end run**. Phone visual review covered the landing/search layout; no claim is made of exhaustive device, browser, keyboard or assistive-technology coverage. JSDOM does not reproduce browser layout, modal focus trapping or CSP enforcement.

## Limits

**Frontend tests cannot prove that the whole site is vulnerability-free.** This is a client-only demonstration. There is no server-side booking system, identity service, real inventory, payment processing or email delivery to test. Client-side values can be changed by a user. Real bookings require authoritative server validation/pricing, authorization and inventory controls, payment-provider integration, production response headers and independent security/accessibility review.
