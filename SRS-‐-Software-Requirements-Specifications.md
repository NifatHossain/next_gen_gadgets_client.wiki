
# Chapter 1: Introduction  

## 1.4: Product Scope 
### 1.4.1 Purpose
The system enables customers to purchase technology products online and allows administrators/sellers to manage products, track orders, and process payments.

### 1.4.2 Benefits and Objectives 

- **Convenient Shopping**: Customers can browse, compare, and buy products easily.
- **Real-time Inventory**: Automated updates to product availability and stock levels.  
- **Secure Payments**: Integration with online payment gateways.
- **Scalable Architecture**: Able to handle thousands of users and products.
- **Delivery & Tracking**: Customers can track shipments  
- **Customer Engagement**: Ratings, reviews, and promotions help build trust.

### 1.4.3 Alignment with Corporate Goals  

- **Digitize the Sales Process**: Enable full digital handling of technology product sales.  
- **Compete with Market Leaders**: Target companies like StarTech and Ryans Computers.  
- **Expand Market Reach**: Improve operational efficiency and reach broader customer segments.  

### 1.4.4 Relating to Business Strategies  
- **B2C Focus**: Emphasis on direct-to-customer sales.  
- **Online-first Strategy**: Prioritize the digital platform over physical outlets.  
- **Omnichannel Integration**: (Optional) Connect online store with offline inventory and logistics for seamless operations.  

## 1.5 Risk Definition  

### 1.5.1 Payment Fraud  
- Risk of stolen credit cards or chargebacks harming sellers or platform reputation.

### 1.5.2 Delivery Issues  
- Risks related to delayed or lost shipments impacting customer satisfaction.

### 1.5.3 High Cart Abandonment  
- Many users may add products to carts but leave without completing purchases.

### 1.5.4 Product Return Conflicts  
- Disputes related to returns, refunds, and warranty claims.

### 1.5.5 System Downtime  
- If the platform becomes unavailable, it could result in revenue loss.

### 1.5.6 Data Breach  
- Security vulnerabilities can leak sensitive customer and payment data.

# Chapter 2: Overall Description

## 2.1 User Classes and Characteristics

### 2.1.1 User Class: Customers
**Description**:  
Individuals or businesses seeking to purchase computer hardware components, such as CPUs, GPUs, motherboards, RAM, storage devices, and peripherals.

**Characteristics**:  
- Include tech enthusiasts, gamers, IT professionals, and system builders.  
- Vary in technical knowledge, from beginners needing guidance to advanced users seeking specific components.  
- Access the website to browse, compare, and purchase PC components.  
- Require intuitive navigation, detailed product specifications, and comparison tools to make informed decisions.

### 2.1.2 User Class: Registered Users
**Description**:  
Customers who create an account on the website to access enhanced features.

**Characteristics**:  
- Typically frequent shoppers or users seeking personalized features like wishlists, order tracking, or tailored recommendations.  
- Have access to order history, saved PC configurations, and wishlists for future purchases.  
- May provide reviews and ratings for products to assist other users.  
- Expect secure account management and personalized recommendations based on their browsing and purchase history.

### 2.1.3 User Class: Administrators
**Description**:  
Website staff responsible for managing content, inventory, and user interactions.

**Characteristics**:  
- Include inventory managers, customer support representatives, and site moderators.  
- Require access to an admin dashboard to manage product listings, process orders, and handle user inquiries.  
- Need tools to update inventory, monitor stock levels, respond to customer queries, and analyze site performance.  
- Possess technical expertise to manage the MEN backend and ensure system reliability.

## 2.2 User Needs

### 2.2.1 Customer Users
- Access to a comprehensive catalog of computer hardware components, including CPUs, GPUs, RAM, storage, power supplies, and peripherals.  
- Detailed product descriptions, technical specifications, high-quality images, and compatibility information.  
- Ability to compare components based on price, performance, brand, and user reviews.  
- Search functionality with filters (e.g., price range, component type, brand) to locate specific products quickly.  
- Responsive design for seamless access on desktop, tablet, and mobile devices.

