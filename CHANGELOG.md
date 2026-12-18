# Changelog

Revisions of published results and of the protocol, with their reasons. Committed weights are never revised.

| date | what | why |
|---|---|---|
| 2026-11-17 | protocol version 1 published | start of the record; first sessions 2026-11-18 (A2, A4, A5) |
| 2026-11-20 | returns/NYSE/2026/2026-11-18.csv revised | source data revised after first publication |
| 2026-11-20 | returns/NYSE/2026/2026-11-19.csv revised | US.SNDK 2026-11-19: eodhd r 6.783 not confirmed by the other vendors; ib r -0.02713 |
| 2026-11-20 | returns/NYSE/2026/2026-11-19.csv revised | source data revised after first publication |
| 2026-11-21 | returns/NYSE/2026/2026-11-18.csv revised | source data revised after first publication |
| 2026-11-21 | returns/NYSE/2026/2026-11-19.csv revised | source data revised after first publication |
| 2026-11-24 | returns/NYSE/2026/2026-11-18.csv revised | source data revised after first publication |
| 2026-11-24 | returns/NYSE/2026/2026-11-19.csv revised | source data revised after first publication |
| 2026-11-24 | returns/NYSE/2026/2026-11-20.csv revised | source data revised after first publication |
| 2026-11-25 | returns/NYSE/2026/2026-11-19.csv revised | source data revised after first publication |
| 2026-11-25 | returns/NYSE/2026/2026-11-20.csv revised | source data revised after first publication |
| 2026-11-25 | returns/NYSE/2026/2026-11-23.csv revised | source data revised after first publication |
| 2026-11-26 | returns/NYSE/2026/2026-11-19.csv revised | source data revised after first publication |
| 2026-11-26 | returns/NYSE/2026/2026-11-20.csv revised | source data revised after first publication |
| 2026-11-26 | returns/NYSE/2026/2026-11-23.csv revised | source data revised after first publication |
| 2026-11-26 | returns/NYSE/2026/2026-11-24.csv revised | source data revised after first publication |
| 2026-11-27 | returns/NYSE/2026/2026-11-20.csv revised | source data revised after first publication |
| 2026-11-27 | returns/NYSE/2026/2026-11-23.csv revised | source data revised after first publication |
| 2026-11-27 | returns/NYSE/2026/2026-11-24.csv revised | source data revised after first publication |
| 2026-11-27 | returns/NYSE/2026/2026-11-25.csv revised | source data revised after first publication |
| 2026-11-28 | returns/NYSE/2026/2026-11-23.csv revised | source data revised after first publication |
| 2026-11-28 | returns/NYSE/2026/2026-11-24.csv revised | source data revised after first publication |
| 2026-11-28 | returns/NYSE/2026/2026-11-25.csv revised | source data revised after first publication |
| 2026-11-30 | returns/NYSE/2026/2026-11-27.csv revised | source data revised after first publication |
| 2026-12-01 | returns/B3/2026/2026-11-25.csv revised | source data revised after first publication |
| 2026-12-01 | returns/B3/2026/2026-11-26.csv revised | source data revised after first publication |
| 2026-12-01 | returns/B3/2026/2026-11-27.csv revised | source data revised after first publication |
| 2026-12-01 | returns/NYSE/2026/2026-11-24.csv revised | source data revised after first publication |
| 2026-12-01 | returns/NYSE/2026/2026-11-25.csv revised | source data revised after first publication |
| 2026-12-01 | returns/NYSE/2026/2026-11-27.csv revised | source data revised after first publication |
| 2026-12-02 | returns/NYSE/2026/2026-11-25.csv revised | source data revised after first publication |
| 2026-12-02 | returns/NYSE/2026/2026-11-27.csv revised | source data revised after first publication |
| 2026-12-02 | returns/NYSE/2026/2026-11-30.csv revised | source data revised after first publication |
| 2026-12-03 | returns/NYSE/2026/2026-11-27.csv revised | source data revised after first publication |
| 2026-12-03 | returns/NYSE/2026/2026-11-30.csv revised | source data revised after first publication |
| 2026-12-03 | returns/NYSE/2026/2026-12-01.csv revised | source data revised after first publication |
| 2026-12-03 | A4, A5: paper trading ended on 2026-12-01; model only from 2026-12-02 | The owner's decision. Both books were flat at the close of 2026-12-01 and left the demo account. They stay in the record with the same start: their weights are still committed before each open, and their public calculation goes on. `books.json` gives `paper_until` (2026-12-01) and says so in `paper_venue`. |
| 2026-12-03 | A4, A5 2026-12-03 recorded missing | After leaving paper, their entries went back to `approved`, which the publisher's software accepted only for books never paper traded, so nothing was committed before the open. Fixed the same day. In the public calculation it is a missed session (section 5): no trade, the 2026-12-02 holdings drift with prices. |
| 2026-12-03 | results/A4/paper_daily.csv, results/A5/paper_daily.csv revised | The paper results end with the last paper session, 2026-12-01: the 2026-12-02 rows (no paper account that day) are removed. A5's 2026-12-01 row now includes the closing sales of its last two lots (B3.FIIB11, B3.VCRR11, BRL 475.28), which had been left out, so A5 ends flat and its 2026-12-01 NAV rises by BRL 7.27. |
| 2026-12-03 | fills of A4 2026-11-23 and 2026-12-01 and of A5 2026-12-01 sealed late | Their evening reports never ran (A4 on 2026-11-23; both books on their last paper day), so these fills were not sealed that evening (section 7). They are sealed with the next results, and revealed 63 sessions after their session, like all fills. |
| 2026-12-04 | returns/NYSE/2026/2026-11-30.csv revised | source data revised after first publication |
| 2026-12-04 | returns/NYSE/2026/2026-12-01.csv revised | source data revised after first publication |
| 2026-12-04 | returns/NYSE/2026/2026-12-02.csv revised | source data revised after first publication |
| 2026-12-05 | returns/NYSE/2026/2026-11-30.csv revised | source data revised after first publication |
| 2026-12-05 | returns/NYSE/2026/2026-12-01.csv revised | source data revised after first publication |
| 2026-12-05 | returns/NYSE/2026/2026-12-02.csv revised | source data revised after first publication |
| 2026-12-05 | returns/NYSE/2026/2026-12-03.csv revised | source data revised after first publication |
| 2026-12-07 | returns/NYSE/2026/2026-12-04.csv revised | source data revised after first publication |
| 2026-12-08 | returns/NYSE/2026/2026-12-02.csv revised | source data revised after first publication |
| 2026-12-08 | returns/NYSE/2026/2026-12-03.csv revised | source data revised after first publication |
| 2026-12-08 | returns/NYSE/2026/2026-12-04.csv revised | source data revised after first publication |
| 2026-12-08 | returns/NYSE/2026/2026-12-02.csv revised | source data revised after first publication |
| 2026-12-08 | returns/NYSE/2026/2026-12-03.csv revised | source data revised after first publication |
| 2026-12-08 | returns/NYSE/2026/2026-12-04.csv revised | source data revised after first publication |
| 2026-12-09 | returns/NYSE/2026/2026-12-03.csv revised | source data revised after first publication |
| 2026-12-09 | returns/NYSE/2026/2026-12-04.csv revised | source data revised after first publication |
| 2026-12-09 | returns/NYSE/2026/2026-12-07.csv revised | source data revised after first publication |
| 2026-12-10 | returns/NYSE/2026/2026-12-04.csv revised | source data revised after first publication |
| 2026-12-10 | returns/NYSE/2026/2026-12-07.csv revised | source data revised after first publication |
| 2026-12-10 | returns/NYSE/2026/2026-12-08.csv revised | source data revised after first publication |
| 2026-12-11 | returns/NYSE/2026/2026-12-07.csv revised | source data revised after first publication |
| 2026-12-11 | returns/NYSE/2026/2026-12-08.csv revised | source data revised after first publication |
| 2026-12-11 | returns/NYSE/2026/2026-12-09.csv revised | source data revised after first publication |
| 2026-12-12 | returns/NYSE/2026/2026-12-10.csv revised | source data revised after first publication |
| 2026-12-15 | returns/NYSE/2026/2026-12-09.csv revised | source data revised after first publication |
| 2026-12-15 | returns/NYSE/2026/2026-12-10.csv revised | source data revised after first publication |
| 2026-12-15 | returns/NYSE/2026/2026-12-11.csv revised | source data revised after first publication |
| 2026-12-16 | returns/NYSE/2026/2026-12-10.csv revised | source data revised after first publication |
| 2026-12-16 | returns/NYSE/2026/2026-12-11.csv revised | source data revised after first publication |
| 2026-12-16 | returns/NYSE/2026/2026-12-14.csv revised | source data revised after first publication |
| 2026-12-17 | returns/NYSE/2026/2026-12-11.csv revised | source data revised after first publication |
| 2026-12-17 | returns/NYSE/2026/2026-12-14.csv revised | source data revised after first publication |
| 2026-12-17 | returns/NYSE/2026/2026-12-15.csv revised | source data revised after first publication |
| 2026-12-18 | returns/NYSE/2026/2026-12-14.csv revised | source data revised after first publication |
| 2026-12-18 | returns/NYSE/2026/2026-12-15.csv revised | source data revised after first publication |
| 2026-12-18 | returns/NYSE/2026/2026-12-16.csv revised | source data revised after first publication |
