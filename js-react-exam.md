# JavaScript Essentials for React - Final Exam

**University of JavaScript**  
**Course:** JS Foundations for React Development  
**Time:** 3 Hours  
**Total Points:** 100

**Instructions:**
- Solve each problem in order
- Write clean, readable code
- Test your solutions
- No syntax errors allowed
- Comments are encouraged

---

## Part 1: Variables and Arrow Functions (10 points)

### Question 1.1 (2 points)
Convert this function declaration to an arrow function:

```javascript
function greet(name) {
    return "Hello, " + name;
}
```

### Question 1.2 (3 points)
Create an arrow function called `calculateTotal` that:
- Takes two parameters: `price` and `quantity`
- Returns the total (price × quantity)
- Uses implicit return (no curly braces)

### Question 1.3 (5 points)
Fix the errors in this code:

```javascript
const getUser = (name, age) => { name: name, age: age };
const double = x => { x * 2 };
```

---

## Part 2: Destructuring (10 points)

### Question 2.1 (4 points)
Extract `name` and `age` from this object using destructuring:

```javascript
const person = {
    name: "Alice",
    age: 28,
    city: "NYC",
    country: "USA"
};

// Your code here
// Should create variables: name and age
```

### Question 2.2 (3 points)
Destructure the first and third elements from this array:

```javascript
const colors = ["red", "green", "blue", "yellow"];

// Your code here
// Should create variables: first and third
```

### Question 2.3 (3 points)
Rewrite this React component to use destructuring in the function parameters:

```javascript
function UserCard(props) {
    return (
        <div>
            <h2>{props.name}</h2>
            <p>{props.email}</p>
        </div>
    );
}
```

---

## Part 3: Template Literals (8 points)

### Question 3.1 (4 points)
Rewrite using template literals:

```javascript
const name = "Bob";
const age = 25;
const message = "My name is " + name + " and I am " + age + " years old.";
```

### Question 3.2 (4 points)
Create a function `createEmailTemplate` that:
- Takes parameters: `name`, `subject`, `message`
- Returns a formatted email using template literals
- Should look like:
```
To: [name]
Subject: [subject]
---
[message]
```

---

## Part 4: Array Methods - map() (12 points)

### Question 4.1 (3 points)
Double each number:

```javascript
const numbers = [2, 4, 6, 8, 10];
// Result should be: [4, 8, 12, 16, 20]
```

### Question 4.2 (4 points)
Extract just the names:

```javascript
const users = [
    { id: 1, name: "Alice", age: 25 },
    { id: 2, name: "Bob", age: 30 },
    { id: 3, name: "Charlie", age: 35 }
];
// Result should be: ["Alice", "Bob", "Charlie"]
```

### Question 4.3 (5 points)
Add a `fullName` property to each user:

```javascript
const users = [
    { firstName: "John", lastName: "Doe", age: 30 },
    { firstName: "Jane", lastName: "Smith", age: 25 }
];
// Result should be:
// [
//     { firstName: "John", lastName: "Doe", age: 30, fullName: "John Doe" },
//     { firstName: "Jane", lastName: "Smith", age: 25, fullName: "Jane Smith" }
// ]
```

---

## Part 5: Array Methods - filter() (10 points)

### Question 5.1 (3 points)
Keep only even numbers:

```javascript
const numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
// Result should be: [2, 4, 6, 8, 10]
```

### Question 5.2 (4 points)
Keep only users over 25 years old:

```javascript
const users = [
    { name: "Alice", age: 22 },
    { name: "Bob", age: 28 },
    { name: "Charlie", age: 35 },
    { name: "Diana", age: 24 }
];
```

### Question 5.3 (3 points)
Keep only products that are in stock:

```javascript
const products = [
    { name: "Laptop", price: 999, inStock: true },
    { name: "Phone", price: 699, inStock: false },
    { name: "Tablet", price: 399, inStock: true }
];
```

---

## Part 6: Spread Operator (12 points)

### Question 6.1 (3 points)
Combine these two arrays:

```javascript
const arr1 = [1, 2, 3];
const arr2 = [4, 5, 6];
// Result should be: [1, 2, 3, 4, 5, 6]
```

### Question 6.2 (4 points)
Update the age property without mutating the original object:

```javascript
const user = {
    name: "Alice",
    age: 25,
    city: "NYC"
};
// Create a new object with age changed to 26
```

### Question 6.3 (5 points)
Add a new item to this array without mutating it:

```javascript
const todos = [
    { id: 1, text: "Learn JavaScript", done: false },
    { id: 2, text: "Build projects", done: true }
];

const newTodo = { id: 3, text: "Master React", done: false };
// Add newTodo to the array
```

---

## Part 7: Ternary Operator (8 points)

### Question 7.1 (3 points)
Convert to ternary operator:

```javascript
let status;
if (age >= 18) {
    status = "adult";
} else {
    status = "minor";
}
```

