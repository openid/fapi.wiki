============================================
FAPI WG Agenda & Meeting Notes (2024-03-20) 
============================================
* Date & Time: 2024-03-20 14:00 UTC
* Location: https://zoom.us/j/97456084642?pwd=bTRFVzk4ZmlRK1M3bEprRlN5c3JFZz09 


.. sectnum:: 
   :suffix: .

.. contents:: Agenda

The meeting was called to order at 14:05 UTC. 

Roll Call (Dave)
=====================
* Attendees: Joseph Heenan, Nat Sakimura, Daniel Fett, Dima Postnikov, Kosuke Koiwai, Dave Tonge, Bjorn Hjelm
* Regrets: 

Adoption of agenda (Dave)
=========================
* 


Events (Mike L.)
======================

IETF 119
----------------------------
Coming up on Mar 16 - 22. Brisbane

https://datatracker.ietf.org/meeting/119/agenda

OAuth Security Workshop
--------------------------
Rome April 10-12 – final call for speakers is open until March 10th. 

All details here: https://oauth.secworkshop.events/osw2024
 
OIDF Workshop at Google 
----------------------------
on Monday, April 15th in Sunnyvale – registration now open and required: https://openid.net/registration-oidf-workshop-monday-april-15-2024/

The OpenID Foundation DCP working group
---------------------------------------------
WG is hosting a hybrid meeting on Friday, April 19, 2024 after IIW Spring 2024. The meeting will allow for in-person and virtual participation and will be hosted at Google in Sunnyvale, CA (address and meeting room to be confirmed). 

Note that registration is only required if you are attending in-person: 

https://www.eventbrite.com/e/openid-foundation-dcp-working-group-hybrid-meeting-tickets-841453930357?aff=oddtdtcreator. 

Please register if you are planning to participate in-person so we can plan accordingly.


Identiverse
---------------------------------------------
May 28-31, Las Vegas

OIDF has a meeting room available for use for the duration of the event

Any working groups wanting to hold a F2F meeting should contact Mike Lescz to coordinate.

FAPI WG will hold F2F

Identiverse agenda has been announced on website


OIDC Calendar
---------------------------------------------
OIDF calendar on website is current: https://openid.net/calendar/




External Orgs & Liaisons (Mike L.)
======================================

Chile
--------------
* Coordinating the call with regulators
* Had a call with a bank with Mark Haine. They are still wondering whether to go to 2.0. 
* May go live in 2025

DCP WG
----------
* VC issuance vote going on. 
* https://openid.net/foundation/members/polls/328

Brazil
---------------------------------------------
OFBR + OPIN – continue to process FAPI re-certification requests. 

Certification Team
---------------------------------------------
The certification team has posted a Java developer opportunity and is actively recruiting: 

https://openid.net/certification-program-recruiting-java-developer/

UAE - (United Emirates)
---------------------------------------------
* The first draft should come out tomorrow. FAPI2 w/private key JWT client authentication, MTLS sender constrained access tokens, RAR, signed request objects 

ISO/IEC JTC 1/SC 27/WG 5
---------------------------------------------
* Liaison statement is to be sent. 
* Info about FAPI 2 that it is close to final. Send the drafts. 
* Also mentioned that it is getting adopted in some jurisdictions and growing number of implementations and certifications 


PRs (Dave)
================================

475 - First draft for MTLS ecosystems
---------------------------------------------
PR #475 

Dima updated but Ralph request other updates

Will coordinate meeting with Ralph, Brian, Mark from DSP in Brisbane


480 - fapi-2_0-security-profile.md edited online with Bitbucket
-----------------------------------------------------------------
PR #480

editorial edits 

Will merge


474 - Fixing `#626 <https://github.com/openid/fapi/issues/626>`__ - Add some more text to Introduction
---------------------------------------------------------
PR #474

Awaiting PR

479 - change this specification to this document - for ISO
-----------------------------------------------------------
PR #479

Editorial text change from “specification” to “document”

May conflict with OIDF IPR notice text

IPR text to remain unchanged

478 - make security considerations top level
---------------------------------------------
PR #478

Changes will affect clause numbering

Note regarding refresh token rotation refers to clause 10, should be 5.3.2.1-10


476 - add wording for state and nonce
---------------------------------------------
PR #476

Explicit support for state values up to 512 and nonce values up to 64

Will merge

477 - improve wording to remove shall be
---------------------------------------------
PR #477

Looks fine

Need to fix typo

Joseph questioned whether we need “shall only” for serving JWK since supporting both HTTP and HTTPS is still compliant

Change to “shall only serve the jwks_uri over TLS”


Issues (Dave)
================================

684 - typ in request objects
---------------------------------------------
`#672 <https://github.com/openid/fapi/issues/672>`__ 

Conformance suite does not validate typ values

Some Brazil banks rejected objects with typ values

Specs are not clear, only JAR mentions it but there is no normative text

Proposed putting some validation for typ values in OP and RP tests

Proposes testing for JWT, oauth-authz-req+jwt, and absent value

Brian suggested to drop JWT value since it’s meaningless. Should not disallow it but also not encourage its usage.

There are various uses for JWTS but typ value may help mitigate type confusion according to BCP

Makes sense to be as strict as possible

JAR recommends requiring explicit typ values for new OAuth deployment profiles where compatibility is not a consideration

Will affect Message Signing, PAR with JAR

WG agrees to make requirement for clients to use  “oauth-authz-req+jwt” and AS to reject if not present


Need resolution for FAPI1 conformance tests

=> Check OP accepts recommended value and RP not sending unacceptable values
for interoperability, AS should also accept “JWT”

Will discuss further 


683 - minimum length for EC keys?
---------------------------------------------
`#671 <https://github.com/openid/fapi/issues/671>`__

FAPI2 SP requires 160 minimum bits but ES256 and EdDSA (Ed25519) uses 256

FAPI1 requires 160 minimum

Text seems to be about key length for JWTS instead of TLS

TLS BCP requires 224

Suggested requiring 3072 for RSA and 256 for EC

Conformance suite does not test TLS keys size 

Agree to require 224 for EC 

Need more input regarding move to 3072/256


642 - Continuation of `#607 <https://github.com/openid/fapi/issues/607>`__ -- Add some text to make the readers aware of the caveats.
---------------------------------------------
`#630 <https://github.com/openid/fapi/issues/630>`__ 

Addressed in Attacker Model

Nat will confirm


AOB (Nat)
=============================
n/a

The meeting adjourned at 15:04.