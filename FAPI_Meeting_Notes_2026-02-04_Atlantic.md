# FAPI WG Meeting Notes - Atlantic (2026-02-04)

## Date & Time
- **Date:** 2026-02-04
- **Time:** 14:00 UTC

## Attendees
- Nat Sakimura (Chair)
- Gail Hodges (OIDF)
- Joseph Heenan (OIDF & Authlete)
- Chris Robbertse (Open Banking Limited)
- Imran Ulghar (Open Banking Limited)
- Matthew Murphy (Mastercard)
- Robert Gallagher (Mastercard)
- George Fletcher (Practical Identity) 
- Filip Skokan (Okta) 
- Dima Postnikov
- Kosuke Koiwai (KDDI) 
- Luiky Vasconcelos (Individual)
- Brian Campbell (Ping) 

**Note:** Dave Tonge was unable to attend this meeting.

## Agenda
1.    Roll Call
2.    Adoption of Agenda
3.    Events
4.    External Orgs & Liaisons
5.    PRs
6.    Issues
7.    AOB

---

## 1. Roll Call & Adoption of Agenda

Roll call conducted via chat. Gail Hodges requested adding FAPI 1.0 and FAPI 2.0 errata progress as an agenda item to provide updates to ISO/IEC JTC 1.

---

## 2. Events

**No material updates.** The long list of events that Mike circulated in the previous week remains current.

---

## 3. External Organizations & Liaisons

### Peru Open Banking Initiative

**Gail Hodges provided an update on Peru:**

- Peru continues to welcome partnership with the OpenID Foundation as they kick off their Open Banking roadmap, expected this spring
- Peru sent questions on reference FAPI profiles for their internal review to help inform their vendor selection process
- Additional clarifying questions received on topics like directed funding coverage
- Peru has requested OIDF support for a workshop event
- Staff plan to fly in Domingos for boots-on-the-ground presence at the workshop
- Plan to invite other expert speakers to participate remotely
- Workshop expected in the coming months

**Action Item:** Gail to follow up on Peru workshop planning

### Colombia Open Banking Event

**Gail Hodges provided an update on Colombia:**

- Still seeking updates on the Q1 2026 Colombia event
- Resources available to support and fund the event
- Event setup depends on coordination between Authlete, Capgemini, and the Colombian government
- Joseph Heenan confirmed he has not heard any updates either
- Both Joseph and Gail will follow up with Ali and other contacts

**Action Items:**
- Gail to send latest email to Joseph with copy
- Nat to follow up with Ali on Friday about Colombia event status

### ISO SC27 Liaison

**Nat Sakimura provided an update:**

- ISO/IEC JTC 1/SC 27 meeting is coming up in 4 weeks
- Need to provide the liaison letter
- Category A liaison status application was sent in January and is expected to be taken up in the SC27 plenary
- Mark Hain has been named as one of the liaisons
- Anyone else interested in participating in SC27 liaison work should contact OIDF

**Action Item:** Anyone wanting to contribute to the SC27 liaison letter should contact Nat

---

## 4. Pull Requests

**Link:** https://bitbucket.org/openid/fapi/pull-requests/

### PR Discussion

Nat noted there are open pull requests that need review.

**Action Item:** All to provide evaluation on pending PR approvals

---

## 5. Issues

### Issue #850 - FAPI2 Attacker Model (ISO/IEC 26083-2)

**Link:** https://bitbucket.org/openid/fapi/issues/850/fapi2-attacker-model-iso-iec-26083-2

This issue relates to ISO submission requirements for the FAPI 2.0 Attacker Model specification.

**Status:** Under discussion. If no objections are raised by the Pacific call Friday, Mark V. will go ahead with the current proposal. 

### Issue #849 - FAPI2 Security Profile (ISO/IEC 26083-1)

**Link:** https://bitbucket.org/openid/fapi/issues/849/fapi2-security-profile-iso-iec-26083-1

This issue relates to ISO submission requirements for the FAPI 2.0 Security Profile specification.

**Status:** Under discussion. Same as #850. 

### Issue #852 - TLS 1.3 and Cipher Suite Requirements (Primary Discussion)

**Link:** https://bitbucket.org/openid/fapi/issues/852/upcoming-requirement-to-implement-tls-13

This was the main technical discussion of the meeting, focused on TLS cipher suite requirements and certification testing. The discussion was combined with Issue #847 - Network Layer Protections.

#### Background Context

The issue stems from questions about:

- What TLS cipher suites should be allowed in FAPI certification testing
- How to handle ChaCha20-Poly1305 cipher suite specifically
- How to align with BCP 195 (Best Current Practice for TLS)
- How to handle key length requirements 
- How to maintain backward compatibility with existing ecosystems

#### Key Technical Discussion Points

**On ChaCha20-Poly1305 Cipher Support:**

