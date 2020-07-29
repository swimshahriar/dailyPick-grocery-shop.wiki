### This page contains the user stories of our project.

#### Number: 01
As an owner/admin, <br/>
I want to add, edit, delete, and view my products. <br/>
So that, I can manage my shop products.

Confirmation/Acceptance:

- Admin can add products by filling out a form containing the product name, image, description, category, price.
- Each product name should be unique. If a product already exists then, the system will show the error message.
- After adding a product, the user can edit the info of that product in the future or also can delete the product.
- If any operation execution is a success or failure, the system will show a popup modal containing the success/error message.
- Before deleting a product, the system will show a popup window containing a confirmation button and a cancel button.

#### Number: 02
As a user, <br/>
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
As a user, <br/>
I want to Filter shop products. <br/>
So that, I can find my desired product fast.

Confirmation/Acceptance:
- On top of the products list page, the user will find a search bar, where users can search for products throughout the shop.
- If the searched product is not available, then the system will show a message of product not found.
- Users can also filter products by offers.
- Besides these, users will also see different categories and users can click on the category name to filter only that category products.


#### Number: 04
As a user, <br/>
I want to rate and review my purchased products. <br/>
So that, Other people can know about the quality of that product.

Confirmation/Acceptance:
* User can only give rating and review if the user has purchased that product.
* User can give a rating between 1 to 5 and write a short review.
* User can see the rating and review if there are any ratings and reviews of that product.
* User can change their rating and review in the future. In that case, the previous rating and review will be replaced by the new one.


#### Number: 05
As a user, <br/>
I want to have a shopping cart. <br/>
So that, I can easily manage my products before purchasing.

Confirmation/Acceptance:

- Each product will have an “add to cart button”. If a user clicks that button, that product will be added to the cart.
- In the cart page, the user will able to increase/decrease the product quantity, remove a product, or even clear out the whole cart.
- After a successful order/purchase cart will become empty.


#### Number: 06
As a user, <br/>
I want to have an order tracking system.<br/>
So that, I can track my order.

Confirmation/Acceptance:

* After ordering, the user will be able to see their orders in the user
profile/orders page.
* User will be able to cancel an order if the order status is in “pending” mode.
* On cancel, the user will receive refund money as quickly as possible.
* User will also be able to see the details of the order, like address,
items, etc by clicking the order name.


#### Number: 07
As an owner/admin, <br/>
I want to have an order management system.<br/>
So that, I can manage my shop orders.

Confirmation/Acceptance:
*  The admin will notify when an order will place in the system.
*  Admin will be able to see order details by tracking the order id.
*  Admin will be able to change order status, and after changing status, that product will move to its status tab.
*  The system will generate an invoice for every particular order.
*  From the dashboard, the admin can verify the payment.
*  The order tracking system can track orders up to successful delivery.
