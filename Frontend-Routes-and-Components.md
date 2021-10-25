# Frontend Routes and Components

## Component Hierarchy:
```JSX
<Root>
   <HashRouter>
      <Navbar/> // contains Kanary logo; search bar; dropdown "Browse" menu; dropdown "Name" menu to select "Watchlist" or "Logout"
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

// Protected Routes:

- `/movies` // frontpage
  - `MovieIndex`
    - `MovieIndexItem`

- `/movies/:movieId`
  - `MovieShow`

- `/genres` // /subjects
  - `GenreIndex`

- `/genres/:genreId` // /category/:genreId
  - `MovieIndexItem`

- `/user/:userId/watchlist`
  - `WatchlistIndex` // or should this still be `MovieIndex` and `MovieIndexItem`, only styled differently with CSS?
    - `WatchlistIndexItem`

- `/s?query=my%20search%20terms`
  - `Search`

