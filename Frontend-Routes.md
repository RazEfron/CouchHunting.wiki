* Root
  * App
    * NavBar (protected)
      * search bar
      * nav links
    * NavBar (auth)
      * join/login buttons
      * SessionForm
    * (main component goes here)
    * Footer

The following routes, defined in App, will render components between NavBar and Footer.

* /
  * Splash
* /signup (auth)
  * SignupForm
  * SessionForm
* /signupextra (auth)
  * signupExtraForm
* /dashboard (protected)
  * sidebar
    * ProfilePreview
  * main
* /users/:userId (protected)
  * profileComponent
  * StatusComponent
  * SecondaryNav onclick handlers will determine which of the below components to render:
    * AboutComponent
    * HomeComponent
    * PhotoIndex 
      * PhotoItem
    * ReferenceIndex 
      * ReferenceItem
* /users/:userId/edit/ (protected)
  * profileForm
  * homeForm
* search/hosts (protected)
  * searchForm
  * hostsIndex
* /chat (protected)
  * /chat/:chatRoomId (protected)
* /bookings (protected)
  * /bookings/bookingId
