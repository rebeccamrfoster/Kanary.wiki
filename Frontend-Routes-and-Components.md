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

- `/login`
  - `LoginForm`

- `/signup`
  - `SignupForm`

### `<ProtectedRoute/>`

- `/movies`
  - `MovieIndex` -- movies are organized on page according to genre
    - `MovieIndexItem`

- `/movies/:movieId`
  - `MovieShow`

- `/genres` -- displays names of genres as list, without images or videos
  - `GenreIndex`

- `/genres/:genreId`
  - `MovieIndex` -- reuse MovieIndex component, but with movies associated with given genreId
    - `MovieIndexItem`

- `/user/:userId/watchlists`
  - `MovieIndex` -- reuse MovieIndex component, but with movies associated with given userId
    - `WatchlistIndexItem` -- styling will be different for individual items

- `/search/:query`
  - `MovieIndex` -- reuse MovieIndex component, but with movies whose title, director, or description matches query string
    - `MovieIndexItem`