## 2.3 Operating Environment

### 2.3.1 Hardware Platform
- **Desktops**: Intel Core i5 processor or equivalent, 8GB RAM, 256GB SSD or higher.  
- **Laptops**: Intel Core i3 processor or equivalent, 4GB RAM, 128GB SSD or higher.  
- **Mobile Devices**: iOS devices (iPhone 8 and above), Android devices (running Android 9.0 and above).

### 2.3.2 Operating System and Versions
- **Windows**: Windows 10 (64-bit), Windows 11 (64-bit).  
- **macOS**: macOS Big Sur (11.0) and above.  
- **Linux**: Ubuntu 20.04 LTS and above, Fedora 34 and above.  
- **Mobile**: iOS 14 and above, Android 9.0 and above.

### 2.3.3 Software Components and Applications
- **Web Browsers**: Google Chrome (latest stable version), Mozilla Firefox (latest stable version), Microsoft Edge (latest stable version), Safari (latest stable version).  
- **Frontend Framework**: Next.js (version 14 or higher) for server-side rendering and static site generation.  
- **Backend Stack**: Node.js (version 18 or higher), Express.js, MongoDB (version 5.0 or higher).

### 2.3.4 Database Compatibility
- **MongoDB**: Version 5.0 or higher

### 2.3.5 Interoperability
- Utilizes RESTful APIs with JSON data interchange for communication between Next.js frontend and MEN backend.  
- Supports integration with third-party services, such as payment gateways (e.g., Stripe, PayPal) and social media login APIs (e.g., Google OAuth, Facebook OAuth).  
- Compatible with external APIs for real-time inventory updates or shipping tracking.

### 2.3.6 Network Requirements
- Requires a stable internet connection with a minimum bandwidth of 5 Mbps for smooth browsing and transactions.  
- Supports both wired (Ethernet) and wireless (Wi-Fi) network connections.

### 2.3.7 Security Considerations
- Employs TLS encryption (SSL certificates) for secure data transmission between client and server.  
- Compatible with industry-standard firewalls and security software to protect against unauthorized access.  
- Uses secure JWT-based authentication for user sessions and bcrypt for password hashing.

## 2.4 Constraints

### 2.4.1 Technical Constraints
- Must use Next.js for the frontend and MEN stack for the backend to ensure consistency with the project’s technology stack.  
- Requires secure payment processing integration with trusted third-party providers (e.g., Stripe, PayPal).  
- Must be scalable to handle increasing user traffic and product listings as the platform grows.

### 2.4.2 Time Constraints
- Development phases must align with set milestones for implementing core features (e.g., registration, login, product catalog) and testing.  
- Launch deadlines may be influenced by market competition and seasonal demand for PC components.

### 2.4.3 Budget Constraints
- Resource allocation for development, cloud hosting (e.g., Vercel for Next.js, AWS for backend), and third-party service integrations.  
- Budget considerations for marketing efforts to attract tech enthusiasts and system builders.

### 2.4.4 Regulatory and Compliance Constraints
- Must comply with data protection regulations (e.g., GDPR, CCPA) for handling user information and payment details.  
- Ensure compliance with e-commerce regulations regarding product descriptions, pricing transparency, and return policies.

### 2.4.5 Resource Constraints
- Availability of skilled developers proficient in Next.js, Node.js, Express.js, and MongoDB.  
- Limited resources for extensive third-party integrations may prioritize essential services (e.g., payment and authentication).

## 2.5 Assumptions