Robert Gallagher shared input from Rich Salz (relayed via chat):

- BCP 195 Section 4.3 points to RFC 8446 (TLS 1.3 specification)
- Any crypto algorithm specified in RFC 8446 is acceptable, including ChaCha20-Poly1305

NOTE: In RFC 8446, TLS_CHACHA20_POLY1305_SHA256 is mandatory to implement. 

- BCP 195 is getting a new RFC that will change requirements to "MUST TLS 1.3" and "MAY TLS 1.2"

**On ECDH Key Requirements:**

Nat Sakimura referenced existing specification text:

> "With regard to ECDH keys, implementers are referred to the IANA 'TLS Supported Groups' registry (formerly known as the 'EC Named Curve Registry') within the 'Transport Layer Security (TLS) Parameters' registry [IANA_TLS] and in particular to the 'recommended' groups. Curves of less than 224 bits MUST NOT be used. This recommendation is in line with the latest revision of [NIST.SP.800-56A]."

**Nat Sakimura also noted the IANA registry link:** https://www.iana.org/assignments/tls-parameters/tls-parameters.xhtml

#### Previous Meeting Resolution

**From the 2026-01-21 Atlantic meeting:**

The working group previously agreed to:
- Allow any cipher supported by Java Crypto Library that is not deprecated by IANA Registry

The certification team lead asked for the guidance to be in FAPI 2.0 errata. 

The WG agreed to include it in FAPI 2.0 errata, and FAPI 1.0 errata as well. 

**Action Items:**

1. **Robert:** Create a PR for the cipher suite changes with the assistance of Nat
2. Leverage existing issue #852 for tracking this work


---

## 6. Any Other Business

### OpenAPI Integration Initiative

**Chris Robbertse provided an update:**

- Reached out to a member of the OpenAPI community on an individual basis (with Pete)
- OpenAPI community is very keen to collaborate
- They want to bring people from their working groups into a FAPI call to discuss integration from their perspective
- There was a conversation on Monday that Gail participated in with Mark Hain from the open banking community
- Mark discussed the use of FAPI and OpenAPI, mentioning that the Arazzo spec was intended as a use case for solving integration problems
- Conversations are flowing with lots of interest from the OpenAPI side to make progress
- Chris attached an OpenAPI example using Arazzo to the relevant GitHub issue

**Challenges:**

- Time zone coordination - many OpenAPI participants are in America, making attendance at this call difficult
- May need to set up a dedicated meeting for this topic

**Nat replied:**

- Planning to discuss OpenAPI integration next week as well
- Also planning to discuss OSCAL (Open Security Controls Assessment Language) profile next week
- If there's enough interest, could start another call dedicated to the OpenAPI integration topic
- Nat may not be able to attend US-friendly time zone meetings due to time zone conflicts (would fall in middle of his night) but will ask Anoop and Dave if they can host the meeting

**Chris Robbertse follow-up:**

- Will give it another week and see where progress is
- Will update the group next week
- Keeping the dedicated meeting option in mind

**Action Items:**

1. **Chris Robbertse:** Update next week on OpenAPI community attendance plans
2. **Nat Sakimura:** Check with Anoop and Dave about participating in potential US time zone meetings

---

## Summary of Key Decisions

1. **Cipher Suite Approach:** Adopted a phased approach for cipher suite deprecation with warnings, transition timelines

2. **Certification Testing:** Allow any cipher supported by Java Crypto Library that is not deprecated by IANA Cipher Suite Registry

3. **Errata Updates:** Both FAPI 1.0 and FAPI 2.0 errata will be updated to reflect the cipher suite approach

4. **OpenAPI Integration:** Continue coordination with OpenAPI community, potentially establishing a dedicated meeting if needed

---

## Links Referenced

- Pull Requests: https://bitbucket.org/openid/fapi/pull-requests/
- Issue #850: https://bitbucket.org/openid/fapi/issues/850/fapi2-attacker-model-iso-iec-26083-2
- Issue #849: https://bitbucket.org/openid/fapi/issues/849/fapi2-security-profile-iso-iec-26083-1
- Issue #852: https://bitbucket.org/openid/fapi/issues/852/upcoming-requirement-to-implement-tls-13
- Issue #847: https://bitbucket.org/openid/fapi/issues/847/52-network-layer-protections-are
- IANA TLS Parameters Registry: https://www.iana.org/assignments/tls-parameters/tls-parameters.xhtml
- Previous meeting notes: https://bitbucket.org/openid/fapi/wiki/FAPI_Meeting_Notes_2026-01-21_Atlantic

---

## Next Meeting

- Atlantic call will continue next week at the regular time
- Topics will include:
    - OpenAPI integration update from Chris
    - OpenAPI and OSCAL profile discussions
    - Continued progress on errata work
    - Follow-up on Peru and Colombia initiatives

---

**Meeting adjourned at the top of the hour.**