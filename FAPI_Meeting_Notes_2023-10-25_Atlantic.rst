============================================
FAPI WG Agenda & Meeting Notes (2023-10-25) 
============================================
* Date & Time: 2023-10-25 14:00 UTC
* Location: https://zoom.us/j/97456084642?pwd=bTRFVzk4ZmlRK1M3bEprRlN5c3JFZz09 


.. sectnum:: 
   :suffix: .

.. contents:: Agenda

The meeting was called to order at 14:03 UTC. 

Roll Call (Nat)
=====================
* Attendees: Harsha Mogili, Nat Sakimura, Lukasz Jaroin, Joseph Heenan, Peter Stanley, Dave Tonge, Justin Richer, Kosuke Koiwai Robert Gallagher, Chris Wood, Mike Leszcz, Takahiko Kawasaki
* Regrets:

Adoption of agenda (Nat)
========================
* Adopted as is. 

Letter of Acceptance
=============================
* See #628
* Nat received the mandate from the WG to send the letter in line with what we did in phase 1 of WP2. 

Events (Mike L.)
=====================
n/a

Liaison/Ext Org (Mike/Chris)
================================
OBIE (Joseph)
-----------------
Closure to issue #570 brought up the question of whether they should move to FAPI 1.0 Final or FAPI 2. 
Extend the lifetime of FAPI 1 ID-1. 

The callers agreed to extend to advise the board March 2025 as EOL for FAPI 1.0 ID-1. 

Joseph is going to create the text for it. 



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