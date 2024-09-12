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
Nat discussed various upcoming events and updates. He mentioned the Identity Week and the City Hub event happening in Washington DC, and other events in Europe and Malaysia. He also noted the upcoming Open ID Foundation workshop and the Dcp working group meeting. 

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