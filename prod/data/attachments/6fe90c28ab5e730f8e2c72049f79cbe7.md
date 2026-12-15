# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: specs/smoke-testing/15-video-library/sensei.library.spec.ts >> Sensei can manage the club library >> SEN-008 - sensei IS offered the library manage link @SEN-008
- Location: e2e/specs/smoke-testing/15-video-library/sensei.library.spec.ts:72:7

# Error details

```
Error: "Manage library" did not appear on /dashboard/myClub/cmxjjlktn03cdu5giow6zebji/library for a role that must have it - the matching absence test elsewhere therefore proves nothing

expect(locator).toBeVisible() failed

Locator: getByRole('link', { name: /^(Manage library|G[ée]rer la biblioth[èe]que)$/i }).first()
Expected: visible
Timeout: 30000ms
Error: element(s) not found

Call log:
  - "Manage library" did not appear on /dashboard/myClub/cmxjjlktn03cdu5giow6zebji/library for a role that must have it - the matching absence test elsewhere therefore proves nothing with timeout 30000ms
  - waiting for getByRole('link', { name: /^(Manage library|G[ée]rer la biblioth[èe]que)$/i }).first()

```

```yaml
- complementary:
  - button "Expand sidebar"
  - navigation:
    - link:
      - /url: /dashboard
    - link:
      - /url: /dashboard/myClub/cmxjjlktn03cdu5giow6zebji/calendar
    - link:
      - /url: /dashboard/messages
    - link:
      - /url: /progress
    - link:
      - /url: /dashboard/myClub/cmxjjlktn03cdu5giow6zebji/library?standalone=true
    - link:
      - /url: /support
    - link:
      - /url: /dashboard/myClub/cmxjjlktn03cdu5giow6zebji/curricula
    - link:
      - /url: "#"
    - link:
      - /url: /dashboard/myClub
    - button
- banner:
  - link "Martial Apps Logo Martial Apps · Automation Club":
    - /url: /dashboard
    - img "Martial Apps Logo"
    - text: Martial Apps · Automation Club
  - button "Send feedback"
  - link "Messages":
    - /url: /dashboard/messages
  - button "17"
  - button "C"
  - button "Overview"
  - button "Sites"
- main:
  - button "Go back"
  - button "Video Library":
    - heading "Video Library" [level=1]
  - paragraph: Explore techniques and moves by belt level
  - button "AUTOMATION CLUB"
  - text: "Viewing: Automation Club"
  - textbox "Search moves..."
  - link "Warm-up":
    - /url: /dashboard/myClub/cmxjjlktn03cdu5giow6zebji/library/warmup
  - button "All"
  - button "Kyu"
  - button "Kyu 10"
  - button "Kyu 9"
  - button "Kyu 8"
  - button "Kyu 7"
  - button "Kyu 6"
  - button "Kyu 5"
  - button "Kyu 4"
  - button "Kyu 3"
  - button "Kyu 2"
  - button "Kyu 1"
  - button "Dan"
  - button "Dan 1"
  - button "Dan 2"
  - button "Dan 3"
  - button "Dan 4"
  - button "Dan 5"
  - button "Dan 6"
  - button "Dan 7"
  - button "Dan 8"
  - button "Dan 9"
  - button "Dan 10"
  - combobox: All types
  - combobox: "Sort: Belt Rank"
  - text: 9 moves
  - button "Grid view"
  - button "List view"
  - link "Rising Face Block Master 2 Age Uke Rising Face Block Kyu 9 Block Master Video 1 VID Video 2 VID":
    - /url: /dashboard/myClub/cmxjjlktn03cdu5giow6zebji/library/cmpuh79t1004t3551ird8toma
    - img "Rising Face Block"
    - text: Master
    - img
    - text: 2 Age Uke Rising Face Block Kyu 9 Block Master
    - img "Video 1"
    - text: VID
    - img "Video 2"
    - text: VID
  - link "Stomp Kick Master 2 Fumikomi Stomp Kick Kyu 9 Kick Master Video 1 VID Video 2 VID":
    - /url: /dashboard/myClub/cmxjjlktn03cdu5giow6zebji/library/cmpuh79xd005p3551mdxp75h5
    - img "Stomp Kick"
    - text: Master
    - img
    - text: 2 Fumikomi Stomp Kick Kyu 9 Kick Master
    - img "Video 1"
    - text: VID
    - img "Video 2"
    - text: VID
  - link "Groin Block Master 2 Gedan Barai Groin Block Kyu 9 Block Master Video 1 VID Video 2 VID":
    - /url: /dashboard/myClub/cmxjjlktn03cdu5giow6zebji/library/cmpuh79si004p3551isszq5ni
    - img "Groin Block"
    - text: Master
    - img
    - text: 2 Gedan Barai Groin Block Kyu 9 Block Master
    - img "Video 1"
    - text: VID
    - img "Video 2"
    - text: VID
  - link "Reverse Punch Master 2 Gyaku Zuki Reverse Punch Kyu 9 Punch Master Video 1 VID Video 2 VID":
    - /url: /dashboard/myClub/cmxjjlktn03cdu5giow6zebji/library/cmpuh79uh00533551bm39bao7
    - img "Reverse Punch"
    - text: Master
    - img
    - text: 2 Gyaku Zuki Reverse Punch Kyu 9 Punch Master
    - img "Video 1"
    - text: VID
    - img "Video 2"
    - text: VID
  - link "Knee Kick Master 2 Hiza Geri Knee Kick Kyu 9 Kick Master Video 1 VID Video 2 VID":
    - /url: /dashboard/myClub/cmxjjlktn03cdu5giow6zebji/library/cmpuh79wt005l355186srjf9z
    - img "Knee Kick"
    - text: Master
    - img
    - text: 2 Hiza Geri Knee Kick Kyu 9 Kick Master
    - img "Video 1"
    - text: VID
    - img "Video 2"
    - text: VID
  - link "Horse Stance Master 2 Kiba Dachi Horse Stance Kyu 9 Stance Master Video 1 VID Video 2 VID":
    - /url: /dashboard/myClub/cmxjjlktn03cdu5giow6zebji/library/cmpuh79r4004f3551riqp48jp
    - img "Horse Stance"
    - text: Master
    - img
    - text: 2 Kiba Dachi Horse Stance Kyu 9 Stance Master
    - img "Video 1"
    - text: VID
    - img "Video 2"
    - text: VID
  - link "Jab Punch Master 2 Kizame Zuki Jab Punch Kyu 9 Punch Master Video 1 VID Video 2 VID":
    - /url: /dashboard/myClub/cmxjjlktn03cdu5giow6zebji/library/cmpuh79v100573551qgi5jpxy
    - img "Jab Punch"
    - text: Master
    - img
    - text: 2 Kizame Zuki Jab Punch Kyu 9 Punch Master
    - img "Video 1"
    - text: VID
    - img "Video 2"
    - text: VID
  - link "Front Snap Kick Master 2 Mae Geri Keage Front Snap Kick Kyu 9 Kick Master Video 1 VID Video 2 VID":
    - /url: /dashboard/myClub/cmxjjlktn03cdu5giow6zebji/library/cmpuh79w8005h3551z1tdqmkg
    - img "Front Snap Kick"
    - text: Master
    - img
    - text: 2 Mae Geri Keage Front Snap Kick Kyu 9 Kick Master
    - img "Video 1"
    - text: VID
    - img "Video 2"
    - text: VID
  - link "Lunge Punch Master 2 Oi Zuki Lunge Punch Kyu 9 Punch Master Video 1 VID Video 2 VID":
    - /url: /dashboard/myClub/cmxjjlktn03cdu5giow6zebji/library/cmpuh79tt004z3551u3ne77p8
    - img "Lunge Punch"
    - text: Master
    - img
    - text: 2 Oi Zuki Lunge Punch Kyu 9 Punch Master
    - img "Video 1"
    - text: VID
    - img "Video 2"
    - text: VID
- alert
```

