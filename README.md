# Object Persistence & Management (C++)

This C++ application is a comprehensive tool for managing a collection of structured data objects (modeled as `Cake`). It demonstrates essential programming concepts such as data encapsulation, array manipulation, sorting algorithms, and file-based data persistence.

###  Logic & Algorithms
The program focuses on managing a list of items with the following core functionalities:
* **Object Modeling:** Uses a custom `struct Cake` to group related data: a name (string) and weight (double).
* **Statistical Analysis:** Calculates the average weight of all items in the list.
* **Data Sorting:** Implements a sorting algorithm (ascending order) based on the weight of the objects.
* **File Persistence:** Allows the user to save the current state of the list to a text file and reload it later, ensuring data is not lost between sessions.



###  Key Features
* **Dynamic Interaction:** A console-based menu for inputting new items, viewing the list, and performing calculations.
* **Persistent Storage:** Uses `<fstream>` for reliable reading and writing of data to `Cakes.txt`.
* **Data Validation:** Ensures average weight is calculated correctly only when data is present.
* **Formatted Output:** Displays the list of objects in a clean, readable table-like format in the console.

###  Technical Stack
* **Language:** C++
* **Standard Headers:** `<fstream>` (File streams), `<string>`, `<vector>`.
* **Concepts:** Structs, Sorting, File I/O, Statistical logic.

###  How to Use
1. Run the application.
2. Use the menu to add new items (Name and Weight).
3. Select "Sort" to organize items by weight.
4. Use "Save" to persist your data to a file.
5. Use "Read" to restore your previous session's data.
