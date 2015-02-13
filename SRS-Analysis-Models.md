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

![PlantUML](http://www.plantuml.com:80/plantuml/png/RP6nJiGm38RtF8NL4UbEOgrOW84L2OaLcTJj1T8uSbB4SUBTSLEr5qutsR8_st_-UEepP0Pnmo53vuHiTXoCiHvJWbVE92S3470a3VaOvy0oO70_MD3V6fxPP5deV_aHCmqinyjL6_GaF4Mesicptj148v-vPvJih8iOygcg2d-ey7g-esJ5nQ9GZ-5mfb-i48Lqu6N0XOw-vpZYK2cwZ_5XShuhJFIOUvPHqo-Ij2pjdIzAfnXPyflbqBdLaM8SDBSDx7RGt3J51MXXn4zAfhRa2dJ01TbQ6jOdjg0wZ5dyslhxlKvNtYXs1-_aEGn9lzVKhMhfeh85rF-ws5XVLBzKR39hfL9SURdeli9iJXRY3m00)