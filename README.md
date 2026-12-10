# Student Expense Tracker

A simple command-line expense management system built with Python. It
helps students record, view, search, summarize, and manage their daily
expenses. Expense records are stored locally in a CSV file.

## Features

-   **Add expenses** with a date, amount, category, and description.
-   **View all expenses** in a sorted table.
-   **Search expenses** by category or description keyword.
-   **View expense summaries**, including:
    -   Total expenditure
    -   Category-wise expenditure
    -   Month-wise expenditure
-   **Delete expenses** using their expense ID.
-   **Export a text report** containing the saved expense records and
    total expenditure.
-   **Input validation** for dates, amounts, and required text fields.
-   **Persistent local storage** using a CSV file.

## Requirements

-   Python 3.8 or later
-   No third-party packages are required. The project uses Python's
    standard library.

## Getting Started

### 1. Clone the repository

``` bash
git clone https://github.com/your-username/your-repository.git
cd your-repository
```

Replace the repository URL with your GitHub repository URL.

### 2. Run the application

``` bash
python expense_tracker.py
```

On some systems, you may need to use:

``` bash
python3 expense_tracker.py
```

## How to Use

After starting the program, choose an option from the menu:

  Option   Action
  -------- --------------------------------------------
  `1`      Add an expense
  `2`      View all expenses
  `3`      Search expenses by category or description
  `4`      View the expense summary
  `5`      Delete an expense by ID
  `6`      Export a text report
  `0`      Exit the application

When adding an expense: - Enter a date in `YYYY-MM-DD` format, or press
Enter to use today's date. - Enter an amount greater than zero (INR). -
Enter a category and description.

## Data Storage and Generated Files

The application creates and uses these files in its working directory:

  -----------------------------------------------------------------------
  File                                Purpose
  ----------------------------------- -----------------------------------
  `expenses.csv`                      Stores expense records. It is
                                      created when expenses are saved.

  `expense_report.txt`                Text report created when you choose
                                      **Export text report**.
  -----------------------------------------------------------------------

The CSV file contains these fields:

-   `expense_id`
-   `date`
-   `amount`
-   `category`
-   `description`

Keep `expenses.csv` if you want to retain your records between runs.

## Project Structure

``` text
.
├── expense_tracker.py
├── expenses.csv          # Created by the application
└── expense_report.txt    # Created when a report is exported
```

## Built With

-   Python
-   `csv` --- reading and writing expense records
-   `os` --- handling file paths and file operations
-   `datetime` --- validating and managing dates
-   `collections.defaultdict` --- calculating grouped totals

## Future Improvements

Possible extensions include: - Monthly budget limits and spending
alerts - Charts for visualizing expenses - Editing existing expense
records - A graphical user interface - Exporting reports to formats such
as PDF or Excel

## Team

**Krishna Rajdeep**
**Suryansh Raguvanshi**
**Sampurna Kumar**
**Yash parashar**
------------------------------------------------------------------------

If you find this project useful, feel free to ⭐ the repository.
