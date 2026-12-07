# Open Ledger — U.S. Political Corruption Tracker

A searchable, sourced database of U.S. political corruption, conflicts of
interest and abuses of power involving the Trump administration and Republican
officials since January 2025.

**Live app:** https://hdr2804.github.io/corruption-tracker/

- **104 records**, each with person, role, date, category, a one-line factual
  summary, an evidentiary status label, and a link to its source.
- **Status taxonomy:** Allegation · Documented fact · Under investigation ·
  Charged · Convicted/adjudicated · Official finding.
- **Categories:** Crypto & business conflicts · Pardons & DOJ · Ethics &
  officials · Oversight, contracts & markets.
- **Dataset:** [`data.json`](data.json) and [`data.csv`](data.csv) are the
  single source of truth — the app renders from `data.json`, and both files
  are free to download and reuse.
- **Methodology:** records are one-line compressions of primary documents
  (DOJ releases, court filings, ethics disclosures, OGE letters) and
  established investigative reporting (Reuters, AP, ProPublica, CREW, NPR and
  other national outlets). Follow the source links — this project amplifies
  the work of the journalists and watchdogs it cites and implies no
  endorsement by them.

Built for [poidh bounty #1577](https://poidh.xyz/base/bounty/1577)
("Build an American Political Corruption Tracker").
