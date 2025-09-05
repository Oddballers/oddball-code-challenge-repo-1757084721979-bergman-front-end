# oddball-code-challenge-repo-1757084721979-bergman-front-end

# Coding Challenge

## Problem Description
Hi Josh! As a Full Stack Engineer at Wilcore, you’ll be contributing to the development of dynamic forms for VA.gov. This challenge will test your skills in building reusable React components, managing data validation, and developing secure APIs. You will be tasked with creating a simple form that validates user input, utilizes a REST API to submit the data, and ensures compliance with accessibility standards.

## Requirements
- Build a front-end form using React that allows users to input their name, email, and a message.
- Implement client-side validation to ensure:
  - The name is required and must be at least 2 characters long.
  - The email is required and must be a valid email format.
  - The message is required and must be at least 10 characters long.
- Create a mock REST API using Express.js that accepts form submissions and responds with a success message.
- Ensure that your code is accessible according to WCAG 2.1 guidelines.
- Write unit tests for your React components and API endpoints.
- Optimize the form for performance.

## Technical Specifications
- Frontend: React (using functional components and hooks)
- Backend: Express.js (Node.js)
- Validation: Use a library like `Yup` for form validation.
- Testing: Use `Jest` for unit tests.
- Ensure the code follows best practices for accessibility (e.g., using semantic HTML, proper ARIA attributes).
- Create a simple README file documenting how to run the application.

## Evaluation Criteria
- **Functionality (40%)**: Does the form validate the input correctly? Is the REST API functioning as expected?
- **Code Quality (30%)**: Is the code well-structured, readable, and maintainable? Are best practices followed?
- **Accessibility (20%)**: Does the form meet accessibility standards? Are ARIA attributes used appropriately?
- **Testing (10%)**: Are there sufficient unit tests for both the front-end and back-end?

## Submission Instructions
1. Fork this repository and create a new branch for your solution.
2. Implement the solution as specified above.
3. Ensure all tests pass.
4. Submit a pull request with a description of your implementation and any challenges you faced during the development process.
5. Deadline for submission is 90 minutes from receipt of this challenge.

## Starter Code
Below are several starter code files for you to work with. Each file contains some intentional bugs. It's your job to identify and fix them as you complete the challenge.

### 1. `src/Form.js` (React Component)
```javascript
import React, { useState } from 'react';
import * as Yup from 'yup';

const Form = () => {
    const [formData, setFormData] = useState({
        name: '',
        email: '',
        message: ''
    });
    const [errors, setErrors] = useState({});

    const validate = () => {
        const schema = Yup.object().shape({
            name: Yup.string().required('Name is required').min(2, 'Name must be at least 2 characters'),
            email: Yup.string().email('Invalid email').required('Email is required'),
            message: Yup.string().required('Message is required').min(10, 'Message must be at least 10 characters')
        });
        return schema.validate(formData, { abortEarly: false })
            .then(() => true)
            .catch(err => {
                const validationErrors = {};
                err.inner.forEach(e => {
                    validationErrors[e.path] = e.message;
                });
                setErrors(validationErrors);
                return false;
            });
    };

    const handleSubmit = async (e) => {
        e.preventDefault();
        const isValid = await validate();
        if (isValid) {
            // Submit the data to the API
            console.log('Submitting data:', formData);
        }
    };

    return (
        <form onSubmit={handleSubmit}>
            <div>
                <label>Name:</label>
                <input type="text" value={formData.name} onChange={e => setFormData({ ...formData, name: e.target.value })} />
                {errors.name && <span>{errors.name}</span>}
            </div>
            <div>
                <label>Email:</label>
                <input type="email" value={formData.email} onChange={e => setFormData({ ...formData, email: e.target.value })} />
                {errors.email && <span>{errors.email}</span>}
            </div>
            <div>
                <label>Message:</label>
                <textarea value={formData.message} onChange={e => setFormData({ ...formData, message: e.target.value })} />
                {errors.message && <span>{errors.message}</span>}
            </div>
            <button type="submit">Submit</button>
        </form>
    );
};

export default Form;
```

### 2. `server.js` (Express API)
```javascript
const express = require('express');
const bodyParser = require('body-parser');
const cors = require('cors');

const app = express();
const PORT = process.env.PORT || 5000;

app.use(cors());
app.use(bodyParser.json());

app.post('/api/submit', (req, res) => {
    const { name, email, message } = req.body;
    if (!name || !email || !message) {
        return res.status(400).json({ error: 'All fields are required' });
    }
    res.status(200).json({ message: 'Submission successful' });
});

app.listen(PORT, () => {
    console.log(`Server running on port ${PORT}`);
});
```

### 3. `src/App.js` (Main Application Entry)
```javascript
import React from 'react';
import Form from './Form';

const App = () => {
    return (
        <div>
            <h1>Contact Us</h1>
            <Form />
        </div>
    );
};

export default App;
```

### 4. `__tests__/Form.test.js` (Unit Tests)
```javascript
import React from 'react';
import { render, screen, fireEvent } from '@testing-library/react';
import Form from '../src/Form';

test('renders form and validates input', () => {
    render(<Form />);
    
    const nameInput = screen.getByLabelText(/name/i);
    fireEvent.change(nameInput, { target: { value: '' } });
    expect(screen.getByText(/name is required/i)).toBeInTheDocument();

    fireEvent.change(nameInput, { target: { value: 'A' } });
    expect(screen.getByText(/name must be at least 2 characters/i)).toBeInTheDocument();
});
```

### Important Notes:
- Ensure that your development environment is set up to run both the React app and the Express server.
- Look for any bugs or issues in the starter code that may hinder functionality or usability. Address these as you work through the challenge.
- Good luck, Josh! We're excited to see your solution!