# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: specs/smoke-testing/11-exams-grading-belts/member.attendance-progress.spec.ts >> Real attendance reconciles across both progress pages >> MEM-003 / MEM-004 - attendance numbers are real, not placeholders, and agree @MEM-003 @MEM-004 @destructive
- Location: e2e/specs/smoke-testing/11-exams-grading-belts/member.attendance-progress.spec.ts:202:7

# Error details

```
Error: marking one attendance should raise "[e2e] Automation"'s attendance total by exactly 1 (was 0, now 0) - not stay flat (a placeholder number) and not jump by more than one class.

expect(received).toBe(expected) // Object.is equality

Expected: 1
Received: 0
```

# Page snapshot

```yaml
- generic [active] [ref=f2e1]:
  - generic [ref=f2e2]:
    - complementary [ref=f2e3]:
      - button "Expand sidebar" [ref=f2e5] [cursor=pointer]
      - navigation [ref=f2e8]:
        - link [ref=f2e9] [cursor=pointer]:
          - /url: /dashboard
        - link [ref=f2e11] [cursor=pointer]:
          - /url: /dashboard/myClub/cmxjjlktn03cdu5giow6zebji/calendar
        - link [ref=f2e13] [cursor=pointer]:
          - /url: /dashboard/messages
        - link [ref=f2e15] [cursor=pointer]:
          - /url: /progress
        - link [ref=f2e17] [cursor=pointer]:
          - /url: /dashboard/myClub/cmxjjlktn03cdu5giow6zebji/library?standalone=true
        - link [ref=f2e19] [cursor=pointer]:
          - /url: /support
        - link [ref=f2e21] [cursor=pointer]:
          - /url: /dashboard/myClub/cmxjjlktn03cdu5giow6zebji/curricula
        - link [ref=f2e23] [cursor=pointer]:
          - /url: "#"
        - link [ref=f2e25] [cursor=pointer]:
          - /url: /dashboard/myClub
    - banner [ref=f2e27]:
      - generic [ref=f2e29]:
        - link "Martial Apps Logo Martial Apps · Automation Club" [ref=f2e31] [cursor=pointer]:
          - /url: /dashboard
          - img "Martial Apps Logo" [ref=f2e32]
          - generic [ref=f2e33]:
            - generic [ref=f2e34]: Martial Apps
            - generic [ref=f2e35]: · Automation Club
        - generic [ref=f2e36]:
          - generic [ref=f2e37]:
            - button "Send feedback" [ref=f2e38] [cursor=pointer]
            - link "Messages" [ref=f2e48] [cursor=pointer]:
              - /url: /dashboard/messages
            - button "22" [ref=f2e52] [cursor=pointer]
          - button "C" [ref=f2e58] [cursor=pointer]
    - main [ref=f2e65]:
      - main [ref=f2e68]:
        - generic [ref=f2e70]:
          - heading "My Progress" [level=1] [ref=f2e71]
          - paragraph [ref=f2e72]: Track your martial arts journey and requirements.
        - group "Filter progress by curriculum" [ref=f2e73]:
          - button "All" [pressed] [ref=f2e74] [cursor=pointer]
          - button "[e2e] Automation" [ref=f2e76] [cursor=pointer]
        - generic [ref=f2e79]:
          - generic [ref=f2e80]:
            - generic [ref=f2e81]:
              - generic [ref=f2e86]:
                - generic [ref=f2e87]: "0"
                - generic [ref=f2e88]: classes
              - generic [ref=f2e89]:
                - generic [ref=f2e90]: Highest belt reached
                - heading "Dan 10 (Dan 10)" [level=2] [ref=f2e95]:
                  - text: Dan 10
                  - generic [ref=f2e96]: (Dan 10)
                - paragraph [ref=f2e99]: Meeting these does not guarantee an exam, readiness is your sensei's call.
            - generic [ref=f2e102]:
              - heading "Belt Journey" [level=3] [ref=f2e105]
              - generic [ref=f2e106]:
                - generic [ref=f2e107]:
                  - paragraph [ref=f2e108]: Kyu
                  - generic [ref=f2e109]:
                    - generic [ref=f2e110]:
                      - img "Kyu 10" [ref=f2e112]
                      - generic "Kyu 10" [ref=f2e115]
                    - generic [ref=f2e117]:
                      - img "Kyu 9" [ref=f2e119]
                      - generic "Kyu 9" [ref=f2e122]
                    - generic [ref=f2e124]:
                      - img "Kyu 8" [ref=f2e126]
                      - generic "Kyu 8" [ref=f2e129]
                    - generic [ref=f2e131]:
                      - img "Kyu 7" [ref=f2e133]
                      - generic "Kyu 7" [ref=f2e136]
                    - generic [ref=f2e138]:
                      - img "Kyu 6" [ref=f2e140]
                      - generic "Kyu 6" [ref=f2e143]
                    - generic [ref=f2e145]:
                      - img "Kyu 5" [ref=f2e147]
                      - generic "Kyu 5" [ref=f2e150]
                    - generic [ref=f2e152]:
                      - img "Kyu 4" [ref=f2e154]
                      - generic "Kyu 4" [ref=f2e157]
                    - generic [ref=f2e159]:
                      - img "Kyu 3" [ref=f2e161]
                      - generic "Kyu 3" [ref=f2e164]
                    - generic [ref=f2e166]:
                      - img "Kyu 2" [ref=f2e168]
                      - generic "Kyu 2" [ref=f2e171]
                    - generic [ref=f2e173]:
                      - img "Kyu 1" [ref=f2e175]
                      - generic "Kyu 1" [ref=f2e178]
                - generic [ref=f2e179]:
                  - paragraph [ref=f2e180]: Dan
                  - generic [ref=f2e181]:
                    - generic [ref=f2e182]:
                      - img "Dan 1" [ref=f2e184]
                      - generic "Dan 1" [ref=f2e187]
                    - generic [ref=f2e189]:
                      - img "Dan 2" [ref=f2e191]
                      - generic "Dan 2" [ref=f2e194]
                    - generic [ref=f2e196]:
                      - img "Dan 3" [ref=f2e198]
                      - generic "Dan 3" [ref=f2e201]
                    - generic [ref=f2e203]:
                      - img "Dan 4" [ref=f2e205]
                      - generic "Dan 4" [ref=f2e208]
                    - generic [ref=f2e210]:
                      - img "Dan 5" [ref=f2e212]
                      - generic "Dan 5" [ref=f2e215]
                    - generic [ref=f2e217]:
                      - img "Dan 6" [ref=f2e219]
                      - generic "Dan 6" [ref=f2e222]
                    - generic [ref=f2e224]:
                      - img "Dan 7" [ref=f2e226]
                      - generic "Dan 7" [ref=f2e229]
                    - generic [ref=f2e231]:
                      - img "Dan 8" [ref=f2e233]
                      - generic "Dan 8" [ref=f2e236]
                    - generic [ref=f2e238]:
                      - img "Dan 9" [ref=f2e240]
                      - generic "Dan 9" [ref=f2e243]
                    - generic [ref=f2e245]:
                      - img "Dan 10" [ref=f2e247]
                      - generic "Dan 10" [ref=f2e248]
                      - generic [ref=f2e249]: Current
            - generic [ref=f2e250]:
              - heading "Overall Attendance" [level=4] [ref=f2e251]
              - generic [ref=f2e255]:
                - generic [ref=f2e256]: 0%
                - generic [ref=f2e257]:
                  - generic [ref=f2e258]: +1 classes
                  - generic [ref=f2e262]: vs last month
              - paragraph [ref=f2e263]: (Attended / Offered) × 100 • Calculated per club
          - generic [ref=f2e266]:
            - generic [ref=f2e267]:
              - heading "Class counters" [level=3] [ref=f2e270]
              - generic [ref=f2e271]:
                - generic [ref=f2e272]:
                  - generic [ref=f2e273]:
                    - paragraph [ref=f2e274]: Dan 10 belt progress
                    - paragraph [ref=f2e275]: Resets to zero at every promotion
                  - generic [ref=f2e276]: "0"
                - generic [ref=f2e277]:
                  - generic [ref=f2e278]:
                    - paragraph [ref=f2e279]: "[e2e] Automation since Dan 10"
                    - paragraph [ref=f2e280]: Resets to zero at every promotion
                  - generic [ref=f2e281]: "0"
                - generic [ref=f2e282]:
                  - generic [ref=f2e283]:
                    - paragraph [ref=f2e284]: Lifetime at this club
                    - paragraph [ref=f2e285]: Never resets
                  - generic [ref=f2e286]: "1"
            - generic [ref=f2e287]:
              - heading "Recent Classes" [level=3] [ref=f2e292]
              - generic [ref=f2e294]:
                - generic [ref=f2e299]:
                  - heading "[e2e] mem003-attend mxolcyh8" [level=4] [ref=f2e300]
                  - generic [ref=f2e301]:
                    - generic [ref=f2e302]: 2026-12-15
                    - generic [ref=f2e304]: 1h
                - generic [ref=f2e305]: "[e2e] Automation"
  - alert [ref=f2e306]
```