# Test source

```ts
  111 |   }
  112 | 
  113 |   /**
  114 |    * Arrive at this screen the way a user does - by following a route that
  115 |    * redirects here - and assert both where we landed and what is offered.
  116 |    *
  117 |    * `/dashboard/myClub` is the case this exists for. The sheets call it a club
  118 |    * picker; it is not. It redirects to the first club the account belongs to
  119 |    * (myClub/page.tsx ~line 13), so the thing to assert is the landing URL, not
  120 |    * a list of clubs to choose from.
  121 |    *
  122 |    * Controls are checked on the same load, because getting here costs a full
  123 |    * club-role resolution and these screens are slow.
  124 |    */
  125 |   async expectReachedVia(
  126 |     from: string,
  127 |     expectedRoute: string,
  128 |     controls: { present: NamedControl[]; absent: NamedControl[] } = { present: [], absent: [] },
  129 |   ): Promise<void> {
  130 |     const escaped = expectedRoute.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');
  131 |     await this.gotoExpectingRedirect(from, new RegExp(`${escaped}/?$`));
  132 | 
  133 |     await expect(
  134 |       this.marker(),
  135 |       `${from} redirected to ${expectedRoute}, but the page never rendered for this role`,
  136 |     ).toBeVisible({ timeout: RENDER_TIMEOUT });
  137 | 
  138 |     await this.expectNotBlocked(expectedRoute);
  139 | 
  140 |     for (const { label, locator } of controls.present) {
  141 |       await expect(
  142 |         locator(this.page).first(),
  143 |         `"${label}" did not appear on ${expectedRoute} for a role that must have it`,
  144 |       ).toBeVisible({ timeout: RENDER_TIMEOUT });
  145 |     }
  146 | 
  147 |     for (const { label, locator } of controls.absent) {
  148 |       await expect(
  149 |         locator(this.page),
  150 |         `"${label}" is visible on ${expectedRoute} for a role that must not have it`,
  151 |       ).toHaveCount(0);
  152 |     }
  153 |   }
  154 | 
  155 |   /**
  156 |    * Both directions on one screen, in a single visit.
  157 |    *
  158 |    * The "you get these, but not those" scenarios - a staff role that is offered
  159 |    * the Members tab and withheld the Settings tab, for instance. Calling
  160 |    * expectControlsPresent and expectControlsAbsent in turn would load the page
  161 |    * twice, and these screens take 5-8s just to resolve their club role.
  162 |    *
  163 |    * The present list also does the absence list's positive-control work: it
  164 |    * proves the page reached the state where controls render at all, on the same
  165 |    * load, for the same role.
  166 |    */
  167 |   async expectControls(
  168 |     route: string,
  169 |     { present, absent }: { present: NamedControl[]; absent: NamedControl[] },
  170 |   ): Promise<void> {
  171 |     await this.gotoAndAwaitClubRole(route);
  172 | 
  173 |     await expect(
  174 |       this.marker(),
  175 |       `expected ${route} to render for this role, but its content never appeared`,
  176 |     ).toBeVisible({ timeout: RENDER_TIMEOUT });
  177 | 
  178 |     for (const { label, locator } of present) {
  179 |       await expect(
  180 |         locator(this.page).first(),
  181 |         `"${label}" did not appear on ${route} for a role that must have it`,
  182 |       ).toBeVisible({ timeout: RENDER_TIMEOUT });
  183 |     }
  184 | 
  185 |     for (const { label, locator } of absent) {
  186 |       await expect(
  187 |         locator(this.page),
  188 |         `"${label}" is visible on ${route} for a role that must not have it`,
  189 |       ).toHaveCount(0);
  190 |     }
  191 |   }
  192 | 
  193 |   /**
  194 |    * The mirror image, and the reason the absence checks mean anything: prove
  195 |    * the very same selectors DO match for a role that should have the controls.
  196 |    * See the false-green rule in README section 7.
  197 |    */
  198 |   async expectControlsPresent(route: string, controls: NamedControl[]): Promise<void> {
  199 |     await this.gotoAndAwaitClubRole(route);
  200 | 
  201 |     await expect(
  202 |       this.marker(),
  203 |       `expected ${route} to render for this role, but its content never appeared`,
  204 |     ).toBeVisible({ timeout: RENDER_TIMEOUT });
  205 | 
  206 |     for (const { label, locator } of controls) {
  207 |       await expect(
  208 |         locator(this.page).first(),
  209 |         `"${label}" did not appear on ${route} for a role that must have it - ` +
  210 |           `the matching absence test elsewhere therefore proves nothing`,
> 211 |       ).toBeVisible({ timeout: RENDER_TIMEOUT });
      |         ^ Error: "Manage library" did not appear on /dashboard/myClub/cmxjjlktn03cdu5giow6zebji/library for a role that must have it - the matching absence test elsewhere therefore proves nothing
  212 |     }
  213 |   }
  214 | 
  215 |   /**
  216 |    * Assert content is WITHHELD from this role - but only once the page has
  217 |    * had the data it would need to render it.
  218 |    *
  219 |    * ==========================================================================
  220 |    * WHY `expectControls`' instant absence check is not enough here - found
  221 |    * 2026-10-15 on `SEC-044`.
  222 |    * ==========================================================================
  223 |    *
  224 |    * `expectControls` judges absence the moment its marker appears. That is
  225 |    * fine when the withheld control renders in the same pass as the marker.
  226 |    * It is NOT fine when the control waits on a fetch of its own: the
  227 |    * Sensei Criteria section shows a spinner until `GET /belts/club/:id`
  228 |    * answers, so an instant check passes during the spinner for EVERY role.
  229 |    * That is exactly how `SEC-044` went green while a secretary was in fact
  230 |    * being shown the whole section - category toggles and "Make Sensei"
  231 |    * buttons included. Proven by screenshot after a 12 s wait.
  232 |    *
  233 |    * So: arm the wait for the response the control depends on BEFORE
  234 |    * navigating, land, wait for it, give one render tick, then judge. The
  235 |    * response must be one the page fires for allowed AND withheld roles alike,
  236 |    * or the wait itself becomes the thing that differs by role.
  237 |    */
  238 |   async expectWithheldAfterLoad(
  239 |     route: string,
  240 |     settleOn: RegExp,
  241 |     absent: NamedControl[],
  242 |   ): Promise<void> {
  243 |     const settled = this.page
  244 |       .waitForResponse(
  245 |         (r) => settleOn.test(new URL(r.url()).pathname) && r.request().method() === 'GET',
  246 |         { timeout: RENDER_TIMEOUT },
  247 |       )
  248 |       .catch(() => undefined);
  249 | 
  250 |     await this.gotoAndAwaitClubRole(route);
  251 |     await expect(
  252 |       this.marker(),
  253 |       `expected ${route} to render for this role, but its content never appeared`,
  254 |     ).toBeVisible({ timeout: RENDER_TIMEOUT });
  255 | 
  256 |     expect(
  257 |       await settled,
  258 |       `${route} never fired the request its gated content depends on ` +
  259 |         `(${settleOn}), so absence below could not be judged.`,
  260 |     ).toBeDefined();
  261 |     // One render tick for the cached query to reach the gated component.
  262 |     await this.page.waitForTimeout(1_500);
  263 | 
  264 |     for (const { label, locator } of absent) {
  265 |       await expect(
  266 |         locator(this.page),
  267 |         `"${label}" is visible on ${route} for a role that must not have it`,
  268 |       ).toHaveCount(0);
  269 |     }
  270 |   }
  271 | 
  272 |   /**
  273 |    * `MEM-004` step 2. The belt-progress counter on the club-scoped progress
  274 |    * page (spec §5.6 counter 1 - classes toward the current belt, reset on
  275 |    * every promotion).
  276 |    *
  277 |    * The old "Classes at Current Belt" card is gone: since the belt redesign
  278 |    * this page renders the same `StudentProgressView` as `/progress`, so the
  279 |    * read is shared - see `readProgressCounter`.
  280 |    */
  281 |   async readBeltProgressCounter(): Promise<number> {
  282 |     return readProgressCounter(this.page, BELT_COUNTER_RULE, 'the belt-progress counter');
  283 |   }
  284 | }
  285 | 
```