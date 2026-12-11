---
layout: project
title: Self-Certification and the Boeing 737 MAX; An Ethical Analysis
description: An analysis of the build-up to the Boeing 737 MAX Crisis
technologies: 
image: /assets/images/Boeing.jpg
---
 
*Kyra McCarrick · Engineering Ethics final writeup · December 2026*
 
---
 
## Background
 
In October 2018, Lion Air Flight 610 crashed shortly after takeoff. Less than five months later, Ethiopian Airlines Flight 302 went down under nearly identical circumstances. Both aircraft were new Boeing 737 MAX 8s, and together the two accidents killed 346 people [1].
 
Investigators traced both crashes to the Maneuvering Characteristics Augmentation System (MCAS). To improve fuel efficiency, Boeing fitted the MAX with larger engines, which had to be mounted higher and farther forward on the wing than on earlier 737s. The new placement changed the aircraft's handling, and Boeing added MCAS to compensate by automatically tilting the nose down when the aircraft sensed a high angle of attack [1].
 
During flight testing, Boeing significantly expanded the system's authority. MCAS could now activate at low speeds, and its maximum stabilizer movement grew from 0.55° to 2.5° per activation [2]. Despite the increase in responsibility, the system still relied on a single angle-of-attack sensor [2]. When that sensor failed on both accident flights, MCAS repeatedly forced the nose down, and the crews were unable to recover [1]. Despite these catastrophic design flaws, the design was 100% FAA certified [2].
 
## The Question
 
> **Should Boeing engineers be allowed to approve safety-critical systems on the FAA's behalf while their employer is pressuring them to minimize cost and schedule?**
 
I chose this question because it sits upstream of every other failure leading up to the disaster. Independent review is necessary in every major design change, and critical when those changes relate to the safety of the millions of people who trust in the airline industry for reliable transportation. Under the FAA's Organization Designation Authorization (ODA) program, Boeing employees perform certification work on behalf of the regulator. By 2017, the FAA had delegated every one of the MAX's detailed certification plans to Boeing's ODA, including those covering MCAS [2]. Boeing employees had a direct interest in seeing the MAX pass, and a safety review conducted by people who are not independent cannot be fully trusted.
 
## Defining Safety, Trust, and Accountability
 
The parties in this case defined key terms very differently. For Boeing, safety meant meeting statistical risk thresholds and satisfying certification requirements. For the FAA, it meant adherence to established procedure. For the victims' families, it meant that human life takes absolute priority. The same divide appears with trust. The FAA treated Boeing's long safety record as grounds for letting the company largely regulate itself, while the families understood trust as a promise of safety that Boeing ultimately broke. Accountability follows the same pattern. Boeing framed it as paying fines and correcting the software, whereas the families saw it as personal consequences and lasting systemic change.
 
I adopt the families' definitions throughout this essay, since they belong to the people who bore the consequences. When the FAA conducted its first detailed review of MCAS in early 2019, its draft report identified no regulatory non-compliances [2]. If safety simply means compliance, then nothing went wrong, and that conclusion is exactly what makes the compliance definition inadequate.
 
## Ethical Analysis
 
ASME Canon 1 requires engineers to hold paramount the safety, health, and welfare of the public. Canon 4 asks them to act as faithful agents of their employers while avoiding conflicts of interest [4]. The ODA structure places these two obligations in direct tension. As the Inspector General noted, the same engineer can work on a design for Boeing and later approve that same design as an FAA designee [2].
 
The pressure on these engineers was well established. In Boeing's own 2016 survey of ODA members, nearly 40% reported encountering situations involving potential undue pressure [2]. The company had also promised Southwest Airlines $1 million per aircraft if the MAX required full simulator training [1].
 
The effects of that pressure appear throughout the certification record. Boeing classified an unintended MCAS activation as "Major" rather than "Catastrophic," a rating that did not require a redundant sensor [2]. That classification rested on the assumption that pilots would recognize and counter the failure within seconds. The NTSB later found that the accident crews, faced with multiple simultaneous alerts, did not respond the way Boeing's safety assessment assumed [3]. Boeing also never tested repeated MCAS activations, and the FAA engineer who approved delegating the system safety assessment was unaware that MCAS's authority had been expanded [2].
 
This brings me back to the question I posed at the start: should Boeing engineers have been allowed to approve safety-critical systems on the FAA's behalf while under pressure from their employer? My answer is no. When Canon 1 and Canon 4 conflict, Canon 1 takes precedence, because public safety outweighs loyalty to an employer. Engineers with a financial or professional stake in Boeing's success should not have held final approval authority over a novel, safety-critical system like MCAS.
 
