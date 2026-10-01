# FAPI Working Group — Pacific Call

**Date:** 2026-09-17

**Time:** 17:00 PST

**Location:** Zoom

---

## 1. Roll Call

Please review the OIDF All referenced policies are published at `https://openid.net/policies`.

### Attendees

| Name | Affiliation |
| --- | --- |
| Nat Sakimura (Chair) | NAT.Consulting |
| Dima Postnikov (Co-Chair) | Individual |
| Anoop Saxena (Co-Chair) | Individual |
| Phillip Koumides | Australian Treasury (Data Standards Body, CDR) |
| Alfred Ho | Australian Treasury (Data Standards Body, CDR) |

### Introductions
 

---

## 2. Adoption of Agenda

The default agenda was adopted:

1. Roll Call  
2. Adoption of Agenda  
3. Events  
4. External Orgs & Liaisons  
5. PRs  
6. Issues  
7. AOB 


---

## 3. Events


### Event calendar as posted


| Date | Event | Location |
| --- | --- | --- |
| 2026-09-14 – 2026-09-17 | ISO/IEC JTC 1/SC 17 Plenary | Chengdu, China |
| 2026-10-19 – 2026-10-21 | FIDO Authenticate 2026 | Carlsbad, CA |
| 2026-11-02 | OIDF Workshop prior to IIW Fall 2026 (hosted by CrowdStrike) | Sunnyvale, CA |
| 2026-11-03 – 2026-11-05 | IIW Fall 2026 | Mountain View, CA |
| 2026-11-14 – 2026-11-20 | IETF 127 | San Francisco, CA |
| 2026-11-17 – 2026-11-18 | Finance of Tomorrow | Rio de Janeiro, Brazil |
| 2026-12-07 – 2026-12-09 | Gartner IAM US | Las Vegas, NV |
| 2027-02-02 – 2027-02-04 | OIDF Global Conference (save the dates) | London, UK |

2027 events for inclusion on the calendar should be sent to `mike.leszcz@oidf.org`.


---

## 4. External Orgs & Liaisons

### Ecosystem engagement —  

### Member reminders — open spec votes

### Member reminder — Ephemeral Subject Identifier vote

The vote to approve the proposed **OpenID Connect Ephemeral Subject Identifier 1.0** Final Specification opened on the day of the call and runs through **Wednesday 2026-09-30**.

- Poll: <https://openid.net/foundation/members/polls/424>



---

## 5. Pull Requests

###  PR #865 — Signed and unsigned authentication requests in FAPI-CIBA

<https://github.com/openid/fapi/pull/865/changes>

FAPI-CIBA needs to support both FAPI 1 and FAPI 2. The pull request makes explicit that, for FAPI 2, authentication requests are unsigned.

- The requirement that the authorization server support both signed and unsigned requests previously sat in the FAPI 1 part. The change moves a requirement into the main body that the authorization server **shall** support unsigned requests, with FAPI 1 additionally permitting signed requests. Dave expected this part to be uncontroversial.
- The client-side text currently says the client shall send unsigned authentication requests. Dave questioned whether a client is non-conformant if it sends signed requests where FAPI 2 message signing is in use, and suggested the client-side sentence could be dropped, since the essential point is that authorization servers accept unsigned requests.
---
###  PR #866 — Binding messages and attacker-controlled consumption devices

<https://github.com/openid/fapi/pull/866>

The existing security considerations text described binding messages as useful. Drawing on recent security analysis and the OAuth Working Group cross-device BCP, the pull request adds that binding messages still do not protect against an attacker-controlled consumption device, and reuses the existing reference to the cross-device BCP. Dave characterised the change as editorial, intended to draw out that a binding message alone is not complete protection.

### 5.3 PR #867 — Consolidating TLS and cryptographic algorithm requirements

<https://github.com/openid/fapi/pull/867>

The pull request removes the repeated TLS considerations, algorithm considerations and encryption algorithm considerations from the security considerations section, replacing them with a requirement to follow the TLS and algorithm requirements of FAPI 1 when used with FAPI 1, and of FAPI 2 when used with FAPI 2.  

## 6. Issues

### 6.1 Issue #864 — OWASP ASVS 5.0 §10.4.8 versus FAPI 2.0 Security Profile §5.3.2.1-9

<https://github.com/openid/fapi/issues/864>

- **ASVS 5.0, V10.4 (OAuth Authorization Server), requirement 10.4.8:** verify that refresh tokens have an absolute expiration, including where sliding refresh token expiration is applied. The Chair read this as requiring an expiry to be set and refresh tokens to be rotated — in effect, that refresh tokens must expire.
- **FAPI 2.0 Security Profile §5.3.2.1-9:** refresh token rotation shall not be used except in extraordinary circumstances.

### 6.2 Issue #848 — Handling of `aud` values and the conformance suite

<https://github.com/openid/fapi/issues/848>

Continuation of the previous week's discussion. Reference: [FAPI meeting notes 2026-09-09, section 5.1](https://github.com/openid/fapi/wiki/FAPI_Meeting_Notes_2026%E2%80%9009%E2%80%9009_Atlantic#51-issue-848--handling-of-fapi1-private_key_jwt-aud-changes-in-certification-tools).

---

## 7. AOB

### 7.1 OpenAPI
* Anoop needs the meeting or Chris contact.
  
---

## Action Items
 

## References

| Item | Link |
| --- | --- |
| Notice of vote — two OpenID Federation extensions | https://openid.net/notice-of-vote-to-approve-proposed-implementers-drafts-of-two-openid-federation-extensions/ |
| Notice of vote — OpenID Connect Key Binding | https://openid.net/notice-of-vote-for-proposed-implementers-draft-of-openid-connect-key-binding/ |
| OIDF seeks Technical Director | https://openid.net/openid-foundation-seeks-technical-director/ |
| 2027 OIDF Global Conference | https://openid.net/conference/ |
| DSB expression of interest | contact@dsb.gov.au |

---
