# Sample State

```javascript
{
    entities: {
        // Current user (with id 24) is only user in store
        users: {
            by_id: {
                24: {
                    id: 24,
                    name: "Rebecca",
                    email: "rebeccamrfoster@gmail.com",
                    watchlist_ids: [1, 2, 3]
                }
            },
            all_ids: [24]
        },
        movies: {
            by_id: {
                1: {
                    id: 1,
                    title: "Moonlight",
                    year: 2016,
                    duration: 111,
                    description: "Oscar-winner for Best Picture, MOONLIGHT is a moving and transcendent look at three defining chapters in the life of Chiron, a young man growing up in Miami.",
                    director: "Barry Jenkins",
                    genre_ids: [1, 2]
                },
                2: {
                    id: 1,
                    title: "Stonewall Uprising",
                    year: 2010,
                    duration: 83,
                    description: "In the early morning hours of June 28, 1969, police raided the Stonewall Inn, a popular gay bar in the Greenwich Village section of New York City.",
                    director: "David Heilbroner, Kate Davis", // what if a movie has more than one director?
                    genre_ids: [1, 3]
                },
                3: {
                    id: 3,
                    title: "I Am Not Your Negro",
                    year: 2016,
                    duration: 94,
                    description: "An Oscar-nominated documentary narrated by Samuel L. Jackson, I AM NOT YOUR NEGRO explores the continued peril America faces from institutionalized racism.",
                    director: "Raoul Peck",
                    genre_ids: [2, 3]
                }
            },
            all_ids: [1, 2, 3]
        },
        genres: {
            by_id: {
                1: {
                    id: 1,
                    name: "LGBTQ Cinema"
                },
                2: {
                    id: 2,
                    name: "Ethnicity & Identity"
                },
                3: {
                    id: 3,
                    name: "Historical Perspectives"
                }
            },
            all_ids: [1, 2, 3]
        }
    },
    ui: {
        loading: false
    }, 
    errors: {
        email: [
            "It looks like this email address is invalid. Please try again.", 
            "The password you've entered is incorrect. Please try again."
        ]
    }, 
    session: {
        currentUserId: 24,
    }
}
```