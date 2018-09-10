# Routes

### **HTML**

* `GET /` `StaticPagesController#root`

## **API Endpoints**

### **users**

* `POST /api/users` - sign up

### **session**

* `POST /api/session` - log in
* `DELETE /api/session` - log out

### **listings**

* `GET /api/listings` - get all listings (filtered by data/params)
* `GET /api/listings/:listing_id` - get a specific listing


### **bookings**

* `POST /api/listings/:listing_id/bookings` - creates booking for specific listing
* `DELETE /api/bookings/:listing_id` - deletes booking 


### **reviews**

* `POST /api/listings/:listing_id/reviews` - creates new review for specific listing
* `PATCH /api/reviews/:review_id` - updates specific review
* `DELETE /api/reviews/:review_id` - deletes specific review

## **Frontend Routes**

* `/ `- home page
* `/login`- login 
* `/signup`- signup
* `/discover` - listings/discover page
* `/listings/:listingId` - listings show page (includes reviews)

