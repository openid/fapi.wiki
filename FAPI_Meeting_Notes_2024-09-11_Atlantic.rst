============================================
FAPI WG Agenda & Meeting Notes (2024-09-011) 
============================================
* Date & Time: 2024-09-11-14:00 UTC
* Location: https://zoom.us/j/97456084642?pwd=bTRFVzk4ZmlRK1M3bEprRlN5c3JFZz09 


.. sectnum:: 
   :suffix: .

.. contents:: Agenda


Roll Call
============
* Bjorn Hjelm
* Nat Sakimura
* Lukasz Jaromin
* Robert Gallagher
* Imran Ulghar
* Aaron Parecki
* Dave Tonge
* Hideki Ikeda

Events
===========
Identity Week and the SIDI Hub event
---------------------------------------
This week in Washington DC

ETSI / CEN Workshop on EU Digital Identity Framework Standards
----------------------------------------------------------------
Sep 10-12 

`Agenda
<https://docbox.etsi.org/ESI/Open/workshops/202409_CEN_ETSI_Workshop/202409_CEN_ETSI_Workshop_Agenda.pdf>`_ 

FIDO APAC Summit 2024
------------------------
September 10 @ 8:00 am – September 11 @ 5:00 pm

https://fidoalliance.org/event/fido-apac-summit-2024/

OpenID Foundation workshop
------------------------------
OpenID Foundation workshop at Cisco on Monday, October 28th (prior to IAW)
Registration open until Friday, October 18th, 12 PM Pacific Time

Registration link - https://openid.net/registration-oidf-workshop-cisco-october-28-2024/

Agenda will be published after finalized.

DCP Working Group Meeting F2F
---------------------------------
Please note that the DCP WG is confirmed to meet at Cisco on Monday, October 28th 9am-12pm PT prior to IIW Fall 2024:

Cisco Campus - Bldg. 10 - Union Square - 300 E Tasman Dr - San Jose, CA 95134

Registration link: https://www.eventbrite.com/e/oidf-dcp-working-group-hybrid-meeting-at-cisco-monday-october-28-2024-tickets-991309442227.

External Liaisons
============================
No substantial updates. 

PRs
======
There is no open PRs right now. 

Issues
=============
# 711: ID token signature validation
-------------------------------------
Dave, Aaron, Nat, Imran, Brian, and others discussed the need for explicit verification of #711 ID tokens in their security profile. They considered the implications of not validating tokens, the potential for non-repudiation scenarios, and the limitations of their security analysis. The team also discussed the possibility of creating a separate specification for OpenID Connect in conjunction with their current profile. 

Brian expressed concerns about the disjoint and reactive nature of the current spec, suggesting a need for a more cohesive approach. Dave proposed reassigning the issue to the message signing spec and having a discussion with Dima and Philip. Nat suggested creating a small document providing guidance for those using FAPI with OpenID Connect. Dima agreed with these suggestions, noting that most ecosystems will likely use FAPI 2 in conjunction with OpenID Connect. Dave and Dima discussed the placement of a security profile within their project, with Dima suggesting it could be included in the ecosystem level profile. 

Dave, Aaron, Dima, and Nat discussed the status of the Fedcm feature, which is currently experimental and at risk of not making it into the final API if there's insufficient interest. Dima expressed his intention to provide feedback on this.

#689: FAPI + FedCM
-----------------------
Dave, Aaron, Dima, and Nat discussed the status of the Fedcm feature (#689), which is currently experimental and at risk of not making it into the final API if there's insufficient interest. Dima expressed his intention to provide feedback on this. Folks should chime in into the `issue <https://github.com/w3c-fedid/idp-registration/issues/2#issuecomment-2329702002>`_. 

Any Other Business
=========================
FAPI Scope Change and Overview Page text change
---------------------------------------------------
Dave also mentioned the need to update the working group's charter and website content, which is outdated. 
For scope change, Nat will ask the foundation counsel what process is needed to make the scope smaller. 
For the overview page, Nat will see if he can edit the page. (The issue #713 was created for this.) 

Brian asked if Tony Nodelin still Co-chairs the working group. Technically he still does as he has not yet stepped down. Nat will ask Tony his intention. 

Nat asked the team to consider whether they're ready to start the security analysis on the Grant management.
This issue will be taken up next week. 

The meeting adjourned at 14:45 UTC