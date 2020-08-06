# Chapter 01

## Introduction

In recent days, online shopping has become very popular. People want to make their life easier by doing many things. Online shopping is one of them. Anyone can order products from online shops. This also helps to prevent traffic jams, saves time and other things too.

### 1.1 Purpose

Our goal is to create an online shop, where people can buy their daily grocery items by searching for products and can also pay through their cards.

### 1.2 Intended Audience

This SRS is intended for:

- Project Managers
- Developers
- Project Testers

General Users:

- Admin
- Customer

### 1.3 Intended Use

- **Project Managers**: This SRS will help the project managers to structure his/her team. So, the project can be done within the deadline and also meets all the requirements.
- **Developers**: Developers will be able to focus on the part that is needed and can work in the right way. This will increase the productivity of the developers.
- **Project Testers**: This SRS will help testers to test the product efficiently and find bugs.
- **Admin**: Admin will use the website to sell the products to the customers.
- **Customers**: Customers will use the website to buy grocery items.

### 1.4 Product Scope

We are building this shop to help people with buying their daily grocery items. There are a lot of shops out there. Competing with another shop will be difficult for newcomers. But, with our service and product quality, we can overcome that.

- It will have all the various types of grocery items.
- It will have a nice user-friendly UI.
- Users will be able to write reviews and rate a product after purchasing that product.
- It will have multiple card payments and cash on delivery, which means the user will be able to make payment at the time of order with multiple or single card or after receiving the product.
- It will have a good order processing system, which means a user can keep track of their order status.
- It will have the option to cancel an order if the order is in pending status.


# Chapter 02

## Overall Description

We will build an online grocery shop from scratch. We will focus on user needs and will try to full fill them properly. We will also have some roles for each of the users like developers, owners, general users, admin. In this chapter, we will talk about these things.

### 2.1 User Classes and Characteristics
We want to develop an online daily grocery shop system. The ultimate control of our system would be
distributed on the hands of three users.
- **Owner**: The owner has all the right to take any decision he wants. He will be able to change admin
and developers. If the admin or developer wants to change or update anything, they must take his
permission.
- **Admin**: Admin will have full access to this system. The admin will be able to manage any and
every activity regarding the system. The admin will also be able to access the system. The admin may
edit, add, delete or update all information stored in the database.
- **Developer**: The Developer will have control of the development section of the system. The developer will
be able to change or update any feature. But the developer won’t be able to fully access the system.
The developer will be able to change the user interface and introduce a new design for the system.
- **General User**: This system will try to build a connection between its users. The user must have a
basic understanding of the computer or android system. The user must know how to operate a computer or
an android phone. The user also must be familiar with terms like login, register, order system, etc.

### 2.2 User Needs
E-Commerce offers the following advantages to consumers.<br/>
- **A large number of products collection**: Customers can choose products and services from any part of the world. E-Commerce store enables a business organization to stock its goods without considering the inventory cost. An E-Commerce business also provides a lot of choices for consumers to choose a product of his /her choice.
- **Convenience**: Customers can choose products and services from anywhere in the world without moving from their workplace or home. If the necessity arises, people may restrict their shopping. E-commerce convenience customers to buy goods or services without causing any physical constraints to the consumers.
- **Saves money**: The customer is free from bearing the value of the middlemen. To attract customers and to combat competitors, many business organizations offer products and services at lower prices. It saves cost for the buyers.
- **Saves Time**: Online shopping is consumed less time for selection, buying, and paying for an online product. His /her product delivered to the customers’ doorsteps within a day. It saves the buyers time.
- **Adequate information**: Internet use as the primary medium to conduct transactions in e-business. The Internet allows customers to search for product information, compare the prices and benefits, and finally evaluate its value before committing a purchase.

Through the Internet, customers can get the solution of their problems and track their delivery status. If a customer faces any while handling the products, they can quickly contact the business through the Internet.

### 2.3 Operating Environment
As our system is basically a website, it can run on any operating system that has a JavaScript-enabled browser.
At this time, we might not use any hosting site for our project. So, anyone can run the project on their local
machine. After implementing a few major features, we will deploy it on the web to test our project. And after
the completion of the project, we will deploy the production version of the project on the web.
### 2.4 Constrainsts

Technical Constraints:

* User must be internet use.
* Product suitability
* Technical limitations
* Huge technological cost.
* Delivery schedule may be a major issue for the eCommerce site.

Business Constraints:

* Budget and market restrictions.
* Resource limitations.
* Legal issues.
* Tax issue.

### 2.5 Assumptions

* Users know e-commerce or online shopping.
* Users may know English.
* Users have an internet connection.
* Users device supports internet connection.


# Chapter 03

## Requirements

We will have two types of requirements, functional and non-functional. In this chapter, we will talk about them.

### 3.1 Functional Requirements

- **Admin can manage products**: Admin will be able to add products and later the admin can also edit, archive, and delete those products.
- **Shopping Cart**: Users will be able to add products by clicking the 'add to cart' button. In the cart page, the user will also be able to manipulate the quantity of each product.
- **Payment**: Users will be able to make a payment with their cards and also they will have an option to pay later(cash on delivery).
- **Product Filtering**: On top of the products list page, the user will find a search bar, where users can search for products throughout the shop. Users will also able to filter products by category and offers.
- **Product Review and Rating**: Users can only give ratings and reviews if the user has purchased that product and also authenticated. The Rating range will be 1 to 5.
- **Order management(Admin side)**: In the admin dashboard, the admin will find an order page. In
the orders page, the admin will be able to see the order details and can change the order status.
- **Order management(Customer side)**: Customers will be able to see their orders in the user pro-
file/orders page and also cancel an order if the order status is in ’Pending’ mode.

 ** **For more details about the functional requirements check the [User Story](https://github.com/swimshahriar/dailyPick-grocery-shop/wiki/User-Story) page.**


### 3.2 Non Functional Requirements

- **Performance**: s our shop is online, the performance will depend on the user machine specs, hosted server response time, internet speed of the user, media file sizes, etc.
- **Safety**: There will be a backup system, which will run automatically to make a backup of our front-end, back-end, and database.
- **Security**: We will hash and salt user passwords so that no can access the user accounts. And our site will have SSL(Secure Sockets Layer) enabled.
- **Scalability**: Ensuring that the system can handle expected traffic and order volume at regular and peak times.
- **Accessibility**: Ensuring that the platform has the basic accessibility standards throughout the service.