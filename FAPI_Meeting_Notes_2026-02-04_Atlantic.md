# (Still Editing)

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

**Gail Hodges noted:** Hoping the Category A status progresses well.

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

This was the main technical discussion of the meeting, focused on TLS cipher suite requirements and certification testing.

#### Background Context

The issue stems from questions about:

- What TLS cipher suites should be allowed in FAPI certification testing
- How to handle ChaCha20-Poly1305 cipher suite specifically
- How to align with BCP 195 (Best Current Practice for TLS)
- How to handle RSA key length requirements (2048-bit vs 3072-bit)
- How to maintain backward compatibility with existing ecosystems

#### Key Technical Discussion Points

**On ChaCha20-Poly1305 Cipher Support:**

Robert Gallagher shared input from Rich Salz (relayed via chat):

- BCP 195 Section 4.3 points to RFC 8446 (TLS 1.3 specification)
- Any crypto algorithm specified in RFC 8446 is acceptable, including ChaCha20-Poly1305
- BCP 195 is getting a new RFC that will change requirements to "MUST TLS 1.3" and "MAY TLS 1.2"

**On ECDH Key Requirements:**

Nat Sakimura referenced existing specification text:

> "With regard to ECDH keys, implementers are referred to the IANA 'TLS Supported Groups' registry (formerly known as the 'EC Named Curve Registry') within the 'Transport Layer Security (TLS) Parameters' registry [IANA_TLS] and in particular to the 'recommended' groups. Curves of less than 224 bits MUST NOT be used. This recommendation is in line with the latest revision of [NIST.SP.800-56A]."

**Nat Sakimura also noted the IANA registry link:** https://www.iana.org/assignments/tls-parameters/tls-parameters.xhtml

#### Previous Meeting Resolution

**From the 2026-01-21 Atlantic meeting:**

The working group previously agreed to:
- Allow any cipher supported by Java Crypto Library that is not deprecated by IANA Registry

#### Current Meeting Discussion

**Approach to Deprecated Ciphers:**

1. When specific ciphers are deprecated, the certification team should issue warnings on those ciphers
2. When TLS 1.2 is deprecated in its entirety, a 12-month timeline starts for transition to TLS 1.3 per 5.2.3 of FAPI 2.0 Security Profile. 
3. During the interim period, warnings continue to be issued
4. A blog post should be published giving OIDF notice to the community of this approach so ecosystem partners can be informed of roadmap implications
5. The certification team should utilize the Allow list for new ciphers to ensure new allowed ciphers are not rejected

**Working Group Guidance vs Certification Approach:**

- Working Group guidance: MUST follow BCP 195
- From a certification point of view: "Allow any cipher supported by Java Crypto Library that is not deprecated by IANA Registry"
- This guidance should be added to both FAPI 1.0 Errata and FAPI 2.0 Errata now underway

#### Ecosystem Considerations

**Discussion about Open Banking UK compatibility:**

The group discussed the need to maintain backward compatibility with existing ecosystems, particularly Open Banking UK, which has specific cipher suite requirements. The approach allows for ecosystem-specific test profiles while maintaining core specification integrity.

**Filip Skokan** and others participated in the technical discussion about implementation implications.

#### Resolutions & Action Items

**Consensus reached:**

The working group agreed to the cipher suite approach as outlined by Gail Hodges, which balances:
- Following BCP 195 as normative guidance
- Allowing certification flexibility for cipher suites supported by Java Crypto Library and not deprecated by IANA
- Providing transition timelines when deprecations occur
- Communicating clearly to ecosystems about the roadmap

**Action Items:**

