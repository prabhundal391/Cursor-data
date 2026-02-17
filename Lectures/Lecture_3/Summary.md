### Meeting Overview

Technical training session covering JSON fundamentals, Python basics, and practical implementation. The instructor walked through JSON syntax, data types, and demonstrated how to read JSON in Python.  

### Git and File Management

- Discussed git ignore functionality and tracking issues
- Resolved issue where files were showing in git changes despite being in ignore list
- Clarified that files already committed will continue to be tracked even after adding to git ignore

### JSON Fundamentals

**Data Types**  

- String: Must use double quotes (single quotes not supported in JSON)
- Number: Can be integer or float
- Boolean: Must be lowercase (true/false)
- Array: Enclosed in square brackets
- Object: Collection of key-value pairs in curly brackets

**Syntax Rules**   

- Keys must always be strings
- Values can be string, number, boolean, array, or object
- Use colon (:) to separate keys from values
- Use comma (,) to separate key-value pairs
- No comma after the last pair in an object
- Curly brackets {} define objects
- Square brackets [] define arrays
- No duplicate keys allowed in same object
- No comments supported in JSON

**Object Structure and Nesting**   

- Objects represent entities with details (e.g., person details, address details)
- Objects can contain nested objects for complex data structures
- Example structure demonstrated with person details including nested address object

### Python Basics

**Environment Setup**  

- Need to install Python on all systems
- Python environment setup session scheduled for next day (15-20 minutes before regular time)
- Students should try to attend environment setup session

**Basic Python Concepts**  

- Variable declaration (x = 10, y = 25)
- Print function for output
- Running Python files via terminal with `python3 [filename.py](http://filename.py)`
- Comments using hash (#) symbol

**Working with JSON in Python**   

- Created Python dictionary (similar to JSON object)
- Demonstrated key-value pair access using bracket notation
- Discussed differences between Python dictionaries and JSON (Python more advanced with additional data types)
- Tomorrow's session will cover reading JSON files and storing in variables

### JSON in System Communication

- JSON is human and computer readable
- Globally accepted format for system-to-system communication
- Different programming languages can communicate via JSON
- Used for sending commands and data between systems

### Action Items

- [ ]  All students to install Python before next session
- [ ]  Students to join 15-20 minutes early tomorrow for Python environment setup
- [ ]  Complete assignment: Create JSON file with personal details plus two other people's details
    - Include nested address object with country, state, and village fields
    - File should be substantial in size
