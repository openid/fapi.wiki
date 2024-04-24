============================================
FAPI WG Agenda & Meeting Notes (2024-04-24) 
============================================
* Date & Time: 2024-04-24 14:00 UTC
* Location: https://zoom.us/j/97456084642?pwd=bTRFVzk4ZmlRK1M3bEprRlN5c3JFZz09 


.. sectnum:: 
   :suffix: .

.. contents:: Agenda

The meeting was called to order at 14:05 UTC. 

Roll Call (Dave)
=====================
* Attendees: Nat Sakimura, Joseph Geebab, Bjorn Hjelm, Filip Skokan, Mark Andrus, Peter Wallach, Rifaat Shekh-Yusef, Robert Gallagher, Dave Tonge, Kosuke Koiwai, Hideki Ikeda, Dima Postnikov
* Regrets:

Adoption of agenda (Dave)
=========================
* Default agenda Adopted. 


Events (Mike L.)
======================
OIDF Workshop at Google on Monday, April 15th in Sunnyvale – workshop recording and deck have been published: https://openid.net/presentations-media/

Identiverse May 28-31 in Vegas
-------------------------------------
OIDF has a breakout room if the WG is interested in meeting

* FAPI WG is confirmed for F2F meeting on Wednesday, May 29, 2024. Mike Leszcz sent a message to the FAPI mail list earlier today requesting those that plan to attend in person respond to that message. Virtual participants will use the standard FA{I WG Zoom session.

EIC June 4-7 in Berlin
---------------------------


OAuth WG
-------------
Interim meetings start on May 7, 12:00 Eastern on Tuesdays. 

* FedCM
* Status attestation, Token Status List, Global Tokn Revocation
* Proof issuer key authority
* Update on OAuth 2.1

OIDF Calendar
---------------------------------------------
OIDF calendar on the website is slightly behind: https://openid.net/calendar/




External Orgs & Liaisons (Mike L.)
======================================
OF & OPIN Brasil
---------------------------------------------
* OFBR—The high volume of FAPI re-certification requests to meet central bank mandates/milestones continued. The certification team is doing an excellent job managing the increased volume.
* OPIN – call today to confirm the transition to an updated single Brazil FAPI profile by May 1st.

UAE
---------------------------------------------
* Domingos leading the analysis of the draft FAPI profile with the Raidiam technical team.


UIDAI
------------
* Unique Identification Authority of India – Gail, Joseph and Mark had a call to discuss how UIDAI may get involved with OIDF. Follow-up call next week to take a deeper dive into some of the OIDF specs and certification.

PRs (Dave)
================================
483 - reworking the text around length of the state parameter
---------------------------------------------------------------------------------------------------------
* https://bitbucket.org/openid/fapi/pull-requests/483
* There were some discussions, but eventually, the callers decided to merge it as is. 

484 - Redirect vs decoupled recommendation for the same device use cases - first attempt.
---------------------------------------------------------------------------------------------------------
* https://bitbucket.org/openid/fapi/pull-requests/484
* To be merged. 


Issues (Dave)
================================
685 Use of TLS 1.2 Ciphers
--------------------------------
* Waiting for Joseph to add some details on the certification suite before closing. 
* https://bitbucket.org/openid/fapi/pull-requests/383 is related. 

688 Simplifying the usage of FAPI-CIBA and FAPI 2 profiles together
----------------------------------------------------------------------------
* 

642 Continuation of #619 -- Add some text to make the readers aware of the caveats.
-----------------------------------------------------------------------------------------
* Closing


689 - FAPI + FedCM
----------------------------------------------------------
* https://bitbucket.org/openid/fapi/issues/689/fapi-fedcm
* Had a meeting with Sam at IIW. 
* Possible PoC to mitigate the NASCAR issue using FedCM. 
* We should invite Sam Goto once the PoC is ready to discuss potential extensions to FedCM APIs. 

AOB (Nat)
=============================
* Mark has sent out draft ISO PAS Explanatory report. See https://lists.openid.net/pipermail/openid-specs-fapi/2024-April/003095.html. Please review. 
* Next call is Pacific Call @ 5 PM 
* Meeting link: https://zoom.us/j/97456084642?pwd=bTRFVzk4ZmlRK1M3bEprRlN5c3JFZz09

The meeting adjourned at 15:04.