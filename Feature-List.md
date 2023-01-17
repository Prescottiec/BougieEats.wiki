# MVP (Minimal Viable Product)

## 1. New user creation, log in, log out, and demo user login
* Users can sign up, log in, and log out
* Users can use a demo login to try the site
* When logging out, users are redirected to the Homepage Page
* Logged out users are redirected to the Homepage page
  * Users that aren't logged in can only access the Homepage page that contains the Login/Sign up features

## 2. Businesses (CRUD)
* Create: Users can add Businesses
  * There will be a button on the Nav Bar to "Add a Business"
* Read: Users can view Businesses.
* Update: Users can edit Businesses they've made.
  * This will be done on the Business details page
* Delete: Users can delete Businesses they've made.
  * This will be done on the Business details page
* Google Maps API
  * When created each Business will generate a view of the Business on Google maps

### Bonus
* Logged in Users will have a "My Businesses" page that shows all their created Businesses on a Map
  * Similar to Search Results but only shows the User's Businesses
  * Will have Edit and Delete icons that will allow the User to Edit or Delete their Businesses
* Google Map of the Businesses' location on their Businesses Details Page
* Clickable markers (a marker) on the Google Map that will display the Businesses' corresponding number and on click of the marker on the map open a small image component showing the Businesses' details

## 3. Reviews (CRUD)
* Users can:
  * Read (get/view) all comments on a specific Business' page (including their own)
  * Create (add) a review on a Business on Specific Business Page with clickable Stars that will display the average of all reviews
  * Update (edit) a review they've left (including star ratings) on a Specific Business Page
  * Delete a review they have made on a Specific Business Page
### Bonus
* Review rating on Search Page Results
  * On the bottom of each business on the search results page, the average rating for that Business will show
* Review rating of the business shown on the Google Map marker when a User clicks that Business' marker

## 4. Images (CRD)
* Users can:
  * Read (get/view) all images on a specific Business' page (all roles)
  * Create (add) a images on a Business on Specific Business Page (all roles)
  * Delete an image they have posted on a Specific Business Page ('Admin' roles only)
### Bonus
* S3 upload for Business images
* While on a Business details page, when clicking on an image an image modal will pop up that contains all of that business's images
* Default user is member and roles can only be changed in the seeder file. A future feature could be automatically making a user admin of a business page as soon as they make a page and not be a global admin.

## Bonus Features
## 5. Search for Businesses
* Search for Businesses by City and State

* Google Maps API
  * When created each business will generate a view of the search results on Google maps

## 6. Google Maps API
* When on 'Search Results' page, the Map shows all of the Businesses that met the search criteria via a Icon Marker
  * The Map is interactive and can be fully controlled by the User, such as zooming in or out, and choosing between satellite or street view
  * On 'Search Results' the User can click on a "Recenter" button that will recenter the Map to it's original location
  * By clicking on a button that corresponds to a Business, the map will automatically zoom and pan to that Business
