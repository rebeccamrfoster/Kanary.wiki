# MVP List

Kanary is a clone of Kanopy. Intended for use in an educational setting, Kanary is a video streaming service that provides access to documentaries and independent films with a unique social, cultural, or political impact.

### 1. Hosting on Heroku (1/2 day)

### 2. User authentication (1 day)
- Users can create a new account
- Users can log in with an existing account
- Users can log in with a Demo account
- Users cannot access website features without logging in (e.g., Genre, Adding to My Watchlist, Video Playback, Search)
- Appropriate error messages are displayed when the user provides incorrect credentials

### 3. Genre (2 days)
- Upon logging in, films are organized by genre on the film index page
- Films are displayed in rows like conveyor belts - clicking an arrow on either side of the row causes the row to shift and a new selection of films to appear
- Clicking on any genre header redirects to a new page containing a list of films within that genre
- Each film's title appears directly below its thumbnail
- When hovering over a particular film:
  - A short description appears over the thumbnail
  - Users can click "Watch" or anywhere else on the thumbnail, opening the film's show page where users can proceed to watch it
  - Users can click "+ My List" to add the film to their Watchlist

### 4. My Watchlist (CRUD) (2 days)
- When hovering over a particular film on the film index page, users can click "+ My List" to add it to their Watchlist
- When the film's show page is opened, users can click "+ My List" to add it to their Watchlist
- Users can click on "My Watchlist" from any page on the website to view the list of films on their Watchlist
- Each film is displayed on its own row with the thumbnail, title, description, and two buttons:
  - Clicking "Watch Now" opens the film's show page
  - Clicking "Remove" deletes the film from the user's Watchlist

### 5. Video Playback (2 days)
- Upon opening a particular film's show page, users can click play on the thumbnail to begin watching the film
- The film's show page displays its thumbnail, title, description, running time, year, filmmakers/director, and subject/genre

### 6. Search (2 days)
- From any page, users can type in the search bar at the top of the screen to search films by genre, title, or director
- From any page, users can select a genre from a dropdown menu at the top of the screen, which redirects to a new page containing a list of films within that genre

### 7. Production README (1/2 day)

# BONUS

### _Bonus_: Time Passed Since Adding to WatchList
- Each film on the Watchlist is displayed with a timestamp that indicates how many days ago the film was added to the Watchlist
### _Bonus_: Film Conveyer Belt on Landing Page
- Users who have not yet logged in can scroll down to see two conveyer belt rows of un-clickable films
### _Bonus_: Share
- Upon opening a particular film in its show page, logged in users can click "Share" and copy the provided link to share the film
### _Bonus_: Ratings
- Logged in users can rate films on a 5-point scale
