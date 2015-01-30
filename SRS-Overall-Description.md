## Product Perspective

Exceed Vote is application used for voting projects which students has created in Exceed Camp. The instructor of the camp needs this application to be used for voting by phones so that the participants can vote more comfortably.

This application will replace the previous solution exceed camps used which are web applications and Google Docs.

![Diagram](SRS-Overall-Description.diagram.png)

## Product Features 

This application will enable voters to see group information and place vote on their own mobile phones. The organizer of the event can customize this application in many ways and easily collect voting result.

## User Classes and Characteristics

There are four group of users who use this application. A user could belongs to more than one group.

1. Voters. They can access the application during the camp and place votes. This is seperated into
   1. Students. They are the creator of projects and in addition to voting, they may edit their own project
   2. Instructors
   3. Visitor (who has been given access by the organizer)
2. Instructors. They might want to access to the same data organizers receive. They are usually voters too.
3. Organizers. They want to customize the application, add projects and see the voting result. They might also be voters.
4. Visitors who has opened the application after the camp has ended might want to see the voting result and list of projects

## Operating Environment

Exceed Camp is held on a remote location (could be not Kasetsart University, Bangkhen). The site should have internet connection but could be unreliable.

Students must also enter their details into a wiki on the Exceed website. This application might be able to replace the wiki.

## Design and Implementation Constraints

1. The voting application should be accessible to every students. (iOS and Android should be supported)
2. The internet connection at the venue could be unstable

## User Documentation

- Install instructions
- Backoffice access instructions

## Assumptions and Dependencies

Assume that

- Most voters are experienced programmers
- All voters has an internet connected phone
- The venue could run a locally hosted server

We could use:

- Apache Cordova
- Ionic Framework
- Django Framework
- Laravel Framework
