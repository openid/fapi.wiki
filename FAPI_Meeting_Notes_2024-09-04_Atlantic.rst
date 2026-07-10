============================================
FAPI WG Agenda & Meeting Notes (2024-09-04) 
============================================
* Date & Time: 2024-09-04-14:00 UTC
* Location: https://zoom.us/j/97456084642?pwd=bTRFVzk4ZmlRK1M3bEprRlN5c3JFZz09 


.. sectnum:: 
   :suffix: .

.. contents:: Agenda


Roll Call
============
* Nat Sakimura (Co-Chair)
* Mike Leszcz
* Hideki Ikeda
* Dave Tonge  (Co-Chair)
* Bjorn Hjelm
* Kosuke Koiwai
* Peter Wallach
* Hideki Ikeda
* Robert Gallagher
* Brian Campbell
* Chris Wood
* Dima Postnikov
* Peter Wallach
* Takahiko Kawasaki
* Joseph Heenan
* Christian Eloysio

Events
===========

SIDI Hub
----------
- Tuesday  September 10 in DC

Identity Week
------------------
- Gail and Mark will be presenting on the 11th and 12th
- NIST 863-4 workshop
- Venable Jeremy Grant Organization
- Industry Workshop to Discuss the New Draft of NIST SP 800-63-4
- Friday, September 13, 2024  8:30 - 9:30 a.m. ET Breakfast and Registration 9:30 - 2:00 p.m. ET Program

 

Fido Authenticate
---------------------
- Carlsbad, California
- Oct 14-16
- Mike Jones will be there. 


OpenID Foundation workshop
------------------------------
- OpenID Foundation workshop at Cisco on Monday, October 28th (prior to IAW)
- Registration open until Friday, October 18th, 12 PM Pacific Time
- Registration link  - https://openid.net/registration-oidf-workshop-cisco-october-28-2024/
- Agenda will be published after finalized

DCP Working Group Meeting
-----------------------------------
- Please note that the DCP WG is confirmed to meet at Cisco on Monday, October 28th 9am-12pm PT prior to IIW Fall 2024:
- Cisco Campus
  - Bldg. 10 - Union Square
  - 300 E Tasman Dr
  - San Jose, CA 95134
- Registration link: https://www.eventbrite.com/e/oidf-dcp-working-group-hybrid-meeting-at-cisco-monday-october-28-2024-tickets-991309442227.


IIW
----------
- Oct 29-31
- Computer History Museum, Mountain View, CA

IETF Dublin
-----------------
- Nov 2 - 8 in Dublin

OIDF Japan Workshop Tokyo
--------------------
- Prior to SIDI hub events in Tokyo 
- Still in planning
- Will share details next meeting

Calendar
--------------
- 2025 events added to OIDF Google Calendar and website calendar
- Send any missing events information to Mike Leszcz

External Liaisons
============================
CFPB
------------
- Had Followed up meeting regarding questions about membership makeup and other information.
- Mark Haines will solicit feedback about OIDF draft standard setting organization application


Canada
------------
- Shared FAPI2 milestones and CFPB updates with them
- Mike will follow up this Friday
- Call with Canada Open Banking team scheduled for 3rd week of September


Chile
------------
- Will have outreach workshop on October 2nd or 3rd
- Waiting for date confirmation
- Will be hybrid workshop in Santiago to be led by John Bradley pending availability
- Webinar in the morning for ecosystem participants
- Q/A session for government officials in the afternoon
- Will share details later
- Elcio Calefi introduced OIDF to Accenture team supporting the banks association in Chile
  - Scheduling a meeting to address their concerns


SAMA
------------
- Joseph and Mike met with new SAMA director on  Monday Aug. 26
- Shared with them the FAPI 2.0 status and milestones
- Continuing to work on their FAPI2 transition plan scheduled for second half  of 2025

FDX
------------
- Looking to partner w/OIDF on CFPB application
- Meeting scheduled for Friday to prepare for in-person meeting in DC on September 13


