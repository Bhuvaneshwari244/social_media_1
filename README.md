# 🌐 CodeAlpha Social Media Application

![Node.js](https://img.shields.io/badge/Node.js-Runtime-green)
![Express.js](https://img.shields.io/badge/Express.js-Backend-black)
![HTML5](https://img.shields.io/badge/HTML5-Frontend-orange)
![CSS3](https://img.shields.io/badge/CSS3-Styling-blue)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-yellow)

A basic full-stack social media web application developed using **HTML, CSS, JavaScript, Node.js, and Express.js** as part of the CodeAlpha Internship.

The application allows users to register, log in, create posts, view a social feed, like posts, comment on posts, and follow other users.

This project demonstrates practical implementation of frontend-backend integration, RESTful APIs, HTTP methods, asynchronous JavaScript, array manipulation, event handling, and in-memory data management.

---

## 📌 1. Project Overview

A social media application is a web-based platform that enables users to create and share content and interact with other users.

This project implements the fundamental features of a social networking platform.

The application follows a client-server architecture:

- **Frontend:** Provides the user interface and handles user interactions.
- **Backend:** Processes requests and manages application logic.
- **Data Storage:** Uses JavaScript arrays and objects to maintain users and posts temporarily.
- **Communication:** Uses HTTP requests and JSON data to exchange information between frontend and backend.

## 🎯 2. Project Objectives

- Develop a basic full-stack social media application.
- Implement user registration and login functionality.
- Create and display user-generated posts.
- Implement likes, comments, and follow functionality.
- Understand REST API development using Express.js.
- Learn frontend and backend communication.
- Practice asynchronous programming using JavaScript.
- Understand data manipulation using JavaScript arrays and objects.

## ✨ 3. Features

### 3.1 User Registration

Allows new users to create an account using:
- Username
- Password
- Optional bio

**Implementation techniques:**
- Form input handling
- HTTP POST requests
- JSON data transfer
- Duplicate username checking
- Array-based user storage

### 3.2 User Login

Allows registered users to access the application using their credentials.

**Implementation techniques:**
- Credential matching
- Array searching using `find()`
- Conditional statements
- Authentication response handling
- Dynamic UI visibility using DOM manipulation

### 3.3 Create Posts

Allows logged-in users to publish status updates.

**Implementation techniques:**
- Textarea input handling
- JavaScript object creation
- HTTP POST requests
- Array insertion using `unshift()`
- Dynamic feed refreshing

### 3.4 Social Media Feed

Displays posts created by different users.

Each post contains:
- Author name
- Post content
- Like count
- Comments
- Like and follow actions

**Implementation techniques:**
- HTTP GET requests
- Array iteration using `map()` and `forEach()`
- Dynamic HTML generation
- DOM manipulation
- Array-to-string conversion using `join()`

### 3.5 Like Posts

Allows users to like posts.

**Implementation techniques:**
- Post identification using `find()`
- Duplicate-like prevention using `includes()`
- Array insertion using `push()`
- Conditional logic

### 3.6 Comment on Posts

Allows users to add comments to existing posts.

**Implementation techniques:**
- Dynamic input identification
- Object creation for comments
- Array insertion using `push()`
- User identification
- Dynamic comment rendering

### 3.7 Follow Users

Allows users to follow other users.

**Implementation techniques:**
- User identification
- Array-based following lists
- Duplicate-follow prevention using `includes()`
- Conditional validation
- HTTP POST requests

---

## 🛠️ 4. Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Defines the application structure |
| CSS3 | Provides styling and layout |
| JavaScript | Implements frontend interactions and application logic |
| Node.js | Executes JavaScript on the server |
| Express.js | Handles backend routing and HTTP requests |
| Body-parser | Parses incoming JSON request bodies |
| CORS | Enables Cross-Origin Resource Sharing |
| Fetch API | Communicates with backend API endpoints |
| JSON | Exchanges data between frontend and backend |
| npm | Manages Node.js dependencies |

---

## 🧠 5. Concepts, Techniques, Methods and Programming Fundamentals

This section explains the main technical concepts used in the project, why they are required, and how they are implemented.

### 5.1 Full-Stack Web Development

**Definition:**

Full-stack development involves building both the frontend and backend components of a web application.

**Frontend:**
- HTML structures the page.
- CSS styles the page.
- JavaScript handles user interactions.

**Backend:**
- Node.js runs server-side JavaScript.
- Express.js handles incoming requests and sends responses.

**Application in this project:**

The frontend sends user actions to the Express backend. The backend processes those actions and returns JSON responses.

### 5.2 Client-Server Architecture

**Definition:**

Client-server architecture is a computing model in which a client sends requests to a server, and the server processes those requests and returns responses.

**Working process:**

1. User performs an action in the browser.
2. Frontend JavaScript sends an HTTP request.
3. Express.js receives the request.
4. Backend processes the requested operation.
5. Server returns a response.
6. Frontend updates the user interface.

### 5.3 REST API (Representational State Transfer)

**Definition:**

REST is an architectural style used to design APIs that allow applications to communicate through standard HTTP methods.

**Application in this project:**

The frontend communicates with the Express backend through API endpoints.

| HTTP Method | Purpose | Project Usage |
|---|---|---|
| GET | Retrieve data | Fetch social media posts |
| POST | Submit or create data | Register, login, create posts, like, comment, follow |

### 5.4 HTTP Methods

**GET Method**

Used to retrieve information from the server.

Example:

```javascript
fetch('/posts')
    .then(response => response.json());
```

In this project, GET retrieves the social media feed.

**POST Method**

Used to send data to the server for processing.

Example:

```javascript
fetch('/posts', {
    method: 'POST',
    headers: {
        'Content-Type': 'application/json'
    },
    body: JSON.stringify({
        userId: currentUser.id,
        content: 'Hello World!'
    })
});
```

In this project, POST is used for registration, login, post creation, likes, comments, and following users.

### 5.5 CRUD Operations

**Definition:**

CRUD represents the four basic operations used to manage application data.

- **C – Create:** Add new data.
- **R – Read:** Retrieve existing data.
- **U – Update:** Modify existing data.
- **D – Delete:** Remove existing data.

**Application in this project:**

| Operation | Implementation |
|---|---|
| Create | Register users, create posts, add comments |
| Read | Retrieve posts and display the feed |
| Update | Add likes and update following lists |
| Delete | Not implemented in the current version |

The project implements selected CRUD operations rather than a complete CRUD system.

### 5.6 DOM Manipulation (Document Object Model)

**Definition:**

The DOM represents an HTML document as a tree of objects. JavaScript can access and modify these objects dynamically.

**Techniques used:**

- `document.getElementById()`
- `innerText`
- `innerHTML`
- `style.display`
- `createElement()`
- `appendChild()`

**Example:**

```javascript
document.getElementById('auth-view').style.display = 'none';

document.getElementById('app-view').style.display = 'block';
```

**Application:**

After successful login, the authentication section is hidden and the main application interface is displayed.

### 5.7 Event Handling

**Definition:**

Event handling allows JavaScript to respond to user actions such as clicking buttons and entering information.

**Application in this project:**

HTML buttons call JavaScript functions through inline `onclick` handlers.

Example:

```html
<button onclick="login()">Login</button>

<button onclick="register()">Register</button>

<button onclick="createPost()">Post Status</button>
```

When a user clicks a button, the corresponding JavaScript function executes.

### 5.8 Asynchronous JavaScript

**Definition:**

Asynchronous programming allows operations such as API requests to execute without blocking the main JavaScript execution flow while waiting for a response.

**Techniques used:**

- `async`
- `await`
- `fetch()`
- Promise-based operations

**Example:**

```javascript
async function loadPosts() {

    const response = await fetch('/posts');

    const posts = await response.json();

    console.log(posts);
}
```

**Application:**

The application uses asynchronous functions for registration, login, post creation, feed retrieval, likes, comments, and following.

### 5.9 Fetch API

**Definition:**

The Fetch API provides a JavaScript interface for making HTTP requests and receiving responses from servers.

**Application:**

The frontend uses `fetch()` to communicate with Express API routes.

It supports:
- Sending GET requests.
- Sending POST requests.
- Sending JSON data.
- Receiving server responses.

### 5.10 JSON (JavaScript Object Notation)

**Definition:**

JSON is a lightweight data-interchange format used to exchange structured information between applications.

**Methods used:**

- `JSON.stringify()` converts JavaScript objects into JSON strings.
- `response.json()` converts JSON responses into JavaScript objects.

Example:

```javascript
const user = {
    username: "testuser",
    password: "test123"
};

const jsonData = JSON.stringify(user);
```

**Application:**

User details, post content, likes, and comments are transferred between frontend and backend using JSON.

### 5.11 Express.js Routing

**Definition:**

Routing determines how a server responds to requests made to specific URLs and HTTP methods.

Example:

```javascript
app.post('/register', (req, res) => {

    const { username, password } = req.body;

    res.json({
        success: true
    });

});
```

**Application:**

Express routes handle registration, login, post creation, feed retrieval, likes, comments, and following.

### 5.12 Middleware

**Definition:**

Middleware functions execute during the request-response cycle. They can process incoming requests, modify request and response objects, and pass control to the next middleware.

**Middleware used:**

```javascript
app.use(bodyParser.json());

app.use(cors());

app.use(express.static(__dirname));
```

**Explanation:**

- `bodyParser.json()` parses incoming JSON request bodies.
- `cors()` enables Cross-Origin Resource Sharing.
- `express.static()` serves static frontend files such as HTML and CSS.

### 5.13 JavaScript Array Methods

Array methods are important in this project because users and posts are maintained using arrays.

| Method | Definition | Application |
|---|---|---|
| `push()` | Adds an element to the end of an array | Adds users, likes, comments, and followed user IDs |
| `unshift()` | Adds an element to the beginning of an array | Places newly created posts at the top of the feed |
| `find()` | Returns the first matching element | Finds users and posts by conditions |
| `includes()` | Checks whether an array contains a value | Prevents duplicate likes and follows |
| `map()` | Transforms array elements into a new array | Adds author information to posts |
| `forEach()` | Executes a function for each array element | Displays posts in the frontend |
| `join()` | Combines array elements into a string | Combines rendered comments |

**Example:**

```javascript
const users = [];

users.push({
    id: 1,
    username: "testuser"
});

const user = users.find(
    u => u.username === "testuser"
);

console.log(user);
```

### 5.14 JavaScript Objects

**Definition:**

Objects store related information as key-value pairs.

Example of a user object:

```javascript
const user = {
    id: 101,
    username: "testuser",
    password: "test123",
    bio: "Web developer",
    following: []
};
```

Example of a post object:

```javascript
const post = {
    id: 201,
    userId: 101,
    content: "Learning JavaScript",
    likes: [],
    comments: []
};
```

**Application:**

Objects represent users, posts, likes, and comments in the backend.

### 5.15 In-Memory Data Storage

**Definition:**

In-memory storage maintains application data in the server's RAM using variables, arrays, and objects instead of a permanent database.

**Implementation:**

```javascript
let users = [];

let posts = [];
```

**Advantages:**
- Simple to implement.
- Useful for learning and prototyping.
- Does not require database configuration.

**Limitations:**
- Data is lost when the server restarts.
- Not suitable for permanent storage.
- Does not provide database-level querying or persistence.

### 5.16 Conditional Statements and Validation

**Definition:**

Conditional statements execute different blocks of code depending on whether a condition is true or false.

Example:

```javascript
if (user) {
    console.log("Login successful");
} else {
    console.log("Invalid credentials");
}
```

**Application:**

Conditional statements are used for:
- Checking duplicate usernames.
- Validating login credentials.
- Checking whether a post exists.
- Preventing duplicate likes.
- Preventing duplicate follows.
- Preventing a user from following themselves.

### 5.17 Unique ID Generation

The backend defines a helper function to generate numeric IDs.

```javascript
const generateId = () => Math.floor(Math.random() * 10000);
```

**Methods used:**
- `Math.random()` generates a pseudo-random number.
- `Math.floor()` rounds the number down to an integer.

These IDs identify users and posts in the in-memory arrays.

**Limitation:** Random IDs are not guaranteed to be unique. A production application should use a reliable unique identifier mechanism.

---

## ⚙️ 6. Implementation Methods and Backend API Endpoints

The following endpoints are implemented in `server.js`.

| HTTP Method | API Endpoint | Functionality |
|---|---|---|
| POST | `/register` | Registers a new user |
| POST | `/login` | Checks login credentials |
| POST | `/posts` | Creates a new post |
| GET | `/posts` | Retrieves all posts |
| POST | `/posts/like` | Adds a like to a post |
| POST | `/posts/comment` | Adds a comment |
| POST | `/follow` | Follows another user |

### 6.1 Registration Logic

1. Receive username, password, and bio.
2. Search the users array using `find()`.
3. Check whether the username already exists.
4. If it exists, return an error message.
5. Otherwise, generate an ID.
6. Create a user object.
7. Add the user to the users array using `push()`.

### 6.2 Login Logic

1. Receive username and password.
2. Search for a matching user.
3. Compare the supplied credentials.
4. Return the user object when a match is found.
5. Otherwise, return an invalid credentials message.

### 6.3 Post Creation Logic

1. Receive the user ID and post content.
2. Generate a post ID.
3. Create a post object with empty likes and comments arrays.
4. Insert the post using `unshift()`.
5. Return a success response.

### 6.4 Feed Retrieval Logic

1. Retrieve the posts array.
2. Use `map()` to process each post.
3. Find the corresponding author from the users array.
4. Add the author's username to the returned post object.
5. Send the feed as JSON.

### 6.5 Like Logic

1. Receive the post ID and user ID.
2. Find the corresponding post.
3. Check whether the user has already liked it using `includes()`.
4. If not, add the user ID to the likes array.
5. Return the response.

### 6.6 Comment Logic

1. Receive post ID, user ID, and comment text.
2. Find the post and user.
3. Create a comment object containing the username and comment text.
4. Add the comment to the post's comments array.
5. Return a success response.

### 6.7 Follow Logic

1. Receive follower ID and author ID.
2. Find the follower in the users array.
3. Check whether the author ID is already in the following array.
4. Add the author ID if not already followed.
5. Return an appropriate response.

---

## 🔄 7. Application Workflow

```text
             User Opens Application
                       |
                       v
                Registration / Login
                       |
                       v
                Backend Validation
                       |
                       v
                 User Authentication
                       |
                       v
                Social Media Dashboard
                       |
          +------------+------------+
          |            |            |
          v            v            v
      Create Post    View Feed    Follow User
          |            |            |
          v            v            v
       POST API      GET API      POST API
          |            |            |
          +------------+------------+
                       |
                       v
                Backend Processing
                       |
                       v
                 JSON Response
                       |
                       v
              Update User Interface
```

---

## 🏗️ 8. Project Architecture

The project follows a simple client-server architecture.

### Frontend Layer

**Files:** `index.html`, `style.css`

Responsibilities:
- Display registration and login forms.
- Display the social media feed.
- Accept post and comment input.
- Trigger JavaScript functions.
- Send API requests.

### Backend Layer

**File:** `server.js`

Responsibilities:
- Initialize the Express server.
- Configure middleware.
- Define API routes.
- Process registration and login requests.
- Manage posts, likes, comments, and follows.
- Send JSON responses.

### Data Layer

**Implementation:** JavaScript arrays and objects.

Responsibilities:
- Maintain user records.
- Maintain post records.
- Store likes and comments.
- Maintain following relationships.

---

## 📂 9. Project Structure

```text
social_media_1/
│
├── index.html
│   └── Frontend structure and JavaScript logic
│
├── style.css
│   └── Application styling
│
├── server.js
│   └── Express server and API endpoints
│
├── package.json
│   └── Project configuration and dependencies
│
├── package-lock.json
│   └── Dependency version information
│
├── .gitignore
│   └── Files excluded from Git tracking
│
└── node_modules/
    └── Installed Node.js dependencies
```

---

## 🚀 10. Installation and Setup

### Prerequisites

- Node.js
- npm
- Visual Studio Code or another code editor
- Web browser

### Step 1: Clone the Repository

```bash
git clone https://github.com/Bhuvaneshwari244/social_media_1.git
```

### Step 2: Navigate to the Project Directory

```bash
cd social_media_1
```

### Step 3: Install Dependencies

```bash
npm install
```

### Step 4: Start the Backend Server

```bash
node server.js
```

The server runs at:

```text
http://localhost:3000
```

### Step 5: Open the Application

Visit:

```text
http://localhost:3000
```

Register a user and log in to explore the social media features.

**Note:** The current `package.json` does not define a `start` script. Therefore, use `node server.js` to start the application.

---

## 🧪 11. API Testing

The API endpoints can be tested using Postman or similar API testing tools.

### Example: Register a User

**Method:** POST

**URL:**

```text
http://localhost:3000/register
```

**Request Body:**

```json
{
    "username": "testuser",
    "password": "test123",
    "bio": "Learning web development"
}
```

**Example Response:**

```json
{
    "success": true,
    "message": "Registered successfully! Please login."
}
```

### Example: Retrieve Posts

**Method:** GET

**URL:**

```text
http://localhost:3000/posts
```

This endpoint returns the available posts in JSON format.

---

## 🔐 12. Current Limitations and Security Considerations

This project is an educational prototype. The following limitations should be considered before production deployment:

- **Temporary storage:** User and post data are stored in memory and disappear when the server restarts.
- **Password security:** Passwords are stored and compared as plain text. Password hashing should be implemented.
- **Authentication:** Login returns a user object, but the application does not implement secure sessions or token-based authentication.
- **Authorization:** API routes accept user IDs from request bodies without securely verifying the authenticated identity.
- **Input validation:** More comprehensive server-side validation is required.
- **HTML injection:** User-generated content is inserted into dynamically generated HTML. Safe rendering and output sanitization are needed.
- **ID generation:** Random numeric IDs may collide.
- **Error handling:** API routes need more comprehensive error handling, including cases where a post or user does not exist.

These are opportunities for future improvement, not features currently implemented.

---

## 📚 13. Learning Outcomes

Through this project, I gained practical experience in:

- Understanding full-stack web development.
- Creating frontend interfaces using HTML and CSS.
- Implementing interactive functionality using JavaScript.
- Developing backend applications using Node.js.
- Creating REST API endpoints using Express.js.
- Understanding HTTP GET and POST methods.
- Performing frontend-backend communication.
- Working with JSON data.
- Using JavaScript array methods and objects.
- Implementing asynchronous functions with `async` and `await`.
- Performing DOM manipulation and event handling.
- Managing temporary application data.
- Understanding client-server architecture.

---

## 🔮 14. Future Enhancements

- Integrate MongoDB or MySQL for persistent data storage.
- Implement password hashing using bcrypt.
- Add secure authentication using sessions or JWT.
- Implement post editing and deletion.
- Add user profile pages and profile pictures.
- Support image and video uploads.
- Add follower and following counts.
- Implement notifications.
- Add search functionality.
- Improve responsive design.
- Implement server-side input validation and authorization.

---

## 👩‍💻 15. Author

**Bhuvaneshwari Rebba**

GitHub: [Bhuvaneshwari244](https://github.com/Bhuvaneshwari244)

## 🙌 Acknowledgement

This project was developed as part of the **CodeAlpha Internship Tasks**.

The project provided hands-on experience in frontend development, backend programming, REST API development, JavaScript programming, and full-stack application integration.

---

⭐ If you find this project useful, consider giving the repository a star!
