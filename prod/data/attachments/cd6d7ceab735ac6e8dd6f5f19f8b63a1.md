# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: specs/smoke-testing/11-exams-grading-belts/member.attendance-progress.spec.ts >> Real attendance reconciles across both progress pages >> MEM-003 / MEM-004 - attendance numbers are real, not placeholders, and agree @MEM-003 @MEM-004 @destructive
- Location: e2e/specs/smoke-testing/11-exams-grading-belts/member.attendance-progress.spec.ts:202:7

# Error details

```
Error: the club-scoped belt-progress counter (spec §5.6 counter 1) should rise by exactly 1 (was 0, now 0) - not stay flat (a placeholder number) and not jump by more than one class.

expect(received).toBe(expected) // Object.is equality

Expected: 1
Received: 0
```

# Page snapshot

```yaml
- generic [active] [ref=f3e1]:
  - generic [ref=f3e2]:
    - complementary [ref=f3e3]:
      - button "Expand sidebar" [ref=f3e5] [cursor=pointer]
      - navigation [ref=f3e8]:
        - link [ref=f3e9] [cursor=pointer]:
          - /url: /dashboard
        - link [ref=f3e11] [cursor=pointer]:
          - /url: /dashboard/myClub/cmxjjlktn03cdu5giow6zebji/calendar
        - link [ref=f3e13] [cursor=pointer]:
          - /url: /dashboard/messages
        - link [ref=f3e15] [cursor=pointer]:
          - /url: /progress
        - link [ref=f3e17] [cursor=pointer]:
          - /url: /dashboard/myClub/cmxjjlktn03cdu5giow6zebji/library?standalone=true
        - link [ref=f3e19] [cursor=pointer]:
          - /url: /support
        - link [ref=f3e21] [cursor=pointer]:
          - /url: /dashboard/myClub/cmxjjlktn03cdu5giow6zebji/curricula
        - link [ref=f3e23] [cursor=pointer]:
          - /url: "#"
        - link [ref=f3e25] [cursor=pointer]:
          - /url: /dashboard/myClub
    - banner [ref=f3e27]:
      - generic [ref=f3e28]:
        - generic [ref=f3e29]:
          - link "Martial Apps Logo Martial Apps · Automation Club" [ref=f3e31] [cursor=pointer]:
            - /url: /dashboard
            - img "Martial Apps Logo" [ref=f3e32]
            - generic [ref=f3e33]:
              - generic [ref=f3e34]: Martial Apps
              - generic [ref=f3e35]: · Automation Club
          - generic [ref=f3e36]:
            - generic [ref=f3e37]:
              - button "Send feedback" [ref=f3e38] [cursor=pointer]
              - link "Messages" [ref=f3e48] [cursor=pointer]:
                - /url: /dashboard/messages
              - button "2" [ref=f3e52] [cursor=pointer]
            - button "C" [ref=f3e58] [cursor=pointer]
        - generic [ref=f3e65]:
          - button "Overview" [ref=f3e66] [cursor=pointer]
          - button "Sites" [ref=f3e67] [cursor=pointer]
    - main [ref=f3e68]:
      - generic [ref=f3e69]:
        - generic [ref=f3e72]:
          - button "Go back" [ref=f3e73] [cursor=pointer]
          - generic [ref=f3e76]:
            - heading "My Progress" [level=1] [ref=f3e77]
            - paragraph [ref=f3e78]: Track your martial arts journey and requirements.
        - main [ref=f3e80]:
          - generic [ref=f3e81]:
            - generic [ref=f3e82]:
              - generic [ref=f3e83]:
                - generic [ref=f3e88]:
                  - generic [ref=f3e89]: "0"
                  - generic [ref=f3e90]: classes
                - generic [ref=f3e91]:
                  - generic [ref=f3e92]: Highest belt reached
                  - heading "Dan 10 (Dan 10)" [level=2] [ref=f3e97]:
                    - text: Dan 10
                    - generic [ref=f3e98]: (Dan 10)
                  - paragraph [ref=f3e101]: Meeting these does not guarantee an exam, readiness is your sensei's call.
              - generic [ref=f3e104]:
                - heading "Belt Journey" [level=3] [ref=f3e107]
                - generic [ref=f3e108]:
                  - generic [ref=f3e109]:
                    - paragraph [ref=f3e110]: Kyu
                    - generic [ref=f3e111]:
                      - generic [ref=f3e112]:
                        - img "Kyu 10" [ref=f3e114]
                        - generic "Kyu 10" [ref=f3e117]
                      - generic [ref=f3e119]:
                        - img "Kyu 9" [ref=f3e121]
                        - generic "Kyu 9" [ref=f3e124]
                      - generic [ref=f3e126]:
                        - img "Kyu 8" [ref=f3e128]
                        - generic "Kyu 8" [ref=f3e131]
                      - generic [ref=f3e133]:
                        - img "Kyu 7" [ref=f3e135]
                        - generic "Kyu 7" [ref=f3e138]
                      - generic [ref=f3e140]:
                        - img "Kyu 6" [ref=f3e142]
                        - generic "Kyu 6" [ref=f3e145]
                      - generic [ref=f3e147]:
                        - img "Kyu 5" [ref=f3e149]
                        - generic "Kyu 5" [ref=f3e152]
                      - generic [ref=f3e154]:
                        - img "Kyu 4" [ref=f3e156]
                        - generic "Kyu 4" [ref=f3e159]
                      - generic [ref=f3e161]:
                        - img "Kyu 3" [ref=f3e163]
                        - generic "Kyu 3" [ref=f3e166]
                      - generic [ref=f3e168]:
                        - img "Kyu 2" [ref=f3e170]
                        - generic "Kyu 2" [ref=f3e173]
                      - generic [ref=f3e175]:
                        - img "Kyu 1" [ref=f3e177]
                        - generic "Kyu 1" [ref=f3e180]
                  - generic [ref=f3e181]:
                    - paragraph [ref=f3e182]: Dan
                    - generic [ref=f3e183]:
                      - generic [ref=f3e184]:
                        - img "Dan 1" [ref=f3e186]
                        - generic "Dan 1" [ref=f3e189]
                      - generic [ref=f3e191]:
                        - img "Dan 2" [ref=f3e193]
                        - generic "Dan 2" [ref=f3e196]
                      - generic [ref=f3e198]:
                        - img "Dan 3" [ref=f3e200]
                        - generic "Dan 3" [ref=f3e203]
                      - generic [ref=f3e205]:
                        - img "Dan 4" [ref=f3e207]
                        - generic "Dan 4" [ref=f3e210]
                      - generic [ref=f3e212]:
                        - img "Dan 5" [ref=f3e214]
                        - generic "Dan 5" [ref=f3e217]
                      - generic [ref=f3e219]:
                        - img "Dan 6" [ref=f3e221]
                        - generic "Dan 6" [ref=f3e224]
                      - generic [ref=f3e226]:
                        - img "Dan 7" [ref=f3e228]
                        - generic "Dan 7" [ref=f3e231]
                      - generic [ref=f3e233]:
                        - img "Dan 8" [ref=f3e235]
                        - generic "Dan 8" [ref=f3e238]
                      - generic [ref=f3e240]:
                        - img "Dan 9" [ref=f3e242]
                        - generic "Dan 9" [ref=f3e245]
                      - generic [ref=f3e247]:
                        - img "Dan 10" [ref=f3e249]
                        - generic "Dan 10" [ref=f3e250]
                        - generic [ref=f3e251]: Current
              - generic [ref=f3e252]:
                - heading "Overall Attendance" [level=4] [ref=f3e253]
                - generic [ref=f3e256]:
                  - generic [ref=f3e257]: 0%
                  - generic [ref=f3e258]:
                    - generic [ref=f3e259]: +1%
                    - generic [ref=f3e263]: vs last month
                - paragraph [ref=f3e264]: (Attended / Offered) × 100 • Calculated per club
            - generic [ref=f3e267]:
              - generic [ref=f3e268]:
                - heading "Class counters" [level=3] [ref=f3e271]
                - generic [ref=f3e272]:
                  - generic [ref=f3e273]:
                    - generic [ref=f3e274]:
                      - paragraph [ref=f3e275]: Dan 10 belt progress
                      - paragraph [ref=f3e276]: Resets to zero at every promotion
                    - generic [ref=f3e277]: "0"
                  - generic [ref=f3e278]:
                    - generic [ref=f3e279]:
                      - paragraph [ref=f3e280]: "[e2e] Automation"
                      - paragraph [ref=f3e281]: Carries over while you stay in this curriculum
                    - generic [ref=f3e282]: "1"
                  - generic [ref=f3e283]:
                    - generic [ref=f3e284]:
                      - paragraph [ref=f3e285]: Lifetime at this club
                      - paragraph [ref=f3e286]: Never resets
                    - generic [ref=f3e287]: "1"
              - generic [ref=f3e288]:
                - heading "Recent Classes" [level=3] [ref=f3e293]
                - generic [ref=f3e295]:
                  - generic [ref=f3e300]:
                    - heading "[e2e] mem003-attend mxjmdvb4" [level=4] [ref=f3e301]
                    - generic [ref=f3e302]:
                      - generic [ref=f3e303]: 2026-12-11
                      - generic [ref=f3e305]: 1h
                  - generic [ref=f3e306]: "[e2e] Automation"
  - alert [ref=f3e307]
```

