~~~~~
{  
    entities: {
        users: {
            1: {
                id: 1,
                email: "testing@gmail.com",
                first_name: "Rayoo",
                last_name: "Woo",
                gender: "male",
                profile_pic_id: 1,
                cover_pic_id: 3,
                location_id: 1,
                workplace_id: 1,
                education_id: 1,
                birth_date = null
            }, 
            2: {
                id: 2,
                email: "testing2@gmail.com",
                first_name: "John",
                last_name: "Doe",
                gender: "female",
                profile_pic_id: 2,
                cover_pic_id: 4,
                location_id: 2,
                workplace_id: 2,
                education_id: 2,
                birth_date = "2010-10-18"
            }, 
        },
        photos: {
            1: {
                id: 1,
                user_id: 1,
                url: "some_image_url"
            },
            2: {
                id: 2,
                user_id: 2,
                url: "www.google.com"
            }
        },
        workplaces: {
            1: {
                id: 1,
                name: "App Academy"
            },
            2: {
                id: 2,
                name: "Random Startup"
            },
        },
        educations: {
            1: {
                id: 1,
                name: "UC Berkeley"
            },
            2: {
                id: 2,
                name: "NYU"
            },
        },
        locations: {
            1: {
                id: 1,
                name: "Berkeley"
            },
            2: {
                id: 2,
                name: "New York"
            },
        },
        posts: {
            1: {
                id: 1,
                body: "Testing. This is the first post.",
                author_id: 2,
                user_id: 1,
                text: true,
                comment_ids: [1, 2, 3],
                post_like_ids: [2, 3, 4]
            },
            2: {
                id: 2,
                body: "random_url.com/aiowoeithwo?woeit=aoewitweoi/",
                author_id: 1,
                user_id: 2,
                text: false,
                comment_ids: [4],
                post_like_ids: [5]
            }
        },
        comments: {
            1: {
                id: 1,
                body: "Commenting on the first post.",
                author_id: 3,
                post_id: 1,
                parent_comment_id: null,
                child_comment_ids: [2, 3],
                comment_like_ids: [5, 6]
            }
        },
    },
    ui: {
        loading: true / false
    },
    errors: {
        login: ["invalid username / password"],
            signup: ["username already taken"],
                posts: ["post body cannot be empty"]
    },
    session: {
    }
}
~~~~