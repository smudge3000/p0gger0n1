# Accessibility manual test record

**Project:** Inaba Log / v0.8.30 candidate  
**Target:** Mobile navigation drawer and the surrounding navigation/focus experience  
**Acceptance reference:** `PLAYER_FACING_WALKTHROUGH_READINESS_AUDIT.md`  
**Overall status:** NOT RUN — manual sessions have not been evidenced  
**Important:** Do not change a status to PASS based on automated browser tests, DOM inspection or screenshots alone.

This is a reusable execution record. Complete one session record for each actual test environment. Use **PASS**, **FAIL**, **BLOCKED** or **NOT RUN** for each check. Use **N/A** only with a written reason. A missing result is not a pass.

## A. Session metadata

Copy this section for each session.

| Field | Record |
|---|---|
| Session ID | |
| Date and local time | |
| Tester | |
| Device make/model | |
| Physical device or emulator/simulator | |
| OS and version | |
| Browser and version | |
| Assistive technology and version (if used) | |
| Viewport in CSS pixels | |
| Orientation | |
| Browser zoom / text scaling | |
| Network state (online/offline) | |
| Candidate URL / commit | |
| Starting page and navigation state | |
| Result | NOT RUN |

## B. Test environment coverage matrix

Record actual environments; do not mark a row complete merely because the software is installed.

| Required session | Minimum environment | Status | Session ID / evidence |
|---|---|---|---|
| Keyboard-only | Desktop browser, physical keyboard, no mouse/touch during the test | NOT RUN | |
| iOS screen reader | Real iPhone/iPad, VoiceOver + Safari | NOT RUN | |
| Android screen reader | Real Android phone/tablet, TalkBack + Chrome | NOT RUN | |
| Desktop screen reader | NVDA + Firefox/Chrome on Windows, or VoiceOver + Safari on macOS | NOT RUN | |
| iOS touch/layout | Real iOS device, Safari; narrow and larger supported viewport | NOT RUN | |
| Android touch/layout | Real Android device, Chrome; narrow and larger supported viewport | NOT RUN | |
| Responsive/reflow | Browser viewport at 320 CSS px wide; test reflow independently of zoom | NOT RUN | |
| Text enlargement | Browser text zoom at 200% and OS text enlargement where available | NOT RUN | |

## C. Keyboard-only test checklist

Run with the mouse and touch input set aside. Begin from a fresh page load. Repeat after navigating to another primary view.

| ID | Action | Expected result | Status | Notes / defect |
|---|---|---|---|---|
| K01 | Load page with drawer closed; press Tab from browser content start | Focus order is logical; closed drawer links are skipped | NOT RUN | |
| K02 | Shift+Tab through header controls | Reverse order is predictable; no hidden drawer control receives focus | NOT RUN | |
| K03 | Focus menu toggle; activate with Enter | Drawer opens; expanded state is true; focus moves to documented first destination | NOT RUN | |
| K04 | Repeat opening with Space | Same result as Enter; page does not unexpectedly scroll | NOT RUN | |
| K05 | Tab through every drawer destination | Each destination is reachable once, in a logical order, with visible focus | NOT RUN | |
| K06 | Shift+Tab back through drawer destinations | Reverse order is logical; focus is never lost | NOT RUN | |
| K07 | Tab past the final drawer destination | As a non-modal disclosure, focus can continue into main content; no trap | NOT RUN | |
| K08 | Shift+Tab from main content back toward navigation | Focus returns predictably through the page's navigation order | NOT RUN | |
| K09 | Press Escape while drawer is open | Drawer closes; focus returns to menu toggle | NOT RUN | |
| K10 | Close using the menu toggle | Drawer closes; toggle state and focus are correct | NOT RUN | |
| K11 | If backdrop/outside-click closing exists, test it separately | Drawer closes; focus returns to toggle; no accidental underlying activation | NOT RUN | |
| K12 | Activate a destination | Correct view opens; drawer closes; focus lands in useful destination context | NOT RUN | |
| K13 | Navigate to another primary view and reopen drawer | Current page is clear; focus and expanded state remain correct | NOT RUN | |
| K14 | Repeat with browser zoom and narrow viewport | Focus remains visible, unobscured and usable | NOT RUN | |

## D. Screen-reader test checklist

Record the exact spoken output or a concise faithful description. Test with real assistive technology.

