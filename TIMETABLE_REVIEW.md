# Timetable and fare review — 18 September 2026

The journey desk uses published references, not a live timetable or fare feed. Review dates are distinct from effective dates. Train movement and speeds remain estimates. No operational guarantee is implied by a published timetable.

## Source selection

- BTS's older [English landing page](https://www.bts.co.th/eng/service/timetable.html) still links November 2021 Green and July 2022 Gold PDFs. Prefer the current [BTS timetable interface](https://www.bts.co.th/traintime-frequency/) and the operator-hosted [Green PDF](https://www.ebm.co.th/cms-routemap/WareHouse/TimeTable/GreenLine.pdf), effective 1 January 2026.
- The operator-hosted [Gold PDF](https://www.ebm.co.th/cms-routemap/WareHouse/TimeTable/GoldLine.pdf) is effective 1 July 2023, matching the newer [BTS PDF](https://www.bts.co.th/pdf/timetable_Gold_1JUL23.pdf). This is the newest normal-service edition located during this review; do not relabel it as a 2026 timetable.
- [SRTET timetable](https://www.srtet.co.th/th/fare-timetable) is for the **Red Lines**, not Airport Rail Link. The selected-origin pages for [Rangsit](https://www.srtet.co.th/th/fare-timetable?s=12) and [Taling Chan](https://www.srtet.co.th/th/fare-timetable?s=0) establish the reverse-direction departures. Do not confuse destination arrival tables with terminal departure tables.
- [MRTA news 35401](https://www.mrta.co.th/th/news-release/35401), dated 2 June 2026, concerns **MRTA Shuttle Bus tracking**, not a railway timetable. It is excluded from rail timing calculations.
- [BEM station timetable](https://metro.bemplc.co.th/Fare-Calculation?lang=en): weekday snapshot reviewed 18 September 2026. Blue/Purple weekend model values remain from the earlier Sunday snapshot (6 September), explicitly not presented as newly verified weekend times.
- [Pink/branch PDF](https://www.ebm.co.th/cms-routemap/WareHouse/TimeTable/PinkLine.pdf): effective 1 September 2025. [Yellow PDF](https://www.ebm.co.th/cms-routemap/WareHouse/TimeTable/YellowLine.pdf): current operator-hosted reference checked on the review date.

## Changes to the animation model

- Green: January 2026 headways; full-length Sukhumvit trains use extension intervals. Additional core trains and late short workings were excluded until 29 December 2026. Silom full-route last departures remain 00:13 from National Stadium and 23:50 from Bang Wa; the 00:00 Bang Wa departure terminates at Krung Thon Buri.
- Gold: Krung Thon Buri 06:00–00:08; Khlong San 06:06–00:14. Updated weekday/weekend 8/10/15-minute interval bands. The last Khlong San departure for all Green Line connections is 23:31.
- Blue weekdays: Lak Song 05:30–23:08; Tha Phra platforms 3–4 05:43–23:14. Purple weekdays: Khlong Bang Phai 05:30–22:56; Tao Poon 06:00–23:35.
- Pink: first Min Buri terminal departure corrected to 05:27.
- Red: explicit published departures, including different peak transitions in each direction. Both directions 05:00–00:00; Light Red every 20 minutes. Source does not label a separate weekend table; this is disclosed.
- Minute-rounded station intervals, intermediate depot launches, delays, cancellations, public holidays and supplementary trains are not fully modeled. Before-06:00 headways not specified in a source remain representative assumptions. The UI identifies normal timetables versus estimated movement.

## Fare coverage

- **BTS Green:** [adult single-journey matrix](https://www.bts.co.th/files/uploads/tickets/pdf/fare_matrix_Eff.1Nov25_SJC.pdf). Extension fares effective 1 November 2025; core fares 1 January 2023. Exact station-pair lookup across Sukhumvit and Silom. The PDF includes future N6; this unopened station is not offered in the map's selector.
- **Red Lines:** [SRTET adult base-fare matrix](https://www.srtet.co.th/th/fare-information), checked 18 September. Exact station-pair lookup, including Red-to-Red transfers. Eligible-card caps, concessions and promotions are not deducted from base fares automatically.
- **Blue:** [BEM announcement, published 15 June 2026](https://metro.bemplc.co.th/Metro-News-Detail?id=40995&lang=th). Adult range **17–44 THB**, effective 3 July 2026–2 July 2028, superseding the 45 THB maximum. The UI links to BEM for exact station-pair fares instead of inventing a distance formula.
- **Gold:** **17 THB**, effective 1 January 2026, corroborated by the [Ministry of Commerce library's reproduction of the announcement](https://e-library.moc.go.th/news/detail/3962). This is identified as a government-library reproduction, not an original operator announcement. [BTS's 2026–27 package terms](https://www.bts.co.th/XtremeSavings/index.html) also specify a 17 THB Gold Line surcharge.
- Purple, Yellow, Pink and the branch: official operator links and the [MRTA fare directory](https://www.mrta.co.th/th/fares); no unverified numeric fare is shown. MRTA's image attachments could not be retrieved during this review (HTTP 403).
- Airport Rail Link: current fare and timetable not established by the supplied sources. Explicitly marked unverified; [government operator information](https://thailand.prd.go.th/en/content/category/detail/id/2078/iid/439307) is linked. SRTET's Red Line data must not be substituted.

## Verification and maintenance

Normalized tables and source snapshots are retained in the local `work/review-2026-09-18` folder. BTS's 61-by-61 and Red's 13-by-13 matrices were checked for dimensions and symmetry. Directional departures, midnight boundaries, mobile widths (320/390), tablet/desktop widths, same-station validation and dialog keyboard/focus behavior were tested. Existing geometry, train-motion and service-notice checks pass.

A review is a dated snapshot, not a scheduled refresh. Recheck official publications before updating the embedded tables. Security headers and the two map-provider runtime network allowlists remain unchanged; external reference links open separately with `noopener noreferrer`.

## Discrepancy review — 22 September 2026

The application has **no live vehicle-position or delay feed**. Synchronizing an animation to the Bangkok clock cannot make it match actual trains. The official BTS route map exposes a Train Time Arrival view; this update links users to that view instead of presenting the simulation as real observations. A supported third-party feed and its reuse terms have not been established. No API credentials were copied and no undocumented encrypted arrival API was integrated.

SRTET's current terminal tables were downloaded again on 22 September and the departures matched the embedded lists. A separate model discrepancy was corrected: Dark Red previously took approximately 22.12 minutes in both directions instead of the operator's approximate 23 minutes outbound and 24 minutes returning from Rangsit; Light Red took approximately 14.61 instead of 16 minutes. Motion timelines now reach the terminal at those published durations, preserving bounded speeds and station stops. Intermediate station timings remain estimates. Sources: https://www.srtet.co.th/th/fare-timetable , https://www.srtet.co.th/th/fare-timetable?s=12 , https://www.srtet.co.th/th/fare-timetable?s=0 .

The UTC+7 calculation was checked across local midnight and weekend transitions. It reads the device clock; no independent server-time synchronization is claimed. The collapsed time-control button now retains “Not live”, and BTS station details link to https://www.bts.co.th/routemap.html . This is a correction to model timing and presentation, **not completion of live tracking**. A specific user-reported station/time discrepancy still requires the affected line, direction, station and observed time.

## Running-time correction — 29 December 2026

Reported problem: trains on the map drifted from the published timetable. The model used generic acceleration and dwell times for BTS, Yellow and Pink, so trains reached distant stations at the wrong minute.

| Line | Before, end to end | Now | Source |
|---|---|---|---|
| Sukhumvit | 86.6 min both ways | 89.5 min to Kheha, 88 min to Khu Khot | Green Line PDF, 1 January 2026 |
| Silom | 27.5 min | 26 min to Bang Wa, 27 min to National Stadium | Same |
| Yellow | 44.5 min | 46 min | Yellow Line PDF |
| Pink | 55.3 min | 60 min | Pink Line PDF, 1 September 2025 |

- Station-to-station times are the median of the published first- and last-train columns. Minute rounding is spread between neighbouring stations, keeping the published total and a dwell of at least 20 seconds. The arrival at each terminal is not published; it mirrors the first interval in the opposite direction.
- Every published station time is now matched within about 1.2 minutes, except on the last full-length BTS trains. Those wait longer around Siam and run up to 3.7 minutes later than the model.
- Added: extra BTS trains between Mo Chit and Samrong (2:30 combined interval on weekdays 07:00–09:00 and 17:00–20:00; 4:30 on average at weekends 11:00–21:00), first trains that start partway along BTS, Yellow and Pink, and the late short runs to Samrong, Ha Yaek Lat Phrao and Krung Thon Buri.
- Peak periods corrected: Blue 07:00–09:00 and 16:30–19:30; Purple 06:30–08:30 and 17:00–19:30 ([secondary source](https://www.thailandstarterkit.com/transportation/how-to-take-the-mrt-in-bangkok/), verified there in November 2026).
- Airport Rail Link now uses the intervals in the Transport Ministry's [Namtang GTFS](https://namtang-api.otp.go.th/opendata), version 28 December 2026 (OTP, CC BY 4.0): weekdays 10 minutes at 06:30–09:30 and 16:30–20:30, 12 minutes in between, 15 minutes early and late; weekends 12 minutes, 15 early and late. No operator timetable was found.
- The SRTET page, dated 29 December 2026, still shows about 23 minutes to Rangsit, 16 minutes to Taling Chan, and 05:00–00:00 service.
- Fixed-date Thai holidays now use the holiday timetable.
- New Year's Eve 2026: full-route trains run until 02:00 on Sukhumvit, Purple, Yellow, Pink and Red; 02:44 from National Stadium and 02:22 from Bang Wa; about 02:25 on Gold; 02:02 from Lak Song and 02:05 from Tha Phra on Blue, every 5 minutes from 23:00. Sources: [The Nation](https://www.nationthailand.com/news/general/40074922), [Thairath](https://www.thairath.co.th/news/local/bangkok/2980209), [PPTV](https://www.pptvhd36.com/wealth/economic/289375), [Krungthep Turakij for Red](https://www.bangkokbiznews.com/news/news-update/1265932). Only the Blue interval was announced. The journey planner still uses the normal holiday timetable that night. No Airport Rail Link announcement was found.

### Search for exact departure times

- **Namtang GTFS (government feed, 28 December 2026):** contains intervals, not individual departures, for all Bangkok urban rail, and marks every station time as approximate. It also conflicts with newer operator documents: Light Red every 30 minutes instead of 20, and 107 minutes end to end on Sukhumvit instead of about 89. It was therefore used only for the Airport Rail Link.
- **Operator sites:** BTS, EBM, NBM and BEM publish first and last trains and intervals. SRTET alone publishes every departure.
- **Live comparison, 29 December 2026, 07:13:** a [public BTS arrivals page](https://bangkoktransit.com/) showed gaps of 1.6 to 3.9 minutes between core Sukhumvit trains where the published interval is 2:30, and 1.9 to 6.8 minutes on Silom where it is 3:45. Some northbound trains ended at Kasetsart University, which the timetable does not mention. Real service does not follow the published interval exactly, so no fixed timetable can reproduce it.
- The live feed behind that page comes from the BTS website through encrypted requests, with no published terms for reuse. It was viewed for comparison only and is not connected to this map.

**Remaining limit:** outside the Red Lines, operators publish first and last trains plus an interval, not every departure. A train on the map can therefore differ from the real one by up to one interval even when service is on time.
