# FAPI WG Agenda & Meeting Notes (2025-01-22)  
## Date & Time: 2025-01-22 17:00 PST 


### Attendees

- Anoop 
 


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



### 2. Events Update

Q1 2026 internal meetings and industry events have been added to all calendars:

- **February 2** – FIDO Paris Seminar (Paris)
- **February 3** – FIDO Alliance Member Plenary (Paris)
- **February 9-12** – TIIME Unconference (Amsterdam)
- **March 9-13** – ISO/IEC JTC 1/SC 27 WG Meeting (Nürnberg, Germany)
- **March 14-20** – IETF 125 (Shenzhen, China)
- **March 16-17** – ISO/IEC JTC 1/SC 27 Plenary (Nürnberg, Germany)
- **March 16-19** – FDX Global Summit 2026 (Washington, DC)
- **April 27** – OIDF Workshop prior to IIW Spring 2026 (Mountain View)
- **April 28-30** – IIW Spring 2026 (Mountain View)
- **May 12-15** – ID4Africa (Abidjan)
- **May 19-22** – EIC 2026 (Berlin)
- **May 27-29** – OAuth Security Workshop (OSW) (Leipzig, Germany)
- **June 2** – FIDO Authenticate APAC 2026 (Singapore)
- **June 15-18** – Identiverse (Las Vegas)
- **June 22-24** – Dice 2026 (Copenhagen)

Q2 meetings have been added to calendars; Q3-Q4 meetings to be added this week and next.

---

## 3. External Organizations & Liaisons

### 3.1 Ecosystem Partner Updates

End-of-year coordination calls with ecosystem partners for 2026 planning and budgeting have been completed:

- **Chile/CMF:** Regulation planned for August 2026. Anticipating a few FAPI2 certifications in 2026 with ecosystem going live in early 2027. Minstait is CMF's implementation partner and may join the Foundation in place of CMF to provide directed funding.

- **SAMA (Saudi Arabia):** Anticipate directed funding early 2026 to support new KSA FAPI2 Profile. Ecosystem will then certify to new profile.

- **UAE:** Follow-up call scheduled for mid-January to discuss transition from FAPI2 ID to FAPI2 Final.

- **OFB & OPIN:** 2026 certification confirmed.

- **Peru:** Positive introductory call completed. Peruvian Monetary Authority (PMA) is adopting FAPI2 as part of Peru's Open Banking initiative and has partnered with Minstait (who is also supporting CMF in Chile). PMA will share draft profile soon.

### 3.2 UK FCA Request for Comment

**Deadline:** January 30, 2026

The UK FCA has published a feedback request on open banking/open finance. Gail Hodges has contacted Dave Tonge regarding OIDF/FAPI Working Group drafting a response. Dave has agreed to take the lead on this effort.

**Link:** https://www.fca.org.uk/news/news-stories/fca-publishes-feedback-call-input-open-finance

Chris Robbertse noted that while supportive, Open Banking Limited representatives will need to recuse themselves from some elements of the response drafting to avoid undue influence, but remain available for clarifications as needed.

---

## 4. Member Reminders

- **Vote Announcement:** Authorization API 1.0 Final Specification approved
    - https://openid.net/authorization-api-1-0-final-specification-approved/

- **2026 OIDF Board Elections:** Concluded last week
    - https://openid.net/2026-openid-foundation-board-of-directors-election-results/

- **OpenID Federation 1.0 Final Specification:** Vote announcement to be published Tuesday, January 20th, with voting opening Tuesday, February 3rd

- **OpenID Connect Relying Party Metadata Choices 1.0:** Public review period started Friday, January 9, 2026; voting scheduled to start Wednesday, March 11th

---


### 5. Issues Discussion 

### Issue: Cryptographic Algorithms and Key Lengths

**Background:**

-   FAPI 1 has specific requirements for key lengths:
    -   RSA: 2048 bits
    -   Elliptic Curve: 160 bits
-   These values are becoming inadequate and will be insufficient in a few years

**ISO Feedback:**

-   Suggested referencing a living document that gets timely updates rather than hard-coding values in the spec itself
-   FAPI already does this for algorithms but not for key lengths

**Current Recommendations (FIPS 186-5):**

-   RSA: 3072 bits (vs. FAPI 1's 2048)
-   Elliptic Curve: 256 bits (vs. FAPI 1's 160)

**Considerations:**

-   Changes would impact existing ecosystems using FAPI 1
-   Open Banking UK has indicated they will continue using FAPI 1 for 5–6 more years
-   Other ecosystems are planning to move to FAPI 2
-   BCP 195 is referenced for algorithms but doesn't provide key length guidance
-   FAPI 2 comments from ISO haven't come back yet
-   With FAPI 2 being submitted to ITU, key length requirements should be verified

**Action Items:**

-   Nat to proactively reach out to Open Banking UK for their input
-   Working group members to provide feedback on the issue
-   Verify FAPI 2 key length requirements before ITU submission

### Issue: Browser Swapping Attack

**Background:**

-   Discussed at the working group meeting on November 3rd/4th
-   Introduced as a novel attack, but was actually discussed 2–3 years ago
-   Dave has linked the full discussion thread in the issue

**Technical Details:**

-   Involves a scenario where the user agent is taken over by an attacker
-   Not much can be done in this attack scenario
-   During formal analysis, the attacker's capabilities were weakened slightly to prove security

**Resolution:**

-   May add to security considerations section
-   Issue to remain open until the OAuth thread discussion is complete

### Issue: Non-Standard TLS Port for Conformance Testing

**Background:**

-   Issue about whether conformance testing should allow non-standard TLS ports

**Discussion:**

-   Understandable that developers might use non-standard ports for development servers
-   For public-facing servers, using non-standard ports doesn't make sense
-   Since FAPI certification is about real deployment testing, standard port should be required

**Consensus Direction:**

-   Require port 443 for TLS for certification
-   Open question: Should this be mandated in the spec itself?

**Action:** Working group members to provide opinions on the issue; will revisit next week

### Issue: RFC 9207 – IdP Mix-Up Attack

**Background:**

-   Comment asking for use of RFC 9207 for IdP mix-up attack protection

**Technical Context:**

-   RFC 9207 defines AS (Authorization Server) identifier
-   The IDP mix-up attack primarily affects OAuth 2.0 servers that don't have issuer identifier
-   FAPI 1 uses OpenID Connect, which already has issuer identifier
-   OpenID Connect is not subject to this attack when using hybrid flow
-   The issuer identifier goes into the authorization server metadata

**Discussion:**

-   Could potentially add to security considerations
-   May be relevant to FAPI 2 if not already addressed
-   Formal analysis was done by the team that discovered the IdP mix-up attack, so should catch any issues

### 7. PR Discussion 

### PR #552 – ISO Editorial Comments
* THis PR has conflicts and recommendation is to create separate new PR for remaining minor fixes (hyphen leftovers, capitalization).

 
### 8. Any Other Business