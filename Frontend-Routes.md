* Root
  * App
    * NavBar
      * search bar
      * nav links
    * (main component goes here)
    * Footer

The following routes, defined in App, will render components between NavBar and Footer.

* /
  * Splash
* /signup
  * SignupForm
  * SessionForm
* /signupextra
  * signupExtraForm
* /dashboard
  * sidebar
    * ProfilePreview
  * main
* /users/:userId
  * profileComponent
* /users/:userId/home
  * homeComponent
* /users/:userId/photos
  * photosProfileComponent
* /users/:userId/references
  * referencesComponentsIndex
    * referencesComponentItem
* /users/:userId/edit/about
  * profileForm
* /users/:userId/edit/home
  * homeForm
* search/hosts
  * searchForm
  * hostsIndex
* search/travelers
  * searchForm
  * travelersIndex
* /inbox
  * refrencesComponent
