### This page contains the user stories of our project.

#### Number: 01
As an owner/admin,
I want to add, edit, delete, and view my products. <br/>
So that, I can manage my shop products.

Confirmation/Acceptance:

- Admin can add products by filling out a form containing the product name, image, description, category, price.
- Each product name should be unique. If a product already exists then, the system will show the error message.
- After adding a product, the user can edit the info of that product in the future or also can delete the product.
- If any operation execution is a success or failure, the system will show a popup modal containing the success/error message.
- Before deleting a product, the system will show a popup window containing a confirmation button and a cancel button.

#### Number: 02
As a user,
I want to have various payment options. <br/>
So that, I can pay for my grocery shopping.

Confirmation/Acceptance:

- If a user is not authenticated, the system will redirect the user to the login/registration page.
- On the cart page, there will be a pay button, which will bring up the payment menu.
- Users can select ‘cash on delivery’ or ‘pay now’.
- If the user selects ‘pay now’, then the user has to put their email and card info.
- Users can use various types of cards to pay the bill.
- On success payment, there will be a success message and the user will be redirected to the orders page.
- On failure system will show a popup message of error.

#### Number: 03
As a user,
I want to Filter shop products.
So that, I can find my desired product fast.

Confirmation/Acceptance:
* On the top of the products list page user will find a search bar, where user can search products throughout the shop.
* If searched product is not available, then the system will show a message of product not found.
* User can also filter products by offers.
* Beside these, user will also see different categories and user can click on the category name to filter only that category products.


#### Number: 04
As a user,
I want to rate and review my purchased products.
So that, Other people can know about the quality of that product.

Confirmation/Acceptance:
* User can only give rating and review, if user has purchased that product.
* User can give rating between 1 to 5 and write a short review.
* User can see the rating and review, if there is any rating and review of that product.
* User can change their rating and review in future. In that case previous rating and review will be replaced by the new one.


#### Number: 05
As a user,
I want to have a shopping cart. <br/>
So that, I can easily manage my products before purchasing.

Confirmation/Acceptance:

- Each product will have an “add to cart button”. If a user clicks that button, that product will be added to the cart.
- In the cart page, the user will able to increase/decrease the product quantity, remove a product, or even clear out the whole cart.
- After a successful order/purchase cart will become empty.


#### Number: 06
As a user,
I want to have an order tracking system.<br/>
So that, I can track my order.

Confirmation/Acceptance:

* Users can add products by click "add to cart" form containing products.
* Users can select a payment system and payment for items.
* On success payment, there will be a success message, and the user will be redirected to the orders page.
* Users will also be able to add their shipping addresses on the payment page.
* On failure system will show a popup message of error.
* Users can track their order status.


#### Number: 07
As an owner/admin, 
I want to have an order management system.<br/>
So that, I can manage my shop orders.

Confirmation/Acceptance:
*  The admin will notify when an order will place in the system.
*  Admin will be able to see order details by tracking the order id.
*  Admin will be able to change order status, and after changing status, that product will move to its status tab.
*  The system will generate an invoice for every particular order.
*  From the dashboard, the admin can verify the payment.
*  The order tracking system can track orders up to successful delivery.



