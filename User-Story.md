# Ecommerce
***
***

## Home Page Feature

**As a customer** I want the following features :
1. To know all the available brands when I am on the home page.
2. Click on Learn more information(present on every brand)
3. Click on Shop(present on every brand).
4. Includes the header and footer.

**So that**
1. I can see all the available products.
2. I will be able to gain some information regarding the brand.
3. I can save time by directly purchasing by clicking on the shop button rather than going to shop and searching about it.
![IMG_20200520_121305](https://user-images.githubusercontent.com/55681132/82437752-90f5b000-9ab5-11ea-80e6-3bb51ee9e284.jpg)

***

## Shop Page Feature

**As a customer** I want my Shop page to contain the following features :
1. Hamburger menu containing filters for men's wear, women's wear, and jewllery.
2. A page where all the available products to be displayed.
3. Filter options - to apply user preferences.
4. Add to the cart option for each product on the products page.

**So that**
1. The customer will be able to see all the available categories.
2. The user can click on the product that is showing on the shop page to see more details of the product.
3. The user will be able to add the product to the cart when clicking on the 'add to cart' button.

**Acceptance criteria**
1. If the user is a registered user for the website, he/she can add his/her interesting products to the cart and buy them by completing the payment.
2. Or else, the user is to be allowed to log in to the website first before allowing the user to add the product to the cart and complete the payment.

***

## Payment gateway
**As a customer**
1.    Clicking on Item
2.    Clicking on Add Cart
3.    Clicking on the View cart
4.    Clicking on payment options

**So that**
I can purchase the products Which I have added in the cart.

**Acceptance Criteria**
The user can able to choose one of the following methods like PAYTM, credit card, Debit card, Paypal.
![image](https://user-images.githubusercontent.com/55681132/82437970-f053c000-9ab5-11ea-8c17-6738faf1a29f.png)

***

## User Registration

**As a customer**, I want a unique ID, through which I can add my address & phone number and also maintain the cart details.

**So that**
1. The address will be automatically updated as I purchase a product.
2. I can keep track of my cart values and buy some other time as well.

***

## Inventory sync

**As an Admin**, I want to share the same accurate available number of products in all the platforms.

Given: After the user purchased a product on Amazon,
When: the payment was completed then the quantity will be reduced by, as per the purchase 
Then: immediately using some third party API’s the quantity should be reduced in all the other platforms like the Padmahastha website etc.

![20200520_110858](https://user-images.githubusercontent.com/55681132/82438093-1ed19b00-9ab6-11ea-8669-9df8ee3c83fd.jpg)

***

## Admin's orders Received page

**As an Admin**, I want to view all the ordered that are placed. That includes id, username, date of order, the total amount received, paid or not, delivered, actions, and delete.
Then: if the admin clicks on actions, then he has to redirect to the order page. The order page should contain order id, order summary, shipping address, payment method, items ordered.
Once you press on deliver the order, the page will be redirected back to the order page showing the order to be delivered.

**So that**
1. The admin must be able to view all products that have been ordered.

2. He must be able to view the order summary and once he clicks on the deliver order option, the status of the order delivered must turn true.

![Screenshot from 2020-06-05 11-46-09](https://user-images.githubusercontent.com/55681132/83843376-77de3780-a722-11ea-9169-ae4b11d0b210.png)

![Screenshot from 2020-06-05 11-46-30](https://user-images.githubusercontent.com/55681132/83843433-93494280-a722-11ea-8c26-fb3ded4f3204.png)

***

## Admin's product Input page

**As an Admin**, When I click on Products in the header. I must be able to :
1. To input products into my page so that all the customers will be able to view these products.
2. I must be able to view all my products in one single page and edit and delete these products. When I click on edit, it must take me to the create product form window with these product details already entered.
3. I must be able to create new products when I click on the Create new Products page.
4. When I click on Create product a new page must open which will contain a form window with the following options:
 (a) name, brand, image, price, category, count in stock, description.
 (b) once I click on create order, I must be redirected to my products page with this order included.

**So that**
The admin must be able to view all his products once he clicks on products and must be able to create new products.

![Screenshot from 2020-06-05 11-46-51](https://user-images.githubusercontent.com/55681132/83843929-a9a3ce00-a723-11ea-917a-9b0cb5685d73.png)


![Screenshot from 2020-06-05 11-47-37](https://user-images.githubusercontent.com/55681132/83843964-b88a8080-a723-11ea-82e5-cab5d4aabcd7.png)


***
***