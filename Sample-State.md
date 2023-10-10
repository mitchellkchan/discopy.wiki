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
                aboutMe: "Hi I'm Tom",
                status: "Online",
                customStatus: "Join my channel!"
            }
        },
        servers: {
            1: {
                id: 1,
                name: "Big Hero 6 Fan Club", 
                creatorId: 2,
                public: true 
            }, 
            2: {
                id: 2,
                name: "Myspace", 
                creatorId: 3,
                public: true 
            }
        },
        channels: {
            1: {
                id: 1,
                serverId: 1,
                name: "Missions"
            }, 
            2: {
                id: 2,
                serverId: 1,
                name: "Armor-Designs"
            },
            3: {
                id: 3,
                serverId: 2,
                name: "Toms-Channel"
            }
        },
        messages: {
            1: {
                id: 1,
                body: "Hello there",
                authorId: 1,
                parentMessageId: null,
                sendableId: 1,
                sendableType: "directMessage",
                createdAt: "2023-10-04T17:06:02.872Z"
            }, 
            2: {
                id: 2,
                body: "Hello, I am Baymax. Your personal healthcare companion.",
                authorId: 2,
                parentMessageId: null,
                sendableId: 1,
                sendableType: "directMessage",
                createdAt: "2023-10-04T17:07:02.872Z"
            },
            3: {
                id: 3,
                body: "Here's a lollipop.",
                authorId: 2,
                parentMessageId: null,
                sendableId: 1,
                sendableType: "directMessage",
                createdAt: "2023-10-04T17:08:02.872Z"
            },
            4: {
                id: 4,
                body: "Welcome to Tom's Channel!",
                authorId: 3,
                parentMessageId: null,
                sendableId: 3,
                sendableType: "channel",
                createdAt: "2023-10-05T17:08:02.872Z"
            }
        },
        directMessages: {
            1: {
                id: 1,
                firstUserId: 1,
                secondUserId: 2
            }
        },
        links: {
            1: {
                id: 1,
                linkingUserId: 1,
                linkedUserId: 2,
                type: "Friends"
            }, 
            2: {
                id: 2,
                linkingUserId: 2,
                linkedUserId: 3,
                type: "Pending"
            }
        },
    },
    ui: {
        loading: true/false,
        modal: true/false
    },
    errors: {
        login: ["Login or password is invalid."],
        signup: ["Email address already in use."]
    },
    session: { currentUserId: 2 }
}
```