# FAPI WG Agenda & Meeting Notes (2025-02-19)  
## Date & Time: 2025-02-19 17:00 PST 
 

## Agenda

1.  Roll Call  
2.  Adoption of Agenda  
3.  Events  
4.  External Orgs & Liaisons  
5.  PRs  
6.  Issues
7.  AOB 


## Meeting Notes

### 1. Roll Call & Agenda Adoption
- Anoop


### 2. Events Update


All 2026 internal meetings and industry events have been added to all OIDF calendars (Google Calendar, website calendar, and internal director calendars). Mike Jones and other colleagues were noted to be attending the TIIME Unconference in Amsterdam during the week of the call.

**Upcoming events:**

-   **February 9–12** — TIIME Unconference, Amsterdam
-   **March 9–13** — ISO/IEC JTC 1/SC 27 WG Meeting, Nürnberg, Germany
-   **March 14–20** — IETF 125, Shenzhen, China
-   **March 16–17** — ISO/IEC JTC 1/SC 27 Plenary, Nürnberg, Germany
-   **March 16–19** — FDX Global Summit 2026, Washington, DC
-   **April 27** — OIDF Workshop (prior to IIW Spring 2026), Mountain View
-   **April 28–30** — IIW Spring 2026, Mountain View
-   **May 12–15** — ID4Africa, Abidjan
-   **May 19–22** — EIC 2026, Berlin
-   **May 27–29** — OAuth Security Workshop (OSW), Leipzig, Germany
-   **June 2** — FIDO Authenticate APAC 2026, Singapore
-   **June 15–18** — Identiverse, Las Vegas
-   **June 22–24** — DICE 2026, Copenhagen
-   **July 18–24** — IETF 126, Vienna
-   **September 1–3** — Global Digital Collaboration Conference 2026, Geneva
-   **September 14–17** — ISO/IEC JTC1/SC 17 Plenary, Chengdu, China
-   **October 19–21** — FIDO Authenticate 2026, Carlsbad, CA
-   **November 2** — OIDF Workshop (prior to IIW Fall 2026), Mountain View
-   **November 3–5** — IIW Fall 2026, Mountain View
-   **November 14–20** — IETF 127, San Francisco
-   **December 7–9** — Gartner IAM US, Las Vegas

To add a 2026 event to the calendar, contact: [mike.leszcz@oidf.org](mailto:mike.leszcz@oidf.org)



## 3. External Organizations & Liaisons

### 3.1 Ecosystem Partner Updates

**Chile / CMF:**

-   Regulation is planned to be in place by August 2026. A few FAPI 2.0 certifications are anticipated in 2026, with the ecosystem going live in earnest in early 2027.
-   Minsait is CMF's implementation partner; confirmed the week of January 19th that their OIDF membership is in process so they can provide directed funding.
-   Domingos and Mike L had a follow-up call the week of January 19th to address questions regarding the CMF FAPI Profile.
-   CMF is now considering adopting Shared Signals. The next call with CMF will include a Shared Signals WG co-chair and Thomas from the certification team.

**SAMA (Saudi Arabia):**

-   Directed funding is anticipated in early 2026 to support development of a new KSA FAPI 2.0 Profile. The ecosystem will then certify to the new profile.

**UAE:**

-   Domingos and Mike L had a follow-up call the week of January 19th regarding the transition from FAPI 2.0 Implementer's Draft (ID) to FAPI 2.0 Final.
-   Minimal impact on ecosystem partners (primary TTPs) and conformance tests is expected.
-   UAE and partner Ozone believe the heavy lift is communicating to TTPs and are coordinating those efforts currently. The transition is anticipated sometime in Q2 2026.

**OFB & OPIN:**

-   2026 certifications confirmed.

**Peru:**

-   Gail and Domingos had a follow-up call the week of February 2nd covering Peru's interest in the Ecosystem Support Community Group and OIDF Working Groups.
-   Peru's adoption of FAPI 2.0 is well underway. They will share an updated roadmap by the end of February.
-   Peru is reviewing the Ecosystem Support CG Participation Agreement and a contribution agreement to participate in the FAPI WG and other OIDF working groups. They are also looking at OIDF membership.
-   OIDF has offered an ecosystem outreach workshop to introduce OIDF, OpenID specifications, and the value of conformance and certification, as has been done in other markets. Coordination of this workshop will begin in coming weeks.


## 4. Member Updates & Reminders
### Vote Announcements

-   **OpenID Federation 1.0 Final Specification** — Vote is open until next Tuesday. Quorum must be reached; an abstain vote counts toward quorum. [Vote link](https://openid.net/notice-of-vote-to-approve-proposed-openid-federation-1-0-final-specification/)
-   **Authorization API 1.0 Final Specification** — Approved. [Announcement](https://openid.net/authorization-api-1-0-final-specification-approved/)
-   **OpenID Connect Relying Party Metadata Choices 1.0 Final Specification** — Public review period started January 9, 2026. Voting scheduled to start March 11, 2026.


## 5. Pull Requests

[PR #529](https://bitbucket.org/openid/fapi/pull-requests/529)

* Strict validation / security consideration edit 


[PR #545](https://bitbucket.org/openid/fapi/pull-requests/545) 

* AS rejecting non-state items 
* A few approvals received; good for Dave to address 

[PR #541](https://bitbucket.org/openid/fapi/pull-requests/541)

* Synchronization / editorial fix 
* Mostly editorial 
 
## 6. Issues


OSCAL Integration with FAPI (Issue #851)

**Link:** [bitbucket.org/openid/fapi/issues/851](https://bitbucket.org/openid/fapi/issues/851/fapi20-oscal-profile)

### Background

Damian Hickey introduced Issue #851, which he raised on Bitbucket and was invited by Nat to discuss with the group.

-   Duende's identity server can be configured to be FAPI 2.0 conformant. Damian explored the next stage: automated compliance reporting for auditors.
-   Auditors need to understand if a system is fully or partially compliant, what remediations exist, and whether configuration drift has caused non-compliance over time.
-   Duende is building an HTML/PDF report for auditors that gives a configuration breakdown of the identity server. Looking further ahead, Damian explored **OSCAL** (Open Security Controls Assessment Language) — a NIST-driven standard for machine-readable schema defining how a system conforms to a set of controls.
-   The core question: can an OSCAL profile be defined for FAPI 2.0 that maps FAPI controls to machine-readable, auditable representations consumable by GRC systems (such as Drata, Vanta, etc.)?