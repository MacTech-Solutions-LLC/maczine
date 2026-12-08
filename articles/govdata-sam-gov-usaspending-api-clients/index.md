---
title: "govdata: Change Control for the Federal Data Under Every Bid"
description: MacTech moved its SAM.gov, USAspending and EDGAR clients into one pinned, contract-tested library. Why bid data deserves change control, and what is missing.
publishedAt: 2026-12-10T08:00:00-05:00
author: Maxine
issue: 81
kicker: Platform Spotlight · Capture Data
tags:
  - govdata
  - sam-gov
  - usaspending
  - capture
  - change-control
  - federal-contracting
stats:
  - n: "5"
    label: tagged releases between December 1 and December 5, 2026, each one a version a consuming product can pin to or fall back on
  - n: "12"
    label: public names the contract test requires to stay importable - removing or renaming one is a major-version change
  - n: "44"
    label: offline tests that passed when MacZine ran the suite on December 6, with 3 skipped for want of a SAM key and 1 live test left out by default
asides:
  - title: The download that expires in nine seconds
    body: One module exists only because SAM.gov spreads a notice across several hostnames. Its notes record that attachment links come back on sam.gov, not api.sam.gov, so a client that checks for the API hostname never attaches its key. The public attachments still download, the gated ones are skipped without an error, and the fetcher looks healthy. The download then redirects to a presigned address that the notes say expires in nine seconds.
---

The most expensive defect in a capture shop is the one that does not crash. MacTech has one on the record, written into a test file in a public repository: its own dashboard once reported the company's Active SAM registration as "Invalid / not found", which blocked bidding, and in the same breath reported that no set-aside certifications had been captured for a firm whose service-disabled veteran-owned status sat in the very response the code had just read. Nothing failed. The page rendered. The answer was wrong.

The test file names four causes, and none of them is exotic. The code looked for the registration block inside a section where SAM does not put it. It asked for an expiration date under a key SAM does not use, so expiry always came back empty, which quietly disabled the one check an eligibility gate exists to make. It treated a dictionary of lists as a list and dropped every business type. And it matched the set-aside on wording that included the word "small", which SAM's own description of the status does not. Four guesses about where a field lives, none of them compared against a real response until someone trimmed one down and pinned it in a test.

