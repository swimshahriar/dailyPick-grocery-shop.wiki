### Use Case 1

**Use Case Name**: Add Product <br/>
**Actor**: Admin/Owner <br/>
**Scenario/Description**: <br/>

- Add product name, description, price, category, and image.
- Check for the minimum requirements of each input field.
- Save product details in the database.

**Exception**: <br/>

- Required page not found.
- No database connection.

**Pre-condition**: <br/>

- URL of the 'add product' page.
- Logged in as an Admin.

**Post-condition**: <br/>

- **Success**: Product added to the database and available in the shop.
- **Failure**: Stay on the same page and show an error message.
- **Exception**: Stay on the same page if possible.

### Use Case 2

**Use Case Name**: Update Product <br/>
**Actor**: Admin/Owner <br/>
**Scenario/Description**: <br/>

- Update product name, description, price, category, and image.
- Check for the minimum requirements of each input field.
- Update product details in the database.

**Exception**: <br/>

- Required page not found.
- No database connection.

**Pre-condition**: <br/>

- URL of the 'update product' page.
- Logged in as an Admin.

**Post-condition**: <br/>

- **Success**: Product updated to the database and available in the shop.
- **Failure**: Stay on the same page and show an error message.
- **Exception**: Stay on the same page if possible.

### Use Case 3

**Use Case Name**: Archive/Delete Product <br/>
**Actor**: Admin/Owner <br/>
**Scenario/Description**: <br/>

- Click the archive/delete button on the product.
- Popup menu to confirm the archive/delete operation.
- Confirm to archive/delete a product.
- Cancel to abort the operation.

**Exception**: <br/>

- Required page not found.
- No database connection.

**Pre-condition**: <br/>

- URL of the archive/delete product page.
- Logged in as an Admin.

**Post-condition**: <br/>

- **Success**: The product moved to the archive section and hidden from the shop.
- **Failure**: Stay on the same page and show an error message.
- **Exception**: Stay on the same page if possible.

### Use Case 4

**Use Case Name**: View Product <br/>
**Actor**: Admin/Owner/Customer <br/>
**Scenario/Description**: <br/>

- Click on different categories.
- Click on a particular product.

**Exception**: <br/>

- Required page not found.
- No database connection.

**Pre-condition**: <br/>

- The Shop has at least one product.

**Post-condition**: <br/>

- **Success**: Product list with each product name, description, price, and image.
- **Failure**: Stay on the same page and show an error message.
- **Exception**: Stay on the same page if possible.

### Use Case 5

**Use Case Name**: Shopping Cart <br/>
**Actor**: Customer <br/>
**Scenario/Description**: <br/>

- Click on the 'add to cart' button to add the product in the cart.
- Click on the '+' icon to increase the quantity of a product.
- Click on the '-' icon to decrease the quantity of a product.
- Click on the 'x' button to remove a product from the cart.
- Click on the 'clear' button to remove all the product from the cart.
- Insert 'promo code' to get a discount on the total amount.

**Exception**: <br/>

- Required page not found.

**Pre-condition**: <br/>

- The Shop has at least one product.

**Post-condition**: <br/>

- **Success**: Total amount, each product with quantity and price.
- **Failure**: Stay on the same page and show an error.
- **Exception**: Stay on the same page if possible.

### Use Case 6

**Use Case Name**: Make Payment <br/>
**Actor**: Customer <br/>
**Scenario/Description**: <br/>

- Insert shipping and contact info.
- Select 'cash on delivery' to give money later.
- Select 'pay now' and insert one/multiple card info to pay.
- Select 'pay partially' and insert card info to pay a minimum amount now and the rest of the money later.

**Exception**: <br/>

- Required page not found.
- Payment server connection problem.

**Pre-condition**: <br/>

- The customer has at least one product in the shopping cart.
- The customer is registered.

**Post-condition**: <br/>

- **Success**: Payment complete message and order placed message.
- **Failure**: Stay on the same page and show an error.
- **Exception**: Stay on the same page if possible.


### Use Case 7

**Use case Name**: Filter Shop Products.<br/>

**Title**: Search Products.<br/>


**Actor**: Customer.<br/>

**Scenario**: 

- Click on the search bar.
- Write the product name.
- Click on the ‘search button’.

**Exception**:<br/>

- Required page not found.
- No internet connection.
- No database connection.

**Pre-condition**:<br/>

- URL of the website.
- URL of the ‘Search Product’ page.
- At least a product is available on the website.

**Post-condition**:<br/>

- **Success**: Show the searched product.
- **Failure**: Stay on the same page and show ‘sorry not found’ message.
- **Exception**: Stay on the same page and show an error message if possible.




### Use Case 8

**Title**: Filter Product.<br/>

**Actor**: Customer.<br/>

**Scenario**: <br/>

- Click on the ‘Filter Product’ button.
- Click on different sections of the offered products.
- Click on the ‘discounted products’ section.

**Exception**:<br/>

- Required page not found.
- No internet connection.
- No database connection.

**Pre-condition**:<br/>

- URL of the website.
- The products are added to the ‘Categorize Products’ section.
- At least a product is available on the website.


**Post-condition**:<br/>

- **Success**: Show the searched product.
- **Failure**: Stay on the same page and show an error message.
- **Exception**: Stay on the same page and show an error message if possible.




