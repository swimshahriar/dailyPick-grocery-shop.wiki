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

### 1.3 Intended Use

- **Project Managers**: This SRS will help the project managers to structure his/her team. So, the project can be done within the deadline and also meets all the requirements.
- **Developers**: Developers will be able to focus on the part that is needed and can work in the right way. This will increase the productivity of the developers.
- **Project Testers**: This SRS will help testers to test the product efficiently and find bugs.

### 1.4 Product Scope

We are building this shop to help people with buying their daily grocery items. There are a lot of shops out there. Competing with another shop will be difficult for newcomers. But, with our service and product quality, we can overcome that.

- It will have all the various types of grocery items.
- It will have a nice user-friendly UI.
- Users will be able to write reviews and rate a product after purchasing that product.
- It will have stripe payment and cash on delivery, which means the user will be able to make payment at the time of order or after receiving the product.
- It will have a good order processing system, which means a user can keep track of their order status.
- It will have the option to cancel an order if the order is in pending status.


# Chapter 02

## Overall Description

### 2.1 User Classes and Characteristics

### 2.2 User Needs

### 2.3 Operating Environment

### 2.4 Constrainsts

### 2.5 Assumptions


# Chapter 03

## Requirements

We will have two types of requirements, functional and non-functional. In this chapter, we will talk about them.

### 3.1 Functional Requirements

- **Admin can manage products**: Admin will be able to add products and later the admin can also edit and delete those products.
- **Shopping Cart**: Users will be able to add products by clicking the 'add to cart' button. In the cart page, the user will also be able to manipulate the quantity of each product.
- **Payment**: Users will be able to make a payment with their cards and also they will have an option to pay later(cash on delivery).


### 3.2 Non Functional Requirements

- **Performance**: s our shop is online, the performance will depend on the user machine specs, hosted server response time, internet speed of the user, media file sizes, etc.
- **Safety**: There will be a backup system, which will run automatically to make a backup of our front-end, back-end, and database.
- **Security**: We will hash and salt user passwords so that no can access the user accounts. And our site will have SSL(Secure Sockets Layer) enabled.
- **Scalability**: Ensuring that the system can handle expected traffic and order volume at regular and peak times.
- **Accessibility**: Ensuring that the platform has the basic accessibility standards throughout the service.