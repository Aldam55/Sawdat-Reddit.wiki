```js
store = {
    session: {},

    communities: {
        allCommunities: {
            [communityId]: {
                communityData
            }
        },
        singleCommunity: {
            communityData,
            Owner: {
                ownerData,
            },
            Posts: []
        }
    },

    posts: {
        community: {
            [postId]: {
                postData,
                Owner: {
                    ownerData
                },
            }
        },
        allPosts: {
            [postId]: {
                postData,
                Owner: {
                    ownerData
                },
                Community: {
                    communityData
                }
            },
        },
        user: {
            [postId]: {
                postData
            }
        }
    },
}
```