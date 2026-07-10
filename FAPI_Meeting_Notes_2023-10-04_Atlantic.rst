============================================
FAPI WG Agenda & Meeting Notes (2023-10-04) 
============================================
* Date & Time: 2023-10-04 14:00 UTC
* Location: https://zoom.us/j/97456084642?pwd=bTRFVzk4ZmlRK1M3bEprRlN5c3JFZz09 


.. sectnum:: 
   :suffix: .

.. contents:: Agenda

The meeting was called to order at 14:03 UTC. 

Roll Call (Nat)
=====================
* Attendees: Brian, Nat, Daniel, Takahiko, Peter, Kosuke, Bjorn, Dave, Domingos
* Regrets:

Adoption of agenda (Nat)
========================
* Adopted as is. 

Events (Mike L.)
=====================
IIW Workshop 
-----------------------------
OIDF planning workshop prior to IIW on Oct 9 at Cisco in Mountain View, California. 

Need to register by Oct 2 Noon PST.  

Link: https://openid.net/registration-workshop-october-9-2023/

FDX Summit
-------------
4-6 Oct. 

Joseph and Mike will be presenting FAPI certification. 

Lukasz will also be presenting FAPI ecosystem and profiling. 

IIW 
------------
Joseph, Justin, Nat, Bjorn will be there. 

ISO SC27 WG5
------------
Need to send out the liaison statement. 

Contact Nat if there is anything the WG should be making note of. 

Otherwise, the stock template will be sent.


Liaison/Ext Org (Mike/Chris)
================================
n/a

PRs (Dave)
=================

* PR #434 - Update DPoP references in FAPI 2 SP

  * Update to references to final spec
  * Need update to correct title

* PR #417 - ciba refactor to support FAPI2

  * Need to address comments in security analysis

* PR #435 - Add note on identity and session management

  * Fix for `#607 <https://github.com/openid/fapi/issues/607>`__ - Authentication property of FAPI 2.0
  * The 2 attacks are out of scope for FAPI 2.0
  * PR points out the limits of the attacker model, no session management and authentication
  * FAPI 2.0 does not deal with identity problems
  * Brian pointed out that there are no Relying Parties in FAPI2. Daniel is going to fix the text.
  * Will need to add the text to the security profile also



Issues (Dave)
==============================

* `#611 <https://github.com/openid/fapi/issues/611>`__: Replace reference to obsolete RFC7525 with BCP195

  * Difficult to link to BCP due to lack of title, authors, publication date
  * People commonly link to the latest document in the BCP series
  * Some don’t mention relevant topics (ciphersuites) needed by FAPI
  * Need wording requiring the use of the latest BCP that updates the list of allowed/disallowed ciphers. Use the latest advice regarding ciphers in the BCP series.
  * Using the latest document is not favored
  * Daniel will create PR

* `#600 <https://github.com/openid/fapi/issues/600>`__ - Is there any test items in 5.1 of FAPI 1 Advanced? (Hanging paragraph in 5.1)

  * Assigned to Edmund

* `#599 <https://github.com/openid/fapi/issues/599>`__ - Can 8.3.5 of FAPI 1 Advanced moved to 8.3.4?

  * Assigned to Edmund

* `#604 <https://github.com/openid/fapi/issues/604>`__ - Add section about errata changes

  * Assigned to Edmund

* `#612 <https://github.com/openid/fapi/issues/612>`__ - " client's misconfigured token endpoint" is confusing

  * Assigned to Edmund

* `#395 <https://github.com/openid/fapi/issues/395>`__: Unclear formatting in FAPI1-Baseline final client section

  * Assigned to Edmund

* `#451 <https://github.com/openid/fapi/issues/451>`__ - FAPI 1 - Authors' Addresses: Edmund's name is missing

  * Assigned to Edmund

* `#610 <https://github.com/openid/fapi/issues/610>`__ - Review FAPI1 security considerations for clarity

  * Dave will create PR
  * Tom has concerns with some wording

* `#591 <https://github.com/openid/fapi/issues/591>`__ - Require servers to allow for clock skew

  * Discussed last week 

    * shall for 10 seconds
    * should for 60 seconds (with note that ecosystems may want to adjust)

* `#609 <https://github.com/openid/fapi/issues/609>`__ - FAPI CIBA

  * Needs update

* `#596 <https://github.com/openid/fapi/issues/596>`__ - Make clear that requests and responses to resource servers don't have to be bound

  * Need to be resolved

* `#613 <https://github.com/openid/fapi/issues/613>`__ - Changes to introduction of http signing section

  * Need to be resolved

* `#592 <https://github.com/openid/fapi/issues/592>`__ - Please put "Draft" in the title of drafts

  * Assigned to Edmund

* `#579 <https://github.com/openid/fapi/issues/579>`__- FAPI2SP: Note about client assertion audience looks misleading

  * Wording has already been discussed

* `#577 <https://github.com/openid/fapi/issues/577>`__ - FAPI2SP appears to permit response_types "id_token", "id_token token" and "none"

  * require response_type=code
  * Dave will create PR

* `#570 <https://github.com/openid/fapi/issues/570>`__ -  Deprecation & removal of FAPI 1 Implementer's Draft conformance certification tests/programme

  * Leave open 

* `#585 <https://github.com/openid/fapi/issues/585>`__ - Add text about conformance testing to FAPI2

  * Add similar text from FAPI 1
  * Daniel will create PR

* `#584 <https://github.com/openid/fapi/issues/584>`__ - Non Repudiation

  * Dave will create PR 

* `#582 <https://github.com/openid/fapi/issues/582>`__ - Value of JARM for non-repudiation

  * Waiting for PR

* `#575 <https://github.com/openid/fapi/issues/575>`__ - Issue with http sig request/response binding

  * Already dealt with

* `#565 <https://github.com/openid/fapi/issues/565>`__ - Add privacy consideration

  * Nat to provide PR

* `#557 <https://github.com/openid/fapi/issues/557>`__ -  [FAPI 2.0] Move "MTLS Protection of all endpoints" from [Message Signing] to [Security Profile]

  * SP does not require MTLS
  * When using TLS as a transport, AS should expect clients to call endpoints in the root of the server metadata and not those found in MTLS endpoint aliases
  * Some ecosystems use MTLS even when using private key JWT
  * Need update from Filip and Joseph

* `#562 <https://github.com/openid/fapi/issues/562>`__ - Scope needs clarification

  * Current text seems to be for clients
  * Turn current text into bullet points
  * Add points for AS, RS, and attacker model




AOB (Nat)
==============================
* n/a 

The meeting adjourned at 15:00.