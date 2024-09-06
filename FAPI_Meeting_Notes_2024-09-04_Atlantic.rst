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
* Imran Ulghar
* Bjorn Hjelm
* Kosuke Koiwai
* Peter Wallach
* Hideki Ikeda
* Robert Gallagher
* Mark Andrus
* Brian Campbell
* Chris Wood
* Filip Skokan
* Dima Postnikov
* Kelly Burgin
* Gail Hodges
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
- Venable  Jeremy Grant Organization
- Industry Workshop to Discuss the New Draft of NIST SP 800-63-4
- Friday, September 13, 2024  8:30 - 9:30 a.m. ET Breakfast and Registration 9:30 - 2:00 p.m. ET Program
 

NIST SP 864-3 Webinar
-------------------------
- August 28
- Link to NIST SP 800-63-4 page that includes details and registration link for NIST workshop in 2 hours at 12pm - ET: https://csrc.nist.gov/pubs/sp/800/63/4/2pd


Fido Authenticate
---------------------
- Carlsbad, California
- Oct 14-16


OpenID Foundation workshop
------------------------------
- OpenID Foundation workshop at Cisco on Monday, October 28th (prior to IAW)
- Registration open until Friday, October 18th, 12 PM Pacific Time
- Registration link  - https://openid.net/registration-oidf-workshop-cisco-october-28-2024/
- Agenda will be published after finalized

DCP Working Group Meeting
-----------------------------------
-Please note that the DCP WG is confirmed to meet at Cisco on Monday, October 28th 9am-12pm PT prior to IIW Fall 2024:
-Cisco Campus
-Bldg. 10 - Union Square
-300 E Tasman Dr
-San Jose, CA 95134
-Here is the Eventbrite registration link: https://www.eventbrite.com/e/oidf-dcp-working-group-hybrid-meeting-at-cisco-monday-october-28-2024-tickets-991309442227.


IIW
----------
- Oct 29-31
- Computer History Museum, Mountain View, CA

IETF Dublin
-----------------
- Nov 2 - 8 in Dublin

OIDF Workshop
-------------------
-Prior to SIDI hub events, in Tokyo 
-Still in planning
-Will share details next meeting

Calendar
--------------
- 2025 events added to OIDF Google Calendar and website calendar
- Send any missing events information to Mike Leszcz

External Liaisons
============================
CFPB
------------
- Had Followed up meeting regarding questions about membership makeup and other information.
- Mark Haines will solicit feedback about OIDF draft standard setting organization application.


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
- Webinar in  the morning
- Q/A session for government officials in the afternoon
- Will share details later

SAMA
------------
- Joseph and Mike met with new SAMA director on  Monday Aug. 26
- Shared with them the FAPI 2.0 status and milestones
- Continuing to work on their FAPI2 transition plan scheduled for second half  of 2025

FDX
------------
- Looking to partner w/OIDF on CFPB application
- Meeting scheduled for Friday to prepare for in-person meeting in DC on September 13




Pull Requests
===================
PR #512 - add reference to fapi2 security analysis
------------------------------------------------------------
- Updated to IEEE link provided by Pedram 
- Resolved

PR #513 - Add a note alerting readers to the fact bcp195 changes
----------------------------------------------------------------------
-  Add note that BCP195 updates periodically and that implementers are expected to be compliant with the new changes within 12 months or sooner depending on nature of change
- Dave to remove “should be” and change to “12 months if not sooner”
- Will merge

PR #514 - attempt at address key compromise issue
------------------------------------------------------------
- Grouped them all under key compromise in security considerations
- Recommends regular automated key rotations, jwk_uri endpoint usage
- Key scope - limit keys for single purpose usage
- Stateful credentials - credentials such as access tokens and refresh tokens can be instantly revoked and prevented from being used again
- Multiple credentials from the same authorization be explicitly established and recorded so they can be revoked at the same time
- Many open banking deployments do not follow recommendations because they want certified keys for signing
- Avoid mentioning time period for key rotations due to differing requirements
- NIST document did not mention key rotation, only key scope is referenced
- Change wording from single use to single purpose 
- JWT access tokens should have state and persisted in a database for checking later
- Compromised keys can be used to forge access tokens so short lived tokens do not help
- Change ‘instantly revoked” to ‘revoked’
- Need discussion on tradeoffs and impacts as recommendation may not apply for all situations
- There are other flavors of stateless tokens that differs from ones being described by recommendations
- Change hard recommendation to recommend that the tradeoffs be considered for stateful and stateless tokens
- Dave to create new PR for stateful credentials and make updates for other suggested changes

PR #515 - update refs to RFCs for http signatures
------------------------------------------------------------
- merged


Issues
=============
FAPI2 Security Profile
------------------------------
#425 - FAPI 2.0 Purpose and FAPI WG Scope
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
* Website text copied from charter which is outdated
* Dave proposed some changes to the charter
* Nat will confirm with OIDF consul regarding wording


#633 - Implementations of FAPI2 Message Signing - Particularly HTTP Message Signatures
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
* Need implementations before spec can proceed to final
* There are many implementations except for HTTP Signing. 
* Test suite tests parts except for HTTP Signing. 
* The callers agreed to split the draft into two and move forward with the part without HTTP signatures. 

Other Issues
-----------------
- N/A

Any Other Business
=========================
- No additional items raised


The meeting was adjourned after addressing all agenda items.