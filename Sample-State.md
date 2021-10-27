# Sample State

```javascript
{
    entities: {
        users: {
            24: {
                id: 24,
                name: "Rebecca Foster",
                email: "rebeccamrfoster@gmail.com",
                movieIds: [3]
            },
            60: {
                id: 60,
                name: "Andrea Ryan",
                email: "andrearyan@hotmail.com",
                movieIds: [1, 2]
            }
        },
        movies: {
            1: {
                id: 1,
                title: "Moonlight",
                year: 2016,
                duration: 111,
                description: "Oscar-winner for Best Picture, MOONLIGHT is a moving and transcendent look at three defining chapters in the life of Chiron, a young man growing up in Miami.",
                director: "Barry Jenkins",
                genreIds: [1, 2]
            },
            2: {
                id: 1,
                title: "Stonewall Uprising",
                year: 2010,
                duration: 83,
                description: "In the early morning hours of June 28, 1969, police raided the Stonewall Inn, a popular gay bar in the Greenwich Village section of New York City.",
                director: "David Heilbroner, Kate Davis", // What if a movie has more than one director? ["David Heilbroner", "Kate Davis"]
                genreIds: [1]
            },
            3: {
                id: 3,
                title: "I Am Not Your Negro",
                year: 2016,
                duration: 94,
                description: "An Oscar-nominated documentary narrated by Samuel L. Jackson, I AM NOT YOUR NEGRO explores the continued peril America faces from institutionalized racism.",
                director: "Raoul Peck",
                genreIds: [2]
            }
        },
        genres: {
            1: {
                id: 1,
                name: "LGBTQ Cinema",
                movieIds: [1, 2]
            },
            2: {
                id: 2,
                name: "Ethnicity & Identity",
                movieIds: [1, 3]
            },
            3: {
                id: 3,
                name: "Historical Perspectives",
                movieIds: [2]
            }
        },
        moviegenres: { // joins table between movies and genres
            1: {
                id: 1,
                movie_id: 1, // Moonlight
                genre_id: 1  // LGBTQ Cinema
            },
            2: {
                id: 2,
                movie_id: 1, // Moonlight
                genre_id: 2  // Ethnicity & Identity
            },
            3: {
                id: 3,
                movie_id: 3, // I Am Not Your Negro
                genre_id: 2  // Ethnicity & Identity
            }
        },
        watchlists: { // joins table between users and movies
            1: {
                id: 1,
                user_id: 24, // Rebecca
                movie_id: 3  // I Am Not Your Negro
            },
            2: {
                id: 2,
                user_id: 60, // Andrea
                movie_id: 1  // Moonlight
            },
            3: {
                id: 3,
                user_id: 60, // Andrea
                movie_id: 2  // Stonewall Uprising
            }
        }
    },
    ui: {
        loading: false
    },
    errors: {
        session: ["The email or password you've entered is incorrect. Please try again."]
    },
    session: {
        currentUserId: 24,
    }
}
```

## Associations:
### User model:
    user has_many watchlists

    user has_many movies through watchlists
### Movie model:
    movie has_many watchlists
    movie has_many moviegenres

    movie has_many genres through moviegenres
    movie has_many users through watchlists // not necessary
### Genre model:
    genre has_many moviegenres

    has_many movies through moviegenres
### Moviegenre model:
    moviegenre belongs_to movie
    moviegenre belongs_to genre
### Watchlist model:
    watchlist belongs_to user
    watchlist belongs_to movie
