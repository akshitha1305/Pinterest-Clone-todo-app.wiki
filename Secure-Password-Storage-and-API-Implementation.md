# Secure Password Storage
## Purpose:
This section outlines the steps for securely storing user account credentials, specifically the password, using the bcrypt hashing algorithm. The steps include research on secure hashing, schema creation, and implementation in the backend.
### 1. Research and Implement bcrypt for Password Storage
bcrypt is a hashing algorithm designed for securely storing passwords. By hashing passwords, we ensure that even if the database is compromised, attackers won't have access to the actual passwords.
### bcrypt Installation:
`npm install bcryptjs`
### Hashing a Password:
Here's an example of how to hash a password using bcrypt:
`const bcrypt = require('bcryptjs');

// Number of rounds for generating salt
const saltRounds = 10;

// Function to hash a password
const hashPassword = async (password) => {
    const salt = await bcrypt.genSalt(saltRounds);
    const hashedPassword = await bcrypt.hash(password, salt);
    return hashedPassword;
};

// Example usage in registration
const hashedPassword = await hashPassword(userPassword);
`
### Storing Hashed Password in Database:
The hashed password is stored in the database in place of the plain-text password. This ensures that even in the case of a database breach, user passwords remain secure.

## 2. Create a SQL Database Schema
### Schema:
We’ll store user credentials in a database table. The schema includes fields for username, email, and the securely hashed password.
`CREATE TABLE users ( <br/>
    id SERIAL PRIMARY KEY, <br/>
    username VARCHAR(255) UNIQUE NOT NULL, <br/>
    email VARCHAR(255) UNIQUE NOT NULL, <br/>
    password VARCHAR(255) NOT NULL <br/>
);
`
# User Registration and Login
## Purpose:
This section explains how to create API endpoints for user registration and login. It covers validating user credentials, saving the hashed password in the database, and authenticating users during login.
## 1. User Registration API
The user registration API accepts user credentials (username, email, password) and securely stores the hashed password in the database.
**Route:** /api/register
**Method:** POST
**Request Payload:**
* username: The user's chosen username (must be unique).
* email: The user’s email (must be unique).
* password: The user’s password (will be hashed using bcrypt).
### Code for User Registration:
`const express = require('express');
const bcrypt = require('bcryptjs');
const User = require('../models/User');
const router = express.Router();

router.post('/register', async (req, res) => {
    const { username, email, password } = req.body;

    // Hash the user's password
    const hashedPassword = await bcrypt.hash(password, 10);

    try {
        // Create new user
        const newUser = new User({
            username,
            email,
            password: hashedPassword
        });

        // Save user to the database
        await newUser.save();
        res.status(201).json({ message: 'User registered successfully' });
    } catch (err) {
        res.status(400).json({ message: 'Error registering user', error: err });
    }
});
`
This code handles the registration process, ensuring that passwords are hashed before being saved to the database.
## User Login API
The login API authenticates users by validating their email and checking if the entered password matches the stored hashed password.
**Route: ** /api/login
**Method:** POST
**Request Payload:**
* email: The user’s email.
* password: The user’s password (will be checked against the stored hashed password).
### Code for User Login:
`router.post('/login', async (req, res) => {
    const { email, password } = req.body;

    try {
        // Find user by email
        const user = await User.findOne({ email });
        if (!user) {
            return res.status(400).json({ message: 'Invalid email or password' });
        }

        // Compare entered password with the stored hashed password
        const isMatch = await bcrypt.compare(password, user.password);
        if (!isMatch) {
            return res.status(400).json({ message: 'Invalid email or password' });
        }

        res.status(200).json({ message: 'Login successful' });
    } catch (err) {
        res.status(500).json({ message: 'Server error', error: err });
    }
});
`
