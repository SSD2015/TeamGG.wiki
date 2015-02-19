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

(same diagram in different orientation)

![PlantUML Horizontal](http://www.plantuml.com:80/plantuml/png/TPB1Ri8m38RlUGghkqq2RT8kLBim3boHa7QTGcFQZ3IEdB2DeRtxqaIKm5WkgUpFzky_DRWD40XOjrq0fHcReCcAJYi47v2Hmi6Xy3jjdMJPGsEazt0K4C-BR7Ojqzwg1HbYM4c3IqQqAJjdfi-Sk7kAPpRBHSGAESVNZhLjSycF4BdtAyMvmm0hUunN4W10t4ghlsNITm4Fh6-8yJAya05RuiDrgn5QHkakhMBt_GRvn8t0IdBGZNRIXcCHPNgFDa7HLw5lMBia3S1GIsTytGph-OvoXROAluQxbsqnQkxSoruRbHXdPDWIz_7p0zddhbjjXb5-xnnnU6l8AdtfnLprsXwBBPAJK3rMC9b0TLybMw26NkxGYzAZ6r0dCpAcudLQlOOeJuXiu9YVJcDruLd4dc63XcphuqycobJrC9sU-sQXDSZuXbTDow7HoQZNYrEa45sudANVO4QFCv7iAlDvSWtH7piypX_WhEHVvCBKa-8hh5XO-ry0)