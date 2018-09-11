React Component Hierarchy with Wireframes

# **General**
##  App 
  * `NavBar`
  * `MainPage` (all other Components are rendered inside here)

##  Nav Bar 

* Login Link
  * Components
     * `SessionFormContainer` 
     * `SessionForm` 
     *  State: `session`
     *  Route: `/#/login`

  ![login page](https://github.com/Meenakshi-Anand/Camp-around/blob/master/wireframes/Loginpage.png)

* Sign Up Link
  * Components
    * `UserFormContainer` 
    * `UserForm`
    * State: `users`
    * Route: `/#/signup`

 ![signup page](https://github.com/Meenakshi-Anand/Camp-around/blob/master/wireframes/Signuppage.png)

##  Main Page 
 * Components
   * `ListingsIndexItem`
   * `SearchFormContainer`
       * SearchForm
 * State: `listings[id]`
 * Route: `/`

![home page](https://github.com/Meenakshi-Anand/Camp-around/blob/master/wireframes/Homepage.png)


## Discover

* `DiscoverContainer` + `Discover`
* Route: /#/discover
* State: `listings`
* Components:
  * `ListingsIndexContainer` + `ListingsIndex`
     * `ListingsIndexItem`
  * `FiltersIndexContainer` + `FiltersIndex`
     * `FiltersIndexItem`

![discover page](https://github.com/Meenakshi-Anand/Camp-around/blob/master/wireframes/Discoverpage.png)

## Listing/Reviews

* `ListingContainer` + `Listing`
* Route: `/#/listings/:listingId`
* State: `listings[:listingId]`
* Components: 
  * `ReviewsIndexContainer` + `ReviewsIndex`
  * `ReviewsIndexItem`
  * `BookingContainer` + `Booking`

![ListingInfoPage](https://github.com/Meenakshi-Anand/Camp-around/blob/master/wireframes/Listinginfopg.png)
