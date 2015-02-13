# Domain model

Note: to view UML use [PlantUML Server](http://www.plantuml.com/plantuml/)

```uml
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
Group "1" -- "1..*" Participants : < belongs to
Participant "*" -- "1..*" Voter : are
Group "1" -- "1" Project : creates
Project "1" -- "*" Screenshot : has
Project "1" -- "*" AppBuild : has
```

Note: The diagram below could be outdated from the markup. If you edit this page, please regenerate the image URL.

![PlantUML](http://www.plantuml.com:80/plantuml/png/RP71JiCm38RlUGghHwHDshNY0Xou8Y7jYapgTO4qZkmKCIRUdJJLsZ3jPCl-RF_vOpsgmfuJoTa011meXtIAKs3fCRWVJ8w3-JN6Bl34gcMX_-KdJDIpdAvNBT2py1YXQgldV2CdEVBAlQ0aPrt4aCvLLVY3RAhdEr8hBXQ5-HZsA_rgXIZeaUS15phwdkA0VQNe8SR7qVckCD5ZEh0CEVqYqNdfmVcYT8oH9RrP3fsxE5ACWsRNm6O3pLrJN80M1lmaDRKbDw0ZgfaDkVHsssrkLu_NZDt3EtaElK9YK_NAgdLgbj82va-vsjeiphMGJScAr5mgbQpAi5dS3MQngn1_)