- Users (Customers, Registered Users) will actively engage with the platform by browsing products, creating accounts, and completing purchases.  
- Users have basic familiarity with e-commerce platforms for navigation, searching, and transaction processes.  
- Administrators possess the technical skills to manage the backend systems and handle customer support tasks.  
- All intended users (developers, testers, stakeholders) have access to the SRS and can understand its content.  
- The SRS accurately addresses the needs and expectations of customers, registered users, administrators, and stakeholders.  
- Effective collaboration among developers, testers, and stakeholders ensures a shared understanding of the SRS.  
- Users have consistent and reliable internet connectivity for seamless interaction with the website.  
- Third-party services (e.g., payment gateways, social login APIs) remain available and reliable during operation.



# Chapter 3: Requirements 
## 3.1 Functional Requirements 
## 3.1.1  User Registration
As a new user, I want to register on the website with my email, password, and optional personal information, so that I can access personalized features like saving PC component preferences, viewing order history, and receiving tailored recommendations.

### Success  
- After completing the registration form with a valid email, password (at least 8 characters, including one uppercase letter, one lowercase letter, one number, and one special character), and optional fields like name, I submitted the form successfully.  
- After successfully submitting the user registration form, the user receives a verification code by email.  
- Upon using the verification code, my account is activated, and I am redirected to the login page.  
- Alternatively, I can register using my Google or Facebook account, and I am redirected to the login page.

## Failure  
- If I enter an invalid email format or an email already in use, the system displays an error message (e.g., "Invalid email format" or "Email already registered") and prompts me to correct the input.  
- If my password does not meet the requirements, the system displays a specific error (e.g., "Password must include at least one uppercase letter, one number, and one special character") and keeps me on the registration page.


## 3.1.2 User Login 
As a registered user, I want to log in to the website with my email and password or social media account, so that I can access my account and use personalized features like browsing saved components, placing orders, or managing my wishlist.

## Success
- After entering my correct email and password in the login form and submitting it, I am authenticated and redirected to my personalized dashboard or the homepage.  
- If I previously registered with a Google or Facebook account, I can log in using those credentials and be redirected to my personalized dashboard or the homepage.  
- If I use the “Forgot Password” link, I receive a password reset email with a secure link, allowing me to reset my password and log in successfully.

## Failure 
- If I enter incorrect credentials, the system displays an error message (e.g., "Invalid email or password") and allows me to try again.  
- If I attempt to log in with a social media account not linked to my profile, the system displays an error (e.g., "No account associated with this Google/Facebook account") and prompts me to register or use different credentials.

## 3.1.3 Searching Product

The user wants to search for items that the user needs. There are some categories of the products users can directly purchase. Using keywords of the products, the user can search for a product. The keyword is about names of the product or description of the product. The keywords that the user searched for previously should be saved in the history. Searching for word suggestions should be visible when the user wants to search. After writing some of the keywords, all the related products should be shown. The system shall provide auto-suggestions based on popular search queries.

### Success
1. Users want to search for products by using keywords. When a user types some of the letters of related products, the user wants to see the list of related products. And suggestions will be visible.  
2. Users want to be able to see auto-suggestions and also show the previously searched products. When users type some of the letters, then there will be product suggestions. Based on these product suggestions, users can select their desired products.

### Failure
1. If the product does not match the keywords, the system shows "Invalid credentials" or "Data does not match", and also shows alternative keywords. Users want to see all the products when they enter any wrong keyword.  
2. If the product is not available or the user enters an entirely wrong keyword, the user will see a "No results found" message. If the connection is lost, the user will get a message that the connection is lost.


## 3.1.4 Filtering Product

As a user, after searching for a product, the user wants to see the related products. After selecting this product, users want to see the category of this product, stock of the product, brand of the product, price of the product, "Add to cart" will be visible, quantity will be visible, and ratings of this product will be visible.

### Success
1. Users want to select a category and see the related products. Then users also want to see the products' brand names by selecting. After selecting a product category, the user wants to see the products that the user wants to see.  
2. Users want to see all the prices of the products. Users want to see the offer price also. And also users want to see the maximum price and minimum price of the selected category of the product. All the related products' prices will be displayed in a list with pictures so users can identify their desired product.

