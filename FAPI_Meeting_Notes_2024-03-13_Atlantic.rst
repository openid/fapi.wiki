============================================
FAPI WG Agenda & Meeting Notes (2024-03-13) 
============================================
* Date & Time: 2024-03-13 14:00 UTC
* Location: https://zoom.us/j/97456084642?pwd=bTRFVzk4ZmlRK1M3bEprRlN5c3JFZz09 


.. sectnum:: 
   :suffix: .

.. contents:: Agenda

The meeting was called to order at 14:05 UTC. 

Roll Call (Dave)
=====================
* Attendees: 
* Regrets: 

Adoption of agenda (Dave)
=========================
* Added issue #682. 


Events (Mike L.)
======================
* IETF 119 Brisbane March 16-22: https://datatracker.ietf.org/meeting/119/agenda
* OSW in Rome April 10-12 – registration is open: https://oauth.secworkshop.events/osw2024
* OIDF Workshop at Google on Monday, April 15th in Sunnyvale – registration now open and required: https://openid.net/registration-oidf-workshop-monday-april-15-2024/
* The OpenID Foundation DCP working group is hosting a hybrid meeting on Friday, April 19, 2024 after IIW Spring 2024. The meeting will allow for in-person and virtual participation and will be hosted at Google in Sunnyvale, CA (address and meeting room to be confirmed). Note that registration is only required if you are attending in-person: https://www.eventbrite.com/e/openid-foundation-dcp-working-group-hybrid-meeting-tickets-841453930357?aff=oddtdtcreator.  Please register if you are planning to participate in-person so we can plan accordingly.
* Identiverse May 28-31 in Vegas – OIDF is planning to have breakout room if the WG is interested in meeting
* OIDF calendar on website is current: https://openid.net/calendar/


External Orgs & Liaisons (Mike L.)
======================================

Brazil
---------------------------------------------
OFBR + OPIN – continue to process FAPI re-certification requests. Certification

UAE - (United Emirates)
---------------------------------------------
* On target to launch later this year.
* Timeline is still for this calendar year. 
* Open Banking with 8 banks with 80% market share, and 2-3 insurers with car insurance only
* Later  8 products targeted, second tier of banks and insurance 

ISO/IEC JTC 1/SC 27/WG 5
---------------------------------------------
* Liaison statement is to be sent. 
* Info about FAPI 2 that it is close to final. Send the drafts. Also mentioned that it is getting adopted. 

Issue #682 Clarify allowed use of `state` and required CSRF protection in FAPI 2.0 SP (Daniel)
===============================================================================================
* A very creative way of shooting ones foot was found: using `state` to carry the PKCE info instead of cookie. 
* Security BCP prohibits it. FAPI 2 should do so as well. 
* Text is to be created. 
* How would it be tested? 
    * A basic test to catch it can be built by sending different state from the AS. 

PRs & Issues (Dave)
================================

PR 474 - Fixing #638 - Add some more text to Introduction
--------------------------------------------------------
* PR #474, #638
* Add information regarding FAPI2 specifications in the series and mentions Attacker Model for reference
* There are 2 introduction clauses in the document due to ISO document requirements
* Need to make them more consistent
* Nat will update


PR 463 Fixes #653 - Update abbreviated terms
--------------------------------------------------------
* PR #463 - https://bitbucket.org/openid/fapi/pull-requests/463
* To be merged

PR 475 First draft for MTLS ecosystems
--------------------------------------------------------------------------------------------
* PR #475 - https://bitbucket.org/openid/fapi/pull-requests/475
* First draft text was provided by Dima. 

  * Objectives
  
    * Note on how current ecosystems use MTLS differently
    * Discovery of endpoints and aliases that may have MTLS and non-MTLS endpoints

* Feedback from Filip and Joseph. 

  * Require client metadata registration in IANA section to be configured to look for MTLS aliases
  * Update sections regarding MTLS for clients referencing the new metadata information
  * Conference suite does not use DCR so may need to add a configuration option
  * May have to add a conformance profile with MTLS protections that can be applied to multiple ecosystem profiles to simplify conformance testing/configuration
  * Server metadata for ecosystems that require MTLS doesn’t make sense. Such ecosystems should use root endpoint metadata

* There is also a comment from Tom on the issue #670. Dima will touch base with him. 
* Dima will amend the text. 

PR 476 -  add wording for state and nonce
--------------------------------------------------------------------------------------------
* PR #476 - https://bitbucket.org/openid/fapi/pull-requests/476
* Support min of 512 for state
* Support min of 64 for nonce if using OIDC
* State is opaque to the AS  but only allows printable ASCII in RFC6749
* Conformance tests do not test for non-ASIII characters due to various issues requiring diagnosing
* Add “For interoperability” and “up to XXX length” 
* Conformance test will change to test acceptance of 512 characters for state and 64 for nonce
* Add wording for clients “states less than 512”
* Dave will update
 

Issues
========

#660 Define requirements for OpenAPI FAPI securityScheme type
----------------------------------------------------------------
* #660
* There is no sensible way to express a security scheme in OpenAPI right now. 
* This ticket is suggesting to create a document so that it can be proposed to them. 
* This does not impact the spec so the spec can proceed independently. 
* Peter Stanley supported it, mentioning that OpenID Connect is a scheme there. 
* Assigned to “Others” component

#651 Avoid "should be" and "shall be" where possible
-----------------------------------------------------------
* #651
* Make authorisation server and/or clients etc. as the subject of the sentence. 
* Dave is going to make a PR for the call next week. 

#642 Continuation of #619 -- Add some text to make the readers aware of the caveats.
--------------------------------------------------------------------------------------
* #642
* Issue linked to #638

#656 - Create terms and definition as well as the abbreviations for the attacker model document
-----------------------------------------------------------
* #656
* Nat will respond to Daniel’s proposal in comment
* Attacker Model has clause titles with General (Review title) needs review/updating
* Nat will create a new issue to address clause titles


(to be continued)

AOB (Nat)
=============================
n/a

The meeting adjourned at 15:04.