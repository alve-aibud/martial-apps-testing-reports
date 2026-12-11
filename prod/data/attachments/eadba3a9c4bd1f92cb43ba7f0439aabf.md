# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: specs/smoke-testing/11-exams-grading-belts/sensei.exam-grading-promotion.spec.ts >> Sensei schedules an exam, grades it, and the promotion sticks >> SEN-005 - the promotions workflow page reflects the exam @SEN-005 @destructive
- Location: e2e/specs/smoke-testing/11-exams-grading-belts/sensei.exam-grading-promotion.spec.ts:201:7

# Error details

```
Error: "[e2e] SEN-004 Exam" should appear in the promotions page's Recent Results once finalized.

expect(locator).toBeVisible() failed

Locator: getByText('[e2e] SEN-004 Exam', { exact: true }).filter({ visible: true }).first()
Expected: visible
Timeout: 15000ms
Error: element(s) not found

Call log:
  - "[e2e] SEN-004 Exam" should appear in the promotions page's Recent Results once finalized. with timeout 15000ms
  - waiting for getByText('[e2e] SEN-004 Exam', { exact: true }).filter({ visible: true }).first()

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
  - button "2"
  - button "C"
  - button "Overview"
  - button "Sites"
- main:
  - button "Go back"
  - heading "Belt Promotions" [level=1]
  - paragraph: Manage eligibility, schedule exams, and record grading results.
  - main:
    - button "Review Eligibility"
    - button "Schedule Exam"
    - button "Conduct Exam"
    - button "Grade"
    - button "Finalize"
    - paragraph: "6"
    - paragraph: Total Students
    - paragraph: "0"
    - paragraph: Eligible
    - paragraph: "6"
    - paragraph: Not Yet
    - paragraph: "0"
    - paragraph: Almost There
    - heading "Students Eligible for Promotion" [level=2]
    - textbox "Search name..."
    - combobox "Filter by belt":
      - option "All Belts" [selected]
    - button "All Curricula"
    - button "All Roles"
    - combobox:
      - option "Name" [selected]
      - option "Belt Level"
      - option "Classes Left"
    - button "All Students"
    - button "Eligible Only"
    - button "Ineligible Only"
    - text: Student Requirements Progress Status CC
    - heading "Club Child" [level=3]
    - text: Kyu 10 → Kyu 9 0 attended 10 required 10 classes short Class attendance CC
    - heading "Club Co-Owner" [level=3]
    - text: Dan 4 → Dan 5 0 attended 280 required 280 classes short Class attendance CM
    - heading "Club Member" [level=3]
    - text: Kyu 7 → Kyu 6 0 attended 40 required 40 classes short Class attendance CO
    - heading "Club Owner" [level=3]
    - text: Dan 5 → Dan 6 0 attended 320 required 320 classes short Class attendance CS
    - heading "Club Secretary" [level=3]
    - text: Kyu 4 → Kyu 3 0 attended 85 required 85 classes short Class attendance CS
    - heading "Club Sensei" [level=3]
    - text: Dan 4 → Dan 5 0 attended 280 required 280 classes short Class attendance Showing 6 of 6 eligible students
    - button "View scheduled exams"
    - heading "Scheduled Exams" [level=2]
    - heading "No exams scheduled" [level=3]
    - paragraph: Select eligible students above to create one.
    - heading "Recent Promotions" [level=2]
    - list:
      - listitem:
        - text: CM
        - heading "Club Member" [level=4]
        - text: 2026-12-11 Kyu 7 Kyu 6 Exam [e2e] OWP-019 Exam
      - listitem:
        - text: CM
        - heading "Club Member" [level=4]
        - text: 2026-12-11 Kyu 7 Dan 10 Manual
      - listitem:
        - text: CM
        - heading "Club Member" [level=4]
        - text: 2026-12-11 Kyu 7 Dan 10 Manual
      - listitem:
        - text: CM
        - heading "Club Member" [level=4]
        - text: 2026-12-11 Kyu 7 Dan 10 Manual
- alert
```

# Test source

