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

![PlantUML](http://www.plantuml.com:80/plantuml/png/TP6nJiGm38RtF8NL4UbEOgrO3WPM92HMPD9SBz36KP8YZXFlZjkegLkEoP7zsVxzHtSO8xnGCk6Y01psXaCw-p5GQD7PRqoMdFfHIXTuPAEcODRf1qocfN3UZYhGOw31WoZ7ZdW7FpZImZrXI5PRZovTH3RGkz59zZScwc3zf92NORlGppeOu-A9SeDrZVaQOu-jK7Jm_dwmNJCnliDqfD3pyzE4c8SURJSf7Roda5urkSQk7JaqlNL55ASdFw6whM2tW-gccio16dhyC559fwv09yn8AN6OBw-1vIcLRIpr_PwxXMMCtS6RwSYr4H8fMH93iyeQaBznCr5kP1jPR5HpHYWM5cVTLvXYS2OchsGzRww1pN7Zp_m15YN_8Yj7PyKRJ1niuoy0)