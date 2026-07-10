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
* Attendees: Daniel Fett, Nat Sakimura, Peter Wallach, Filip Skokan, Robert Gallagher, Brian Campbell, Dima Posnikov, Dave Tonge, Jacob Ideskog, Kosuke Koiwai, Bjorn Hjelm
* Regrets: 

Adoption of agenda (Dave)
=========================
* Added issue `#670 <https://github.com/openid/fapi/issues/670>`__. 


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



OIDC Calendar
---------------------------------------------
OIDF calendar on website is current: https://openid.net/calendar/




External Orgs & Liaisons (Mike L.)
======================================

Brazil
---------------------------------------------
OFBR + OPIN – continue to process FAPI re-certification requests. 

Certification Team
---------------------------------------------
Certification team has posted a Java developer opportunity and is actively recruiting: 

https://openid.net/certification-program-recruiting-java-developer/

UAE - (United Emirates)
---------------------------------------------
* On target to launch later this year.
* Timeline is still for this calendar year. 
* Open Banking with 8 banks with 80% market share, and 2-3 insurers with car insurance only
* Later  8 products targeted, second tier of banks and insurance 

ISO/IEC JTC 1/SC 27/WG 5
---------------------------------------------
* Liaison statement is to be sent. 
* Info about FAPI 2 that it is close to final. Send the drafts. 
* Also mentioned that it is getting adopted in some jurisdictions and growing number of implementations and certifications 

Issue `#670 <https://github.com/openid/fapi/issues/670>`__ Clarify allowed use of `state` and required CSRF protection in FAPI 2.0 SP (Daniel)
===============================================================================================
* PKCE provides CSRF protections and technically don’t need state any longer since it works in similar ways
* Code verifier checked by AS so it is more reliable
* A very creative way of shooting ones foot was found: using `state` to carry the PKCE info instead of cookie. 
* Attacker can inject authorization response into the client and the client would use state to figure out which code verifier to use, thus loosing protection
* Security BCP prohibits it. FAPI 2 should do so as well. 
* FAPI non-nomatively states that PKCE can be used instead of state but lacks statement that code challenge/verifier must be securely bound to the session
* Security Analysis assumed code challenge/verifier was bound to the session
* Text is to be created. 

  * Proposed “The PKCE challenge shall be transaction-specific and securely bound to the client and the user agent in which the transaction was started.”
  * From BCP 2.1.1
  * Proposed changing “transaction” to “flow”
  * “Transaction” needs to be defined if used

* How would it be tested? 

  * A basic test to catch it can be built by sending different state from the AS. 

* Regarding binding state : see https://datatracker.ietf.org/doc/html/draft-ietf-oauth-security-topics#section-4.7.1 second bullet point
* Common problem is that state is not bound to the session and clients just trust the state returned from AS
* Assigned to Dave. 

PRs & Issues (Dave)
================================

PR 474 - Fixing `#626 <https://github.com/openid/fapi/issues/626>`__ - Add some more text to the Introduction
------------------------------------------------------------------
* PR #474 - https://bitbucket.org/openid/fapi/pull-requests/474
* Made both introduction clauses consistent per Dima’s comment
* The attacker model applies only to this document and not the entire set of the FAPI, so it should state this by first introducing the document set and then stating that the attacker model applies to this document. 
* Various grammar errors to be fixed. 
* Nat will update

PR 475 First draft for MTLS ecosystems
--------------------------------------------------------------------------------------------
* PR #475 - https://bitbucket.org/openid/fapi/pull-requests/475
* Allows AS to advertise more endpoints in the mtls_aliases parameter (.e.g. PAR)
* Clarified that clients are required to use new discovery metada
* Dima will remind Ralph and Mark to review
* 5.5 may need revision if PR is merged
* Intent/purpose of PR is not clear
* New metadata is not clear that client must use mtls always and does not specify the metadata parameters
* Context needs to be clear
* MTLS controls may be at the transport layer and is out of client’s control
* Need a way to inform client to use MTLS for endpoints that normally would not use MTLS
* IANA registration text  should be descriptive only and should not contain normative text and just refer back to the document
* mtls_aliases original intent was to support same endpoint for different contexts
* Dima will update




AOB (Nat)
=============================
n/a

The meeting adjourned at 15:04.