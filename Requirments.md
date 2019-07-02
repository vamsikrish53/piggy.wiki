                                                         **PIGGY**
                                                 (The Replica of SWIGGY) <br/>
                                     PIGGY is an online Food delivery ordering system. <br/>

***

It mainly contains 5 Modules.
1. Customer Module <br/>
2. Restaurant Module <br/>
3. Customer Service Module (Extended Use case can be looked at later) <br/>
4. Super Admin (Extended Use case can be looked at later) <br/>
5. Order tracking and Delivery Boy Module (Extended Use case can be looked at later) <br/>
Purpose and functionalities of each module <br/>

**Customer Module:**
As an End user they should be able to perform the following operations
1. Register (with Name, Email, phone, and Password) and Login (with Email/Phone and          password) in to piggy.com. If registered for first time an email verification should be done without that he cannot proceed further.
2. Once logged in they should be prompted to choose location to which order needs to delivered (This location can be saved so the next time user no need to type location every time he visits site)
3. Customer should be provided with list of delivering restaurants near by the location (5KM range) 
4. Once customer chooses any restaurant he should be provided with restaurant menu and option to add/remove the food items to cart. (Customers cannot add food items from different restaurant to the cart if they he tries to add show him a warning showing already items in cart will be removed and proceed)
5. Once he chooses his food items he should be provided with payment gateway interface and after payment successful he should get the delivery information like ET to food arrivial etc….(Extended Use case can be looked at later)
6. There should be a workflow system that should be shown to customer after ordering food. Workflow includes (Food Ordered -> Restauant acccepted -> Food Preparing -> Delivery boy arriving -> Delivery Boy arrived -> Food picked up -> Delivered) (Extended Use case can be looked at later)

***

**Restaurant Module:**
As a Business/Restaurant user they should be able to perform the following operations
1. Register his Restaurant (with Name, Email, phone, and Password) and Login(with Email/Phone and  password) in to restaurant .piggy.com
2. Once he logins he should be able to add his Restaurant Details like ( Name, Address, Type, Cost for two) One Restaurant owner can add only one Restaurant with one email id
3. After that he can add/remove his Restaurant food items.
4. He provided with an option to make his Restaurant Online / Offline for food delivery.
5. He should be provided with orders features when any customer order from this restaurant that order details (Order id, Order items)


***

Initial release of piggy should have Basic Features of  <br/>
     Customer Module (Login/Register/View Restaurants/ Add or Remove Items to cart)
     Restaurant Module (Login/Register/ Add or Edit or Remove Restaurants)

Remaining can be looked at later
