# Client–Server Architecture : Complete Working Notes

## 1. Introduction to Client–Server Architecture

Whenever we open a website such as Google, Amazon, Facebook, or any other website, communication takes place between two major components:

1. **Client:** The application or device that requests information.
    
2. **Server:** The computer or system that receives the request, processes it, and sends a response.
    

This communication model is called **Client–Server Architecture**.

### Real-Life Example

Think about visiting a restaurant:

- You (Client) place an order.
    
- The waiter (Request/Communication) takes your order to the kitchen.
    
- The kitchen (Server) prepares your food.
    
- The waiter brings the food back to you (Response).
    

Similarly, when you open a website, your browser sends a request to a server, and the server sends the requested information back.

---

## 2. What Happens When We Type a URL and Press Enter?

Suppose you type the following URL in your browser:

```
https://www.example.com
```

And press Enter.

Have you ever wondered what happens behind the scenes?

Let's understand the complete process step by step.

### Step 1: User Enters a URL

The user enters a website address in the browser's address bar.

Example:

```
https://www.example.com
```

The browser identifies the URL and starts the process of locating the requested website.

### Step 2: DNS Resolution – Finding the Server

Computers communicate with each other using IP addresses.

```
www.example.com
       |
       v
   DNS Server
       |
       v
   IP Address
```

**What is DNS?**

DNS stands for Domain Name System.

It converts a human-readable domain name into an IP address.

For example:

- Domain Name: `www.google.com`
    
- IP Address: An address associated with Google's server.
    

Think of DNS as the phonebook of the internet.

Instead of remembering an IP address, we simply type a domain name.

### Step 3: Establishing a Connection

After finding the server's IP address, the browser establishes a connection with the server.

For HTTPS websites:

- TCP is commonly used to establish the connection.
    
- TLS establishes an encrypted and secure communication channel.
    

The browser and server can now communicate securely.

### Step 4: Browser Sends an HTTP Request

After establishing the connection, the browser sends an HTTP request to the server.

Example:

```
GET / HTTP/1.1
Host: www.example.com
```

Here:

- `GET` means the browser wants to retrieve information.
    
- `/` represents the requested homepage.
    
- `Host` identifies the website.
    

The server receives this request and starts processing it.

### Step 5: Server Receives the Request

Now the request reaches the server.

A server can use different technologies, such as:

|Technology|Purpose|
|---|---|
|Node.js|Runs JavaScript on the server|
|Apache|Web server software|
|Nginx|Web server and reverse proxy|
|PHP|Server-side programming language|
|Python|Server-side programming language|
|Java|Server-side programming language|

**Important:** Node.js, Apache, and Nginx are not exactly the same type of technology.

- Node.js is a JavaScript runtime used to execute server-side JavaScript.
    
- Apache and Nginx are web server software used to handle HTTP requests and responses.
    

### Step 6: Server Processes the Request

The server checks what the user has requested.

For example, imagine a user opens an e-commerce website and requests a product page.

The server may need to:

1. Identify the requested URL.
    
2. Execute the required backend logic.
    
3. Retrieve product information from the database.
    
4. Prepare the response.
    
5. Send the response back to the browser.
    

**Example: Node.js Backend Code**

```
const express = require("express");

const app = express();

app.get("/", (req, res) => {
    res.send("Welcome to My Website!");
});

app.listen(3000, () => {
    console.log("Server is running");
});
```

When the browser requests `/`, the server responds with:

```
Welcome to My Website!
```

### Step 7: Database Communication

Sometimes the server needs information stored in a database.

For example, when a user logs into a website, the server may need to retrieve the user's account information.

Popular databases include:

|Database|Type|
|---|---|
|MySQL|Relational Database|
|PostgreSQL|Relational Database|
|MongoDB|NoSQL Database|
|Oracle|Relational Database|
|Redis|In-memory Data Store|

**Database Communication:**

```
Browser
   |
   v
Backend Server
   |
   v
Database
   |
   v
Backend Server
   |
   v
Browser
```

**Important:** The browser generally does not communicate directly with the database. The backend server manages database communication.

### Step 8: Server Sends an HTTP Response

After processing the request, the server sends an HTTP response to the browser.

Example:

```
HTTP/1.1 200 OK
Content-Type: text/html
```

Response body:

```
<h1>Welcome to My Website!</h1>
<p>This is my homepage.</p>
```

Some common HTTP status codes:

