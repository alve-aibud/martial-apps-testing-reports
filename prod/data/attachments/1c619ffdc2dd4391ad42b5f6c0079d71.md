# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: specs/smoke-testing/04-navigation-core-ui/secretary.blocked.spec.ts >> Secretary is blocked from owner-only screens >> SEC-044 - secretary is not offered Sensei Criteria @SEC-044
- Location: e2e/specs/smoke-testing/04-navigation-core-ui/secretary.blocked.spec.ts:57:7

# Error details

```
Error: "the Sensei Criteria controls" is visible on /dashboard/myClub/cmxjjlktn03cdu5giow6zebji/members?tab=sensei-criteria for a role that must not have it

expect(locator).toHaveCount(expected) failed

Locator:  getByText(/^(Sensei-qualified belt categories|Cat[ée]gories de ceinture qualifiant pour Sensei|Sensei-conferring categories|Cat[ée]gories conf[ée]rant le r[ôo]le de Sensei)$/i).first()
Expected: 0
Received: 1
Timeout:  10000ms

Call log:
  - "the Sensei Criteria controls" is visible on /dashboard/myClub/cmxjjlktn03cdu5giow6zebji/members?tab=sensei-criteria for a role that must not have it with timeout 10000ms
  - waiting for getByText(/^(Sensei-qualified belt categories|Cat[ée]gories de ceinture qualifiant pour Sensei|Sensei-conferring categories|Cat[ée]gories conf[ée]rant le r[ôo]le de Sensei)$/i).first()
    24 × locator resolved to 1 element
       - unexpected value "1"

```

# Page snapshot

```yaml
- generic [active] [ref=e1]:
  - generic [ref=e2]:
    - complementary [ref=e3]:
      - button "Expand sidebar" [ref=e5] [cursor=pointer]
      - navigation [ref=e8]:
        - link [ref=e9] [cursor=pointer]:
          - /url: /dashboard
        - link [ref=e11] [cursor=pointer]:
          - /url: /dashboard/myClub/cmxjjlktn03cdu5giow6zebji/calendar
        - link [ref=e13] [cursor=pointer]:
          - /url: /dashboard/messages
        - link [ref=e15] [cursor=pointer]:
          - /url: /dashboard/myClub/cmxjjlktn03cdu5giow6zebji/members
        - link [ref=e17] [cursor=pointer]:
          - /url: /progress
        - link [ref=e19] [cursor=pointer]:
          - /url: /dashboard/myClub/cmxjjlktn03cdu5giow6zebji/library?standalone=true
        - link [ref=e21] [cursor=pointer]:
          - /url: /support
        - link [ref=e23] [cursor=pointer]:
          - /url: /dashboard/myClub/cmxjjlktn03cdu5giow6zebji/curricula
        - link [ref=e25] [cursor=pointer]:
          - /url: "#"
        - link [ref=e27] [cursor=pointer]:
          - /url: /dashboard/myClub
        - button [ref=e29] [cursor=pointer]
    - banner [ref=e31]:
      - generic [ref=e32]:
        - generic [ref=e33]:
          - link "Martial Apps Logo Martial Apps · Automation Club" [ref=e35] [cursor=pointer]:
            - /url: /dashboard
            - img "Martial Apps Logo" [ref=e36]
            - generic [ref=e37]:
              - generic [ref=e38]: Martial Apps
              - generic [ref=e39]: · Automation Club
          - generic [ref=e40]:
            - generic [ref=e41]:
              - button "Send feedback" [ref=e42] [cursor=pointer]
              - link "Messages" [ref=e52] [cursor=pointer]:
                - /url: /dashboard/messages
              - button "6" [ref=e56] [cursor=pointer]
            - button "C" [ref=e62] [cursor=pointer]
        - generic [ref=e69]:
          - button "Overview" [ref=e70] [cursor=pointer]
          - button "Members" [ref=e71] [cursor=pointer]
          - button "Sites" [ref=e72] [cursor=pointer]
    - main [ref=e73]:
      - generic [ref=e76]:
        - button "Back to roster" [ref=e78] [cursor=pointer]
        - heading "Sensei Criteria" [level=4] [ref=e83]
        - generic [ref=e86]:
          - paragraph [ref=e87]: Choose which belt categories qualify a member for the Sensei role. Any member holding a belt in a checked category becomes eligible. Assistant teachers can be any member, with no belt requirement.
          - generic [ref=e89]:
            - generic [ref=e90]: Sensei-conferring categories
            - generic [ref=e91]:
              - generic [ref=e92] [cursor=pointer]:
                - checkbox "Kyu" [ref=e93]
                - generic [ref=e94]: Kyu
              - generic [ref=e95] [cursor=pointer]:
                - checkbox "Dan" [checked] [ref=e96]
                - generic [ref=e97]: Dan
          - generic [ref=e98]:
            - paragraph [ref=e99]: Members who qualify (3)
            - generic [ref=e100]:
              - generic [ref=e101]:
                - generic [ref=e102]: CC
                - generic [ref=e103]:
                  - paragraph [ref=e104]: Club Co-Owner
                  - generic [ref=e105]: Dan 4
                - generic [ref=e108]: Already Sensei
              - generic [ref=e111]:
                - generic [ref=e112]: CO
                - generic [ref=e113]:
                  - paragraph [ref=e114]: Club Owner
                  - generic [ref=e115]: Dan 5
                - generic [ref=e118]: Already Sensei
              - generic [ref=e121]:
                - generic [ref=e122]: CS
                - generic [ref=e123]:
                  - paragraph [ref=e124]: Club Sensei
                  - generic [ref=e125]: Dan 4
                - generic [ref=e128]: Already Sensei
  - alert [ref=e131]
```

# Test source

```ts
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
  211 |       ).toBeVisible({ timeout: RENDER_TIMEOUT });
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
> 268 |       ).toHaveCount(0);
      |         ^ Error: "the Sensei Criteria controls" is visible on /dashboard/myClub/cmxjjlktn03cdu5giow6zebji/members?tab=sensei-criteria for a role that must not have it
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