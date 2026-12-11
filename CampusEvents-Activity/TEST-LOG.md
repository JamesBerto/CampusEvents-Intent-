# TODO 12 · Test Log and Reflection

Name: BERTO, JAMES A._____  Section: COM242___  Date: DECEMBER 8, 2026

Device or emulator used (name and API level): PIXEL 8 PRO____________
Does it have a map app? (yes / no / tested both): ______________________

## Self-check result

LabSelfCheckTest: _8_ / 8 passed. If any failed, write the test name and what you think caused it:

## Manual tests

| # | Test | Input or change | Expected result | Actual result | Pass? |
|---|------|-----------------|-----------------|---------------|-------|
| 1 | Valid input | Campus Tech Expo, 40 | Details: Campus Tech Expo · Seats: 40 · National University Manila | | |
| 2 | Zero seats | Campus Tech Expo, 0 | Seats: 0 | | |
| 3 | Blank title | (spaces), 40 | Error on title, stays on form | | |
| 4 | Blank seats | Campus Tech Expo, (blank) | Error on seats, stays on form | | |
| 5 | Too large | Campus Tech Expo, 2147483648 | Error on seats, stays on form | | |
| 6 | Missing data | SEATS and VENUE putExtra lines commented out | Seats unavailable · Venue unavailable · map button disabled | | |
| 7 | Map handoff | Tap Open venue in Maps | Map app opens, or "No map app available." and the screen stays open | | |

Screenshots attached (file names): 

Changed files(Folder)
image.jpg
image(1).jpg
image(2).jpg
image(3).jpg
image(4).jpg
image(5).jpg
image(6).jpg


## Reflection (3–5 sentences)

Explain:
1. Why does opening Event Details use an **explicit** Intent?
It uses explicit to specifically open the exact screen with the EventDetailsActivity.class. It tells the
android where to go directly, event title, seat count, and venue go along with it.
2. Why does opening the venue use an **implicit** Intent?
Opening the venue uses an implicit intent because the app ask android to open a geo: location without choosing 
specific app. Android will look which app can handle the request and then open it when one of the apps are
available like maps. If theres no available app that can do the request, it will show "no map available"
instead of crashing.
3. How does the receiver tell **0 seats** apart from **missing** seat data?
The app can tell zero seats from missing seat data because it treats -1 as “nothing was sent.” 
If someone actually typed 0, Android hands back a real 0; if the seat data never made it over, 
it comes back as -1. So the screen shows “Seats: 0” for a real zero, and “Seats unavailable” when the data 
just isn’t there.

> 
