## User Interface

### Voter application

When opening the application, a list of groups is presented.

![Home page](ui/home.png)

User tap on a group. Their project information is displayed along with voting form.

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

## Software Interface

The communication between the mobile application and the backend will use JSON as serialization format.

## Communication Interface

The visitor authentication protocol is follows:

1. Visitor opens application
2. Application requests a token from the server. A token has an ID and a 5 digits number. They're both unique and the number is visible to the user.
3. Administrator enters the number into the backoffice and enter the visitor's information
4. Application polls the server using the ID and if the ID has been added to the server it logs the user in.

Voters authenticating using username/password use [OAuth2's Resource Owner Password Credentials Grant](http://tools.ietf.org/html/rfc6749#section-4.3) flow