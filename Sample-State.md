```javascript
{
    entities: {
        currentUser: {
            id: 2,
            username: "DemoUser",
            displayName: "demo-lition",
            email: "discopydemo@user.io",
            phoneNumber: "1234567890",
            avatar: "https://funko.com/dw/image/v2/BGTS_PRD/on/demandware.static/-/Sites-funko-master-catalog/default/dw9f3e00d3/images/funko/66312-1.png?sw=800&sh=800",
            aboutMe: "On a scale of one to ten, how would you rate your pain?",
            status: "Online",
            customStatus: "I have some concerns."
        },
        users: {
            1: {
                id: 1,
                username: "mitchibonbon",
                displayName: "mitchibonbon",
                avatar: "",
                status: "Offline",
                customStatus: "They don't think it be like it is, but it do"
            },
            3: {
                id: 3,
                username: "myspacetom",
                displayName: "Tom",
                avatar: "https://pbs.twimg.com/profile_images/1237550450/mstom_400x400.jpg",
                aboutMe: "Hi I'm Tom"
                status: "Online",
                customStatus: "Join my channel!"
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
                linking_user_id: 2,
                linked_user_id: 3,
                type: "pending"
            }
        },
        messages: {
            1: {
                id: 1,
                body: "Hello there",
                authorId: 1,
                parentMessageId: null,
                createdAt: "2023-10-04T17:06:02.872Z"
            }, 
            2: {
                id: 2,
                body: "Hello, I am Baymax. Your personal healthcare companion.",
                authorId: 2,
                parentMessageId: null,
                createdAt: "2023-10-04T17:07:02.872Z"
            },
            3: {
                id: 3,
                body: "Here's a lollipop.",
                authorId: 2,
                parentMessageId: null,
                createdAt: "2023-10-04T17:08:02.872Z"
            },
            4: {
                id: 4,
                body: "Welcome to Tom's Channel!",
                authorId: 3,
                parentMessageId: null,
                createdAt: "2023-10-05T17:08:02.872Z"
            }
        },
        servers: {
            1: {
                id: 1,
                name: "Big Hero 6 Fan Club", 
                creator_id: 2,
                public: true 
            }, 
            2: {
                id: 2,
                name: "Myspace", 
                creator_id: 3,
                public: true 
            }
        },
        channels: {
            1: {
                id: 1,
                server_id: 1,
                name: "Missions"
            }, 
            2: {
                id: 2,
                server_id: 1,
                name: "Armor-Designs"
            },
            3: {
                id: 3,
                server_id: 2,
                name: "Toms-Channel"
            }
        },
        direct_messages: {
            1: {
                id: 1,
                sent_message_id: 1,
                receipient_id: 2
            }, 
            2: {
                id: 2
                sent_message_id: 2,
                receipient_id: 1
            },
            3: {
                id: 3
                sent_message_id: 3,
                receipient_id: 1
            }
        },
        channel_messages: {
            1: {
                id: 1,
                sent_message_id: 4,
                channel_id: 3
            }
        },
        joined_servers: {
            1: {
                id: 1,
                server_id: 1,
                user_id: 2
            }, 
            2: {
                id: 2,
                server_id: 2,
                user_id: 2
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