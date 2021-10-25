# Frontend Routes and Components

### Component Hierarchy:
```JSX
<Root>
   <HashRouter>
      <Navbar/> // contains Kanary logo; dropdown "Browse" menu; dropdown "Name" menu to select "Watchlist" or "Logout"
      // main component is injected here
      <Footer/> // contains logos and links for GitHub, LinkedIn, and portfolio website; personal picture; credits for images/videos
   </HashRouter>
</Root>
```

# Frontend Routes:
<Route path="/red" component={ Red } />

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

- `/video/name-of-video`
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