European Digital Identity Frameworks 
------------
Implementation acts public review will be closing this weekend - Sep 7


Pull Requests
===================
PR #514 - attempt at address key compromise issue
------------------------------------------------------------
- Separated out from another PR to address key compromise from Cyber Safety Review Board report
- Approved and will merge


PR #513 - Add a note alerting readers to the fact bcp195 changes
----------------------------------------------------------------------
-  Add note that BCP195 updates periodically and that implementers are expected to be compliant with the new changes within 12 months or sooner depending on nature of change
- Dave to remove “should be” and change to “12 months if not sooner”
- Will merge

PR #`#516 <https://github.com/openid/fapi/issues/516>`__ - next attempt at stateful credentials
------------------------------------------------------------
- Recommended implementers consider tradeoffs for stateful and stateless credentials
- Fixed Reference to wrong RFC
- Will merge



Issues
=============
FAPI2 Security Profile
------------------------------
`#425 <https://github.com/openid/fapi/issues/425>`__ - FAPI 2.0 Purpose and FAPI WG Scope
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
* Website text copied from charter which is outdated
* Dave proposed some changes to the charter
* Nat will confirm with OIDF consul regarding wording



`#621 <https://github.com/openid/fapi/issues/621>`__ - Implementations of FAPI2 Message Signing - Particularly HTTP Message Signatures
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
* Need implementations before spec can proceed to final
* There are many implementations except for HTTP Signing. 
* Test suite tests parts except for HTTP Signing. 
* The callers agreed to split the draft into two and move forward with the part without HTTP signatures. 


Spec Updates
=============

FAPI2 Security Profile
------------------------------
- All issues resolved
- No disapproval for moving spec to 60 days public review
- Will publish new revision of current spec 

FAPI2 Message Signing
------------------------------
- Waiting for implementations of HTTP Message Signaures to move forward
- Authlete is ready to provide an implementation
- Many ecosystems are also waiting for Message Signing
- Catch 22 situation
- There was a suggestion remove HTTP Message Signatures and put it in 1.1
- For HTTP Message Signatgures, clients need to obtain a public key from resource server to verify signatures from resource endpoints.
- Resource servers need to provide mechanism to obtain public keys
- Suggested to use OAuth 2.0 Protected Resource Metadata which is not final yet
- RS would likely need to implement OAuth 2.0 Protected Resource Metadata
- Many ecosystems are only concerned with signing authorization requests and responses
- HTTP Message Signatures is not a concern for now but is implemented in UK and Europe
- Berlin Group still using the cavage draft 
- UK is using detached JWTS
- Message Signing Spec still not address how to obtain the public keys to verify signatures, so interoperability and conformance might be a problem
- At the moment, if conformance tests are developed, users would be expected to provide the public key as part of the configuration
- There is a concern about OAuth 2.0 Protected Resource Metadata and usage in Federation cases and ecosystems that distribute keys from central repository
- Proposal to separate Message Signing into 2 parts

  - Signed authorization requests and responses
  - HTTP Message Signatures

- Dave will create an issue and PR to separate the Message Signing spec to  proceed to working group last call
- Will also need to add missing people to acknowledgements

FAPI 1 Errata
------------------------------
- Errata will go forward

Implementation Guidance
------------------------------
- Should start work on this guidance

CIBA
------------------------------
- There are issues remaining to work on


FedCM
------------------------------
- Related to `#677 <https://github.com/openid/fapi/issues/677>`__ - FAPI + FedCM
- There is a discussion about Google’s FedCM API which offers some improvements to user experiences.
- List the user’s recently used banks instead of listing the whole list
- But browsers are reluctant to offer such features unless there is clear demand 
- Need implementations and support for the FedCM group to demonstrate to browser that there is interest
- Need to spread word among Fintechs and banks to show support 
- Another catch 22 situation like Sign-in with Google





Other Issues
-----------------
- N/A

Any Other Business
=========================
- No additional items raised


The meeting was adjourned after addressing all agenda items.