### Question 7.2 (5 points)
Create a function `getDiscount` that:
- Takes a parameter `isMember` (boolean)
- Returns "20% off" if member, "10% off" if not
- Use ternary operator

Then use it with map to add discount to each user:

```javascript
const users = [
    { name: "Alice", isMember: true },
    { name: "Bob", isMember: false },
    { name: "Charlie", isMember: true }
];
// Result should add discount property to each user
```

---

## Part 8: Logical Operators (10 points)

### Question 8.1 (3 points)
What will these output? Explain why.

```javascript
console.log(true && "Hello");
console.log(false && "Hello");
console.log("" && "Hello");
console.log("World" && "Hello");
```

### Question 8.2 (3 points)
Provide default value using ||:

```javascript
const username = null;
// Create a variable displayName that shows username or "Guest"
```

### Question 8.3 (4 points)
Fix this rendering issue (it shows "0" on screen):

```javascript
const items = [];
// This renders "0" on screen when items is empty:
return <div>{items.length && <p>You have items!</p>}</div>;

// Fix it so nothing renders when items is empty
```

---

## Part 9: Optional Chaining (8 points)

### Question 9.1 (4 points)
Rewrite using optional chaining:

```javascript
const user = {
    profile: {
        address: {
            city: "NYC"
        }
    }
};

const city = user && user.profile && user.profile.address && user.profile.address.city;
```

### Question 9.2 (4 points)
Safely access the street, provide "Unknown" as default:

```javascript
const user = {
    name: "Alice",
    address: {
        city: "NYC"
        // street is missing
    }
};
// Get street with default "Unknown"
```

---

## Part 10: Async/Await (12 points)

### Question 10.1 (6 points)
Convert this Promise chain to async/await:

```javascript
function getUser(id) {
    return fetch(`https://api.example.com/users/${id}`)
        .then(response => response.json())
        .then(data => data)
        .catch(error => console.error(error));
}
```

### Question 10.2 (6 points)
Write an async function `fetchMultipleUsers` that:
- Takes an array of user IDs: `[1, 2, 3]`
- Fetches all users in parallel using `Promise.all`
- Returns array of user data
- Has proper error handling with try/catch

---

## BONUS: Real React Scenario (10 points)

You're building a user list component. Complete this code:

```javascript
const users = [
    { id: 1, name: "Alice", age: 28, active: true },
    { id: 2, name: "Bob", age: 17, active: false },
    { id: 3, name: "Charlie", age: 35, active: true },
    { id: 4, name: "Diana", age: 22, active: false }
];

// Task 1: Filter to show only active adult users (age >= 18 and active === true)

// Task 2: Map to create JSX elements (you can use template strings to simulate JSX)
// Each should look like: `<li key={id}>{name} (Age: {age})</li>`

// Task 3: What if users array is empty or undefined? Add safety check
```

---

# Answer Key

## Part 1: Variables and Arrow Functions

### Question 1.1
```javascript
const greet = (name) => "Hello, " + name;
// or
const greet = name => "Hello, " + name;
```

### Question 1.2
```javascript
const calculateTotal = (price, quantity) => price * quantity;
```

### Question 1.3
```javascript
// Error 1: Missing parentheses around object literal
const getUser = (name, age) => ({ name: name, age: age });
// Better with shorthand:
const getUser = (name, age) => ({ name, age });

// Error 2: Missing return keyword with braces
const double = x => { return x * 2 };
// or remove braces:
const double = x => x * 2;
```

---

## Part 2: Destructuring

### Question 2.1
```javascript
const { name, age } = person;
```

### Question 2.2
```javascript
const [first, , third] = colors;
```

### Question 2.3
```javascript
function UserCard({ name, email }) {
    return (
        <div>
            <h2>{name}</h2>
            <p>{email}</p>
        </div>
    );
}
```

---

## Part 3: Template Literals

### Question 3.1
```javascript
const message = `My name is ${name} and I am ${age} years old.`;
```

### Question 3.2
```javascript
const createEmailTemplate = (name, subject, message) => {
    return `To: ${name}
Subject: ${subject}
---
${message}`;
};

// or
const createEmailTemplate = (name, subject, message) => `To: ${name}
Subject: ${subject}
---
${message}`;
```

---

## Part 4: Array Methods - map()

### Question 4.1
```javascript
const doubled = numbers.map(num => num * 2);
```

### Question 4.2
```javascript
const names = users.map(user => user.name);
```

### Question 4.3
```javascript
const usersWithFullName = users.map(user => ({
    ...user,
    fullName: `${user.firstName} ${user.lastName}`
}));