### Failure
1. If there is no product that the user wants, then a message will be shown: "Results not found". If keywords are wrongly typed, the same message will display, and then the system will show the complete product list.  
2. If no offer exists, the user will see the message that there are no offers or discounts. Also, when a user wants to pay for the selected product online but is not logged in, the system will redirect to the registration or login page.

## 3.1.5 Add to Cart
As a registered user, I want to add selected computer hardware components to my cart so that I can review and purchase them later at my convenience.

### Success  
- When the user clicks "Add to Cart" on any product, it is successfully added to the user's cart.  
- A confirmation message like "Product added to cart" is displayed.  
- The cart icon updates to show the total number of items added.  
- The user can view, update quantities, or remove products from the cart at any time before checkout.  

### Failure 
- If the user is not logged in, the system redirects them to the login page with a prompt to log in first.  
- If the product is out of stock, the system shows a "Product not available" message, and it cannot be added to the cart.  


## 3.1.6 Buy Now  
As a registered user, I want to use the "Buy Now" option to directly purchase a product without adding it to the cart so that I can quickly complete the checkout process.

### Success  
- When the user clicks "Buy Now" on a product, they are taken directly to the checkout page for that specific product.  
- The checkout process allows the user to confirm shipping details and payment method.  
- After successful payment, an order confirmation page is displayed.  
- The user receives a confirmation email with the order details.  

### Failure 
- If the user is not logged in, the system redirects them to the login page with a message prompting login to proceed with purchase.  
- If the product is out of stock, the system displays "Product not available" and disables the "Buy Now" button.  


## 3.1.3 Add New Product  
As an admin, I want to add new products according to category, including image of the product, product description, specification, price, warranty etc.

### Success:  
- Admin will be shown an alert of “product added successfully”.  
- New product will be added into database.  
- Admin will be redirected to the add product page.  

### Failure:  
- Error message “Something went wrong, try again” will be shown.  


## 3.1.4 Update Existing Product  

As an admin, I want to update existing products. All field of the product should be upgradeable, each field should show previously stored data before updating.

### Success:  
- Admin will be shown an alert of “product updated successfully”.  
- Product will be updated into database.  
- Admin will be redirected to the previous page.  

### Failure:  
- Error message “Something went wrong, try again” will be shown.  


## 3.1.5 Delete Existing Product  

As an admin, I want to delete previously added products as required. A confirmation message should be shown before deleting.

### Success:  
- Admin will be shown an alert of “product was removed”.  
- Product will be deleted from database.  

### Failure:  
- Error message “Something went wrong, try again” will be shown.  


## 3.2 Non-Functional Requirements  

### 3.2.1 Performance Requirements  

- **Response Time**: The system should respond to user interactions within 2 seconds under normal load to ensure a smooth user experience.  
- **Scalability**: The system must handle at least a 20% increase in concurrent users during peak periods without a noticeable drop in performance.

### 3.2.2 Safety Requirements  

- **User Data Protection**: The system must apply strong data protection measures to ensure confidentiality and integrity, preventing unauthorized access or breaches.  
<!-- - **Transaction Integrity**: The system should be able to recover and preserve ongoing transactions in the event of a system failure or disruption. -->

### 3.2.3 Security Requirements  

- **User Authentication**: Secure authentication is required to protect user accounts.  
- **Data Encryption**: All sensitive data (e.g., personal and financial) must be encrypted both during transmission and in storage.

### 3.2.4 Software Quality Attributes  

- **Usability**: The system should have a user-friendly interface, achieving at least a 90% user satisfaction score in surveys.  
- **Reliability**: The platform must maintain a minimum uptime of 99.99% to ensure consistent availability.

### 3.2.5 Business Rules  

- **Purchase Eligibility**: Only users who are registered can order products.  
- **Return Process**: All returns must follow a standardized workflow involving admin approval and confirmation to ensure accountability and consistency.
