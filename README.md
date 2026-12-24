# Expense Tracker | Python & Streamlit

A simple, interactive, and beginner-friendly **Expense Tracker** built using Python and Streamlit. This project helps users record, manage, and monitor their daily expenses through an interactive web interface.

The project demonstrates the practical implementation of fundamental Python programming concepts, including **functions, loops, conditional statements, and file handling**, with a simple `.txt` file used for data storage instead of a database.

It is designed for Python beginners, students, and aspiring developers who want to understand how core programming concepts work together in a practical application.

---

## Project Overview

The Expense Tracker allows users to manage their everyday expenses through a user-friendly Streamlit interface.

The backend is developed using fundamental Python concepts, while Streamlit provides an interactive frontend. All expense records are stored in a plain text file, making the project lightweight and easy to understand.

### Key Highlights

- Built using core Python programming concepts.
- Interactive frontend developed with Streamlit.
- File-based data storage using `.txt` files.
- Modular backend logic using Python functions.
- Conditional statements for handling application logic.
- Loops for processing and displaying expense records.
- Beginner-friendly project structure.

---

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend logic and application development |
| Streamlit | Interactive frontend and user interface |
| Text File (`.txt`) | Persistent expense data storage |
| File Handling | Reading and writing expense records |

---

## Core Python Concepts Implemented

One of the primary objectives of this project is to demonstrate how fundamental Python programming concepts can be applied to build a functional application.

### 1. Functions

Functions are used to divide the application into smaller, reusable, and manageable components.

Examples of functionality that can be implemented through functions:

- Adding a new expense.
- Reading existing expense records.
- Calculating total expenses.
- Displaying expense details.
- Saving expense information to a text file.

Example:

```python
def add_expense(amount, category, description):
    # Logic to add a new expense
    pass
```

### 2. Loops

Loops are used to iterate through expense records and perform repetitive operations.

Examples:

- Reading multiple expense entries from a text file.
- Displaying all recorded expenses.
- Calculating the total amount spent.
- Processing individual expense records.

Example:

```python
total_expense = 0

for expense in expenses:
    total_expense += expense["amount"]
```

### 3. Conditional Statements

Conditional statements (`if`, `elif`, and `else`) are used to control the application's execution based on user input and application requirements.

Examples:

- Checking whether the expense amount is valid.
- Handling empty expense records.
- Identifying the selected expense category.
- Displaying appropriate success or error messages.
- Handling different user actions.

Example:

```python
if amount > 0:
    print("Valid expense amount")
else:
    print("Please enter a valid amount")
```

### 4. File Handling

Python file handling is used to store and retrieve expense information without requiring a database.

The application uses:

- `open()` to access the text file.
- `write()` to save expense records.
- `read()` to retrieve stored records.
- `with` statement to manage file operations safely.

---

## Data Storage Approach

Unlike applications that use databases such as MySQL, PostgreSQL, or MongoDB, this project uses a simple `.txt` file to maintain expense records.

**Storage File:** `[expenses.txt]`

The application follows a basic file-based storage approach:

1. Users enter their expense details through the Streamlit interface.
2. Python processes the submitted information.
3. Expense records are written into the text file.
4. When required, the application reads the file.
5. Retrieved records are processed and displayed through Streamlit.

### Why Text File Storage?

- Easy to implement and understand.
- No database installation or configuration required.
- Demonstrates practical Python file-handling concepts.
- Suitable for small learning-oriented applications.
- Provides persistent storage between application sessions, provided the file remains available.

**Note:** This storage approach is intended for learning and small-scale projects. Larger applications would benefit from SQLite or a production database.

---

## Streamlit Frontend

The frontend is developed using **Streamlit**, a Python framework for building interactive web applications.

It allows users to interact with the Expense Tracker without directly executing backend functions.

### User Interface Capabilities

- Enter expense amounts.
- Select expense categories.
- Add expense descriptions.
- Submit and save expense records.
- View previously recorded expenses.
- View calculated expense totals.

