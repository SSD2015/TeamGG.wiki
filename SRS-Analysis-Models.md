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
}

class Participant{
}

class Project {
  name
  description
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

![PlantUML](http://www.plantuml.com:80/plantuml/png/TP51Ry8m38NFv5TOtMqIrIRjGhKBSE2AXBJh55fJCjeuSi8sXlRVvpQY3Mph9PNzvVdvPMyg11-GaSB9eV87OvrctKBPQE_Xh2OBNHvgfgEjbjGGmretk694goPpPlg8rRid-MOpmOahv5ZSE3QsZl2tKb7oXMJSMG5OtQ8S_Lm0ubfRywM3eHkuOtr9ZDVbfGvO4vzkfGPe9QOTzErZkqKUET-G31l9jUPWIkEq3UUaolI6PO1aG8M-PEDwZm2YGYE-ARiz_PxY3MCh_EpELjU9gRbpYwDfgfvnZGuxubP-tv5zLDsPflTuT8uul9PaAtCTohngZHrSIRcF5BB73APJoEwpFXyeeDK7z2eDwmzehoCojEIuh5w0s5Cg9Zdqyrnk9va9zWnRRCZM7WAfj9KzvFce6uqMeEKnRqJJePAa-FNgKabC9ob7wtymGyQHwEDA-t5o0PAFxHxd5p0w-HUv2lNY-0PB5ZR-1m00)