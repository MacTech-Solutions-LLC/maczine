---
title: "The Maintenance Family: 18 SPRS Points in Other People's Hands"
description: NIST 800-171 maintenance, 3.7.1 to 3.7.6, carries 18 SPRS points, and outsiders do most of the work. The evidence is a record of how you hosted them.
publishedAt: 2026-12-08T08:00:00-05:00
author: Maxine
issue: 79
kicker: Control Explainer · Maintenance
tags:
  - nist-800-171
  - maintenance
  - cmmc-level-2
  - sprs
  - msp
stats:
  - n: "18"
    label: SPRS points across the six maintenance requirements, 3.7.1 through 3.7.6, in the DoD Assessment Methodology
  - n: "16"
    label: of those points sit on 3-point and 5-point requirements, which 32 CFR 170.21 bars from a Level 2 POA&M
  - n: "10"
    label: NIST SP 800-171A assessment objectives in the family, four of them under 3.7.2 alone
asides:
  - title: The cleaning crew is a different requirement
    body: The NIST discussion of 3.7.6 draws the line itself. The requirement covers people performing hardware or software maintenance on your systems. Custodial staff and building maintenance, whose duties merely put them inside the physical perimeter, are addressed by 3.10.1 instead.
  - title: Credentials with an expiry built in
    body: For vendors who need privileged access on little or no notice, the 3.7.6 discussion says organizations may issue temporary credentials based on their own risk assessment, for one-time use or for very limited time periods. An account that expires on its own never has to be remembered.
---

Most of NIST SP 800-171 is written about your own people: what they may log into, what they must be trained on, what happens to their accounts when they leave. The Maintenance family is written about everyone else. In a contractor of ten to fifty people, the hands that open the cases and take over the consoles belong to the managed service provider, the copier technician, the machine vendor with a diagnostic laptop, and a warranty depot three states away that nobody at the company has ever met. Six requirements, 3.7.1 through 3.7.6, govern those hands. Together they carry 18 points in the DoD Assessment Methodology and ten assessment objectives in NIST SP 800-171A, and no product satisfies them on its own, because what they ask for is not a capability. It is a record of how you behaved as a host.

The weights say how seriously DoD takes that. Requirements 3.7.2 and 3.7.5 are worth 5 points each, 3.7.1 and 3.7.4 are worth 3, and 3.7.3 and 3.7.6 are worth 1. Under 32 CFR 170.21, only 1-point requirements may ride on a Level 2 plan of action, so 16 of the family's 18 points have to be met before the assessment. The remaining two can be deferred only if the overall score reaches 88, and then for a single 180-day window, on [the terms MacZine has laid out before](/maczine/poam-eligibility-180-day-closeout). This is not a family to finish later.

It begins with a sentence that sounds like nothing: "Perform maintenance on organizational systems." Requirement 3.7.1 has one objective, whether system maintenance is performed, and a shop whose MSP patches the servers has plainly performed some. But the NIST discussion stretches the scope to every kind of maintenance on any component, hardware, firmware or application, by any local or nonlocal entity, and it goes out of its way to name scanners, copiers and printers. The 800-171A examine list then asks for maintenance records and manufacturer or vendor maintenance specifications. So the 3 points turn on whether the company can show what was serviced, by whom and when, across equipment it does not think of as IT. Much of that record probably exists already in the MSP's ticket queue, which is one more reason to treat the provider as [inside your assessment, not beside it](/maczine/external-service-providers-gcc-high-srm). The copier technician's visit is likelier to exist only in someone's memory.

Requirement 3.7.2 is where the family gets expensive. It asks for controls on the tools, techniques, mechanisms and personnel used for maintenance, and 800-171A splits it into four objectives, one per noun. All four must be met or all 5 points go. The discussion is candid about the worry: maintenance tools sit outside the system boundary, get brought in for diagnosis and repair, and are "potential vehicles for transporting malicious code, either intentionally or unintentionally." NIST leaves the controls to the organization and suggests approving, controlling and monitoring. In practice that means a short list of what is allowed to touch the enclave, whether it is the MSP's remote-management agent or the vendor's laptop, and a name beside each approval. Requirement 3.7.4 is the narrow companion, 3 points for checking media that carry diagnostic and test programs for malicious code before use. Its objective confines the check to systems that process, store or transmit CUI, which tells a shop exactly where the technician's USB drive must be scanned first: somewhere else. The discussion adds that a drive found to be carrying malware is not a maintenance problem. It is an incident, to be handled as one.

> The technician's competence is the vendor's business. What came in with the technician, what it could reach, and when the visit ended are yours.

Nowhere is that division plainer than in 3.7.5, the requirement that describes most MSP relationships. It demands multifactor authentication to establish a nonlocal maintenance session over an external network, and termination of the connection when the work is complete. The first objective borrows from a control this column has covered: the discussion says the authentication should reflect [the network access requirements in 3.5.3](/maczine/multifactor-authentication-3-5-3-sliding-scale), and a shared vendor login protected by a password fails it on its face. The second objective is the one small shops rarely consider. An assessor may test, in 800-171A's words, the "mechanisms for terminating nonlocal maintenance sessions and network connections," and examine maintenance and diagnostic records. A remote-support channel that is simply always up has no completion to point to. The evidence wanted is unglamorous: for each session, who connected, how they proved it, when they started and when the door closed behind them.

The two 1-point requirements cover the moments when the visitor and the equipment trade places. Requirement 3.7.3 says equipment removed for off-site maintenance must be sanitized of any CUI, and the discussion lists the arrangements it has in mind, warranty among them. The failure here is rarely a decision. It is a dead laptop, a prepaid shipping label and an employee trying to be helpful. NIST points to SP 800-88 for the method, and MacZine has walked through [what that guide now expects](/maczine/media-sanitization-nist-800-88-rev-2); the maintenance requirement adds only that the question be asked before the box is sealed, and that the answer be written down, whether it reads "sanitized" or "drive removed and retained."

Requirement 3.7.6 asks that maintenance personnel without the required access authorization be supervised. The examine list for it is revealing: service provider contracts, service-level agreements, a list of authorized personnel, maintenance records, access control records. An assessor is sorting outsiders into two populations. The MSP's named engineers can be authorized, on a list, under a contract. The field technician who arrives because the plotter jammed cannot, and someone must stay with that technician for the length of the job. That technician is also a visitor, which produces an oddity worth knowing. The escort falls under 3.10.3, one of the 1-point requirements 170.21 bars from a plan of action outright, as the [walk through physical protection](/maczine/physical-access-3-10-1-3-10-5-small-shop) showed. Supervision of the same person as a maintainer under 3.7.6 may be deferred. A sign-in line that records who stayed beside the technician and what was worked on answers both, and makes the distinction academic.

The interview lists across the family name "personnel with system maintenance responsibilities." In a shop that outsources its maintenance, that person is usually whoever unlocks the door for the technician or approves the MSP's ticket, and may never have been told the job was a security function. Finding that out is the kind of thing a [readiness assessment](/readiness) is for.

It is tempting to read these six requirements as a demand to know your systems as well as the people who service them. They ask nothing of the sort. The vendor will always understand the machine better than its owner, and the family concedes the point by never mentioning skill at all. What it withholds is the assumption that understanding a machine entitles anyone to be alone with it. A small contractor cannot match its outsiders' expertise and is not asked to. It is asked to be the party in the room who knows who came, with what, by which door, and that they are gone.
