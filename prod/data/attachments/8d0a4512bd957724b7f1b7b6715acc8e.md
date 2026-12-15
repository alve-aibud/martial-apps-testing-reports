# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: specs/smoke-testing/08-class-creation/owner.canada-timezone-scheduling.spec.ts >> SMK-040 / SMK-041 - classes and exams follow their site's timezone >> SMK-041 - Pacific (BC): a class 20 min from now, on the site's clock, is stored at that real time @SMK-041 @destructive
- Location: e2e/specs/smoke-testing/08-class-creation/owner.canada-timezone-scheduling.spec.ts:139:11

# Error details

```
Error: the 30-minute window starting 2026-12-14 23:30 crosses local midnight, which one event (one date, start before end) cannot express. Re-run outside the local midnight window - this is not a timezone bug.

expect(received).toBe(expected) // Object.is equality

Expected: "2026-12-14"
Received: "2026-12-15"
```

# Test source

```ts
  284 |   expect(
  285 |     offsetMinutes,
  286 |     `the ${zone.province} site did not report a usable UTC offset ` +
  287 |       `(timezoneDetails.offset = "${offsetLabel}").`,
  288 |   ).not.toBeNull();
  289 | 
  290 |   const rooms = await request.get(
  291 |     `${env.apiURL}/clubs/${clubId}/sites/${siteId}/rooms?limit=100`,
  292 |     { headers },
  293 |   );
  294 |   const roomsBody = await rooms.json().catch(() => null);
  295 |   const roomList: Array<Record<string, unknown>> =
  296 |     roomsBody?.data?.data ?? roomsBody?.data?.rooms ?? roomsBody?.data ?? [];
  297 | 
  298 |   // `roomId`, not `id` - the room list names it differently from the site
  299 |   // list, a trap `ensureExamFixturesRoom` already recorded the hard way.
  300 |   let roomId = (Array.isArray(roomList) ? roomList : []).find((r) => r?.name === roomName)
  301 |     ?.roomId as string | undefined;
  302 | 
  303 |   if (!roomId) {
  304 |     const roomRes = await request.post(
  305 |       `${env.apiURL}/clubs/${clubId}/sites/${siteId}/rooms`,
  306 |       { headers, data: { name: roomName, capacity: 10, roomsize: '30', floor: '1' } },
  307 |     );
  308 |     expect(
  309 |       roomRes.ok(),
  310 |       `could not create the ${zone.province} fixture room (${roomRes.status()}).`,
  311 |     ).toBeTruthy();
  312 |     const roomBody = await roomRes.json().catch(() => null);
  313 |     roomId = (roomBody?.data?.roomId ?? roomBody?.data?.id) as string | undefined;
  314 |   }
  315 | 
  316 |   expect(roomId, `no room id for the ${zone.province} fixture.`).toBeTruthy();
  317 | 
  318 |   return {
  319 |     siteId: siteId as string,
  320 |     roomId: roomId as string,
  321 |     roomRoute: fillRoute('room', { clubId, siteId: siteId as string, roomId: roomId as string }),
  322 |     offsetMinutes: offsetMinutes as number,
  323 |     offsetLabel,
  324 |   };
  325 | }
  326 | 
  327 | /**
  328 |  * ============================================================================
  329 |  * WHY THE SERVER'S OFFSET, NOT THIS MACHINE'S - found 2026-12-09.
  330 |  * ============================================================================
  331 |  *
  332 |  * The wall clock "on a site's clock" is only as right as the timezone DATA
  333 |  * used to compute it, and the data changed: tzdata 2026e moves British
  334 |  * Columbia (and, per the backend's own rule table, Alberta and Manitoba) onto
  335 |  * permanent daylight time, so America/Vancouver is UTC-7 in December. The
  336 |  * backend runs on that data and asserts it (`clubTime.js` ZONE_RULE_OFFSETS,
  337 |  * `tests/helpers/runtimeTzdata.js`: "this permanent-time case needs Node 24").
  338 |  *
  339 |  * This suite runs on Node 22 locally (tzdata 2024a) and Node 20 in CI, which
  340 |  * still say UTC-8. Computing "now in Vancouver" with `Intl` therefore put
  341 |  * every booking an hour off, and the server - correctly - refused a class
  342 |  * "20 minutes from now" as being in the past. The test was wrong, not the app.
  343 |  *
  344 |  * So bookings are built from the offset the SERVER reports for the site right
  345 |  * now (`timezoneDetails.offset`, computed with `Intl` at the current instant
  346 |  * on the server). That keeps the test valid whatever tzdata the runner has.
  347 |  * It does not weaken what is proven: the zone still has to be the SITE's, and
  348 |  * the server's own past guard still has to agree with the booking to the
  349 |  * minute - a wrong zone (the club fallback, or a client-sent one) still fails.
  350 |  */
  351 | export function parseUtcOffset(label: string): number | null {
  352 |   if (label === 'UTC' || label === 'GMT') return 0;
  353 |   const m = /^(?:UTC|GMT)([+-])(\d{2}):(\d{2})$/.exec(label);
  354 |   if (!m) return null;
  355 |   const minutes = Number(m[2]) * 60 + Number(m[3]);
  356 |   return m[1] === '-' ? -minutes : minutes;
  357 | }
  358 | 
  359 | /** `{ date, time }` of `instant` at a fixed UTC offset. */
  360 | export function wallClockAtOffset(offsetMinutes: number, instant: Date): { date: string; time: string } {
  361 |   const shifted = new Date(instant.getTime() + offsetMinutes * 60_000).toISOString();
  362 |   return { date: shifted.slice(0, 10), time: shifted.slice(11, 16) };
  363 | }
  364 | 
  365 | /**
  366 |  * `bookingIn`, but from a fixed offset rather than the runner's tzdata. Valid
  367 |  * for a booking within the next hour or so - a DST transition inside that
  368 |  * window is the only thing that could make the offset stale, and the same
  369 |  * midnight guard as `bookingIn` applies.
  370 |  */
  371 | export function bookingAtOffset(
  372 |   offsetMinutes: number,
  373 |   offsetFromNow: number,
  374 |   durationMinutes: number,
  375 |   now: Date = new Date(),
  376 | ): { date: string; startTime: string; endTime: string } {
  377 |   const s = wallClockAtOffset(offsetMinutes, new Date(now.getTime() + offsetFromNow * 60_000));
  378 |   const e = wallClockAtOffset(offsetMinutes, new Date(now.getTime() + (offsetFromNow + durationMinutes) * 60_000));
  379 |   expect(
  380 |     e.date,
  381 |     `the ${durationMinutes}-minute window starting ${s.date} ${s.time} crosses local ` +
  382 |       `midnight, which one event (one date, start before end) cannot express. Re-run ` +
  383 |       `outside the local midnight window - this is not a timezone bug.`,
> 384 |   ).toBe(s.date);
      |     ^ Error: the 30-minute window starting 2026-12-14 23:30 crosses local midnight, which one event (one date, start before end) cannot express. Re-run outside the local midnight window - this is not a timezone bug.
  385 |   return { date: s.date, startTime: s.time, endTime: e.time };
  386 | }
  387 | 
```