// or without spread:
const usersWithFullName = users.map(user => ({
    firstName: user.firstName,
    lastName: user.lastName,
    age: user.age,
    fullName: `${user.firstName} ${user.lastName}`
}));
```

---

## Part 5: Array Methods - filter()

### Question 5.1
```javascript
const evens = numbers.filter(num => num % 2 === 0);
```

### Question 5.2
```javascript
const adults = users.filter(user => user.age > 25);
```

### Question 5.3
```javascript
const inStockProducts = products.filter(product => product.inStock);
// or explicitly:
const inStockProducts = products.filter(product => product.inStock === true);
```

---

## Part 6: Spread Operator

### Question 6.1
```javascript
const combined = [...arr1, ...arr2];
```

### Question 6.2
```javascript
const updatedUser = { ...user, age: 26 };
```

### Question 6.3
```javascript
const updatedTodos = [...todos, newTodo];
```

---

## Part 7: Ternary Operator

### Question 7.1
```javascript
const status = age >= 18 ? "adult" : "minor";
```

### Question 7.2
```javascript
const getDiscount = (isMember) => isMember ? "20% off" : "10% off";

const usersWithDiscount = users.map(user => ({
    ...user,
    discount: getDiscount(user.isMember)
}));

// or inline:
const usersWithDiscount = users.map(user => ({
    ...user,
    discount: user.isMember ? "20% off" : "10% off"
}));
```

---

## Part 8: Logical Operators

### Question 8.1
```javascript
console.log(true && "Hello");    // "Hello" - returns right side
console.log(false && "Hello");   // false - returns left side
console.log("" && "Hello");      // "" - empty string is falsy
console.log("World" && "Hello"); // "Hello" - returns right side
```

### Question 8.2
```javascript
const displayName = username || "Guest";
```

### Question 8.3
```javascript
// Fix 1: Check if length is greater than 0
return <div>{items.length > 0 && <p>You have items!</p>}</div>;

// Fix 2: Use double negation
return <div>{!!items.length && <p>You have items!</p>}</div>;

// Fix 3: Use ternary
return <div>{items.length ? <p>You have items!</p> : null}</div>;
```

---

## Part 9: Optional Chaining

### Question 9.1
```javascript
const city = user?.profile?.address?.city;
```

### Question 9.2
```javascript
const street = user?.address?.street ?? "Unknown";
```

---

## Part 10: Async/Await

### Question 10.1
```javascript
async function getUser(id) {
    try {
        const response = await fetch(`https://api.example.com/users/${id}`);
        const data = await response.json();
        return data;
    } catch (error) {
        console.error(error);
    }
}
```

### Question 10.2
```javascript
async function fetchMultipleUsers(ids) {
    try {
        const promises = ids.map(id => 
            fetch(`https://api.example.com/users/${id}`).then(r => r.json())
        );
        const users = await Promise.all(promises);
        return users;
    } catch (error) {
        console.error('Error fetching users:', error);
        return [];
    }
}

// or
async function fetchMultipleUsers(ids) {
    try {
        const users = await Promise.all(
            ids.map(async (id) => {
                const response = await fetch(`https://api.example.com/users/${id}`);
                return response.json();
            })
        );
        return users;
    } catch (error) {
        console.error('Error fetching users:', error);
        return [];
    }
}
```

---

## BONUS: Real React Scenario

```javascript
// Task 1: Filter
const activeAdults = users.filter(user => user.age >= 18 && user.active);

// Task 2: Map to JSX
const userElements = activeAdults.map(user => 
    `<li key=${user.id}>${user.name} (Age: ${user.age})</li>`
);

// Task 3: Safety check
const safeUserElements = users?.filter(user => user.age >= 18 && user.active)
    .map(user => `<li key=${user.id}>${user.name} (Age: ${user.age})</li>`) || [];

// or
const renderUsers = (users) => {
    if (!users || users.length === 0) {
        return "<p>No users found</p>";
    }
    
    return users
        .filter(user => user.age >= 18 && user.active)
        .map(user => `<li key=${user.id}>${user.name} (Age: ${user.age})</li>`);
};

// Complete solution
const activeAdults = (users || [])
    .filter(user => user.age >= 18 && user.active)
    .map(user => `<li key=${user.id}>${user.name} (Age: ${user.age})</li>`);

console.log(activeAdults);
// Result: ['<li key=1>Alice (Age: 28)</li>', '<li key=3>Charlie (Age: 35)</li>']
```

---

## Grading Rubric

**90-100:** Excellent - Ready for React  
**80-89:** Good - Review weak areas  
**70-79:** Fair - More practice needed  
**Below 70:** Keep practicing fundamentals

---

## What to Focus on Based on Your Score

**Scored low on Parts 1-3?** → Practice basic syntax more  
**Scored low on Parts 4-5?** → Focus on array methods  
**Scored low on Parts 6-7?** → Practice immutability and conditionals  
**Scored low on Parts 8-9?** → Study modern JS features  
**Scored low on Part 10?** → Practice async programming  

**Good luck! 🚀**