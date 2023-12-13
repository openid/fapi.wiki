============================================
FAPI WG Agenda & Meeting Notes (2023-12-13) 
============================================
* Date & Time: 2023-12-13 14:00 UTC
* Location: https://zoom.us/j/97456084642?pwd=bTRFVzk4ZmlRK1M3bEprRlN5c3JFZz09 


.. sectnum:: 
   :suffix: .

.. contents:: Agenda

The meeting was called to order at 14:04 UTC. 

Roll Call (Nat)
=====================
* Attendees: Mike L., Nat, Peter Wallach, Daniel Fett, Mark Haine, Kosuke Koiwai, Brian Campbell, Dima Postnikov, Bjorn Hjelm, Victor Lu, Justin Richer. Peter Stanley (OBL), Domingos Creado, Joseph Heenan, Mark Andrus
* Regrets: Dave, 

Adoption of agenda (Nat)
========================
* CAMARA Project report added. 

Liaisons
==================
CAMARA Project (Bjorn)
--------------------------
* Issue #??? - Reached out to Camara leadership. 
* Proposal to do FAPI update on Dec. 20 15:00 UTC. 20 minutes slot. Nat intends to attend but he will reach out to Dave as well as he would be more alert. From the certification team, Mike L. and Domingos will be there. 
* They are interested in certification profiles as well. 

Open Finance Brazil (Mike L.)
-----------------------------------
* (to be filled in)

Events
============
Japan Workshop (Mike L.)
-----------------------------
* Workshop information, including registration link: https://openid.net/registration-oidf-workshop-tokyo-2024/
* Registration is REQUIRED. 

Voting for Errata
=========================
* Vote to Approve Proposed Second Errata Set for OpenID Connect Specifications: https://openid.net/foundation/members/polls/325

CFPB Response (Mark)
==========================

Comments being prepared on the `spreadsheet <https://docs.google.com/spreadsheets/d/14x6BOqO8l5-yjk0qm1m6aaDwjqpseLgMTCIx_Rd036I/edit#gid=0>`_. 

Mark is still working on it. 

It seems it is a good idea to hinge on their use of the words "communication protocol". 

Mark will create the response for review and notify the WG. 
In the mean time, if you have additional comments, please add to the spreadsheet above. 


Issues & PRs (Nat)
==============================

Normative:
------------
1. grant type restrictions
~~~~~~~~~~~~~~~~~~~~~~~~~~~~
* issue #577 and `PR442 <https://bitbucket.org/openid/fapi/pull-requests/442>`_
* Reviewed and it looks good except for missing back ticks. It will be merged once this is fixed. 

2. clock skew
~~~~~~~~~~~~~~~~
* issue #603 and `PR440 <https://bitbucket.org/openid/fapi/pull-requests/440>`_
* Merged. 

Editorial:
--------------
1. consistency of "shall only"
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
* issue #631 and `PR453 <https://bitbucket.org/openid/fapi/pull-requests/453>`_
* Merged

New: 
--------
1. one-time use of request_uri causing error
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
It was found in Australia that once-only for request_uri in PAR causes errors in some browser-to-app interactions. 

Wording from PAR: 

    Authorization servers SHOULD treat request_uri values as one-time use but MAY allow for duplicate requests due to a user reloading/refreshing their user agent.
https://www.rfc-editor.org/rfc/rfc9126.html#section-4

Dima is going to open the issue. We are going to reach out to the Stuttgart team to find if it is a show-stopper if we relax it. 


AOB (Nat)
=============================
* We will have a call on Dec. 20. 
* Call on Dec 27 and the week after is cancelled. 


The meeting adjourned at 14:55.