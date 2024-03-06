============================================
FAPI WG Agenda & Meeting Notes (2024-03-06) 
============================================
* Date & Time: 2024-03-06 14:00 UTC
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
* Adopted as is. 


Events (Mike L.)
======================
* IETF 119 coming up on Mar 16 - 22. https://datatracker.ietf.org/meeting/119/agenda

OAuth Security Workshop
--------------------------
Rome April 10-12 – final call for speakers is open until March 10th. All details here: https://oauth.secworkshop.events/osw2024
 
OIDF Workshop at Google 
----------------------------
on Monday, April 15th in Sunnyvale – registration now open and required: https://openid.net/registration-oidf-workshop-monday-april-15-2024/

The OpenID Foundation DCP working group
---------------------------------------------
WG is hosting a hybrid meeting on Friday, April 19, 2024 after IIW Spring 2024. The meeting will allow for in-person and virtual participation and will be hosted at Google in Sunnyvale, CA (address and meeting room to be confirmed). Note that registration is only required if you are attending in-person: https://www.eventbrite.com/e/openid-foundation-dcp-working-group-hybrid-meeting-tickets-841453930357?aff=oddtdtcreator. Please register if you are planning to participate in-person so we can plan accordingly.



External Orgs & Liaisons (Mike L.)
======================================
* OFBR – continued high volume of FAPI re-certification requests to meet central bank mandates/milestones. Certification team is doing an excellent job in managing the increased volume.
* OPIN – starting to see next phase of FAPI re-certifications
* EAU - (United Emirates)


FAPI 2.0 PRs & Issues (Dave)
================================

PR 463 Fixes #653 - Update abbreviated terms
--------------------------------------------------------
* PR 463 https://bitbucket.org/openid/fapi/pull-requests/463
* To be merged

PR 475 First draft for MTLS ecosystems
--------------------------------------------------------------------------------------------
* https://bitbucket.org/openid/fapi/pull-requests/475
* First draft text was provided by Dima. 
* Feedback from Filip and Joseph. 
* There is also a comment from Tom on the issue #670. Dima will touch base with him. 
* Dima will amend the text. 

PR 476 add wording for state and nonce
--------------------------------------------------------------------------------------------
* https://bitbucket.org/openid/fapi/pull-requests/476
* Dima asked for min and max so that the boundary condition is clear. 
* Less than 512 chars for interop purpose & entropy for min? 
* George pointed out that state is opaque to the AS so not so supportive.  

Issues
========

#660 Define requirements for OpenAPI FAPI securityScheme type
----------------------------------------------------------------
* #660
* There is no sensible way to express a security scheme in OpenAPI right now. 
* This ticket is suggesting to create a document so that it can be proposed to them. 
* This does not impact the spec so the spec can proceed independently. 
* Peter Stanley supported it, mentioning that OpenID Connect is a scheme there. 

#651 Avoid "should be" and "shall be" where possible
-----------------------------------------------------------
* #651
* Make authorisation server and/or clients etc. as the subject of the sentence. 
* Dave is going to make a PR for the call next week. 

#642 Continuation of #619 -- Add some text to make the readers aware of the caveats.
--------------------------------------------------------------------------------------
* #642
* Issue linked to #638

(to be continued)

AOB (Nat)
=============================
n/a

The meeting adjourned at 15:04.