|Status Code|Meaning|
|---|---|
|200|OK – Request successful|
|201|Created – Resource created|
|301|Permanently Moved|
|400|Bad Request|
|401|Unauthorized|
|403|Forbidden|
|404|Not Found|
|500|Internal Server Error|

### Step 9: Browser Displays the Website

Now the browser receives the response.

The browser processes different resources:

- **HTML:** Creates the structure of the webpage.
    
- **CSS:** Controls the design, colors, layout, and styling.
    
- **JavaScript:** Adds functionality and interactivity.
    
- **Images and other assets:** Display visual content.
    

The browser parses HTML, builds the DOM, processes CSS, executes JavaScript, and renders the webpage on the screen.

---

## 3. Complete Client–Server Architecture Diagram

Understand the following diagram carefully.

```
              USER
                |
                |
         Enters Website URL
                |
                v
       +------------------+
       |      CLIENT      |
       |                  |
       |  Web Browser     |
       |                  |
       | HTML             |
       | CSS              |
       | JavaScript       |
       +------------------+
                |
                |
          HTTP Request
                |
                v
       +------------------+
       |      SERVER      |
       |                  |
       | Node.js          |
       | Apache           |
       | Nginx            |
       | PHP / Python     |
       +------------------+
                |
                |
         Backend Processing
                |
                v
       +------------------+
       |     DATABASE     |
       |                  |
       | MySQL            |
       | MongoDB          |
       | PostgreSQL       |
       +------------------+
                |
          Database Response
                |
                v
       +------------------+
       |      SERVER      |
       +------------------+
                |
          HTTP Response
                |
                v
       +------------------+
       |      CLIENT      |
       |                  |
       | Browser Displays |
       | Website          |
       +------------------+
```

---

## 4. Understanding Client-Side Technologies

Client-side development refers to the code that runs in the user's browser.

The three major technologies are:

### 1. HTML – Structure

HTML defines the structure of a webpage.

Example:

```
<h1>Welcome to My Website</h1>

<p>This is my first webpage.</p>

<button>Click Me</button>
```

### 2. CSS – Styling

CSS controls how the webpage looks.

Example:

```
h1 {
    color: blue;
    text-align: center;
}

button {
    background-color: green;
    color: white;
}
```

### 3. JavaScript – Functionality

JavaScript makes the webpage interactive.

Example:

```
document.querySelector("button")
    .addEventListener("click", function() {
        alert("Button Clicked!");
    });
```

### Client-Side Summary

|Technology|Responsibility|
|---|---|
|HTML|Structure|
|CSS|Presentation|
|JavaScript|Functionality and interactivity|
|Browser|Executes and displays the webpage|

---

## 5. Understanding Server-Side Technologies

Server-side development refers to the code that executes on the server rather than in the user's browser.

The server handles business logic, authentication, database operations, and HTTP responses.

### Popular Backend Technologies

|Technology|Description|
|---|---|
|Node.js|Executes JavaScript on the server|
|Express.js|Backend web framework for Node.js|
|PHP|Server-side programming language|
|Python|Backend development using Django and Flask|
|Java|Backend development using Spring Boot|
|ASP.NET|Microsoft's backend development framework|

### Example: Node.js Backend

```
const http = require("http");

const server = http.createServer((req, res) => {

    res.writeHead(200, {
        "Content-Type": "text/plain"
    });

    res.end("Hello from Node.js Server!");

});

server.listen(3000, () => {
    console.log("Server Started");
});
```

When a browser sends a request to this server, it responds with:

```
Hello from Node.js Server!
```

---

## 6. Difference Between Client-Side and Server-Side

|Client-Side|Server-Side|
|---|---|
|Runs in the browser|Runs on the server|
|HTML, CSS, JavaScript|Node.js, PHP, Python, Java|
|Handles UI and interactions|Handles business logic|
|Displays website content|Processes requests|
|Can validate input for user experience|Must validate input securely|
|Communicates with backend APIs|Communicates with databases|
|User can inspect client-side code|Backend implementation is not normally exposed to the browser|

---

## 7. Practical Example: How Login Works

Suppose you visit a website and enter:

- Email: [student@gmail.com](mailto:student@gmail.com)
    
- Password: 123456
    

What happens when you click the Login button?

### Step-by-Step Working

1. User enters email and password in the browser.
    
2. JavaScript collects the entered values.
    
3. Browser sends the login request to the backend server using HTTP/HTTPS.
    
4. Backend server receives the email and password.
    
