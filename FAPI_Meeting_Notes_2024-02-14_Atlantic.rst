============================================
FAPI WG Agenda & Meeting Notes (2024-02-14) 
============================================
* Date & Time: 2024-02-14 14:00 UTC
* Location: https://zoom.us/j/97456084642?pwd=bTRFVzk4ZmlRK1M3bEprRlN5c3JFZz09 


.. sectnum:: 
   :suffix: .

.. contents:: Agenda

The meeting was called to order at 14:05 UTC. 

Roll Call (Dave)
=====================
* Attendees: Brian Campbell, Nat Sakimura, Filip Skokan, Axel Nennker, Robert Gallagher, Mike Leszcz, Peter Wallach, Joseph Heenan, Kosuke Koiwai, Peter Stanley, Mark Andrus, George Fletcher, Ralph Bragg, Gail Hodges, Daniel Fett, Lukasz Jaromin, Takahiko Kawasaki, Dave Tonge, Bjorn Hjelm, Victor Lu, Dima Postnikov
* Regrets: 

Adoption of agenda (Dave)
=========================
* Adopted as is. 


Events (Mike L.)
======================
OAuth Security Workshop 2024 (Daniel)
---------------------------------------
April 9 - 10, Rome. 

Submissions are open. 

Deadline: 10th March for final submissions. 

https://oauth.secworkshop.events/osw2024

The next deadline is March 10 for submissions.


OpenID Foundation Workshop (Mike)
-------------------------------------
April 15, 12:30 - 16:00 @ Google. 

Working to confirm logistics with Google. 

Will publish and promote announcement and registration as soon as all details are sorted.

Authenticate 2024
-------------------------------------
Call for speakers is open from now until March 4, 2024

https://authenticatecon.com/authenticate-2024-call-for-speakers/

Tokyo Workshop 2024 recording available
--------------------------------------------
* https://openid.net/presentations-media/

Shared Signal Interop
------------------------
Seven companies to participate. 

DCP Meeting
-------------------
Friday April 19. after IIW 
Probably at Google. 
Details to be published. 

IETF 119
-------------------------------------
https://www.ietf.org/how/meetings/119/
March 16-22, 2024. Brisbane, Australia - Brisbane Convention Centre
Topics:

* SD-JWT,
* VC
* Transaction Tokens
* Attestation documents
* CEDAR profile for RAR
* ...



External Orgs & Liaisons (Mike L.)
======================================
SIDI Hub
--------------
ID4Africa is week of May 21-24. In Cape Town. We plan to have a SIDI hub Summit the day before May 20 in Cape Town.

Brazil (Mike)
----------------
Certification team is processing high volume of recertification requests.

SAMA
----------------
Joseph and Mike will had a call regarding update on OIDF FAPI2 status including conformance and SAMA will comeback with transition plans to FAPI2. 


Security Analysis (Gail)
---------------------------------

CAMARA Project (Axel)
-----------------------------
Identity and Consent Management Special Group is discussing taking part in FAPI 2.0 SP.
The meeting is at 16:00. 

https://github.com/camaraproject/IdentityAndConsentManagement/issues

This is separate from KYC Group. 


FAPI 2.0 PRs &Issues (Dave)
================================

PR 466 Addresses `#660 <https://github.com/openid/fapi/issues/660>`__ - inconsistent capitalization
--------------------------------------------------------
* PR #466
* It should be merged. 

PR 463 Fixes `#641 <https://github.com/openid/fapi/issues/641>`__ - Update abbreviated terms
--------------------------------------------------------
* PR 463 https://bitbucket.org/openid/fapi/pull-requests/463

PR 471 Make clearer why we don't need encrypted id tokens
-------------------------------------------------------------
* PR 471 https://bitbucket.org/openid/fapi/pull-requests/471
* Accepted

PR 458 attempt to clarify and improve mtls-everywhere interoperability
------------------------------------------------------------------------
* PR 458 https://bitbucket.org/openid/fapi/pull-requests/458
* Related to `#658 <https://github.com/openid/fapi/issues/658>`__ https://github.com/openid/fapi/issues/658
* Dima expressed concern about the breaking change that it may imply. 
* Filip clarified that the current proposed wording is not trying to change the current behaviour. However, it was not read like that, so the wording probably needs rework. 
* Ralph pointed out the original text is ambiguous and we need to be careful not to break ecosystems. 


AOB (Dave)
=============================
n/a

The meeting adjourned at 15:04.