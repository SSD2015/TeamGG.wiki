# Domain model

Note: to view UML use [PlantUML Server](http://www.plantuml.com/plantuml/)

```
left to right direction

class Voter{
  name
  type
  organization
}

class Vote{
  score
}

class VoteCategory{
  name
  type
}

class Group {
  name
  slogan
  logo
}

class Participant{
}

class Project {
  name
  description
  tag
}

class Screenshot {
  index
  image
}

class AppBuild {
  platform
  version
  file
  support_condition
}

class Admin{
}

Voter "1" -- "*" Vote : makes
VoteCategory "1" -- "*" Vote : has
Vote "1" -- "1" Project : for

Group "1" -- "1..*" Participant : < belongs to
Participant "1" -- "1" Voter : are
Group "1" -- "1" Project : creates
Project "1" -- "*" Screenshot : has
Project "1" -- "*" AppBuild : has
Admin "1" -- "*" Group :  manage
Admin "1" -- "*" Project :  manage
Admin "1" -- "*" VoteCategory : create
Admin "1" -- "1" Voter : is
```

Note: The diagram below could be outdated from the markup. If you edit this page, please regenerate the image URL.

![PlantUML](http://www.plantuml.com/plantuml/png/TP6nJiGm38RtF8NL4UbEOgrO3WPM92HMPD9SBz36KP8YZXFlZfkehLkEoP7zsVxzHtSO8xnGCk6Y01psXaCw-p5GQD7PRqoMdFfHIi_mo4PDmQpJ3vXCI-6y7JL3Zu463w8SE-8T_E182_U48LbjFRfq4Tb0xqOdsT-Og8FrMI4lmtQXdtKmniKJbGRh6lCrnXvReUZW_VrWkoOpliDqfD3pyzE4M8OURPUL3jvJIA-QN6FNZXoQthgiCni9rMq5knrKDrLs1MheySD49Isw0fsm87E9mtHo3QnBgUBVND_lkLjunTWTl9cEN1iXaP8bCRIeh07v_pOJvKRsZyL6DMM4Ok5jqNs5cPqjH3P9rilc6jWSDtx97s1HyY-oSdHIlC74mJR-0W00)