# Test source

```ts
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
  474 |       ).toBe(before + 1);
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
> 500 |       ).toBe(clubBefore + 1);
      |         ^ Error: the club-scoped belt-progress counter (spec §5.6 counter 1) should rise by exactly 1 (was 0, now 0) - not stay flat (a placeholder number) and not jump by more than one class.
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
  575 |             .put(`${env.apiURL}/clubs/${clubId}/members/${member?.memberId}/info`, {
  576 |               headers: { 'x-app-id': env.appId },
  577 |               data: { beltId: originalBeltId },
  578 |             })
  579 |             .catch((err: Error) => ({ status: () => 0, statusText: () => err.message }));
  580 |           restoreNote =
  581 |             `attempt ${attempt}: currently ${currentBeltId ?? '(unreadable)'}, ` +
  582 |             `PUT returned ${res.status()}`;
  583 |         }
  584 | 
  585 |         if (restoreNote) {
  586 |           throw new Error(
  587 |             `CLEANUP FAILED - the member's belt was NOT restored and the shared ` +
  588 |               `account is now wedged on the promoted belt. Every later run of ` +
  589 |               `this test will fail on its own guard until this is put back by ` +
  590 |               `hand.\n` +
  591 |               `  club:   ${clubId}\n` +
  592 |               `  member: ${member?.memberId}\n` +
  593 |               `  restore beltId to: ${originalBeltId}\n` +
  594 |               `  last ${restoreNote}`,
  595 |           );
  596 |         }
  597 |       }
  598 |       if (attendanceId && oneClassId) {
  599 |         await ownerApi
  600 |           .delete(`${env.apiURL}/clubs/${clubId}/classes/${oneClassId}/attendance/${attendanceId}`, {
```