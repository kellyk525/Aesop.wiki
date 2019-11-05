
Organization of all components:
* `Root`
    * `App`
        * `NavBar`
        * (main component goes here)
        * Footer

The following routes, defined in `App`, will render components between `NavBar` and `Footer`
* `/`
    * `Splash`
* `/login`
    * `LoginForm`
* `/signup`
    * `SignupForm`
* `/products`
    * `ProductIndex`
        * `ProductIndexItem`
* `/products/skin`
    * `SkinCareIndex`
* `/products/hair`
    * `HairIndex`
* `/products/bath&body`
    * `BathBodyIndex`
* `/users/:userId`
    * `ProfileComponent`
* `/cart`
    * `CartIndex`


