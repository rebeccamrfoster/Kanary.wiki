# Frontend Routes and Components

## Component Hierarchy:
```JSX
<Root>
   <HashRouter>
      <Navbar> // contains Kanary logo; search bar; dropdown "Browse" menu; dropdown "Name" menu to select "Watchlist" or "Logout"
         <NavLink to="/"/> // Kanary logo
         <SearchBar/>      // search by title or director
         <Browse/>         // dropdown menu with Genres
         <Options/>        // dropdown menu with options to navigate to "Watchlist" or "Logout"
      </Navbar>
      // main component is injected here
      <Footer/> // contains logos and links for GitHub, LinkedIn, and portfolio website; personal picture; credits for images/videos
   </HashRouter>
</Root>
```

## Frontend Routes:

- `/`
  - `SplashContent`

- `/logout`
  - `SplashContent`

- `/login`
  - `SessionForm`

- `/signup`
  - `SessionForm`

- `/frontpage`
  - `MovieIndex`
    - `MovieIndexItem`

- `/video/name-of-video` /movie/:movieId
  - `MovieShow`

- `/subjects`
  - `GenreIndex`

- `/category/:genreId`
  - `MovieIndexItem`

- `/user/:userId/watchlist`
  - `WatchlistIndex` // or should this still be `MovieIndex` and `MovieIndexItem`, only styled differently with CSS?
    - `WatchlistIndexItem`

- `/s?query=my%20search%20terms`
  - ``

