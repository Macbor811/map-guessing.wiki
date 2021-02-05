# Map-Guessing
Web game created in Flask.

## Project requirements
* Flask~=1.1.2
* SQLAlchemy~=1.3.22
* Pillow~=8.0.1
* geotiler~=0.14.4
* numpy~=1.19.3
* opencv-python~=4.4.0.46
* numpy~=1.19.3
* geopy~=2.1.0
* matplotlib~=3.3.3

## Endpoints

### Index
Route: '/'  
Methods: GET  
Authorized: yes  

Main page containing navigation to all important parts of the website and a leaderboard.


### Login
Route: '/login'  
Methods: GET, POST  
Authorized: no  

**GET**  
Page containing a login form and a link to registration page.

**POST**  
Form parameters: 'username', 'password'

Checks parameters against users database and redirects to index page in case of success or login page in case of incorrect parameters.


### Register
Route: '/register'  
Methods: GET, POST  
Authorized: no  

**GET**  
Page containing a user registration form.

**POST**  
Form parameters: 'username', 'password'

Tries to create user with supplied parameters and redirects to login page in case of success or register page in case of registration failure.


### Logout
Route: '/logout'  
Methods: GET  
Authorized: yes  

Clears current session and redirects to login page.


### Game
Route: '/game'  
Methods: GET  
Authorized: yes  

Creates a new game session or resumes current one. Redirects to current round page or shows game result in case of a finished game.


### Game settings
Route: '/game-settings'  
Methods: GET, POST  
Authorized: yes  

**GET**  
Page containing a form allowing users to customize a game session.

**POST**  
Form parameters: 'zoom', 'roundsCount', 'labelsEnabled', 'timeLimit'

Inserts submitted parameters into session and redirects to game page to create a game.


### Round
Route: '/round/\<int:nr\>'  
Methods: GET, POST  
Authorized: yes  

**GET**  
Route parameters: nr  

Page representing a single round of the game. Contains a random map fragment and a map allowing user to place their guess.

**POST**  
Form parameters: 'selectedCoords'  

Submits coordinates guessed by user and redirects to round result page.


### Round result
Route: '/round/\<int:nr\>/result'  
Methods: GET
Authorized: yes  

Route parameters: nr  

Page showing the actual location of the random map fragment and the guessed location picked by user, and the distance between them as a score.

