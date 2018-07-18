## Lookups

### School Districts

* districtID guid/char(36)
* name varchar(200)

### Schools

* schoolID guid/char(36)
* districtID guid/char(36)
* name varchar(200)

## Actor Entities

### Surveyors

* surveyorID guid/char(36)
* name varchar(200)

### Students

* studentID guid/char(36)
* schoolID guid/char(36)
* name varchar(200)
* dob datetime/timestamp

## Mappings

### Surveyors -- School Districts

* surveyorID guid
* districtID guid

## Survey Data

TBD