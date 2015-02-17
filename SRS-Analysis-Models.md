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

![PlantUML](http://www.plantuml.com:80/plantuml/png/TP6nRW8n38PdyXJMTQi4QgKke2x0m8g4rBLoxyoHSXT7JcXBKT-zvYAEG6aMH_ON-_UVZQq8GYGXZdjF9cojyoZOGjbW270mWncMsrfuvwevDoomn8OMGkJCO2h2dobxzwHdF5QSfI99oPKNw-e4_nYJMhwmZZiO08SjQUZc0h3KwEmtHijNy94D9GjTfkSOgMRPNxVgeOMAzf2LGyCwGoyQ-SmjKQ8jhKSN3rbM-9tAcB-lA9HYVQTGXs5zfbVbSScmuVJ0keg-Zh75EbCqzNwsiqtLCRx1k6PfzVf14bBJjMqwfJllMU9hoQwobuvCgzQwNfIcEp-XU2nWE8JYlkZCWGcqkALWSgTkG1jCI5_ISDfy0YhFc6HZNn-Dz7LccMBFy4ODkpf0P9ENYeVHwDmt2Pq0wazUDSs7gfEgDvXJ9XETkPoats1wZnFHsPNNq-G9g3_k-3b_WBEIVv4BKq-Ahx1iOHj-0G00)