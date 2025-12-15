# Redux Toolkit CRUD Dashboard

This project is a React.js dashboard application that demonstrates how to fetch data from a public GET API and manage it using Redux Toolkit. The application supports full CRUD (Create, Read, Update, Delete) operations and displays data in a clean dashboard table.

---

## Features

- Fetch data from a public API
- State management using Redux Toolkit
- Create new records (local Redux state)
- Read and display data in a table
- Update existing records
- Delete records
- Loading and error handling
- Clean and modular project structure

---

## Tech Stack

- React.js
- Redux Toolkit
- JavaScript (ES6+)
- Axios / Fetch API
- HTML5
- CSS3

---

## API Used

Public API used for fetching data:

https://jsonplaceholder.typicode.com/users

Note: This is a mock API. Create, Update, and Delete operations are handled locally in Redux state.

---

## CRUD Operations Using Redux Toolkit

Create  
Add a new record to the Redux store.

Read  
Fetch data from the API and display it in a table.

Update  
Edit an existing record and update Redux state.

Delete  
Remove a record from Redux state.

---

## How to Run the Project Locally

### Step 1: Clone the Repository

git clone https://github.com/gadhwal-10/Redux-CRUD-Assign

---

### Step 2: Navigate to the Project Folder

cd assign

---

### Step 3: Install Dependencies

npm install

---

### Step 4: Start the Development Server

npm start

---

The application will run on:

http://localhost:3000

---

## Node.js Compatibility Issue

If you encounter the following error:

ERR_OSSL_EVP_UNSUPPORTED

This happens due to incompatibility between Node.js v17+ and older webpack versions used by react-scripts.

### Solution:

- Use Node.js v16 LTS  
OR  
- Enable OpenSSL legacy provider

---

## Assignment Objectives Covered

- Fetch data from a public GET API
- Store and manage data using Redux Toolkit
- Implement CRUD operations
- Display data in a dashboard table
- Handle loading and error states
- Maintain a clean project structure

---

## Author

Aryan Gadhwal

---

## License

This project is for educational and assignment purposes only.
