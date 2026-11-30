---
title: campusmapper
date: 2026-11-04
tags:
  - project
  - android
  - java
---
team project built with three classmates for [[ut san antonio|ut san antonio]] cs 3443 (application programming).

[github](https://github.com/gvuzi/campus-mapper)

an offline native android app that turns utsa schedule codes (like "mh 1.2.3") into visual pins on a campus map.

a user enters their name and student id, then adds their courses with a room code. the app parses each room into building, floor, corridor, and room number, then plots a pin for every building they have class in. tapping a pin opens that building's details with the course and exact room. a student list screen lets you switch between everyone who's been registered and open their map.

building names and coordinates load from a bundled `buildings.csv` asset into a hash map at launch, with click handling split into small controller classes to keep the activities thin. the trickiest part was scaling pins across different screen sizes by watching layout dimensions with `viewtreeobserver` and calculating relative offsets against a base map image.