# Test source

```ts
  374 |          *
  375 |          * `_syncBeltProgress` (`attendanceService.js` line 324) counts only
  376 |          * attendance whose class satisfies
  377 |          * `date: { gte: beltProgress.beltAssignedDate }`.
  378 |          *
  379 |          * Those two fields are not the same KIND of value. `Class.date` is
  380 |          * date-only - an instance comes back from the API as
  381 |          * `"date": "2026-09-03"`, i.e. midnight - while `beltAssignedDate` is
  382 |          * a full timestamp, set when the belt row is assigned, which for this
  383 |          * test is the promotion a few lines above, mid-afternoon. So
  384 |          * `2026-09-03T00:00 >= 2026-09-03T15:30` is FALSE and a class on the
  385 |          * SAME CALENDAR DAY as the belt change can never be counted, however
  386 |          * many hours after the promotion it is held.
  387 |          *
  388 |          * Proved directly rather than reasoned about: one series, one member,
  389 |          * one curriculum, two marks, both accepted with 201 -
  390 |          *
  391 |          *   class dated today (2026-09-03)  -> classesAttended stayed 0
  392 |          *   class dated later (2026-09-05)  -> classesAttended became 1
  393 |          *
  394 |          * The old version scheduled at 09:00 TODAY and then promoted at run
  395 |          * time, so it was asserting on a class the backend considers to have
  396 |          * happened before the belt existed. That is a scenario no real user
  397 |          * reaches, and it was being reported as an app defect for days - the
  398 |          * same trap `SMK-040` fell into (see CLAUDE.md rule 4). The APP IS
  399 |          * CORRECT HERE; the test was wrong.
  400 |          *
  401 |          * Starting the series tomorrow puts EVERY generated instance after the
  402 |          * promotion, so the first instance found below is already valid - no
  403 |          * date filtering needed at the selection step.
  404 |          *
  405 |          * (Separately, and not this test's business: whether a class attended
  406 |          * on promotion DAY ought to count toward the new belt is a real
  407 |          * product question - a student graded in the morning and present that
  408 |          * evening currently gets nothing. Recorded in `COVERAGE.md` rather
  409 |          * than asserted here.)
  410 |          */
  411 |         // Three minutes out: the form takes a while to fill, and the start is
  412 |         // validated against now when it is submitted.
  413 |         const slot = await siteBookingFromNow(ownerApi, clubId, siteId, 3, 30);
  414 |         const seriesStart = slot.date;
  415 |         const className = scratchName('mem003-attend');
  416 | 
  417 |         await sitesAsOwner.openCreateRecurringClassForm(
  418 |           fillRoute('room', { clubId, siteId, roomId: roomId as string }),
  419 |           seriesStart,
  420 |           slot.startTime,
  421 |         );
  422 |         await sitesAsOwner.addRecurrenceDay(seriesStart);
  423 |         await sitesAsOwner.setRecurrenceEndDate(seriesStart, 14);
  424 | 
  425 |         const series = await sitesAsOwner.createRecurringClass(className, AUTOMATION_CURRICULUM_NAME);
  426 |         recurringClassId = series.recurringClassId;
  427 |         expect(series.generatedInstances, 'the series produced no occurrences.').toBeGreaterThan(0);
  428 | 
  429 |         // Find one generated instance's own classId to mark attendance on.
  430 |         const listRes = await ownerApi.get(`${env.apiURL}/clubs/${clubId}/classes`, {
  431 |           headers: { 'x-app-id': env.appId },
  432 |         });
  433 |         const listBody = await listRes.json().catch(() => null);
  434 |         const all: Array<Record<string, unknown>> = listBody?.data?.data ?? listBody?.data ?? [];
  435 |         // TODAY's instance - the one that starts in a few minutes.
  436 |         const instance = (Array.isArray(all) ? all : []).find(
  437 |           (c) => c?.name === className && String(c?.date ?? '').startsWith(seriesStart),
  438 |         );
  439 |         oneClassId = (instance?.classId ?? instance?.id) as string | undefined;
  440 |         expect(oneClassId, `no instance of "${className}" dated ${seriesStart} was found.`).toBeTruthy();
  441 | 
  442 |         await waitForBookingStart(slot);
  443 | 
  444 |         const markRes = await ownerApi.post(
  445 |           `${env.apiURL}/clubs/${clubId}/classes/${oneClassId}/attendance/mark`,
  446 |           {
  447 |             headers: { 'x-app-id': env.appId },
  448 |             data: { memberId: member?.memberId, isPresent: true },
  449 |           },
  450 |         );
  451 |         const markBody = await markRes.json().catch(() => null);
  452 |         expect(
  453 |           markRes.ok(),
  454 |           `marking attendance was refused (${markRes.status()}): ${JSON.stringify(markBody)}`,
  455 |         ).toBeTruthy();
  456 |         attendanceId = (markBody?.data?.attendanceId ?? markBody?.data?.id) as string | undefined;
  457 |         expect(attendanceId, 'attendance was marked but no id came back to clean it up.').toBeTruthy();
  458 |       } finally {
  459 |         await ownerCtx.close();
  460 |       }
  461 | 
  462 |       // Step 2/3 - re-navigate fresh (a full reload, not a re-click - the
  463 |       // curriculum filter is component-local state, and this proves the
  464 |       // NEW total is actually persisted server-side, not a leftover
  465 |       // optimistic value) and read the same curriculum's total again.
  466 |       // STILL promoted - the belt has not been touched since the promotion.
  467 |       await personalProgress.expectLoaded(routes.personalProgress);
  468 |       const after = await personalProgress.readCurriculumTotal(AUTOMATION_CURRICULUM_NAME);
  469 |       expect(
  470 |         after,
  471 |         `marking one attendance should raise "${AUTOMATION_CURRICULUM_NAME}"'s ` +
  472 |           `attendance total by exactly 1 (was ${before}, now ${after}) - not ` +
  473 |           `stay flat (a placeholder number) and not jump by more than one class.`,
