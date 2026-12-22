# ShopSphere -- Online Shopping System

## Project Report

**Developed by:** Swetha S\
**Department:** B.Tech -- Artificial Intelligence and Data Science\
**Project Type:** Front-End Web Development Mini Project\
**Technologies:** HTML5, CSS3 and JavaScript

------------------------------------------------------------------------

## 1. Introduction

ShopSphere is a front-end online shopping website designed to provide a
simple and convenient product-browsing experience. The website presents
products from different categories and allows users to search for
products, add items to a shopping cart, manage a wishlist and apply a
discount coupon.

The project demonstrates how HTML, CSS and JavaScript can be combined to
build an interactive e-commerce interface.

## 2. Objectives

-   To design a simple and user-friendly online shopping interface.
-   To display products with their names, categories, images and prices.
-   To implement product search and category filtering.
-   To provide basic shopping-cart and wishlist features.
-   To calculate the cart total and apply a demo discount coupon.
-   To understand the use of JavaScript for interactive web pages.

## 3. Technologies Used

  -----------------------------------------------------------------------
  Technology                          Role in the Project
  ----------------------------------- -----------------------------------
  HTML5                               Creates the structure and content
                                      of the website.

  CSS3                                Provides the layout, colours,
                                      spacing and responsive styling.

  JavaScript                          Handles product display, search,
                                      filtering, cart updates, wishlist
                                      actions and coupon calculation.
  -----------------------------------------------------------------------

## 4. System Description

The ShopSphere home page contains a header with the website name, a
product-search field and a shopping-cart button. A category navigation
bar allows users to view all products or filter by Fashion, Electronics,
Beauty and Accessories.

A promotional banner introduces the store with the message "Discover.
Shop. Enjoy." The product section displays product cards with an image,
product name, category, price and action buttons.

The shopping-cart section displays selected items, quantities and the
total amount. Users can enter the demo coupon code `SAVE10` to apply a
10% discount when the cart contains products.

## 5. Main Features

### 5.1 Product Display

Products are displayed as individual cards containing an image, name,
category and price.

### 5.2 Product Search

Users can search for products by entering a product name in the search
field.

### 5.3 Category Filtering

Products can be filtered using the available categories: - All -
Fashion - Electronics - Beauty - Accessories

### 5.4 Shopping Cart

Users can add products to the cart, increase the quantity of an existing
item and remove items. The cart count and total price are updated
automatically.

### 5.5 Wishlist

Users can add products to or remove products from a wishlist during the
current page session.

### 5.6 Discount Coupon

The demo coupon `SAVE10` applies a 10% discount to the cart total when
the cart is not empty.

### 5.7 Order Confirmation

The Place Order button displays an order-confirmation message and clears
the current cart. This is a demonstration only; it does not submit a
real order.

### 5.8 Responsive Layout

CSS grid and a mobile-screen media query help the product cards and
header adapt to different screen sizes.

## 6. Working Procedure

1.  The website loads the product information from a JavaScript array.
2.  JavaScript displays the product cards on the page.
3.  The user can search for a product or select a category.
4.  When the user selects Add to Cart, the product is added to the cart.
5.  The cart quantity and total amount are recalculated.
6.  The user can apply the `SAVE10` coupon to receive the demo discount.
7.  The Place Order button displays a confirmation message and resets
    the cart.

## 7. Project Structure

``` text
ShopSphere/
│
├── index.html
├── style.css
├── script.js
└── README.md
```

-   `index.html` -- Contains the website structure.
-   `style.css` -- Contains the visual design and responsive layout.
-   `script.js` -- Contains the product data and shopping functions.
-   `README.md` -- Provides project information and setup instructions.

## 8. Testing

The following basic functions can be tested in the browser:

  -----------------------------------------------------------------------
  Test                                Expected Result
  ----------------------------------- -----------------------------------
  Open `index.html`                   The ShopSphere home page is
                                      displayed.

  Search for a product                Matching product cards are
                                      displayed.

  Select a category                   Products from that category are
                                      displayed.

  Add a product to cart               The cart count and total are
                                      updated.

  Add the same product again          Its quantity increases.

  Remove a product                    The item is removed and the total
                                      is recalculated.

  Enter `SAVE10` with a non-empty     A 10% discount is applied.
  cart                                

  Place an order with an empty cart   A message asks the user to add
                                      products.

  Place an order with products in the A demo confirmation message appears
  cart                                and the cart is cleared.
  -----------------------------------------------------------------------

## 9. Limitations

-   The project is a front-end demonstration and does not use a backend
    server.
-   Product and cart information are not stored in a database.
-   User registration and login are not implemented.
-   The wishlist and cart are not saved after the page is refreshed.
-   No real payment gateway or order-processing service is connected.
-   Product images depend on external image URLs.

## 10. Future Enhancements

The project can be improved by adding: - User registration and secure
login. - Database connectivity for products and orders. - Persistent
cart and wishlist storage. - Product ratings and customer reviews. -
Order history and order tracking. - Secure payment gateway
integration. - AI-based product recommendations based on user interests.

## 11. Conclusion

ShopSphere demonstrates the basic working of an online shopping website
using HTML, CSS and JavaScript. It includes product browsing, search,
category filtering, cart management, wishlist actions and coupon
calculation. Developing this project provides practical experience in
front-end web development and helps build an understanding of common
e-commerce features.

**Note:** ShopSphere is an educational project. The checkout and order
confirmation are simulated and do not process real purchases.
