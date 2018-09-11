```javascript
{
  entities: {
    users: {
      1: {
        id: <ObjectId1>,
        first_name: 'Meenakshi',
        last_name: 'Anand',
        username: 'meenakshi',
        zipcode: 94105,
        image_url: './images/meenakshi.png',
      },
      2: {
        id: <ObjectId2>,
        first_name: 'Swati',
        last_name: 'Shah',
        username: 'swati345',
        zipcode: 94704,
        image_url: './images/swati.png',
      },
      3: {
        id: <ObjectId3>,
        first_name: 'Pink',
        last_name: 'flamingo',
        username: 'pink345',
        zipcode: 94504,
        image_url: './images/pinki.png',
      },
      4: {
        id:<ObjectId4>,
        firstName: 'Blue',
        lastName: 'bird',
        username: 'blue345',
        zipcode: 94705,
        imageUrl: './images/blue.png',
      }
    },
    listings: {
     1: {
      _id:<ObjectId1>
      host_id:<ObjectId2>
      title: 'WindTree Vista',
      description:'WindTree is an awesome retreat perched high on top of the Santa Cruz Mountains in California',
      check_in:'After 2PM', 
      check_out:'Before 11AM',
      cancellation_policy:'Moderate',
      pets_allowed:false,
      terrain:'Mountain',
      price:50,
      capacity:4,
      type:'Camping',
      photos:['https://www.gettyimages.com/photos/flamingo','https://www.gettyimages.com/photos/rabbit'],
      activities: ['Swimming','Trekking'],
      reviews: {
          1: {
           author_id:<ObejectId3>,
           comment: 'Had an awesome time with my brothers!',
           created_at:"12:34:56 05/30/2018", 
           updated_at: "12:36:56 05/30/2018"
           }
      },
      bookings : {
          1: {
           guest_id:<ObejectId3>,
           start_date:06/01/2018,
           end_date:06/03/2018,
           num_guests:3
          }
      }
     }
    }
   },
   errors: {
    login: ["Incorrect username or password"],
    createReview: ["Comment cannot be blank"],
    createBooking: ["Please select proper check-in and check-out dates"]
   },
   isAuthenticated: {
    isAuthenticated: true
   }
 }
 ```