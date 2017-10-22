* `Root`
  - `App`
    - `NavBar`
    - `ShortcutBar`
    - `MainPage`
    - `Footer`

Note: All other components are rendered inside of MainPage

## Feature 1: Making running routes using map

### To display routes
  * `DisplayRoutes`
    - `SectionNavBar` (can be reused)
    - `RouteIndexContainer`
      - `RouteIndex`
        - `RouteIndexItem`

### To create/edit route
* `CreateRoute` (reuse for edit route)
    - `RouteDetailsForm`
    - `MapSearch`
    - `MapUtility`
    - `Map`

### To show one route
* `ShowRouteContainer`
  * `ShowRoute`
    * `RouteDetails`
      * `RouteMap`
    * `RouteNav`