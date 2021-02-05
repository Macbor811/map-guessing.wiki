# Map-Guessing Documentation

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
















