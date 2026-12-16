# Python File Handling and CSV Student Marks Processing

## Project Overview
This project demonstrates Python file handling concepts using the `open()` function, `with` statement, file modes, and the built-in `csv` module.

The main program reads student marks from a CSV file, calculates the total marks, assigns grades, and writes the processed results into a new CSV file. It also maintains an execution log in `log.txt` every time the program runs.

## Objectives
- Understand Python file handling.
- Learn file modes: `r` (read), `w` (write), and `a` (append).
- Practice reading and writing CSV files using the `csv` module.
- Calculate total marks and assign grades automatically.
- Maintain execution logs using a text file.
- Handle invalid or unusual input with clear error messages.

## Technologies Used
- Python 3
- CSV Module
- VS Code / Google Colab
- Git and GitHub

## Project Structure

```text
Python-File-Handling-CSV/
│
├── file_handling_examples.py
├── student_marks.py
├── students.csv
├── student_results.csv
├── log.txt
└── README.md
```

## File Handling Examples

Four small examples are included to demonstrate:

1. **Read Mode (`r`)** – Reads data from an existing file.
2. **Write Mode (`w`)** – Creates a file and writes data into it.
3. **Append Mode (`a`)** – Adds new content without deleting existing data.
4. **CSV Module** – Reads and writes structured data using CSV files.

## Main Program

The `student_marks.py` program performs the following operations:

1. Reads student names and subject marks from `students.csv`.
2. Calculates the total marks for each student.
3. Assigns grades based on total marks.
4. Writes the results into `student_results.csv`.
5. Appends an execution record to `log.txt`.
6. Handles invalid marks or unusual input with clear error messages.

## Sample Input

**students.csv**

```csv
Name,English,Maths,Science
Arun,85,90,88
Bharath,75,80,78
Kumar,45,50,55
```

## Sample Output

**student_results.csv**

```csv
Name,English,Maths,Science,Total,Grade
Arun,85,90,88,263,A
Bharath,75,80,78,233,B
Kumar,45,50,55,150,C
```

*Note: Grade boundaries depend on the conditions implemented in the Python program.*

## Execution Logging

Every successful execution adds a new line to `log.txt`.

Example:

```text
Program executed successfully.
Program executed successfully.
Program executed successfully.
```

The program is tested three times to verify that the log file contains three execution records.

## Error Handling and Testing

The program is tested with the following cases:

- Valid student marks.
- Invalid or missing marks.
- Unusual or empty CSV input.
- Repeated execution to verify log appending.

The program displays clear error messages when it encounters invalid input.

## How to Run

1. Clone or download this repository.
2. Open the project folder in VS Code.
3. Make sure Python 3 is installed.
4. Place the