### Use Case 9

**Title**: Offered Products.<br/>

**Actor**: Admin.<br/>

**Scenario**: <br/>

- Add product name, photo, and description.
- Add a discounted price.
- Add products for a limited time.
- Check the minimum requirements for each field.
- Temporarily save the products with updated prices in the database.
- Create different categories of products for sale (i.e. ‘Discounted Products’, ‘Flagship Sale’ etc.).
- Add products to the ‘Filter Product’ section.

**Exception**:<br/>

- Required page not found.
- No internet connection.
- No database connection.

**Pre-condition**:<br/>

- URL of the website.
- URL of the ‘Add Product’ page.
- Logged in as an Admin.
- At least a product is available on the website.


**Post-condition**:<br/>

- **Success**: Add the product into various categories.
- **Failure**: Stay on the same page and show an error message.
- **Exception**: Stay on the same page and show an error message if possible.




### Use Case 10

**Use case Name**: Rate and Review Products. <br/>


**Title**: Rate Product.<br/>

**Actor**: Customer.<br/>

**Scenario**: <br/>

- Click on the ‘Rate My Product’ button.
- Click on points from 1 to 5.
- Click on the ‘Update My Rating’ button.
- Click on points from 1 to 5.

**Exception**:<br/>

- Required page not found.
- No internet connection.
- No database connection.

**Pre-condition**:<br/>

- The customer is registered.
- URL of the website.
- At least a product is available on the website.


**Post-condition**:<br/>

- **Success**: Show the rating of the product.
- **Failure**: Stay on the same page and show an error message.
- **Exception**: Stay on the same page and show an error message if possible.



### Use Case 11

**Title**: Review Product.<br/>

**Actor**: Customer.<br/>

**Scenario**: <br/>

- Click on the ‘Review My Product’ button.
- Provide a text not more than 50 words.
- Click on the ‘Update My Review’ button.
- Provide a text not more than 50 words.

**Exception**:<br/>

- Required page not found.
- No internet connection.
- No database connection.

**Pre-condition**:<br/>

- The customer is registered.
- URL of the website.
- The products are added to the ‘discounted products’ section.
- At least a product is available on the website.


**Post-condition**:<br/>

- **Success**: Show the review of the product.
- **Failure**: Stay on the same page and show an error message.
- **Exception**: Stay on the same page and show an error message if possible.


### Use Case 12

**Title**: Update Rating and Review.<br/>

**Actor**: Admin.<br/>

**Scenario**: <br/>

- Click on the ‘Filter and Review’ section.
- Remove the rating temporarily.
- Remove the rating permanently.
- Remove the review temporarily.
- Remove the review permanently.

**Exception**:<br/>

- Required page not found.
- No internet connection.
- No database connection.

**Pre-condition**:<br/>

- Logged in as an Admin.
- URL of the website.
- At least a rating is available on the website.
- At least a review is available on the website.


**Post-condition**:<br/>

- **Success**: Remove the rating or review.
- **Failure**: Stay on the same page and show an error message.
- **Exception**: Stay on the same page and show an error message if possible.

### Use Case 13

#### Title: Cancel Order<br/>
#### Actor: Customer.<br/>
#### Scenario: 
* Click on the cancel order button.
* Reconfirm for cancel order from the pending mode.
* Cancel specific products from the order.
#### Exception:
* Required page not found.
* No internet connection.
* No database connection.
#### Pre-condition:
* The customer must be registered.
* The order should be in pending mode.
#### Post-condition:
* Success: Show the confirmation message and cancel the order from the order list.
* Failure: Stay on the same page and show the 'system error' message.
* Exception: Stay on the same page and show an error message if possible.

### Use Case 14

#### Title: Customize Order <br/>
#### Actor: Customer. <br/>
#### Scenario: <br/>
* Schedule orders by customizing time and details.
* Change the delivery date.
* Hold the delivery in an emergency.
#### Exception:<br/>
* Required page not found.
* No internet connection.
* No database connection.
#### Pre-condition:<br/>
* The customer must be registered.
* Minimum requirements should need.
#### Post-condition:<br/>
* Success: Show the progress of massage and change delivery time from the database.
* Failure: Stay on the same page and show an error message.
* Exception: Stay on the same page and show an error message if possible.

### Use Case 15
#### Title: Verify Order<br/>
#### Actor: Admin<br/>
#### Scenario: <br/>
* Verify order by track order id from order details.
* Hold the order if need.
* Click on the 'verified button for the next move.
#### Exception:<br/>
* Required page not found.
* No internet connection.
* No database connection.
#### Pre-condition:<br/>
* Login from the admin account.
* URL of the order management page.
#### Post-condition:
* Failure: Stay on the same page and show an error message.
* Exception: Stay on the same page and show an error message if possible.

### Use Case 16

#### Title: Change Order Status<br/>
#### Actor: Admin<br/>
#### Scenario: <br/>
* Change order status for the next move.
* Click on the 'next button".
#### Exception:<br/>
* Required page not found.
* No internet connection.
* No database connection.
#### Pre-condition:<br/>
* Login from the admin account.
* Products must be ready for the next move.
#### Post-condition:<br/>
* Success: Show the success message.
* Failure: Stay on the same page and show an error message.
* Exception: Stay on the same page and show an error message if possible


