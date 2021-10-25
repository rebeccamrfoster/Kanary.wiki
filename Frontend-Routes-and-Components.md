# Frontend Routes and Components

### Component Hierarchy:
```JSX
<Root>
   <HashRouter>
      <Navbar/> // contains Kanary logo; dropdown "Browse" menu; dropdown "Name" menu to select Watchlist
         // main component is injected here
      <Footer/> // contains logos and links for GitHub, LinkedIn, and portfolio website; personal picture; credits for images/videos
   </HashRouter>
</Root>
```



- `NavBar` will be visible on all routes, containing Logo, dropdown Browse menu, dropdown "Rebecca" menu for Watchlist
- Footer will be visible on all routes

`/`
- `SplashContent`

`/login`
- `SessionForm`

`/logout`
- `SplashContent`

`/frontpage`
- `MovieIndex`
  - `MovieIndexItem`

`/video/name-of-video`
- 

`/subjects`
- `GenreIndex`

`/category/:genreId`
- `MovieIndexItem`

`/user/:userId/watch-list`
- ``

`/s?query=my%20search%20terms`
- ``

