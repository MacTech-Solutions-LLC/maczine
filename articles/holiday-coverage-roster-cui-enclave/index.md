---
title: The Holiday Shutdown Is a Security Decision. Write Down the Roster
description: No DFARS or NIST 800-171 clock stops for a December shutdown. Who watches the CUI enclave from Dec. 24 to Jan. 4 belongs on a dated coverage roster.
publishedAt: 2026-12-11T08:00:00-05:00
author: Maxine
issue: 82
kicker: Field Report · Incident Response
tags:
  - incident-response
  - dfars
  - kev
  - nist-800-171
  - patch-management
  - holiday-coverage
stats:
  - n: "72 hrs"
    label: from discovery to a DIBNet report under DFARS 252.204-7012, counted straight through weekends and holidays
  - n: "3 of 4"
    label: KEV entries CISA added December 3 and 4, 2026 that carry a three-day federal due date
  - n: "11"
    label: KEV federal due dates that fell between December 24, 2025 and January 4, 2026
asides:
  - title: How the dates were checked
    body: From CISA's catalog feed, version 2026.12.04, 1,814 entries, read on December 6. Due dates are the dueDate field as CISA published it. Those dates bind federal civilian agencies under BOD 26-04, not contractors; they are used here as a public measure of how fast a deadline can arrive.
---

The best argument for closing a small defense shop between Christmas Eve and the first working day of January is that it is the safest thing most of them do all year. Nobody pushes a firewall rule at four on a Friday. Nobody upgrades the file server with half the people who understand it at an airport. A change freeze removes the largest single source of outages in any small environment, which is the staff's own hands, and the people who carry the pager for the other fifty weeks have earned twelve days without it. Tired administrators make worse security decisions than rested ones. All of that is true, and a shop that freezes changes in late December is doing something defensible.

## The freeze stops your changes, not theirs

The trouble is what the argument leaves out. A freeze governs the changes you make. It has no authority over the ones made to you: the vendor advisory, the exploited flaw, the login from a country you do not operate in. And every obligation that answers those events keeps counting through the closure.

DFARS 252.204-7012 defines "rapidly report" as "within 72 hours of discovery of any cyber incident." The definition contains no business days. NIST SP 800-171 requirement 3.6.1 asks for an "operational incident-handling capability" and its assessment objectives test detection and containment separately; 3.6.2 asks whether the identified authorities were in fact notified. Requirement 3.14.1 measures flaw correction against the time frame you wrote down, and 3.14.3 asks whether security alerts and advisories are monitored and acted on. Each of those four is worth five points in the DoD Assessment Methodology. Even the one-point 3.3.4 turns on a name: its first objective is whether the personnel to be alerted when audit logging fails are identified. None of these requirements describes a capability that is permitted to be closed.

## What this month's catalog says about timing

Consider last week. On Thursday, December 3, CISA added an incorrect authorization flaw in the Acronis Backup plugin for cPanel and WHM and its extension for Plesk (CVE-2026-87887) to the Known Exploited Vulnerabilities catalog, with a federal due date of December 17. On Friday, December 4, it added three more: two flaws in Ping Identity's PingIDM (CVE-2026-80325 and CVE-2026-80326) and one in Microsoft Azure API Management (CVE-2026-139934) that the catalog says lets an unauthenticated attacker perform administrative operations on affected Classic instances. All three were due Monday, December 7. The federal clock for an identity platform ran across a weekend, start to finish.

Those dates bind federal civilian agencies. CISA's own alerts say the directive "applies only to FCEB agencies," and [Issue 69](/maczine/kev-three-day-deadlines-bod-26-04) covered why a contractor should read them as a benchmark for "timely" all the same. The new point is one of arithmetic. As of the December 4 catalog, no due date yet falls inside the closure, and with three-day deadlines none would: the entries that will land there have not been published. Anything CISA adds from Monday, December 21 onward on the short tier comes due on or after Christmas Eve. Last year the catalog did not rest either. A WatchGuard Firebox flaw added December 19, 2025 was due December 26; a MongoDB flaw was added on December 29; eleven federal due dates in all fell between December 24 and January 4.

Attackers read calendars too. In August 2021 the FBI and CISA issued a joint advisory, AA21-243A, reporting "an increase in highly impactful ransomware attacks occurring on holidays and weekends," and citing that year's Mother's Day, Memorial Day and Fourth of July weekends. Among its recommendations was one that costs nothing to buy: identify the security staff who will be on call.

## Twelve days is a staffing decision someone already made

Picture a hypothetical fifteen-person engineering firm with one IT lead, a managed service provider, and a CUI enclave. It closes Thursday, December 24 and reopens Tuesday, January 5: twelve days dark. The enclave does not close. The firewall still faces the internet, and the logs still fill.

Somebody is the incident-handling capability for those twelve days. If the answer is the IT lead, that person is the capability from a ski lift, and nobody asked. If it is the MSP, the answer is in a contract few owners have read with December in mind: whether the holiday counts as business hours, what response time applies outside them, and whether the provider treats an alert as its call to act on or yours to approve. If it is the monitoring itself, then an alert is arriving in an inbox nobody opens. Continuous checks narrow the gap, and the [EnclaveWatch spec sheet](/enclavewatch) is plain about what such checks do not claim to prove; they do not decide that an incident has been discovered, and discovery is where [the 72-hour clock](/maczine/dfars-7012-72-hour-incident-clock) starts.

> A shop that closes for twelve days has not paused its security program. It has appointed someone to run it, and usually forgotten to tell them.

The reporting step has its own holiday failure. The clause requires a contractor to "have or acquire a DoD-approved medium assurance certificate" to file at DIBNet. Certificates expire, and in a small firm it is worth asking how many people hold one. If the answer is one and that holder is unreachable on December 28, the firm has a credential and no way to use it.

## One page, dated before anyone leaves

The decision has a natural artifact, and it is a single page with a date on it. It names the primary and the backup on call for each stretch of the closure, with phone numbers that are not the office line, and it says who has authority to declare an incident so the clock question is not debated by text message. It names every person who holds a current medium-assurance certificate and can reach DIBNet from where they will actually be, with the certificate's expiry beside the name. It quotes the MSP's holiday terms in the provider's own words. Because a subcontractor that reports to DoD owes its prime the incident report number "as soon as practicable," it carries the prime's security contact as well.

Then it states the freeze as a rule with an exception, which is the part most shops skip. The freeze starts on a date and ends on a date. One class of event breaks it, a known-exploited flaw on anything that faces the internet being the obvious candidate, and one named person can approve the emergency change, which still gets recorded the way [3.4.3 expects every change to be](/maczine/change-control-3-4-3-security-impact-3-4-4). Last, it says who looks at the alert queue and the CISA feed, on which days, and where they note that they looked.

Filed with the incident response plan, that page is evidence for the objectives above in a way a policy never is, because it shows the capability was staffed on specific dates by specific people. It also costs an hour.

The case for the shutdown survives all of this. Rest is real, and the freeze is sound engineering. What does not survive is the idea that closing the office is the absence of a decision. The freeze was always a choice about who may touch the enclave and when. The roster is the same choice, finished: it is what turns twelve unwatched days into twelve days somebody agreed to watch.
