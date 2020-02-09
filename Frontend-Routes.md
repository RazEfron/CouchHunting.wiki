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
* /users/:userId/home (protected)
  * homeComponent
* /users/:userId/photos (protected)
  * photosProfileComponent
* /users/:userId/references (protected)
  * referencesComponentsIndex
    * referencesComponentItem
* /users/:userId/edit/about (protected)
  * profileForm
* /users/:userId/edit/home (protected)
  * homeForm
* search/hosts (protected)
  * searchForm
  * hostsIndex
* /inbox (protected)
  * refrencesComponent
