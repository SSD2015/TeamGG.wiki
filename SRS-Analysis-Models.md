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
}

class Participant{
}

class Project {
  name
  description
  tag
  logo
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

![PlantUML](http://www.plantuml.com:80/plantuml/png/TP5FJyCm3CNFowUmoWrf5KXSDd7PTjWL2OahCgtNXRLnv6Jyc_ZkU8tMPWDwQ2Bx5x-Nbwsj2K8a8OwVdapOMUTHi8EgnH3WO2PBh7QDyDxLAsvPu05RMWkHCvE52B-dwjMTVhEPuYmrIIe-Uh6kIV2tCMda4wlSmG0ux4YNNXU0fK5dlp1Qle2FRAXOwBoymaWDo-Vbg05QgsaFVNlVlP2CN6XPnKRo0INQodfqyP1LXL-fYf09r1GgiRxtg7BOw5zdyNZeiJhUDcmvdREkfe_Zsc6JMLjulzpRjkuPtsBSi7IwVIC9QVR6jhtJlVSiyRbYLzlpQ1PrPztWJSjzi53S5Z2TGd5Tz2d173hSKJ1vP7z0Mqp8qDBb5C0Sr9unAS-XNvPwEajEiNjuePPT4o2ooLl5JLcESvFHEQ0-wSNGN5IJLB_1d2gPwIpbPFqFPiWu4NrSUJyfpq7pSSV7-GMCJlv5pa8zERx0iWlRy0C0)