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

![PlantUML](http://www.plantuml.com:80/plantuml/png/TP51JyCm38NFv5TOvOR411ANJLms3bmdJUAAJ6kwi3QEd0mO4_yTjz7Qh40lYUolViylMriHX4X270-UJDXPvr6mXRB14E1eBbPOxchXlQiUk661DJRqA4JEN2n5-2DLB-_qcyyLPwb8Kd7ZnRewmT_6f95Fh7970-2m9JrwNG2M6ftzmcXv0dTiA5delFo0aMgMmtJK03sgQGzTsxgAFaSiDAnQUj6JHtwD4crfFRfupAh2RrH6o6Gg2gLOtpjLKQn7UbDsouOjnpDXssATELjwlzhRfkePts1yPMdr-auIqj1Ns_HEzzwpnEUINMNFarbMhNM3AIttkK9nMy3rDHHNHHyIBA357GMJ9_O7jCM432qzJfilGEqPa-8S-hEP_fr5fjWzl533hWuGsUIjucOs6-Scemj0VT79q5nKarI_mPmgcUaivMJz3sR8E15zN7a_AIz0yt7Tu_m2HYV_8cUXdXnFi6nX6tu0)