# Renewable tender tracker - 07 Dec 2026

- **3** new tenders
- **1** revised bid dates
- **10** closing within 7 days
- **318** award records across 246 tenders
- **186** financing targets

**Business scope: FY26 onward. Cutoff 1 April 2025.** 867 winner rows in scope; 808 pre-FY26 excluded (retained in tenders.csv).

Primary output: **data/renewable_tender_winners.csv** (one row per tender-award relationship).
- **571** high-severity data-quality flags

## New tenders
| Authority | Tender | Closes |
|---|---|---|
| SECI | Design, Establishment and Operation of a Centralized Renewable Energy Asset Mana | 2027-01-18 |
| SECI | RfS for assured Peak Supply of 24000 MWh from ISTS-Connected Solar Projects | 2027-01-07 |
| NTPC | Supply, Installation, Commissioning & Comprehensive O&M and AMC of Robotic Dry M | 2026-12-21 |

## Financing targets (top 10 by capacity)
| # | Winner | MW | Tech | COD | Confidence |
|---|---|---|---|---|---|
| 1 | NTPC Green | 27686 | Unclassified | 2028-10-28 | Press report - verify |
| 2 | Renew | 8600 | Solar + Storage | 2028-06-26 | Press report - verify |
| 3 | Adani Power; Renew | 2500 | Round-the-Clock / CfD / Trading | 2028-04-07 | Press report - verify |
| 4 | Adani Power | 2500 | Round-the-Clock / CfD / Trading | 2028-04-06 | Press report - verify |
| 5 | Adani Power | 2500 | Solar | 2028-11-28 | Press report - verify |
| 6 | ReNew | 2000 | Solar | 2027-04-24 | Press report - verify |
| 7 | Engie | 2000 | Energy Storage (BESS) | 2027-05-18 | Press report - verify |
| 8 | Renew | 2000 | Energy Storage (BESS) | 2027-05-19 | Press report - verify |
| 9 | SAEL | 2000 | Solar + Storage | 2027-11-08 | Press report - verify |
| 10 | Renew | 2000 | Energy Storage (BESS) | 2028-03-22 | Press report - verify |

## Needs manual verification
| Authority | Winner | TenderKey |
|---|---|---|
| SECI | Renew | T-f2ff6c795ea5 |
| SECI | Renew | f2ff6c795ea5 |
| SECI | ENGIE; NLC India; Rays Power | T-c99bd23af287 |
| SECI | ENGIE; NLC India; Rays Power | c99bd23af287 |
| SECI | Waaree; KP Energy; Vena Energy | T-519bbe8b1f67 |
| SECI | Waaree; KP Energy; Vena Energy | 519bbe8b1f67 |
| NTPC | Pace Digitek | T-ba290cae1701 |
| SECI | Greenko; Torrent; Tata Power | T-2b32a0fbd349 |
| SECI | Greenko; Torrent; Tata Power | 2b32a0fbd349 |
| SECI | Waaree | bd1bd676960c |
| GUVNL | NLC India | T-70cc4438cd19 |
| GUVNL | NLC India | T-bd812b7761b5 |
| GUVNL | Juniper; Jakson | T-948bf847c4a1 |
| GUVNL | Juniper | T-82c8f8303a06 |
| GUVNL | Engie | T-0b5ee904fc8d |

## Sources that failed
| Source | Status | Error |
|---|---|---|
| SECI_AWARDED | FAILED | fetch failed for https://www.seci.co.in/Bidder/view/tender/results/all-award/lis |
| NHPC | EMPTY | - |

> Records from a failed source are preserved untouched, not marked delisted.

_Confidence: Portal and Manual are official. Press report and AI need the Award URL checked before use._