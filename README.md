# Module End Assignment-Python-Survey-Feedback-Analyzer
A Python-based survey feedback analyzer that collects, cleans, and analyzes textual feedback using core Python programming concepts.

# Survey Feedback Analyzer using Python

## Project Overview

The **Survey Feedback Analyzer** is a Python-based project developed as part of the Module End Assignment – Python Fundamentals. The project focuses on collecting, cleaning, and analyzing textual survey feedback to extract meaningful insights using core Python programming concepts.

The program uses a dictionary of lists to store survey records and applies loops, conditional statements, string manipulation, user-defined functions, and built-in functions to process feedback data and generate summary insights.

## Objectives

- Store and manage survey feedback using a dictionary of lists.
- Collect additional feedback dynamically from users.
- Perform basic text cleaning and standardization.
- Count feedback entries containing specific keywords.
- Calculate the average survey rating.
- Identify the longest feedback comment based on word count.
- Extract unique words from all feedback entries.
- Sort feedback records by rating in descending order.

## Methodology & Implementation

The project was completed through the following steps:

### 1. Preloaded Feedback Data

Created a dictionary named `feedback_data` containing four lists:

- `S_No` – Serial numbers of feedback records.
- `Name` – Names of respondents.
- `Feedback` – Written survey comments.
- `Rating` – Ratings provided by respondents (1–5).

The initial dataset contained 10 preloaded feedback records.

### 2. Adding Additional Feedbacks

Implemented user input functionality to collect additional survey responses.

- Used `input()` to collect respondent details.
- Used `for` and `while` loops to control data collection and validation.
- Used `try-except` to handle invalid numeric inputs.
- Used `max()` to generate the next serial number automatically.
- Applied conditional statements to validate ratings between 1 and 5.
- Used `.append()` to add new records to the existing dictionary.

Two additional feedback records were collected, increasing the dataset from 10 to 12 records.

### 3. Text Cleaning and Standardization

Processed all feedback entries to maintain consistent text formatting.

The following operations were performed:

- Removed punctuation marks (`.`, `,`, `!`, `?`) using `.replace()`.
- Removed extra spaces using `.split()` and `' '.join()`.
- Converted all feedback text into lowercase using `.lower()`.
- Stored the cleaned feedback in the dictionary.

This ensured consistent text formatting before performing keyword analysis.

### 4. Word Count Insights

Created a user-defined function:

`count_word_in_feedbacks(word)`

The function accepts a word as input and counts how many feedback entries contain that word.

The function uses:
- `.strip()` and `.lower()` for input standardization.
- `.split()` to separate feedback into individual words.
- `for` loops to iterate through feedback entries.
- `if` conditions to check word membership.
- A counter variable to calculate the number of matching feedback entries.
- `return` to return the final count.

The function was used to analyze the keywords **good**, **poor**, and **excellent**.

### 5. Final Summary and Insights

The final analysis included:

**a. Displaying the cleaned dataset**

Used `pprint()` to display the final dictionary in a structured and readable format.

**b. Calculating the average rating**

Used `sum()` to calculate the total ratings, `len()` to determine the number of feedback records, and `round()` to format the average rating.

**Formula:**

`Average Rating = Total Ratings / Total Feedbacks`

**c. Identifying the longest feedback**

Used `.split()` and `len()` to calculate the word count of each feedback entry. The `max()` function identified the highest word count, and conditional statements displayed the corresponding feedback details.

**d. Extracting unique words**

Used a Python `set` to eliminate duplicate words across all feedback entries. The `sorted()` function arranged the unique words alphabetically.

**e. Sorting feedbacks by rating (Optional)**

Used `zip()` to combine ratings, serial numbers, names, and feedback comments. The `sorted()` function, with `key=lambda item: item[0]` and `reverse=True`, arranged the records from highest to lowest rating.

## Python Concepts and Functions Used

| Category | Concepts / Functions |
|---|---|
| Data Structures | Dictionary, Lists, Tuples, Sets |
| User Input | `input()`, `int()` |
| Conditional Statements | `if`, `else` |
| Loops | `for`, `while` |
| Exception Handling | `try`, `except`, `ValueError` |
| String Methods | `.replace()`, `.split()`, `.join()`, `.lower()`, `.strip()` |
| List Methods | `.append()` |
| Built-in Functions | `sum()`, `len()`, `max()`, `min()`, `sorted()`, `range()`, `round()`, `zip()`, `set()` |
| User-Defined Functions | `def`, parameters, `return` |
| Other Concepts | Lambda Function, Membership Operator (`in`), Increment Operator (`+=`) |
| Module | `pprint` |

## Key Formulas and Operations

| Purpose | Formula / Operation |
|---|---|
| Next Serial Number | `max(feedback_data['S_No']) + 1` |
| Average Rating | `sum(Rating) / len(Rating)` |
| Word Count | `len(feedback.split())` |
| Longest Feedback | `max(word_counts)` |
| Keyword Matching | `if word in feedback.split()` |
| Increment Counter | `count += 1` |
| Unique Words | `set()` followed by `sorted()` |
| Descending Rating Sort | `sorted(data, key=lambda item: item[0], reverse=True)` |

## Final Results

The following results were obtained from the completed notebook with 12 feedback records:

| Analysis | Result |
|---|---:|
| Total Feedback Records | 12 |
| Total Ratings | 42 |
| Average Rating | 3.50 / 5 |
| Feedbacks Containing "good" | 4 |
| Feedbacks Containing "poor" | 2 |
| Feedbacks Containing "excellent" | 2 |
| Longest Feedback Word Count | 7 |
| Total Unique Words | 32 |

**Longest Feedback:** "poor response and poor handling of issue"

**Respondent:** Kiran

**Word Count:** 7

## Technologies Used

- **Programming Language:** Python
- **Development Environment:** Jupyter Notebook
- **Libraries:** Python Standard Library (`pprint`)

## How to Run the Project

1. Clone or download this repository.
2. Open the `.ipynb` file using Jupyter Notebook, JupyterLab, or Google Colab.
3. Execute the notebook cells sequentially from top to bottom.
4. Enter the number of additional feedback records when prompted.
5. Provide the respondent's name, written feedback, and rating.
6. Review the cleaned data, keyword analysis, and final summary insights.

## Conclusion

This project demonstrates the practical application of fundamental Python programming concepts in a simple text-based data analysis scenario. It covers data storage, dynamic user input, data cleaning, keyword identification, statistical calculations, and summary generation.

The project provides hands-on experience in handling structured data and transforming unstructured textual feedback into meaningful insights using Python.