| ID | Action | Expected result | Status | Spoken output / defect |
|---|---|---|---|---|
| SR01 | Navigate to menu toggle | Announces button role, meaningful name and collapsed state | NOT RUN | |
| SR02 | Activate menu toggle | Announces expanded state; focus context is understandable | NOT RUN | |
| SR03 | Navigate by landmarks | Navigation landmark has a meaningful, non-duplicated name | NOT RUN | |
| SR04 | Navigate through drawer links | Every link has a meaningful destination name and link role | NOT RUN | |
| SR05 | Inspect current destination | Current page is programmatically identified and announced | NOT RUN | |
| SR06 | Close drawer with supported keyboard/AT interaction | Collapsed state is announced; focus is restored predictably | NOT RUN | |
| SR07 | Navigate beyond drawer to main content | Main content remains reachable; no focus trap or confusing duplicate landmark | NOT RUN | |
| SR08 | Activate a destination | New destination context is announced or can be reached predictably | NOT RUN | |
| SR09 | Reopen and close repeatedly | No stale state, duplicate controls or contradictory announcements | NOT RUN | |

## E. Touch, layout and visual test checklist

Test both portrait and landscape where the device supports them. Record viewport dimensions in CSS pixels, not physical screen pixels.

| ID | Action | Expected result | Status | Notes / defect |
|---|---|---|---|---|
| T01 | Open and close drawer using touch | Toggle and close affordances are discoverable and reliably operable | NOT RUN | |
| T02 | Tap each destination | Correct destination activates; drawer closes | NOT RUN | |
| T03 | Scroll a long drawer | All destinations remain reachable; scroll does not trap or jump unexpectedly | NOT RUN | |
| T04 | Rotate device | Drawer state/layout remains understandable; no clipped controls | NOT RUN | |
| T05 | Test 320 CSS px viewport reflow | Content reflows without loss of information/functionality or two-dimensional page scrolling, except content that inherently requires it | NOT RUN | |
| T06 | Test 200% browser text enlargement | Text remains readable; labels and controls do not overlap or disappear | NOT RUN | |
| T07 | Test OS text enlargement | Important content and controls remain usable | NOT RUN | |
| T08 | Inspect touch target dimensions and spacing | Targets meet WCAG 2.2 AA 24 × 24 CSS px minimum or a documented exception; aim for 44 × 44 CSS px | NOT RUN | |
| T09 | Inspect text contrast | Normal text at least 4.5:1; large text at least 3:1 | NOT RUN | |
| T10 | Inspect focus/control contrast | Visible focus indicator and meaningful control boundaries meet applicable contrast requirements | NOT RUN | |
| T11 | Enable reduced motion | Non-essential drawer motion is reduced or removed | NOT RUN | |
| T12 | If available, enable forced-colors/high-contrast mode | Navigation, focus and state remain perceivable and operable | NOT RUN | |
| T13 | Use browser back/forward after navigation | View and current-page indication stay consistent; focus remains usable | NOT RUN | |

**Target-size note:** 44 × 44 CSS px is the project's preferred design target, not the WCAG 2.2 AA minimum. WCAG 2.2 SC 2.5.8 uses 24 × 24 CSS px with defined exceptions. Record the dimensions or the precise exception; do not use the 44 px aspiration to misstate the conformance threshold.

**Reflow note:** Test 320 CSS px viewport reflow as its own check (WCAG 2.2 SC 1.4.10). Test 200% text resizing separately (SC 1.4.4). Do not treat a 200% browser zoom screenshot as a substitute for both checks.

## F. Defect log

Create one row per issue. Attach a screenshot, short recording or reproducible steps where possible, but do not include personal data.

| Defect ID | Session ID | Severity (blocker/major/minor) | Steps to reproduce | Expected | Actual | Evidence link | Retest status |
|---|---|---|---|---|---|---|---|
| | | | | | | | |

## G. Session conclusion

- **Session result:** NOT RUN
- **Checks passed:** 0
- **Checks failed:** 0
- **Checks blocked:** 0
- **Checks not run:** all until recorded
- **Defects opened:** 
- **Retest required:** 
- **Tester notes:** 

## H. Overall accessibility gate

The overall manual gate remains **NOT RUN / OPEN** until all required environment sessions in section B have actual evidence and every applicable checklist item is evaluated.

- **PASS:** all required sessions are completed; no blocker or major accessibility defect remains; any minor issue has a documented disposition; regressions are rechecked and recorded.
- **FAIL:** a critical navigation path is unavailable, the closed drawer remains focusable or exposed, keyboard focus is trapped/lost/obscured, a screen-reader user cannot identify or operate a destination, or layout/touch defects prevent use.
- **BLOCKED:** a required environment or assistive technology is unavailable. Record what prevented testing; do not convert BLOCKED into PASS.
- **NOT RUN:** no test evidence has been collected.

Automated CI, Playwright, DOM assertions, static screenshots and preview checks are supporting evidence only. They cannot fill in these manual session results.

## I. Existing automated evidence (reference only)

The exact-head Actions run must be recorded separately from manual results. For the current documentation checkpoint, Actions #2861 (run `47585182645`) passed 1,142/1,142 smoke checks, isolated preview integrity (24 scripts / 30 offline assets), and automated desktop/mobile browser QA with zero browser errors. This is not a manual keyboard, screen-reader or physical-device pass.
