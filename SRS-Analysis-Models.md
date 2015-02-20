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

## Relational model
### Group table
Name    | Type | Note
--------|------|------
id      | int PRIMARY KEY AUTO_INCREMENT | 
name    | varchar(255) | 
number  | tinyint NULL | Group number (like 1, 2, 3). It might be changed so we doesn't store it in the primary key

### Project table

Name    | Type | Note
--------|------|------
id      | int PRIMARY KEY AUTO_INCREMENT | 
name    | varchar(255) | 
group_id | int | Foreign key to `group` table
description | text DEFAULT "" | I think the application should set like 250 maximum length but text type is used to support possible requirement changes
logo    | varchar(255) DEFAULT "" | Path to the image file

### User table

Name    | Type | Note
--------|------|------
id      | int PRIMARY_KEY AUTO_INCREMENT | 
username | varchar(255) | For KU login use `b5...@ku.ac.th`, otherwise it is username without @...
password | varchar(255) | For KU login the password is **NOT** stored. Otherwise it **MUST** be hashed ([scrypt](https://github.com/wg/scrypt)?).
type    | tinyint | 0=voter, 1=instructor, 2=organizer. (2 can do everything 1 can, 1 can do everything 0 can but not vice-versa)
name    | varchar(255) NULL DEFAULT NULL | Human name (eg. Manatsawin instead of b5610545757)
organization | varchar(255) NULL | Their organization. Not parsed by application
group_id | int NULL DEFAULT NULL | Foreign key to `group`. Can be null if user does not belongs to any group. Having a group make user type 0 able to access group backoffice

Organizer can allow students access beforehand by adding their usernames into this table.

### Token table

**Note:** If Play framework has good session system it can be used instead of this

Name    | Type | Note
--------|------|------
id      | varchar(255) PRIMARY_KEY | Generated randomly
user_id | int  | Foreign key to `user` table

### VoteCategory table

Name    | Type | Note
--------|------|------
id      | int PRIMARY_KEY AUTO_INCREMENT |
name    | varchar(255) | 
type    | tinyint | 0=best of, 1=star

### Configuration table

Name    | Type | Note
--------|------|------
key     | varchar(255) PRIMARY_KEY |
value   | text NULL |

Example of configuration keys: `allow_voting`, `announcement`, `allow_group_edit`

### Vote table

Name    | Type | Note
--------|------|------
id      | int PRIMARY_KEY AUTO_INCREMENT |
category_id | int | Foreign key to `vote_category` table
user_id | int | Foreign key to `user` table
project_id | int | Foreign key to `project` table
score   | int DEFAULT 1 | For best of vote it is always 1

### Additional tables

These additional tables may or may not be used:

- Screenshots
- AppBuild

If you need it, please design it or ask @whs to make one.