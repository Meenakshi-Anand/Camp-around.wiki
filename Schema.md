### **Users**

```javascript
{
  first_name: {
     type: String,
     required: true
   },
  last_name: {
     type: String,
     required: true
   },
  username: {
     type: String,
     required: true,
     unique: true
  }, 
  password: {
    type: String,
    required: true
  },
  zipcode: {
    type: Number,
    required: true
  },
   image_url: {
    type: String,
    required: true
  }
}
```
### **Listings**

```javascript
{
  host_id:{
     type: Schema.Types.ObjectId,
     ref: "users"
  }
  title: {
     type: String,
     required: true,
     unique: true
   },
  description: {
     type: String,
     required: true
   },
  check_in: {
     type: String,
     required: true
  }, 
  check_out: {
    type: String,
    required: true
  },
  cancelllation_policy: {
    type: String,
    required: true
  },
  pets_allowed: {
    type: Boolean,
    required: true
  },
  terrain: {
    type: String,
    required: true
  },
  price: {
    type: Number,
    required: true
  },
  capacity: {
    type: Number,
    required: true
  },
  type: {
    type:String,
    required: true
  },
  photos: {
   image_url: {
     type:[String],
     required: true
  },
  activities: {
     activity:{
       type:[String],
       required: true
     }
  },
  reviews: {
     user_id: {
       type: Schema.Types.ObjectId,
       ref: "users"
     },
     comment: {
       type: String,
       required: true
     },
     created_at: {
       type: Date,
       required: true
     }, 
    updated_at: {
       type: Date,
       required: true
    }
  },
 bookings : {
    guest_id:{
       type: Schema.Types.ObjectId,
       ref: "users"
    },
    start_date:{
       type:date,
       required:true
    },
   end_date:{
      type:date,
      required:true
   },
   num_guests:{
      type:date,
      required:true
  }
 }
}
```