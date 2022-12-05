store = {
    session: {},
    spots: {
        spotId: {
            spotData,
        }
    }
    reviews: {
        spotReviews: [
            {
             reviewId: {
                  reviewData,
                  User: {userData for who reviewed},
             },
            },
        ],
       userReviews: {
             reviewId: {
                  reviewData,
                  User: {userData for current user's reviews},
             },
       }, 
    },
},