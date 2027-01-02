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
| 2026-12-18 | A27, A28, A41 join the record with their first session on 2026-12-21 | The owner's decision. All three were already paper traded: A27 and A28 since 2026-11-30 (demo account, BRL 2,000,000 each), A41 since 2026-12-18 (USD 800,000). Their results before 2026-12-21 are not part of this record. A28's weights are committed like the others, but its public results are not published yet: the futures rule of protocol version 1 (section 6) is written for DI1 contracts and would overstate the return of a short index future. |
| 2026-12-18 | A6, A7, A8 retired; last session 2026-12-18 | The owner's decision. A41 takes over from A8 on the paper account: A8's paper trading ended at the 2026-12-17 close. Their history stays here and their committed weights are still revealed on schedule. `tools/verify.py` no longer expects sessions after a recorded retirement. |
| 2026-12-18 | 2026-12-17 recorded missing for all eight books (A1 to A8) | The publisher's computer was down until 09:47 São Paulo time and the 09:20 commitment did not run. In the public calculation it is a missed session (section 5): no trade, the previous holdings drift with prices. From now on the commitment runs as soon as the computer is back, for the markets that have not opened yet. |
| 2026-12-18 | results/A2/paper_daily.csv revised on 2026-12-16 | The paper account's ledger had credited fund distributions on units bought on or after their ex dates. Removing them lowers the published NAV by BRL 1,302.81 from 2026-11-18, 2,078.41 from 2026-12-01, 2,513.94 on 2026-12-08, 3,886.94 on 2026-12-09 and 4,008.94 from 2026-12-10. |
| 2026-12-18 | A6, A7, A8: a model input corrected from the 2026-12-14 commitment | Two earnings-surprise inputs did not match quarters to the year before for companies with 52/53-week fiscal years (151 companies). The settings are unchanged, so `settings_hash` does not show it. Earlier commitments stand. |
| 2026-12-18 | A1 to A5: a model input corrected from the 2026-12-15 commitment | Fund offerings are now dated from their own documents (an earlier, closed offering could be used before), and an offering value of zero counts as unknown. The settings are unchanged, so `settings_hash` does not show it. Earlier commitments stand. |
| 2026-12-18 | Books are strategies: BZE, BZH and USE replace the entries A27, A28 and A41 announced earlier today | The owner's decision, made before their first session (2026-12-21), so nothing was committed under those ids. A revision of a strategy (A27, A28, A41) is now a dated entry in its book's history, not a new book; `books.json` lists the revisions and each weights file names its own. USE continues the history committed as A8 through 2026-12-18. `tools/public_calc.py` follows a book across its revisions; no result already published changes. |
| 2026-12-18 | FII is a strategy book from 2026-12-21 and continues A2; A1, A3, A4, A5 retired after 2026-12-18 | The owner's decision: one book per strategy. FII carries A2's whole record (weights, public and paper results) from 2026-11-18, with no restart. A1, A3, A4 and A5 were other portfolios of the same funds, not revisions of FII. Their history stays here and their committed weights are still revealed on schedule. |
| 2026-12-19 | returns/NYSE/2026/2026-12-14.csv revised | source data revised after first publication |
| 2026-12-19 | returns/NYSE/2026/2026-12-15.csv revised | source data revised after first publication |
| 2026-12-19 | returns/NYSE/2026/2026-12-16.csv revised | source data revised after first publication |
| 2026-12-19 | returns/NYSE/2026/2026-12-17.csv revised | source data revised after first publication |
| 2026-12-21 | FII: two model inputs corrected from the 2026-12-21 commitment; one fund on hold in the paper account | A fund's share offering no longer counts once it is cancelled, and fund distributions from 2016 that were missing from the database were added. Earlier commitments stand. Separately, the paper account is not trading one fund for now. The committed weights are the model's and still include it, so the public calculation and the paper results can differ until the hold ends. |
| 2026-12-22 | returns/NYSE/2026/2026-12-16.csv revised | source data revised after first publication |
| 2026-12-22 | returns/NYSE/2026/2026-12-17.csv revised | source data revised after first publication |
| 2026-12-22 | returns/NYSE/2026/2026-12-18.csv revised | source data revised after first publication |
| 2026-12-23 | returns/NYSE/2026/2026-12-17.csv revised | source data revised after first publication |
| 2026-12-23 | returns/NYSE/2026/2026-12-18.csv revised | source data revised after first publication |
| 2026-12-23 | returns/NYSE/2026/2026-12-21.csv revised | source data revised after first publication |
| 2026-12-24 | returns/NYSE/2026/2026-12-21.csv revised | source data revised after first publication |
| 2026-12-24 | returns/NYSE/2026/2026-12-22.csv revised | source data revised after first publication |
| 2026-12-24 | returns/NYSE/2026/2026-12-23.csv revised | source data revised after first publication |
| 2026-12-25 | returns/NYSE/2026/2026-12-18.csv revised | source data revised after first publication |
| 2026-12-25 | returns/NYSE/2026/2026-12-21.csv revised | source data revised after first publication |
| 2026-12-25 | returns/NYSE/2026/2026-12-22.csv revised | source data revised after first publication |
| 2026-12-25 | returns/NYSE/2026/2026-12-23.csv revised | source data revised after first publication |
| 2026-12-26 | returns/NYSE/2026/2026-12-21.csv revised | source data revised after first publication |
| 2026-12-26 | returns/NYSE/2026/2026-12-22.csv revised | source data revised after first publication |
| 2026-12-26 | returns/NYSE/2026/2026-12-23.csv revised | source data revised after first publication |
| 2026-12-26 | returns/NYSE/2026/2026-12-24.csv revised | source data revised after first publication |
| 2026-12-29 | returns/NYSE/2026/2026-12-22.csv revised | source data revised after first publication |
| 2026-12-29 | returns/NYSE/2026/2026-12-23.csv revised | source data revised after first publication |
| 2026-12-29 | returns/NYSE/2026/2026-12-24.csv revised | source data revised after first publication |
| 2026-12-29 | results/FII/paper_daily.csv, 2026-12-28 row revised | Two orders refused in the morning and sent again were counted twice in the execution figures. filled_share goes from 0.8968 to 0.8933, bp_vs_vwap from -5.81 to -7.84 and bp_vs_close from -0.49 to -5.52. NAV, return, fills and traded value are unchanged. |
| 2026-12-30 | returns/B3/2026/2026-12-22.csv revised | source data revised after first publication |
| 2026-12-30 | returns/NYSE/2026/2026-12-23.csv revised | source data revised after first publication |
| 2026-12-30 | returns/NYSE/2026/2026-12-24.csv revised | source data revised after first publication |
| 2026-12-30 | returns/NYSE/2026/2026-12-28.csv revised | source data revised after first publication |
| 2026-12-31 | returns/NYSE/2026/2026-12-24.csv revised | source data revised after first publication |
| 2026-12-31 | returns/NYSE/2026/2026-12-28.csv revised | source data revised after first publication |
| 2026-12-31 | returns/NYSE/2026/2026-12-29.csv revised | source data revised after first publication |
| 2027-01-01 | returns/NYSE/2026/2026-12-24.csv revised | source data revised after first publication |
| 2027-01-01 | returns/NYSE/2026/2026-12-28.csv revised | source data revised after first publication |
| 2027-01-01 | returns/NYSE/2026/2026-12-29.csv revised | source data revised after first publication |
| 2027-01-01 | returns/NYSE/2026/2026-12-30.csv revised | source data revised after first publication |
| 2027-01-02 | returns/NYSE/2026/2026-12-24.csv revised | source data revised after first publication |
| 2027-01-02 | returns/NYSE/2026/2026-12-28.csv revised | source data revised after first publication |
| 2027-01-02 | returns/NYSE/2026/2026-12-29.csv revised | source data revised after first publication |
| 2027-01-02 | returns/NYSE/2026/2026-12-30.csv revised | source data revised after first publication |
| 2027-01-02 | returns/NYSE/2026/2026-12-31.csv revised | source data revised after first publication |
