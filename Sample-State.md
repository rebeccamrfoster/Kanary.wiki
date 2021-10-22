# Sample State

```javascript
{
    entities: {
        // Current user (with id 24) is only user in store
        users: {
            byId: {
                24: {
                    id: 24,
                    name: "Rebecca",
                    email: "rebeccamrfoster@gmail.com",
                    watchlistIds: [1, 2, 3] // is this key-value pair necessary?
                }
            },
            allIds: [24]
        },
        movies: {
            byId: {
                1: {
                    id: 1,
                    title: "Moonlight",
                    year: 2016,
                    duration: 111,
                    description: "Oscar-winner for Best Picture, MOONLIGHT is a moving and transcendent look at three defining chapters in the life of Chiron, a young man growing up in Miami.",
                    director: "Barry Jenkins",
                    genreIds: [1, 2] // need to update schema to reflect that this value is an array
                },
                2: {
                    id: 1,
                    title: "Stonewall Uprising",
                    year: 2010,
                    duration: 83,
                    description: "In the early morning hours of June 28, 1969, police raided the Stonewall Inn, a popular gay bar in the Greenwich Village section of New York City.",
                    director: "David Heilbroner, Kate Davis", // what if a movie has more than one director?
                    genreIds: [1, 3]
                },
                3: {
                    id: 3,
                    title: "I Am Not Your Negro",
                    year: 2016,
                    duration: 94,
                    description: "An Oscar-nominated documentary narrated by Samuel L. Jackson, I AM NOT YOUR NEGRO explores the continued peril America faces from institutionalized racism.",
                    director: "Raoul Peck",
                    genreIds: [2, 3]
                }
            },
            allIds: [1, 2, 3]
        },
        genres: {
            byId: {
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
            allIds: [1, 2, 3]
        }
    },
    ui: {
        loading: false
    }, 
    errors: {
        login: [
            "It looks like this email address is invalid. Please try again.", 
            "The password you've entered is incorrect. Please try again."
        ]
    }, 
    session: {
        currentUserId: 24,
    }
}
```