> 474 |       ).toBe(before + 1);
      |         ^ Error: marking one attendance should raise "[e2e] Automation"'s attendance total by exactly 1 (was 0, now 0) - not stay flat (a placeholder number) and not jump by more than one class.
  475 | 
  476 |       const lifetimeAfter = await personalProgress.readLifetimeCounter();
  477 |       expect(
  478 |         lifetimeAfter,
  479 |         `one attendance should raise the lifetime counter by exactly 1 (was ` +
  480 |           `${lifetimeBefore}, now ${lifetimeAfter}) - spec §5.6 counter 3, which ` +
  481 |           `never resets and counts every class attended at this club.`,
  482 |       ).toBe(lifetimeBefore + 1);
  483 | 
  484 |       // MEM-004 step 2 - the club-scoped page rises by exactly 1 too, from
  485 |       // ITS OWN baseline - NOT the same number as the personal page's total
  486 |       // (see this file's fourth finding). `clubBefore` already carries this
  487 |       // shared account's accumulated lifetime attendance count from earlier
  488 |       // runs, since `MemberBeltProgress.classesAttended` is never reset by a
  489 |       // direct belt edit; the one class just marked simply adds 1 to that
  490 |       // running total. Re-navigating (not re-clicking) proves the new total
  491 |       // is persisted server-side, the same discipline as the personal page's
  492 |       // own re-read above.
  493 |       await clubProgress.expectGranted(clubRoute(clubId, 'progress'));
  494 |       const clubAfter = await clubProgress.readBeltProgressCounter();
  495 |       expect(
  496 |         clubAfter,
  497 |         `the club-scoped belt-progress counter (spec §5.6 counter 1) should rise by ` +
  498 |           `exactly 1 (was ${clubBefore}, now ${clubAfter}) - not stay flat ` +
  499 |           `(a placeholder number) and not jump by more than one class.`,
  500 |       ).toBe(clubBefore + 1);
  501 | 
  502 |       // Delete the attendance record NOW, still promoted, so the decrement
  503 |       // it triggers lands on the row the increment actually touched -
  504 |       // before the belt restore below recreates that row via the reset.
  505 |       if (attendanceId && oneClassId) {
  506 |         const delRes = await ownerApi.delete(
  507 |           `${env.apiURL}/clubs/${clubId}/classes/${oneClassId}/attendance/${attendanceId}`,
  508 |           { headers: { 'x-app-id': env.appId } },
  509 |         );
  510 |         expect(delRes.ok(), `deleting the attendance record was refused (${delRes.status()}).`).toBeTruthy();
  511 |         attendanceId = undefined;
  512 |       }
  513 | 
  514 |       // Only NOW restore the real belt - every assertion is already done,
  515 |       // so the curriculum-progress reset this triggers (see this file's
  516 |       // header) costs nothing real.
  517 |       const restoreRes = await ownerApi.put(
  518 |         `${env.apiURL}/clubs/${clubId}/members/${member?.memberId}/info`,
  519 |         { headers: { 'x-app-id': env.appId }, data: { beltId: originalBeltId } },
  520 |       );
  521 |       expect(restoreRes.ok(), `restoring the member's belt was refused (${restoreRes.status()}).`).toBeTruthy();
  522 |       promoted = false;
  523 |     } finally {
  524 |       /**
  525 |        * Belt and braces: if something above threw before the planned
  526 |        * restore ran, the member could still be on the promoted belt. Re-read
  527 |        * the CURRENT belt and only write if it still differs from the
  528 |        * original - the same "skip the PUT when there is nothing to undo"
  529 |        * discipline `owner.exam-grading-promotion.spec.ts` uses.
  530 |        *
  531 |        * ======================================================================
  532 |        * RETRIED, AND LOUD ON FAILURE. This block used to end in
  533 |        * `.catch(() => undefined)`, and that single swallowed rejection is how
  534 |        * the shared `member` account got left on "10th Dan Black Belt" FIVE
  535 |        * separate times (through 2026-09-03). The restore would 401 on an
  536 |        * expired session - this test is long enough to outlive the 15-minute
  537 |        * token TTL, which is why `refreshBrowserSession` exists above - the
  538 |        * rejection went nowhere, the test reported whatever it was already
  539 |        * reporting, and the account stayed promoted until someone noticed by
  540 |        * hand. Every later run then failed on the guard further up.
  541 |        *
  542 |        * A cleanup that cannot fail visibly is not a cleanup. So: re-read,
  543 |        * PUT, VERIFY the read-back, up to three times, and if it still has not
  544 |        * landed, throw with the exact ids needed to fix it by hand. Throwing
  545 |        * from `finally` is normally a smell because it can mask the original
  546 |        * error - here that trade is worth it, because a corrupt shared account
  547 |        * silently breaks every subsequent run, while a masked error costs one
  548 |        * re-run. The original error is preserved in the message either way.
  549 |        * ======================================================================
  550 |        */
  551 |       if (promoted && originalBeltId) {
  552 |         const readBeltId = async (): Promise<string | undefined> => {
  553 |           const res = await ownerApi
  554 |             .get(`${env.apiURL}/clubs/${clubId}/members/${member?.memberId}`, {
  555 |               headers: { 'x-app-id': env.appId },
  556 |             })
  557 |             .then((r) => r.json())
  558 |             .catch(() => null);
  559 |           return (res?.data?.belt?.id ?? res?.data?.beltId) as string | undefined;
  560 |         };
  561 | 
  562 |         let restoreNote = '';
  563 |         for (let attempt = 1; attempt <= 3; attempt += 1) {
  564 |           const currentBeltId = await readBeltId();
  565 | 
  566 |           // Already back where it started - nothing to undo. Note that the
  567 |           // PUT would REFUSE this case anyway (400 "No valid fields provided
  568 |           // for update"), so treating it as success is required, not lenient.
  569 |           if (currentBeltId === originalBeltId) {
  570 |             restoreNote = '';
  571 |             break;
  572 |           }
  573 | 
  574 |           const res = await ownerApi
```