# Frontend Routes and Components

## Component Hierarchy:
```JSX
<Root>
   <Provider>
      <HashRouter>
         <App>
            <Navbar/> // contains Kanary logo; search bar; dropdown "Browse" menu; dropdown "Name" menu to select "Watchlist" or "Logout"
            <Switch>
               // main component is injected here
            </Switch>
            <Footer/> // contains logos and links for GitHub, LinkedIn, and portfolio website; personal picture; credits for images/videos
         </App>
      </HashRouter>
   <Provider>
</Root>
```

## Frontend Routes:

### `<AuthRoute/>`

- `/`
  - `Splash`

- `/logout`
  - `Splash`

- `/login`
  - `SessionForm`

- `/signup`
  - `SessionForm`

### `<ProtectedRoute/>`

- `/movies`
  - `MovieIndex`
    - `MovieIndexItem`

- `/movies/:movieId`
  - `MovieShow`

- `/genres` -- displays names genres as list across screen, without images or videos
  - `GenreIndex`

- `/genres/:genreId`
  - `MovieIndex` -- reuse MovieIndex component, but with conditional logic that movie id and genre id are associated in moviegenres table
  - `MovieIndexItem`

- `/user/:userId/watchlists`
  - `WatchlistIndex` // or should this still be `MovieIndex` and `MovieIndexItem`, only styled differently with CSS?
    - `WatchlistIndexItem`

- `/search/:query`
  - `SearchResults`

