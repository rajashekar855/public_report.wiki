# Objective
Develop a Python-based calculator program capable of performing addition and subtraction of decimal numbers with robust error handling, logging, and proper documentation.

<video width="320" height="240" controls>
  <source src="video.mov" type="video/mp4">
</video>

## Functional Requirements

### 1. Operations:
   - Perform addition of two decimal numbers.
   - Perform subtraction of two decimal numbers.
### 2. Rounding:
   - Results must be rounded off to two decimal places.
### 3. Error Handling:
   - Handle invalid operations gracefully.
   - Provide meaningful error messages for invalid inputs or operations.
### 4. Logging:
   - Maintain logs for:
     - Errors (e.g., invalid inputs).
     - Operations performed successfully, including input and output values.
   - Log file should be created in the execution directory.

## Non-Functional Requirements

### 1. Performance:
   - The calculator should provide results in real-time without noticeable delay.
### 2. Documentation:
   - Include comments in the code explaining the logic.
   - Provide a README file with:
     - Instructions on running the code.
     - Examples of usage.
     - Information on log files and error handling.

## Technical Requirements
### 1. Programming Language: Python 3.x
### 2. Libraries:
   - `logging` for log management.
   - `decimal` for precise arithmetic operations.
## Validation and Testing
### 1. Test cases should cover:
   - Valid operations (e.g., `2.34 + 5.67` and `9.12 - 4.56`).
   - Edge cases (e.g., `0 + 0`, `0.00 - 5.67`).
   - Invalid inputs (e.g., non-numeric values, missing inputs).
   - Logging verification.
## Deliverables
### 1. Python script file (`calculator.py`) with the following features:
   - Addition and subtraction functionality.
   - Rounding off to two decimal places.
   - Robust error handling and logging.
### 2. Documentation:
   - Inline comments in the Python script.
   - README file.
### 3. Log file:
   - Automatically generated during execution.
   - Records errors and successful operations.
### 4. Example usage:
   - `calculator.py 3.1415 + 2.7182`
   - `calculator.py 10.50 - 3.75`