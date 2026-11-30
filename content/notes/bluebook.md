---
title: bluebook
date: 2026-11-05
---
[[ut san antonio| utsa]] bluebook is utsa's public web application to insight students on faculty, course, and departmental information.

--- 
## how 
you are able to search with 3 different parameters.
course subject, faculty, or keyword.

## parameters
**course subject.** drop down list of every subject at utsa.
e.g. `Biology (BIO)`, `Data Science (DS)`, or `Astronomy (AST)`

**faculty.** text search field.

**keyword.** text search field.

## filters
filter by either current courses, all courses, past courses, or future courses.

---
## data
what returns from queries using either **faculty** or **keyword** are tables of data showing 20 rows at a time.

| sem/yr | crn | course | title | instructor | instructor evaluation | textbooks | syllabus | course evaluation |
| ------ | --- | ------ | ----- | ---------- | --------------------- | --------- | -------- | ----------------- |
> fields can be labeled `n/a`, reflecting there is no data available/at this time.

**sem/yr**
`fall (date)` , `spr (sem yr)`, `sum (sem yr)` e.g. `fall 2026, spr 2022`

**crn**
course reference number, unique 5 digit identification number assigned to every specific course and section offered during a given semester. e.g. `23953`

**course**
`subject_code course_num.section_num`  e.g. `ahc 4113.003`

**title**
course title e.g. `history of modern architecture`

**instructor**
`last_name, first_name middle_name` middle name appears if applicable, if not just `last_name, first_name`

**instructor evaluation and course evaluation**
current/future courses shows placeholder dates. e.g. `01/01/2027`
past courses once published to bluebook, shows `rating / 5.0 [x] students responded` e.g. `4.8 / 5.0 16 students responded`

**textbooks**
links to the online campus store showing the textbooks required for that specific course. doesn't show on past courses.

**syllabus**
used to have a link to the pdf of the syllabus, but starting fall 2024 course syllabi is all hosted on [simple syllabus](https://utsa.simplesyllabus.com/en-US/syllabus-library) 



