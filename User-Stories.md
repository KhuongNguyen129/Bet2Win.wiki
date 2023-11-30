# USERS
* Sign Up 
   * As an unregistered and unauthorized user, be able to sign up for the website via a sign-up form.
      * I would like to be able to enter my first name, last name, email address, password, balance on a clearly laid out form.
      * I would like the website to log me in upon successful completion of the sign-up form, so that I can seamlessly access the site's 
         functionality
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my 
         password).

* Log In
   * As a registered and unauthorized user, be able to log in to the website via a log-in form.
      * I would like to be able to enter my email and password on a clearly laid out form.
      * I would like the website to log me in upon successful completion of the lob-up form.
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my 
         password).

* Demo User
   * As an unregistered and unauthorized user, I would like an easy way to allow me to visit the site as a guest without signing up.
      * I can click on a Demo User button to log me in and allow me access as a normal user so that I can test the site's features and 
        functionality without needing to stop and enter credentials.

* Sign Out
   * As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
      * I can log out of my account and be redirected to the landing page so that I can easily log out to keep my information secure.


# Games

* Create a game
   * As a logged in verified shop account, I want to be able to create a new game.
      * I would like to be able to enter game name, description, spread, total, money_line, owner, min_bet, max_bet on a clearly laid out 
         form, so that my games will show up.

* Viewing all the games
   * As a logged in or logged out user, I want to be able to view a selection of all the games that I created.
   * When I'm on the /games page:
      * I can view most closest games, so that I can choose and decide which games i want to bet.
   * When I'm on the /games/:id page:
      * I can view the content of the specific game

* Updating Game
   * As a logged in user with the game owner status, I want to be able to edit my game.
   * When I'm on the /game/current pages:
      * I can click "update" to make changes to the games I have listed.

* Deleting Game
   * As a logged in user with the game owner status, I want to be able to delete my game by clicking a Delete button.
   * When I'm on the /game/current pages:
      * I can click "Delete" to permanently delete a games I have listed.

# Bets
* Create Bets
   * Create bet for a specific game
      * As a logged in user, I want to be able to create a bets on a specific game.
      * When I'm on the /games/:id page:
         * I would like to be able put money down for that game by fill out the input field and click the button Bet

* Viewing all bets that I made
   * When I'm on the /games/:id page:
      * As a logged in, I want to be able to view all the bet that I made.

* Updating Bet
   * When I'm on the /games/:id pages:
      * Time before the game:
         * I can click "update" to make changes to the bet on the game I have made.
      * Time pasted the game:
         * cant disable the update button


* Deleting a bet for a specific game
   * As a logged in user that has bet and when I'm on the /games/:id pages:
      * I can click "Delete" button to delete a bet I have posted.

# Comments
* Create comments
   * As a logged in user, I want to be able to create a comment on a specific game.
   * When I'm on the /games/:id page:
      * I would like to be able to leave a feedback so that others may be able to see how is this game be.

* Viewing all comments
   * As a logged in or logged out user, I want to be able to view all the comment for a specific game.
   * When I'm on the /games/:id page:
      * I can view up to the 5 most recent comments, so that I can decide if I want to watch this game.

* Updating a comments
   * As a logged in user that has left a comment for a game, I want to be able to edit my comment by clicking an Edit button.
   * When I'm on the /games/:id pages:
      * I can click "Edit" to make permanent changes to the comment I have posted.

* Deleting a comment
   * As a logged in user that has left a comment for a game, I want to be able to delete my comments by clicking a Delete button.
   * When I'm on the /games/:id pages:
      I can click "Delete" button to permanently delete a comments I have posted.

# Favorite_team

* Create a favorite team
   * As a logged in, I want to be able to create a list of favorite team.
      * I would like to be able to enter team name, node user_id on a clearly laid out form, so that my favorite games will show up.

* Viewing all the favorite team games
   * As a logged in, I want to be able to view a selection of all the favorite games that I created.
   * When I'm on the /favorite_team page:
      * I can view the content of the favorite team game

* Updating a favorite team
   * As a logged in, I want to be able to edit node for my favorite team.
   * When I'm on the /favorite_team/current pages:
      * I can click "update" to make changes to the node of my favorite team.

* Deleting a favorite team
   * As a logged in user, I want to be able to delete my favorite team by clicking a Delete button.
   * When I'm on the /game/current pages:
      * I can click "Delete" to permanently delete a favorite team I have listed.

# Search
   * I want to search for team based on certain criteria, so that I can quickly find that team information.


# user_profile
   * Able to log in with google account
