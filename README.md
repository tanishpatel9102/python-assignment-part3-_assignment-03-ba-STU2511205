🧠 Python File Handling + API + Error Logger
👀 What this is

This project is kind of a mix of multiple things I learned in Python:

File handling
Working with APIs
Exception handling
Basic validation

Instead of keeping them separate, I combined everything into one script to see how they work together.

⚙️ What it does
📄 File handling (notes system)
Creates a file called python_notes.txt
Writes some Python topics into it
Appends more topics later
Reads the file line-by-line
Lets you search for a keyword inside the file

You can actually see the final content here:

🌐 API stuff (using dummy data)
Fetches product data from an API
Displays it in a table format
Filters products with rating ≥ 4.5
Sorts them by price
Fetches products by category (like laptops)
Sends a POST request (just for practice)
🧮 Safe functions (error handling)
A safe divide function (handles divide-by-zero, wrong types)
A safe file reader (handles missing files)
Safe API calls (handles timeout, connection errors)

So basically, the program doesn’t crash easily.

🔁 Input validation loop
Takes product ID from user
Checks if input is valid (number, range 1–100)
Fetches product info if valid
Lets user exit by typing quit
🚨 Error logging system
Logs errors into a file called error_log.txt
Stores:
Timestamp
Function name
Error type
Message

Example logs from this project:

This makes debugging way easier.

▶️ How to run
python part3_api_files.py

Make sure you have:

Python installed
requests library installed

If not:

pip install requests
📁 Files in this project
python-assignment-part1/
│
├── part3_api_files.py
├── python_notes.txt
├── error_log.txt
└── README.md
💭 What I learned
How file read/write/append actually works
Using APIs in Python (GET + POST)
Handling real-world errors properly
Writing safer code using try-except
Making small systems like logging
⚠️ Notes
API is from dummyjson (just for practice)
Some errors are intentionally triggered to test logging
Requires internet for API part

👨‍💻 Author

Tanish Patel
