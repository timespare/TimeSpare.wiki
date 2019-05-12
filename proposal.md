# TimeSpare

## Sample State

```javascript
{
    entitities:{
        user:{
            id: 1,
            username:"dragonfruit123",
            background: "imsupercool",
            imgUrl:"somecrazylongurlorsomethinglikethat"
        },
        listings:{
            2: {
                id: 2,
                creatorId: 1,
                beginTime:"2019-05-22T15:00:00.000Z",
                endTime:"2019-05-22T17:00:00.000Z",
                description:"I can teach K-12 kids how to solve math problems using a piano. ",
                tags:["education","math","piano"],
                creatorImgUrl:"supercrazylongurlissuperlong"
            }
        },
        bookings:{
            5: {
                id: 5,
                creatorId: 19,
                beginTime:"2019-05-22T15:00:00.000Z",
                endTime:"2019-05-22T17:00:00.000Z",
                description:"I can teach K-12 kids how to solve math problems using a piano too. ",
                tags:["education","math","piano"],
                creatorImgUrl:"anothersupercrazylongurlthatislong"
            }
        },
        timeSlots:[
            {
                beginTime:870,
                endTime: 990,
                description:"I can teach you how to sing in 10 sessions!",
                tags:["music"]
            },
            {
                beginTime:120,
                endTime: 180,
                description:"Sick of vacuuming your house? I can vacuum for you!",
                tags:["cleaning"]
            }
        ]
    },

    errors:{
        session:["Invalid credentials"],
        listings: ["Unable to create this listing."],
        bookings:[]

    },
    session:{
        currentUserId: 1
    }
}

```

## Frontend Routes

- `/` splash page
- `/login` & `/signup` - user auth
- `/listings/create` - listing create form
- `/listings/:listingId` - listing detail page
- `/profile` - user's profile page

## Backend Routes

- `/api/users`
- `/api/listings`
- `/api/bookings`

## MVP list

tba
