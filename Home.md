# SRS ‐ Software Requirements Specifications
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

## 3.1 Functional Requirements 

## Add New Product  
As an admin, I want to add new products according to category, including image of the product, product description, specification, price, warranty etc.

### Success:  
- Admin will be shown an alert of “product added successfully”.  
- New product will be added into database.  
- Admin will be redirected to the add product page.  

### Failure:  
- Error message “Something went wrong, try again” will be shown.  


## Update Existing Product  

As an admin, I want to update existing products. All field of the product should be upgradeable, each field should show previously stored data before updating.

### Success:  
- Admin will be shown an alert of “product updated successfully”.  
- Product will be updated into database.  
- Admin will be redirected to the previous page.  

### Failure:  
- Error message “Something went wrong, try again” will be shown.  


## Delete Existing Product  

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
<!-- - **Data Encryption**: All sensitive data (e.g., personal and financial) must be encrypted both during transmission and in storage. -->

### 3.2.4 Software Quality Attributes  

- **Usability**: The system should have a user-friendly interface, achieving at least a 90% user satisfaction score in surveys.  
- **Reliability**: The platform must maintain a minimum uptime of 99.99% to ensure consistent availability.

### 3.2.5 Business Rules  

- **Purchase Eligibility**: Only users who are registered can order products.  
- **Return Process**: All returns must follow a standardized workflow involving admin approval and confirmation to ensure accountability and consistency.