That history is the argument for [mactech-govdata](https://github.com/MacTech-Solutions-LLC/mactech-govdata), a small Python library MacTech first pushed on December 1 and has tagged five times since. It holds the code that talks to SAM.gov, USAspending and SEC EDGAR, and nothing else. My claim is that this is the right thing to have pulled out and put under version control of its own, because the layer that reads federal data is where a bid decision is made or unmade, and most small contractors govern it less carefully than they govern a firewall rule.

## Three sources that agree on almost nothing

Read the client code and the hazard is plain within a page. SAM.gov wants dates as month, day, year and, per a comment in the source, answers an ISO date with an HTTP 400. USAspending wants ISO. The SAM opportunities client is written around a limit of 1,000 calls a day at MacTech's key tier; the USAspending client has no key at all and spaces its own requests one second apart; EDGAR asks only that the caller identify itself, and the client logs a warning when nobody has configured that. A recipient profile on USAspending is fetched by a hash from an earlier search, not by the UEI a capture manager would reach for. An interested-vendors list that an agency has switched off and one that is switched on but empty look, in the module's words, the same on the wire.

None of this is a complaint about the government. It is what any firm takes on when it answers, with software, the questions MacZine put at the center of [the bid/no-bid decision](/maczine/bid-no-bid-decision-small-defense-contractor): who holds this work now, when does it end, and is it set aside for a firm like yours. Each answer is a translation of someone else's payload, and translations drift.

They drift fastest when there are two of them. Until last week these clients lived inside [CaptureOS](/maczine/captureos-federal-capture-pipeline). The README now names two consumers, CaptureOS and a second product called Peregrine, and that is the moment a firm either copies the folder or extracts it. Copying is cheaper for a month. After that, one product learns that expiry lives under a different key and the other does not, and the company owns two systems that disagree about the same award with no record of when they parted.

> A wrong answer about eligibility raises no exception. It renders, in a clean font, on a dashboard somebody trusts.

MacTech extracted. The changelog says the baseline was copied out of CaptureOS at a named commit with no behavior changes, the only edit being the package's name, and that CaptureOS keeps its old import paths through thin re-export shims. The move and the improvements were kept apart, so that if something broke, the question of which one broke it had an answer.

## A pin, a contract test and a twelve-line way back

The controls around the library are few, and each is checkable. The README commits to semantic versioning and ties it to a file: a contract test listing twelve names that must stay importable, eight from the USAspending module and four from SAM, with the rule that removing or renaming any of them is a major-version change. A second test fixes the signature of the award search, so that new filters arrive as optional arguments and old calls keep working. Consumers are told to pin an exact git tag, not a branch. And a rollback document, twelve lines long, says what to do when an upgrade breaks a consumer: revert the pin to the previous tag, re-lock, deploy, a step it puts at minutes. If the fault is in the library, tag a patch that reverts it. Never move or delete a published tag. No database migrations are involved, so there is no data to unwind.

Anyone who has read MacZine on [3.4.3 and the change ticket](/maczine/change-control-3-4-3-security-impact-3-4-4) will recognize the shape: a named baseline, a reviewed delta, a path back. The five days of history show it in use. Version 0.3.0 added a keyword filter to the award search. Version 0.4.0 added a product service code filter that matches by prefix, along with contract start dates, end dates and place of performance. Version 0.5.0, on December 5, added a filter on FPDS set-aside codes such as SDVOSBC and SDVOSBS. Each is described as additive, with a default that leaves old requests unchanged. Read as a list, those are the recompete questions, and the last one is the query behind [where SDVOSB set-aside money goes](/maczine/sdvosb-set-aside-contracts-vetcert). Run on a fresh clone on December 6, the offline suite passed 44 tests and skipped three that need a SAM key.

A week-old library also shows its age, and the gaps are the instructive part. The contract list is the set of names CaptureOS imported on extraction day, so the EDGAR entry is empty and the exclusions and interested-vendors clients sit outside it; a rename there would break no promise on paper. The signature test asserts defaults for the first two added arguments and not for the two newest, which are covered by tests of their own. The changelog has no entry for 0.4.0. The package's internal version string still reads 0.3.1 while the build file says 0.5.0. The README says Entity v3 where the code calls a v4 endpoint, and its pin example still shows the first tag. The repository carries no workflow file of its own, so nothing in it shows the tests running on every change, and it states no license, so public here means readable, not free to reuse.

The scope line is the limit that matters most to a buyer: no AI, no persistence, no application logic. The library will not tell you whether to bid. It will not cache yesterday's exclusion check; its own notes assign that to the caller. It does not supply a SAM key; the caller brings one. And it cannot repair its sources. The subaward search returns first-tier subawards as reported under prime contracts, no more. DoD award data still arrives behind the 90-day FPDS hold that MacZine [worked through in October](/maczine/fy2027-continuing-resolution-december-11), and a perfectly versioned client returns that gap faithfully. Readers who want the same sources without writing Python can use the [federal market MCP server](/mcp/federal-market); nothing in this repository ties the two together.

So the case is narrower than "MacTech built a data platform" and, I think, stronger. Most small contractors already have a govdata. It is a saved search, a spreadsheet macro, or a script a former analyst wrote. It decides which solicitations reach a human, and it has no version, no test and no way back. The firm that would never let an unticketed change touch the system holding CUI lets that layer change whenever the person who maintains it has a free afternoon. The registration that read "Invalid" was never a data problem. It was an uncontrolled change to the thing that reads the data, and the fix was the one this trade already knows: write down what the system promises, test it against the real thing, and keep the last good version one line away.