1. **Gail Hodges:** Identify or create issue/PR numbers for FAPI 2.0 Errata and FAPI 1.0 Errata to document this cipher suite approach
2. **Volunteer needed:** Blog post copy to inform ecosystems proactively about this change for FAPI 1.0 and FAPI 2.0 to support their roadmaps
3. **Robert Gallagher:** Create a PR for the cipher suite changes (Nat will assist if needed, as Robert hasn't created a PR before)
4. **Leverage existing issue #852** for tracking this work

**Voting:**
- No opposition was raised to the proposed approach
- Resolution adopted by consensus

### Issue #847 - Network Layer Protections

**Link:** https://bitbucket.org/openid/fapi/issues/847/52-network-layer-protections-are

Brief mention during the meeting but not discussed in detail.

**Status:** Remains open for future discussion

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

**Historical Context:**

**Gail Hodges added in chat:**
> "Mark developed some of the original copy for OpenAPI using ARAZZO (sp?), several years ago. Mark is interested in the direction of that work since he contributed to it. Mark H saw the value for progressing this topic, supporting how English language specs like FAPI might be represented in a way that is more deterministic by non-English speakers...and maybe also machines (e.g. AI?)"

**Chris Robbertse reaction:** ❤️ to this comment

**Nat Sakimura responded:**

- Planning to discuss OpenAPI integration next week as well
- Also planning to discuss OSCAL (Open Security Controls Assessment Language) profile next week
- If there's enough interest, could start another call dedicated to the OpenAPI integration topic
- Nat may not be able to attend US-friendly time zone meetings due to time zone conflicts (would fall in middle of his night)
- Will ask Anoop and Dave if they can host the meeting

**Chris Robbertse follow-up:**

- Will give it another week and see where progress is
- Will update the group next week
- Keeping the dedicated meeting option in mind

**Action Items:**

1. **Chris Robbertse:** Update next week on OpenAPI community attendance plans
2. **Nat Sakimura:** Discuss OpenAPI and OSCAL topics next week
3. **Nat Sakimura:** Check with Anup and Dave about participating in potential US time zone meetings
4. **All:** Review the Arazzo example Chris attached to the GitHub issue

### PR Creation for BCP-195/IANA Issue

**Robert Gallagher asked:** What needs to happen next on the BCP-195 and IANA issue, since he worked on the prior issue? Does he need to do anything?

**Nat Sakimura responded:**
- If Robert can create a PR, that would be much appreciated
- If Robert is unable to create the PR, Nat will create it
- Robert indicated he hasn't created a PR before but will try to make it a learning experience
- Nat confirmed he will create the PR since Robert hasn't done it before

**Action Item:** Nat Sakimura to create PR for BCP-195/IANA cipher suite changes

---

## Summary of Key Decisions

1. **Cipher Suite Approach:** Adopted a phased approach for cipher suite deprecation with warnings, transition timelines, and community communication via blog post

2. **Certification Testing:** Allow any cipher supported by Java Crypto Library that is not deprecated by IANA Registry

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

## Action Items Summary

| **Action** | **Owner** | **Due** |
|------------|-----------|---------|
| Follow up on Peru workshop planning | Gail Hodges | Ongoing |
| Send latest Colombia email to Joseph | Gail Hodges | Next week |
| Follow up with Ali on Colombia event | Nat Sakimura | Friday |
| Anyone wanting to contribute to SC27 liaison letter should contact Nat | All interested | Before SC27 meeting (4 weeks) |
| Continue coordination with Tony Nadalin on pending PR approvals | Nat Sakimura | Ongoing |
| Identify/create issue/PR numbers for FAPI 1.0 and FAPI 2.0 Errata (cipher suite changes) | Gail Hodges | Next week |
| Volunteer for blog post copy about cipher suite changes | **VOLUNTEER NEEDED** | TBD |
| Create PR for BCP-195/IANA cipher suite changes | Nat Sakimura | Next week |
| Update on OpenAPI community attendance plans | Chris Robbertse | Next week |
| Discuss OpenAPI and OSCAL topics | Nat Sakimura | Next meeting |
| Check with Anup and Dave about US time zone meeting participation | Nat Sakimura | Next week |
| Review Arazzo example on GitHub | All | Next meeting |

---

**Meeting adjourned at the top of the hour.**