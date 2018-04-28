# Development Diary [TER]
When we make changes in our project and push them to github then others pull those changes, it sometimes requires more additional steps to apply those changes (migrate, install requirements ...). So the committers, please note your summary of changes and how to apply these changes here.

### Apr 28, 2018 - Alex
* After pull repo do:
1. Delete your database (db.sqlite3)
2. `$ python3 manage.py makemigrations (to be sure)`
3. `$ python3 manage.py migrate`
4. `$ python3 manage.py loaddata backend/fixtures/database.json`

* Championship development completed

### Apr 27, 2018 - Alex
* Disable point gain in versus mode

* Enable add code via a file from player's computer

### Apr 20 to 26, 2018 - Alex
* Standard tank for all players

* Ranking display

* Choose a player to challenge him

* Choose a player to train

* Bug fix

### Apr 19, 2018 - Alex
* Update of the graphic charter (2)

* Bug fix

### Apr 16 to 17, 2018 - Alex
* Update of the graphic charter (1)

* Update of the framework version