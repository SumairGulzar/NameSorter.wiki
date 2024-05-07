# Name Sorter
## Overview
### Name Sorter is a simple C# console application that sorts a list of names alphabetically by last name and, if necessary, by given names.

## Features
* Sorts names alphabetically by last name, then by given names.
* Handles names with up to three given names.
* Reads unsorted names from a text file.
* Writes sorted names to a text file.

## Installation
1. Clone the repository to your local machine.
2. Open the solution in Visual Studio or your preferred C# IDE.
## Usage
### Sorting Names
1. Navigate to the project directory.
2. Open a command prompt or terminal window.
3. Run the following command to build the project:

`dotnet build`

4. Run the following command to execute the program and sort names from a file:

`dotnet run -- ./unsorted-names-list.txt`

Replace ./unsorted-names-list.txt with the path to your input file.

5. The sorted names will be displayed in the console, and a file named sorted-names-list.txt will be created in the working directory containing the sorted names.

### Running Tests

1. Navigate to the project directory.
2. Open a command prompt or terminal window.
3. Run the following command to execute the tests:

`dotnet test`

## Structure
* **Program.cs:** Contains the main entry point for the application.
* **Name.cs:** Defines the Name class representing a person's name.
* **NameSorter.cs:** Implements the NameSorter class responsible for sorting names.
* **FileReader.cs:** Implements the FileReader class responsible for reading names from a file.
* **FileWriter.cs:** Implements the FileWriter class responsible for writing names to a file.
* **Tests/:** Contains unit tests for the application.

## Code Explanations
* **Program.cs:** This file contains the entry point of the application. It initializes the NameSorter class, reads unsorted names from a file using the FileReader class, sorts the names using the NameSorter class, and writes the sorted names to a file using the FileWriter class.
* **Name.cs:** The Name class represents a person's name. It consists of a LastName property and a list of GivenNames.
* **NameSorter.cs:** The NameSorter class is responsible for sorting a list of names. It contains a SortNames method that takes a list of Name objects as input and returns a sorted list of names. Names are sorted first by last name and then by given names.
* **FileReader.cs:** The FileReader class is responsible for reading names from a text file. It contains a ReadNamesFromFile method that takes a file path as input and returns a list of Name objects representing the names read from the file.
* **FileWriter.cs:** The FileWriter class is responsible for writing names to a text file. It contains a WriteNamesToFile method that takes a list of Name objects and a file path as input and writes the names to the specified file.

## Testing
The application includes unit tests to ensure correctness and reliability. These tests cover the sorting logic and file I/O operations.

## Acknowledgments
This project is inspired by the coding challenge provided by Dye and Durham Canada.