5. Server checks the user information against the database.
    
6. Database returns the matching account information.
    
7. Server verifies the password against its securely stored password hash.
    
8. Server sends a success or failure response.
    
9. Browser displays the appropriate message.
    

### Login Architecture

```
USER
 |
 v
LOGIN FORM (HTML + CSS)
 |
 v
JAVASCRIPT
 |
 | HTTP POST REQUEST
 v
BACKEND SERVER (Node.js)
 |
 v
DATABASE (MySQL / MongoDB)
 |
 | User Information
 v
BACKEND VALIDATION
 |
 | HTTP RESPONSE
 v
BROWSER
 |
 v
LOGIN SUCCESS / LOGIN FAILED
```

**Important Security Point:** Passwords should never be stored as plain text in a database. They should be stored using secure password hashing techniques.

---

## 8. Practical Example: How a Search Feature Works

Suppose you open an e-commerce website and search for a mobile phone.

### Step-by-Step Working

1. User enters `iPhone` in the search box.
    
2. JavaScript captures the search text.
    
3. Browser sends a request to the backend API.
    
4. Backend searches for matching products in the database.
    
5. Database returns matching product records.
    
6. Backend sends the results to the browser, usually in JSON format.
    
7. JavaScript displays the products on the webpage.
    

### Search Working Diagram

```
User Searches "iPhone"
          |
          v
     JavaScript
          |
          v
      HTTP Request
          |
          v
    Backend Server
          |
          v
       Database
          |
          v
   Matching Products
          |
          v
     JSON Response
          |
          v
      JavaScript
          |
          v
  Display Search Results
```

---

## 9. Important Concepts to Remember

|Term|Meaning|
|---|---|
|Client|Application that requests a service|
|Server|System that processes requests|
|Browser|Software used to access websites|
|URL|Address of a web resource|
|DNS|Converts domain names into IP addresses|
|IP Address|Network address used to identify a device|
|HTTP|Protocol for web communication|
|HTTPS|Secure HTTP communication using TLS|
|Frontend|User-facing part of an application|
|Backend|Server-side part of an application|
|API|Interface that allows software systems to communicate|
|Database|Stores and manages application data|
|Request|Message sent by the client|
|Response|Message returned by the server|
|DOM|Document Object Model representing HTML elements|

---

## 10. Test Your Understanding – Scenario-Based Questions

### Question 1: Website Loading

A student enters `www.google.com` in the browser and presses Enter.

Answer the following:

1. Which technology helps convert the domain name into an IP address?
    
2. Which component sends the HTTP request?
    
3. Where does the request go?
    
4. Which technologies are responsible for the webpage structure and design?
    
5. Who sends the HTTP response?
    

### Question 2: Login Application

You are developing a login application using HTML, CSS, JavaScript, Node.js, and MySQL.

Identify:

1. Which technology creates the login form?
    
2. Which technology styles the login form?
    
3. Which technology collects the email and password?
    
4. Which technology handles the login request?
    
5. Where is user information stored?
    
6. Who verifies the user's credentials?
    

### Question 3: E-Commerce Application

A customer searches for a product on an online shopping website.

Explain the complete communication process between:

1. Browser
    
2. JavaScript
    
3. Backend Server
    
4. Database
    
5. Browser Response
    

---

## 11. Final Summary

Whenever a user enters a URL and presses Enter, a series of operations takes place behind the scenes.

### Remember This Complete Flow

```
USER
  |
  v
BROWSER
  |
  v
URL ENTERED
  |
  v
DNS LOOKUP
  |
  v
SERVER CONNECTION
  |
  v
HTTP REQUEST
  |
  v
BACKEND SERVER
  |
  v
DATABASE (IF REQUIRED)
  |
  v
BACKEND PROCESSES REQUEST
  |
  v
HTTP RESPONSE
  |
  v
BROWSER RECEIVES RESPONSE
  |
  v
HTML + CSS + JAVASCRIPT
  |
  v
WEBSITE DISPLAYED TO USER
```

### The Most Important Concepts to Understand

- **Frontend:** Responsible for what the user sees and interacts with.
    
- **Backend:** Responsible for processing requests and implementing application logic.
    
- **Database:** Responsible for storing and retrieving information.
    
- **Client and Server:** Communicate using HTTP/HTTPS protocols.
    
- **Browser:** Receives resources, processes HTML, CSS and JavaScript, and displays the website.
    

**Happy Learning and Keep Practicing!**