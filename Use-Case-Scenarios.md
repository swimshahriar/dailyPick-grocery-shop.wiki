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
