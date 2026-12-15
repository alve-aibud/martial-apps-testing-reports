# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: specs/smoke-testing/16-realtime-messaging/owner-member.broadcast-bell.spec.ts >> A club broadcast reaches the member bell >> CR-008 - the bell reflects a new broadcast without a reload @CR-008 @destructive
- Location: e2e/specs/smoke-testing/16-realtime-messaging/owner-member.broadcast-bell.spec.ts:24:7

# Error details

```
Error: the bell badge did not change from "22" without a reload. If this fails, record the real behaviour rather than assuming the sheet is right or wrong - see this file's header.

expect(locator).not.toHaveText(expected) failed

Locator:  locator('button[title="Notifications"]').filter({ visible: true }).first().locator('span').filter({ visible: true }).first()
Expected: not "22"
Received: "22"
Timeout:  30000ms

Call log:
  - the bell badge did not change from "22" without a reload. If this fails, record the real behaviour rather than assuming the sheet is right or wrong - see this file's header. with timeout 30000ms
  - waiting for locator('button[title="Notifications"]').filter({ visible: true }).first().locator('span').filter({ visible: true }).first()
    63 × locator resolved to <span class="absolute -top-0.5 -right-0.5 min-w-[16px] h-[16px] text-black text-[9px] font-bold rounded-full flex items-center justify-center px-0.5">22</span>
       - unexpected value "22"

```

```yaml
- text: "22"
```

# Test source

```ts
  1  | import { test, expect, asRole } from '../../../support/fixtures';
  2  | import { env } from '../../../config/environments';
  3  | import { routes } from '../../../support/routes';
  4  | import { messagingLocators } from '../../../locators/messaging.locators';
  5  | import { BasePage } from '../../../pages/base.page';
  6  | 
  7  | /**
  8  |  * Smoke group 16 - real-time messaging.
  9  |  *
  10 |  * Manual scenario: manual-qa/cross-role-journeys.md
  11 |  *   CR-008  Live broadcast → the member's bell
  12 |  *
  13 |  * See `owner.club-announcement.spec.ts` for what the broadcast itself is
  14 |  * and is not (NOT the "Bulk Message" tool).
  15 |  *
  16 |  * This test is a genuine measurement, not an assumption either way - see
  17 |  * its own result before trusting the sheet's "updates live, no refresh"
  18 |  * claim or dismissing it.
  19 |  */
  20 | 
  21 | test.use(asRole('ownerPrimary'));
  22 | 
  23 | test.describe('A club broadcast reaches the member bell', () => {
  24 |   test('CR-008 - the bell reflects a new broadcast without a reload @CR-008 @destructive', async ({
  25 |     browser,
  26 |     clubAnnouncementPage,
  27 |   }, testInfo) => {
  28 |     testInfo.annotations.push({
  29 |       type: 'manual-scenario',
  30 |       description: 'manual-qa/cross-role-journeys.md#CR-008',
  31 |     });
  32 | 
  33 |     const memberCtx = await browser.newContext({ storageState: env.authFile('member') });
  34 |     try {
  35 |       const memberPage = await memberCtx.newPage();
  36 |       await new BasePage(memberPage).gotoAndAwaitClubRole(routes.dashboard);
  37 | 
  38 |       const bell = messagingLocators.notificationBellTrigger(memberPage);
  39 |       await expect(bell, 'the notification bell should be visible for a member.').toBeVisible({
  40 |         timeout: 30_000,
  41 |       });
  42 | 
  43 |       const before = (await messagingLocators.notificationBellBadge(memberPage).textContent().catch(() => null)) ?? '(none)';
  44 | 
  45 |       const stamp = Date.now().toString(36);
  46 |       const title = `[e2e] CR-008 ${stamp}`;
  47 |       const body = `[e2e] Automated broadcast-to-bell check, ${stamp}.`;
  48 | 
  49 |       await clubAnnouncementPage.open();
  50 |       await clubAnnouncementPage.sendAnnouncement(title, body);
  51 | 
  52 |       // THE ACTUAL CLAIM UNDER TEST: without touching `memberPage` again -
  53 |       // no reload, no re-navigation - does the badge change on its own?
  54 |       await expect(
  55 |         messagingLocators.notificationBellBadge(memberPage),
  56 |         `the bell badge did not change from "${before}" without a reload. ` +
  57 |           'If this fails, record the real behaviour rather than assuming the ' +
  58 |           'sheet is right or wrong - see this file\'s header.',
> 59 |       ).not.toHaveText(before, { timeout: 30_000 });
     |             ^ Error: the bell badge did not change from "22" without a reload. If this fails, record the real behaviour rather than assuming the sheet is right or wrong - see this file's header.
  60 |     } finally {
  61 |       await memberCtx.close();
  62 |     }
  63 |   });
  64 | });
  65 | 
```