============================================
FAPI WG Agenda & Meeting Notes (2023-09-27) 
============================================
* Date & Time: 2023-09-27 14:00 UTC
* Location: https://zoom.us/j/97456084642?pwd=bTRFVzk4ZmlRK1M3bEprRlN5c3JFZz09 


.. sectnum:: 
   :suffix: .

.. contents:: Agenda

The meeting was called to order at 14:03 UTC. 

Roll Call (Nat)
=====================
* Attendees: Nat, Brian, Bjorn, Kouske, Peter Stanley, Daniel, Peter Wallach, Robert, Dave, Mike L. Michael Palage, Takahiko. 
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


Liaison/Ext Org (Mike/Chris)
================================

OFB
------
Open Finance Brazil making FAPI profile updates. 
Test suite is going to be completed in next couple of days. 

OIB
-----
Proposed milestones for recertification - Feb to Apr. etc. 

ISO/SC27/WG5
--------------
Time to send liaison statement. 
Ping Nat if there is anything to be stated there. 



PRs (Dave)
=================
432 Update http signing intro text
---------------------------------------------
* https://bitbucket.org/openid/fapi/pull-requests/432
* Please review. 

433 make clear that requests and responses can be signed independently
----------------------------------------------------------------------------
* https://bitbucket.org/openid/fapi/pull-requests/433
* Created two clauses to address the issue. 
* Please review. 

417 ciba refactor to support FAPI2
----------------------------------------
* https://bitbucket.org/openid/fapi/pull-requests/417
* This PR is to make CIBA applicable to both FAPI1 and FAPI2. 
* The PR is ready for review. It is big but much appreciated. 


Issues (Dave)
==============================
#622 Review FAPI1 security considerations for clarity
----------------------------------------------------------
* #622 
* ### 8.3.2 Client credential and authorization code phishing at token endpoint
* ### 8.3.3 Identity provider (IdP) mix-up attack
* ### 8.3.5 Access token phishing
* ### 8.4.2 Authorization request parameter injection attack
* ### 8.4.3 Authorization response parameter injection attack
* The wording of the first one could be improved but others seem to be fine. 

#603 Clock skew
-----------------------
* #603 - shall be at least 10 seconds and should not be more than 60 seconds. 

#626 DPoP Reference
-----------------------
* #626 Assigned to Daniel

#619 Authentication property of FAPI 2.0
-----------------------------------------------
* #619
* Assigned to Daniel



AOB (Nat)
==============================
* n/a 

The meeting adjourned at 15:00.