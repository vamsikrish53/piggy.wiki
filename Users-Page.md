# Users Functional Doc
* Register (with Name, Email, phone, and Password) and Login (with Email/Phone and password) in to piggy.com. If registered for first time an email verification should be done without that he cannot proceed further.
* Once logged in they should be prompted to choose location to which order needs to delivered (This location can be saved so the next time user no need to type location every time he visits site)
* Customer should be provided with list of delivering restaurants near by the location (5KM range)
* Once customer chooses any restaurant he should be provided with restaurant menu and option to add/remove the food items to cart. (Customers cannot add food items from different restaurant to the cart if they he tries to add show him a warning showing already items in cart will be removed and proceed)
* Once he chooses his food items he should be provided with payment gateway interface and after payment successful he should get the delivery information like ET to food arrivial etc….(Extended Use case can be looked at later)
* There should be a workflow system that should be shown to customer after ordering food. Workflow includes (Food Ordered -> Restaurant accepted -> Food Preparing -> Delivery boy arriving -> Delivery Boy arrived -> Food picked up -> Delivered) (Extended Use case can be looked at later)

# Users Technical Doc
## Creating an user
### Standard user creation
* Fill the standard user details
* check for uniqueness
* assign user respective role **STANDARD_USER**
* save the user with status **UNDER_VERIFICATION**
* Trigger mail verification
### Restaurant registration (restaurant owner/user registration)
* Fill the registration user details
* check for uniqueness
* assign user respective role **RESTAURANT_USER**
* save the user with status **UNDER_VERIFICATION**
* Trigger mail verification
### Delivery Boy registration
* Fill the standard user details
* check for uniqueness
* assign user respective role **DELIVERY_USER**
* save the user with status **UNDER_VERIFICATION**
* Trigger mail verification
##Verifying an User
###Verifying an standard user
* On clicking the verify user link from their respective mails, do a post call to make the user status **ACTIVE**
*
###Verifying an Restaurant user
###Verifying an Delivery Boy user
