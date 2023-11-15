============================================
FAPI WG Agenda & Meeting Notes (2023-11-15) 
============================================
* Date & Time: 2023-11-15 14:00 UTC
* Location: https://zoom.us/j/97456084642?pwd=bTRFVzk4ZmlRK1M3bEprRlN5c3JFZz09 


.. sectnum:: 
   :suffix: .

.. contents:: Agenda

The meeting was called to order at 14:__ UTC. 

Roll Call (Nat)
=====================
* Attendees: Mike, Nat, Lukasz, Rifaat, Joseph, Takahikom Kosuke, Dave, Brian, Bjorn, Dima
* Regrets: 

Adoption of agenda (Nat)
========================
* CFPB Response: https://lists.openid.net/pipermail/openid-specs-fapi/2023-October/002970.html

Events (Mike L.)
=====================
Annual Board Meeting in Japan and workshop
-------------------------------------------------
* Board meeting on Jan 18. 
* Workshop that afternoon. 
* Virtual participation is possible. 

Liaison/Ext Org (Mike/Chris)
================================
Australia (Dima)
---------------------
* There is a consultation going on the authentication. 
* Please get in touch with Dima within a day to get your comments in. 

Open Finance Brasil (Mike)
----------------------------
* Simplified profile testing starting in Feb. 
* New profile to be in effect in May. 

SAMA
---------
* Call confirmed next Monday. 

CFPB
---------
* CFPB recently published their rules – shared spreadsheet to collect feedback for CFPB: https://docs.google.com/spreadsheets/u/4/d/14x6BOqO8l5-yjk0qm1m6aaDwjqpseLgMTCIx_Rd036I/htmlview.  
* Feedback due 12/14/23
* Two calls scheduled: 
    * EU & US focussed slot - 17th November – 16:30 GMT – 11:30 EST – 08:30 PT
    * EU & Asia focussed slot – 16th November – 10:30 GMT – 19:30 JST – 21:30 Aus
* Please get in touch with Mark for the call-in info. 
* Lukasz: Who would be the SSO recognised? 
* Joseph: SSO probably means FDX. 

IETF/OAuth
--------------
* Scope questions of OAuth as some of the VC related work may belong to new proposed WG that had BoF. 
    * SPICE/WHIMSE BoF. 
* SD-JWT, SD-JWT-VC, attestation-based client authentication, OAuth Status List. 
* Browser based app discussion. New authors joining to help this documentation. Significantly improved. 
* Transaction tokens and Identity chaining. 
** Good support for adopting the document. Official call for adoption in the ML. 

PRs (Dave)
=================
* PR 441
    * https://bitbucket.org/openid/fapi/pull-requests/441
    * We should not hide normative text in the NOTE. Dave to do another go. 

* PR 444
    * https://bitbucket.org/openid/fapi/pull-requests/444
    * The typo needs to be fixed. 

* PR 438 Phished code injection
    * https://bitbucket.org/openid/fapi/pull-requests/438
    * Passive form was removed from the PR. Nat approved. 
    * Joseph pointed out that something similar potentially need to be in FAPI2. Joseph will review the needs. 

* PR 440 Clock Skew
    * https://bitbucket.org/openid/fapi/pull-requests/440
    * Mark to review the language. 

* PR 442 improve wording around which grant and response types are supported
    * https://bitbucket.org/openid/fapi/pull-requests/442
    * We want to allow future specifications to be used with FAPI2 so we do not want to lock down only to response_type=code. 

Issues (Dave)
==============================
n/a


AOB (Nat)
=============================
Clock change
----------------
The UK and the US will go off daylight saving time next week and the week after, respectively. 
This meeting is hinged to UTC, so it means the meeting time will shift t for them. 
Please be aware of it. 

The meeting on the IETF week
--------------------------------
* The call the week after conflicts with IETF OAuth WG F2F so we are cancelling it. 

The meeting adjourned at 15:00.