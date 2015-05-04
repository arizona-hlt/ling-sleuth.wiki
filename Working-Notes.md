# Needed prior to summer camp:
- ~~Fix division on quiz score (float)~~
- ~~Documentation on what fields in csv need to match up with `quizzes.py` file~~
- ~~Figure out how to explain things better/comment code. :) Wht is the csv doing.  What NEEDS to be in CSV.~~
- ~~Fix quiz submission for blank answer field.~~
- ~~Fix rank upgrade~~
- ~~XP auto applied after quiz submission - another check to determine if leveled/ranked up~~
- past modules should be "greyed" out in the learn.html page. - requires many-to-many db relationship
- Users tied to modules tied to completion - requires many-to-many db relationship
- ~~Display incorrect quiz questions on the results page~~
- Admin interface: change user rank/permissions... (flask-admin?); add "add_admin" function to manage.py.
- Add modules as skills
- ...
- Develop Module Content
- Develop Quiz Content
- Done! :dancer: 

# Not pressing - eventually
- Change hex to int
- Change all mentions of `permissions` to `xp` for consistency (except for module.permissions, which has a distinct meaning from module.xp)
- ~~Quiz generation automatically/Flask form from file (csv/tsv)~~
- Move quiz question validation out of views.py
- Fix refresh/reboot command issue
- Place quiz questions/answers in separate docs (i.e. not all q's in one doc)
