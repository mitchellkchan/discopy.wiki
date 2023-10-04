```javascript
{
    entities: {
        loggedInUser: {
            username: "DemoUser",
            displayName: "demo-lition",
            email: "discopydemo@user.io",
            phoneNumber: "1234567890"
        },
        messages: {
            1: {
                id: 1,
                body: "hello there",
                authorId: 1,
                parentMessageId: 4
            }, 
            2: {
                id: 2,
                body: "general kenobi",
                authorId: 1,
                parentMessageId: 4
            },
            3: {
            },
            4: {
            },
            5: {
            },
            6: {
            },
        },
        friends: {
            1: {
            }, 
            2: {
            },
            3: {
            }
        },
        servers: {
            1: {
            }, 
            2: {
            },
            3: {
            }
        },
        channels: {
            1: {
            }, 
            2: {
            },
            3: {
            },
            4: {
            }
        },
        direct_messages: {
            1: {
            }, 
            2: {
            },
            3: {
            },
            4: {
            }
        },
        channel_messages: {
            1: {
            }, 
            2: {
            },
            3: {
            },
            4: {
            }
        },
        links: {
            1: {
                id: 1,
                linking_user_id: 1,
                linked_user_id: 2,
                type: "friends"
            }, 
            2: {
                id: 2,
                linking_user_id: 1,
                linked_user_id: 2,
                type: "friends"
            }, 
            3: {
                id: 3,
                linking_user_id: 1,
                linked_user_id: 3,
                type: "pending"
            }, 
            4: {
                id: 4,
                linking_user_id: 1,
                linked_user_id: 4,
                type: "blocked"
            }, 
        },
        joined_servers: {
            1: {
            }, 
            2: {
            },
            3: {
            },
            4: {
            }
        },
    },
    ui: {
        loading: true/false,
        modal: true/false
    },
    errors: {
        login: "Login or password is invalid.",
        signUpForm: "Email address already in use."
    },
    session: { currentUserId: 2 }
}
```