*Note: The exact interface features depend on the implemented application.*

---

## Project Structure

The following is a suggested project structure. Update the file names according to your actual repository.

```text
Expense-Tracker/
│
├── app.py                  # Streamlit application entry point
│
├── [backend.py]            # Python backend logic
│
├── [expenses.txt]          # File used to store expense records
│
├── requirements.txt        # Project dependencies
│
└── README.md               # Project documentation
```

---

## Installation and Setup

Follow these steps to run the project locally.

### Prerequisites

Make sure you have the following installed:

- Python 3.9 or above (replace with your actual supported version).
- pip (Python package manager).
- VS Code or any preferred code editor.

### Step 1: Clone the Repository

```bash
git clone [YOUR_GITHUB_REPOSITORY_URL]
```

### Step 2: Navigate to the Project Directory

```bash
cd Expense-Tracker
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

Activate the virtual environment.

**Windows:**

```bash
venv\Scripts\activate
```

** macOS / Linux:**

```bash
source venv/bin/activate
```

### Step 4: Install Dependencies

```bash
pip install -r requirements.txt
```

If you do not have a `requirements.txt` file yet, install Streamlit directly:

```bash
pip install streamlit
```

### Step 5: Run the Application

```bash
streamlit run app.py
```

The application will start locally. Open the URL displayed in your terminal, usually:

```text
http://localhost:8501
```

---

## How to Use the Application

1. **Launch the Application:** Run the Streamlit application using the command provided above.
2. **Enter Expense Details:** Provide the expense amount, category, and description.
3. **Submit Expense:** Submit the information through the interface.
4. **Save Records:** The backend processes the information and stores it in the `.txt` file.
5. **View Expenses:** View previously recorded expenses through the application.
6. **Monitor Spending:** Check the calculated expense total, if implemented.

---

## Dependencies

The project uses the following dependencies:

| Package | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | Interactive web interface |

**requirements.txt**

```text
streamlit==[YOUR_STREAMLIT_VERSION]
```

To check your installed Streamlit version:

```bash
pip show streamlit
```

To generate a complete dependency list:

```bash
pip freeze > requirements.txt
```

---

## Features

- Simple and interactive expense management interface.
- Add and store expense records.
- Persistent storage using a text file.
- Python functions for reusable application logic.
- Loops for processing expense records.
- Conditional statements for decision-making.
- File handling for reading and writing data.
- Streamlit-based frontend.
- Beginner-friendly application architecture.

---

## Future Improvements

The project can be extended with additional functionality as development progresses.

Potential improvements include:

- **Expense Editing:** Allow users to modify existing expense records.
- **Expense Deletion:** Add functionality to delete selected records.
- **Category-wise Analysis:** Display spending breakdowns by category.
- **Date-wise Filtering:** Filter expenses by date, month, or year.
- **Data Visualization:** Integrate Matplotlib or Plotly for interactive charts.
- **Database Integration:** Replace text file storage with SQLite or PostgreSQL.
- **Budget Management:** Allow users to set monthly budgets.
- **Export Functionality:** Download expense reports in CSV or Excel format.
- **User Authentication:** Introduce login and individual expense management.

---

## Learning Outcomes

Through this project, I explored and implemented:

- Python functions and modular programming.
- Loops and iterative operations.
- Conditional statements and decision-making.
- File handling and persistent data storage.
- Connecting Python backend logic with a Streamlit frontend.
- Building and running an interactive Python web application.
- Organizing a practical Python project.

---

## Author

**[YOUR NAME]**

- GitHub: [YOUR GITHUB PROFILE URL]
- LinkedIn: [YOUR LINKEDIN PROFILE URL]

---

## Project Status

**Status:** [Completed / In Progress]

This project was developed as a practical implementation of Python programming fundamentals, with a focus on building a functional application using simple and understandable programming techniques.

If you find this project useful for learning Python, feel free to explore the repository and share your feedback.

**If you like this project, consider giving it a ⭐ on GitHub!**