```ts
  120 |         examiners,
  121 |         `the reset exam "${EXAM_NAME}" came back with fewer than 2 examiners - ` +
  122 |           `reset-for-testing should not have touched them.`,
  123 |       ).toHaveLength(2);
  124 |     } else {
  125 |       const room = await ensureExamFixturesRoom(ownerApi, clubId, 'SEN-004');
  126 |       const opened = await sitesPage.openCreateEventForm(
  127 |         room.roomRoute,
  128 |         'exam',
  129 |         new Date(Date.now() + 9 * 86_400_000).toISOString().slice(0, 10),
  130 |         '15:00',
  131 |       );
  132 |       expect(opened, 'the exam form did not open from the exam-fixtures room.').toBe(true);
  133 | 
  134 |       // No target-belt step: spec §6.1 removed the exam-level target belt.
  135 |       // Each candidate now carries their own, defaulting to their next belt
  136 |       // (§6.2) and editable on the grading screen - the create form has no
  137 |       // belt field at all since 2026-09 (`ExamForm.tsx`).
  138 | 
  139 |       await sitesPage.pickExamDate(EXAM_DAYS_AHEAD);
  140 |       examiners = await sitesPage.selectExamPeople('Examiners *', 2);
  141 |       expect(examiners, 'two distinct examiners should have been ticked.').toHaveLength(2);
  142 |       expect(new Set(examiners).size, `the same examiner was ticked twice: ${examiners.join(', ')}`).toBe(2);
  143 | 
  144 |       await sitesPage.selectExamPersonByName('Candidates *', candidate?.name ?? '');
  145 | 
  146 |       expect(
  147 |         await sitesPage.examValidationErrors(),
  148 |         'the exam form is already complaining before submit.',
  149 |       ).toEqual([]);
  150 | 
  151 |       examId = await sitesPage.createSimpleEvent(EXAM_NAME, 'exams');
  152 |       expect(examId, 'the exam was submitted but came back without an id.').toBeTruthy();
  153 |     }
  154 | 
  155 |     // Today in the club's timezone, in the 01:00-02:00 slot - see
  156 |     // `makeExamGradable`. `OWP-019` holds 00:00-01:00 and the two files run in
  157 |     // the same group, so the slots must not overlap or whichever lands second
  158 |     // takes a 409 on the examiner they are guaranteed to share.
  159 |     const gradable = await makeExamGradable(
  160 |       ownerApi,
  161 |       clubId,
  162 |       examId as string,
  163 |     );
  164 |     expect(
  165 |       gradable,
  166 |       `could not put "${EXAM_NAME}" on a gradable booking (a few minutes from now on its ` +
  167 |         `site's clock, then wait for it to start) - see makeExamGradable.`,
  168 |     ).toBeTruthy();
  169 | 
  170 |     await gradingPage.open(clubId, examId as string);
  171 | 
  172 |     // Re-read who still needs marking rather than clicking every examiner -
  173 |     // the toggle FLIPS, and `reset-for-testing` leaves `isPresent` alone, so a
  174 |     // reset exam comes back with its examiners still present from last run.
  175 |     // Identical to `OWP-019`; see `examinersNeedingPresence`'s own header.
  176 |     const needPresence = await examinersNeedingPresence(ownerApi, clubId, examId as string);
  177 |     await gradingPage.markExaminersPresent(needPresence);
  178 | 
  179 |     await gradingPage.passCandidate(candidate?.name ?? '');
  180 | 
  181 |     const finalized = await gradingPage.finalize();
  182 |     expect(finalized, 'submitting the finalize confirmation sent no request.').toBeDefined();
  183 |     expect(finalized?.ok, 'POST .../grading/finalize was refused for a sensei.').toBeTruthy();
  184 |     expect(finalized?.passed, 'exactly one candidate should have been marked passed.').toBe(1);
  185 | 
  186 |     const promoted = await ownerApi.get(`${env.apiURL}/clubs/${clubId}/members/${candidateMemberId}`, {
  187 |       headers: { 'x-app-id': env.appId },
  188 |     });
  189 |     const promotedBody = await promoted.json().catch(() => null);
  190 |     const newBeltId = promotedBody?.data?.belt?.id ?? promotedBody?.data?.beltId;
  191 |     expect(
  192 |       newBeltId,
  193 |       "finalizing should have changed the candidate's belt away from what it was before.",
  194 |     ).not.toBe(candidateOriginalBeltId);
  195 |   });
  196 | 
  197 |   /**
  198 |    * `SEN-005` steps mirror `OWP-020` - see that test's comment for why this
  199 |    * is a read/navigation proof, not a second mutation.
  200 |    */
  201 |   test('SEN-005 - the promotions workflow page reflects the exam @SEN-005 @destructive', async ({
  202 |     page,
  203 |     clubId,
  204 |   }, testInfo) => {
  205 |     testInfo.annotations.push({
  206 |       type: 'manual-scenario',
  207 |       description: 'manual-qa/role-sensei.md#SEN-005',
  208 |     });
  209 | 
  210 |     await page.goto(`/dashboard/myClub/${clubId}/promotions`, { waitUntil: 'domcontentloaded' });
  211 |     await expect(
  212 |       page.getByText(/access denied|accès refusé/i),
  213 |       'the promotions page should not deny access to a sensei.',
  214 |     ).toHaveCount(0, { timeout: 15_000 });
  215 | 
  216 |     await expect(
  217 |       page.getByText(EXAM_NAME, { exact: true }).filter({ visible: true }).first(),
  218 |       `"${EXAM_NAME}" should appear in the promotions page's Recent Results ` +
  219 |         'once finalized.',
> 220 |     ).toBeVisible({ timeout: 15_000 });
      |       ^ Error: "[e2e] SEN-004 Exam" should appear in the promotions page's Recent Results once finalized.
  221 |   });
  222 | 
  223 |   /**
  224 |    * `ownerApi`, NOT the file's own `request` fixture - `PUT
  225 |    * .../members/:memberId/info` is gated to `club_owner_primary`,
  226 |    * `club_owner` and `secretary` only (`clubRoutes.js` line 873); a sensei
  227 |    * cannot call it. Since `test.use(asRole('sensei'))` at the top of this
  228 |    * file makes the bare `request` fixture sensei-authenticated too, using it
  229 |    * here silently 403'd on every attempt - confirmed the restore never
  230 |    * actually happened despite `afterAll` reporting a "CLEANUP FAILED" each
  231 |    * time, rather than the (mistaken) belt-change assumption behind that
  232 |    * message.
  233 |    */
  234 |   // Wrapped in try/finally so the parent-account lock releases even when
  235 |   // there is nothing to restore or the restore itself throws - see the
  236 |   // identical note in owner.exam-grading-promotion.spec.ts.
  237 |   test.afterAll(async ({ ownerApi, clubId }) => {
  238 |     try {
  239 |       // Off today's calendar first, before any early return - see the
  240 |       // identical note in owner.exam-grading-promotion.spec.ts.
  241 |       // Day 22, not 21: OWP-019 parks on day 21 and the two share examiners -
  242 |       // the same day and time is a 409, which left this exam on TODAY (2026-12-11).
  243 |       if (examId) await parkExamAwayFromToday(ownerApi, clubId, examId, 22);
  244 | 
  245 |       if (!candidateMemberId || !candidateOriginalBeltId) return;
  246 | 
  247 |       // See the identical note in owner.exam-grading-promotion.spec.ts -
  248 |       // skips a redundant PUT that the API refuses rather than no-ops.
  249 |       const current = await ownerApi.get(`${env.apiURL}/clubs/${clubId}/members/${candidateMemberId}`, {
  250 |         headers: { 'x-app-id': env.appId },
  251 |       });
  252 |       const currentBody = await current.json().catch(() => null);
  253 |       const currentBeltId = currentBody?.data?.belt?.id ?? currentBody?.data?.beltId;
  254 |       if (currentBeltId === candidateOriginalBeltId) return;
  255 | 
  256 |       const restored = await ownerApi
  257 |         .put(`${env.apiURL}/clubs/${clubId}/members/${candidateMemberId}/info`, {
  258 |           headers: { 'x-app-id': env.appId },
  259 |           data: { beltId: candidateOriginalBeltId },
  260 |         })
  261 |         .then((r) => r.ok())
  262 |         .catch(() => false);
  263 | 
  264 |       if (!restored) {
  265 |         // eslint-disable-next-line no-console
  266 |         console.error(
  267 |           `CLEANUP FAILED: could not restore ${ROLES.parent.email}'s original ` +
  268 |             `belt (${candidateOriginalBeltId}). Fix by hand: PUT ` +
  269 |             `.../clubs/${clubId}/members/${candidateMemberId}/info with ` +
  270 |             `beltId=${candidateOriginalBeltId}.`,
  271 |         );
  272 |       }
  273 |     } finally {
  274 |       releaseParentLock?.();
  275 |     }
  276 |   });
  277 | });
  278 | 
```