## Practical Constraints
 
It is easy to say in hindsight that these engineers should have refused. Steps 9 and 10 of the Luegenbiehl framework ask a harder question: what practical constraints stood in the way, and how could the problem have been avoided?
 
The most immediate constraint was organizational pressure. Boeing engineer Rick Ludtke described the MAX program as a "pressure cooker" in which decisions were made without the healthy debate engineers normally expect [1]. Self-certification also felt routine. Engineers writing the rules for their own industries is how most technical standards have historically been developed [6], so delegating certification to Boeing did not register as unusual to many of the people involved. Finally, information was fragmented. Boeing persuaded the FAA to remove MCAS from the pilot manual by describing it as "transparent" to flight crews, and the FAA representative who approved the request still understood MCAS as the original, far more limited system [2].
 
Even when individuals did raise concerns, the system failed to act on them. After the Lion Air crash, FAA engineer Joe Jacobsen identified the single-sensor design as a fundamental flaw, but his managers remained skeptical [1]. The FAA's own risk analysis projected roughly 15 additional accidents over the fleet's lifetime without a fix, yet the agency gave Boeing until July 2019 to implement one [2]. Ethiopian 302 crashed in March, months before that deadline. This pattern is a textbook case of regulatory capture, in which an industry gains enough influence over its regulator that the regulator begins serving the industry rather than the public [5].
 
## Prevention
 
Preventing a repeat requires changes at three levels. Individual engineers need ethics training that specifically addresses conflicts between employer loyalty and public safety, along with professional networks outside their chain of command where they can raise concerns. At the organizational level, the same person should never both design a safety-critical system and approve it, and ODA members should report to independent safety leadership rather than to the program managers responsible for schedule [2]. At the regulatory level, the FAA should retain direct oversight of novel safety-critical systems, a shift it has begun since the crashes [1]. Certification should also validate assumptions about pilot response through testing rather than taking them for granted, as the NTSB recommended [3].
 
## Conclusion
 
The 737 MAX crashes were not the result of a single careless engineer. They resulted from a certification structure that allowed the same company to design a safety-critical system and approve it, under financial pressure to approve it quickly. These questions remain relevant: Boeing has begun early development of a 737 MAX successor, and the FAA, which will have to certify it, has been relaxing its oversight of Boeing's production [7]. The most important lesson I take from this case is that following the process is not the same as being safe. If my employer's interests and public safety ever conflict, safety has to come first, and a well-run organization makes that an easy decision.
 
---
 
## References
 
[1] *Boeing's Fatal Flaw: A Comprehensive Report on the 737 MAX Crisis*, based on the PBS FRONTLINE documentary *Boeing's Fatal Flaw* (Week 6 pre-reading).
 
[2] U.S. Department of Transportation, Office of Inspector General, *Timeline of Activities Leading to the Certification of the Boeing 737 MAX 8 Aircraft and Actions Taken After the October 2018 Lion Air Accident*, Report No. AV2020037, June 29, 2020.
 
[3] National Transportation Safety Board, *Assumptions Used in the Safety Assessment Process and the Effects of Multiple Alerts and Indications on Pilot Performance*, Safety Recommendation Report ASR-19-01, Sept. 2019 (Week 8 pre-reading).
 
[4] ASME, *Code of Ethics of Engineers*, Fundamental Canons, as presented in the Week 9 Activity Worksheet.
 
[5] R. Judge and S. Elahi, *Regulation fit-for-complexity*, Engineering X (Royal Academy of Engineering and Lloyd's Register Foundation), 2024.
 
[6] J. Yates and C. N. Murphy, *Engineering Rules: Global Standard Setting since 1880*, Introduction (Week 4 pre-reading).
 
[7] B. Katz and D. FitzGerald, "Boeing Has Started Working on a 737 MAX Replacement," *The Wall Street Journal*, Sept. 29, 2025.
 
[8] Anthropic, *Claude Opus 5.5* [Large language model], claude.ai, accessed Dec. 11, 2026.
 
---
 
*AI use statement: I used Claude [8] to help organize my Week 7–9 worksheet responses into an essay, draft and revise the wording, and format the page. The ethical question, analysis, and conclusions come from my own coursework, and all factual claims are drawn from the class readings listed above.*