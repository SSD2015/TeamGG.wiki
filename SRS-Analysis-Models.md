# Domain model

Note: to view UML use [PlantUML Server](http://www.plantuml.com/plantuml/)

```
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

Voter "1" -- "*" Vote : makes
VoteCategory "1" -- "*" Vote : has
Vote "1" -- "1" Project : for

Group "1" -- "1..*" Participant : < belongs to
Participant "1" -- "1" Voter : are
Group "1" -- "1" Project : creates
Project "1" -- "*" Screenshot : has
Project "1" -- "*" AppBuild : has
```

Note: The diagram below could be outdated from the markup. If you edit this page, please regenerate the image URL.

![PlantUML](http://www.plantuml.com:80/plantuml/png/RP51JyCm38Nl-HLMZqYRnBNY0Xou8Y5nHIRrka0QHqwA61F_7JVHkZ3jz2Bxi_twQZsc1A-SIOu68E14AlaG5s4PCRWVp8w3-JN6hl329ij2_ykFc6baELokMg4duJb2qqwUzOO-LFdCFQDaPrt4a8zDLVY3R6xd1qfMN2mEzHYEP_h52b58Uwu3BWpqlUY4O-FeFiQ7sVcXCD5Zth5C-lmYINNfpldYT8wH9RzP3eCx9LA2W-wsWyq6kfkkf00zJFX9oRIHN87sM96rfNBwn1xKXp4rhxM_tUfqaurYT_1EdiEO8BDfMytIwh87rFzriR6zg7cfsMHEbSPnasNrVOLPaop47m00)