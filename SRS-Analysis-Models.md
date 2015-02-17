# Domain model

Note: to view UML use [PlantUML Server](http://www.plantuml.com/plantuml/)

```
hide stereotype
skinparam class {
	BackgroundColor PaleGreen
	ArrowColor #444499
	BorderColor SpringGreen
}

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
  number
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
  name
}

Voter "1" -- "*" Vote : makes
VoteCategory "1" -- "*" Vote : has
Vote "1" -- "1" Project : for

Group "1" -- "1..*" Participant : < belongs to
Participant "0..1" -- "1" Voter : are
Group "1" -- "1" Project : creates
Project "1" -- "*" Screenshot : has
Project "1" -- "*" AppBuild : has
Admin "1" -- "*" Group :  manage
Admin "1" -- "*" Project :  manage
Admin "1" -- "*" VoteCategory : create
Admin "1" -- "1" Voter : is
```

Note: The diagram below could be outdated from the markup. If you edit this page, please regenerate the image URL.

![PlantUML](http://www.plantuml.com:80/plantuml/png/TP5FJyCm3CNFowUmoWrf5KXSDd7PTjWL2OahCgtNXRLnv6Jyc_ZkU8tMPWDwSMN_ulVoihKrGOWanF7JamaxwpmATb2r608Sp6I9rQuHthjwnIqBF61BQo5oPh8GuVVKlRhJRpPJdAKcISr7BzOr2Vus9gryOfKx60277MdfTG5O6dJs2wFb2_Z8Xeg5pjihZDImV5wk6g2rclRGZ_VT2yd8XPPLJ7-qydZW0INQodfqyP1rXL-fYf3fr1GgiRwtgghOZFHZTRnjs78wO5rD7yVQOPDPMtY_tDksxXdVOjomTFhxHXBIqerjUwTxxrdYSyMkjkVHBEhEki6KjljWeRWjO3g5uhheKu8vTBYZOFB8_e2sc91XfELqypceFMDIdiEyBFLq5fbYz_12BRicG6IJZugRiXpt9gDpG7tIYwMvg2QfVeCvTJBJMSh9-X_Ca74Y-hZoULAUW-RZZe_p2nYT_8kSXNfoV85b5xRX1m00)