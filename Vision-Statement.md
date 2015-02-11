Prepared by [[Team GG|Team GG]]

# Background, Requirements, and Opportunity
## Background
Exceed camp is a software development camp held by the Department of Computer Engineering, Kasetsart University (Bangkhen Campus). Most first year students will attend this camp every year. They will have to create a project under a theme under a limited time and there will be a vote for the best project.

In Exceed camp 11, held in 2014 every voters must enter their vote into a computer kiosk. There are several problems with this way of voting: the voters must queue up and expanding the queue is not feasible, there are no information on projects except for the name.

The goal of creating Exceed Vote application is to helps the organizers of the camp collect voting result easily and encourage participation from the participants.

## Opportunity
The customer expects that every participant should have an internet connected smartphone. Using smartphones, they can place vote result from their phone with ease.

There also could be additional features that employ smartphone features such as trying the project with their own phone (which couldn't be done in the past) and QR code or NFC scanning to confirm that the voter has really viewed the project's booth.

## Business Objectives and Success Criteria
1. There will be increase of number of voters.
2. The application is delivered in time for the camp.
3. All voters must be able to place their vote

## Customer or Market Needs
1. The organizer of the camp needs to collect voting result quickly and easily.
2. The voters want to place vote with ease.
3. The customer expects that voters will have an internet connected Android or iOS smartphone.
4. The customer expects that the internet at the site is not so reliable
5. The customer expects that the application will help increase camp participation
6. The customer expects changes that couldn't be predicted and the solution should be quite configurable.
7. The customer expects that some voter will not possess KU account and are not camp participants.

## Risks
1. The application must be delivered before the camp is held. This is critical.
2. Voters may have an unsupported phone (eg. feature phone). We might make a voting kiosk but this is not the main focus of this application.
3. The internet is down during camp so the application should be able to hosted locally.
4. The site does not allow hosting of local website (eg. firewall restrictions). We have to host the application externally. If both 3 and 4 happen a voting kiosk would solve the problem.

# Vision of the Solution
## Vision Statement
When voter opened the application, a list of groups is presented.

![Home page](ui/home.png)

Voter tap on a group. That group's project information is displayed along with voting form.

![Group page](ui/group.png)

If the user change their vote in the "best" type of voting, a dialog will show to confirm their change and tell them their previous choice.

![Best voting change](ui/change.png)

### Group application

Any member of the group may enter this page to edit their information.

![Group backoffice](ui/groupbackoffice.png)

### Backoffice

![Admin menu](ui/adminmenu.png)

![Admin configuration](ui/adminconfig.png)

![Admin group configuration](ui/groupconfig.png)

If a group is selected an interface similar to group's backoffice page is shown but member of the group can be edited

![Admin voting result](ui/voteresult.png)

## Major Features
1. Has list and comprehensive information of projects
2. Vote can be changed any time before closing time
3. Has real time voting result
4. Voting categories can be configured

## Assumptions and Dependencies
- All voters has an internet connected phone
- The venue could run a locally hosted server

# Scope and Limitations
## Scope of Initial Release
1. Has a list of projects
2. Can place vote
3. Can add group
4. Can see result
5. Can close voting
6. Voting categories can be configured
7. Android support

## Scope of Subsequent Releases
1. Has more projects information (for example, description of the project)
2. Can install project's Android application (if any).
3. Allow voters who do not have KU account.
4. iOS support

# Business Context
## Stakeholder Profiles
Stakeholder | Major Value                  | Attitude                       | Major Interest
------------|------------------------------|--------------------------------|-------------------
Customer    | Increased camp participation | wish to help organizer         | Attractiveness to student
Organizer   | Simple organization          | doesn't want application to get in their way too much | Fast voting result and participation
Voters      | Get the job done quickly     | may not be attentive to voting | View others' product

## Operating Environment
Exceed Camp is held on a remote location (could be other than Kasetsart University, Bangkhen Campus). The site should have internet connection but could be unreliable.