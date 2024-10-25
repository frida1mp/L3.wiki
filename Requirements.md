## 1\. Functional requirements ()
- The app should load and display a list of products (cars) from a products.json file or an API endpoint.
- The app should allow products to be viewed with details such as name, description, price, and an image.
- Users should be able to view their booked cars through their email.

- Users should be able to select a product and make a booking request.
- The app should collect user information (name, contact details) required for making a booking and add as customer for traceability.
- A booking confirmation should be displayed upon successful booking.

- The app should use localStorage to retain user information and data.
- Bookings should be temporarily stored in local storage until the server side is implemented.

- The app should validate user input for forms, such as ensuring valid email formats or required fields.
- Errors should be displayed to the user in a clear, understandable format, and logged for troubleshooting if necessary.
- Failed data fetches (like loading products.json) should display a user-friendly error message.

## 2\. Non functional requirements

- See product backlog

## 3\. Non-functional organizational requirements

- Vanilla js, vs-code, deployment on Netlify.

### 3.1 CI/CD

> Github main branch

### 3.2 Code standard

- Npm standard with costumized additions.

### 3.3 Documentation
- View ReadMe.md

### 4.1 Ethical requirements

This application is meant to be user friendly and store bookings for the user. Dealing with user information and adding customer data to the storage requires a lot of ethical points. User/customer information needs to be safely stored. And there needs to be a request to the user that they can allow the application to store their information before we store it. This is not yet implemented. 

The importance of protecting the stored user data is crucial due to GDPR and protecting the intergrity of our customers.

### 4.2 Legality & Standards
The application handles user data in form of name and email so far. The application is still under development and does not yet have implemenation for storing this data presistently and safely. Today the data is only stored as far as localStorage goes, which means there is not data that is percistent. To make the user aware of this we have put a label on the application that informs the user that the application is under devlopment.