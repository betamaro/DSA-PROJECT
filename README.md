🎮 Boggle Word Puzzle Game | C++ DSA Project

A C++-based interactive word puzzle game that combines Trie data structures, Depth-First Search (DFS), backtracking, and object-oriented programming to solve word-search puzzles efficiently.

!C++ !Data Structures !Algorithms !Platform !Project

📌 Overview

The Boggle Word Puzzle Game is an interactive C++ application developed to demonstrate the practical implementation of Data Structures and Algorithms.

The game generates a random 4×4 grid of letters and challenges users to identify valid words by connecting adjacent letters within the grid.

Players can either solve the puzzle manually or use the automated solver to identify valid words.

The project combines efficient dictionary searching, grid traversal, recursion, and backtracking to provide an interactive demonstration of fundamental computer science concepts.

🎯 Project Objectives
Implement fundamental data structures in a practical application.
Demonstrate efficient word searching using a Trie.
Apply DFS and backtracking to explore possible letter combinations.
Develop an automated puzzle-solving algorithm.
Implement user interaction through a console-based interface.
Apply object-oriented programming principles such as inheritance and abstraction.
✨ Key Features
1. Random 4×4 Grid Generation
Automatically generates a letter-based puzzle grid.
Uses a grid-generation module to initialize the game.
Provides a different puzzle configuration through random generation.
2. Interactive User Solver

Players can manually search for words by selecting grid coordinates.

The user-solving module:

Accepts coordinate-based input.
Checks whether the selected letters form a valid word.
Validates words against the dictionary.
Provides an interactive way to solve the puzzle.
3. Automated Puzzle Solver

The automated solver searches the grid to identify valid dictionary words.

It uses:

Depth-First Search.
Recursive traversal.
Backtracking.
Visited-cell tracking.
Trie-based word validation.
4. Trie-Based Dictionary Search

The project implements a Trie data structure to efficiently store and search dictionary words.

The dictionary is loaded from Words_Dic.txt.

Key operations include:

Word insertion.
Prefix traversal.
Word lookup.
Efficient dictionary-based validation.
5. Object-Oriented Architecture

The project uses an abstract base class called GridSolver, which provides a common interface for different solving strategies.

Two derived classes implement the solving approaches:

UserSolve
AutoSolve

This separation makes the code modular and easier to maintain.

🧠 Data Structures and Algorithms

One of the main goals of this project is to demonstrate how different data structures and algorithms work together to solve a practical problem.

Concept	Implementation	Purpose
2D Grid	Grid	Stores puzzle letters
Trie	DictionaryTrie	Efficient dictionary lookup
DFS	AutoSolve	Explores possible letter paths
Backtracking	GridSolver implementations	Reverses invalid exploration paths
Recursion	Grid traversal	Searches neighboring cells
Dynamic Arrays	Vector	Stores grid and traversal data
Tree Nodes	Node	Represents Trie nodes
Max Heap	Maxheap	Heap-based data structure implementation
Trie Data Structure

A Trie is a tree-based data structure that stores strings character by character.

Instead of comparing complete words repeatedly, the algorithm traverses the Trie according to the letters found in the grid.

This allows efficient prefix-based searching and helps eliminate invalid search paths.

Depth-First Search (DFS)

DFS explores possible paths through the letter grid.

Starting from a particular cell, the solver explores neighboring cells recursively while maintaining information about visited positions.

Backtracking

Backtracking allows the solver to return to a previous position when a particular path cannot produce a valid word.

This prevents unnecessary exploration and ensures that grid positions are handled correctly during traversal.

🏗️ System Architecture

The application follows a modular architecture that separates grid generation, dictionary management, and puzzle-solving functionality.

text
                  MAIN APPLICATION
                       main.cpp
                          |
                          v
                   GRID GENERATION
                    Grid_Generator
                          |
                          v
                    4 x 4 LETTER GRID
                          |
                          v
                    GRID SOLVER
                     GridSolver
                          |
                 +--------+--------+
                 |                 |
                 v                 v
              UserSolve         AutoSolve
                 |                 |
                 v                 v
           User Coordinates    DFS Traversal
                 |                 |
                 |             Backtracking
                 |                 |
                 +--------+--------+
                          |
                          v
                  DICTIONARY TRIE
                  DictionaryTrie
                          |
                          v
                  Words_Dic.txt
                          |
                          v
                  WORD VALIDATION
                          |
                          v
                  PUZZLE RESULTS

📂 Repository Structure
text
DSA-PROJECT/
│
├── main.cpp
│
├── Grid.h
├── Node.h
├── GridSolver.h
├── Grid_Generator.h
├── InputGrid.h
├── Input.h
│
├── DictionaryTrie.h
├── AutoSolve.h
├── UserSolve.h
├── Maxheap.h
│
├── Words_Dic.txt
│
├── Boggle.cbp
├── Boggle.depend
├── Boggle.layout
│
├── BoggleFinal.zip
├── SpellChecker.exe
│
├── DSA FINAL REPORT.pdf
│
└── README.md

Important Files
File	Description
main.cpp	Main entry point and game menu
Grid.h	Grid representation and management
Grid_Generator.h	Random grid generation
InputGrid.h	Grid input functionality
GridSolver.h	Abstract base class for puzzle solvers
DictionaryTrie.h	Trie implementation and dictionary operations
Node.h	Node structure for the Trie
AutoSolve.h	Automated puzzle-solving implementation
UserSolve.h	User-controlled puzzle-solving implementation
Maxheap.h	Max Heap data structure
Words_Dic.txt	Dictionary containing valid words
Boggle.cbp	Code::Blocks project configuration
DSA FINAL REPORT.pdf	Academic project documentation
⚙️ Technologies Used
Technology	Purpose
C++	Core application development
Standard Template Library (STL)	Vectors, strings, and other utilities
Trie	Dictionary storage and searching
DFS	Grid traversal
Backtracking	Search optimization
Object-Oriented Programming	Modular software architecture
Code::Blocks	Project development environment
🚀 Installation and Setup
1. Clone the Repository
bash
git clone https://github.com/betamaro/DSA-PROJECT.git

cd DSA-PROJECT

2. Requirements

Make sure you have:

Windows operating system.
C++ compiler with C++11 or later support.
Code::Blocks IDE (recommended).
The project dictionary file Words_Dic.txt.

Important: The current implementation includes Windows-specific headers such as windows.h and console commands such as cls. Therefore, Windows is the recommended environment.

3. Open in Code::Blocks
Launch Code::Blocks.
Select File → Open.
Navigate to the cloned repository.
Open Boggle.cbp.
Build the project.
Run the application.
🎮 How to Play
Step 1: Launch the Application

Run the compiled application.

The program initializes the game and generates a random letter grid.

Step 2: View the Puzzle Grid

A 4×4 letter grid is displayed.

Your objective is to identify valid dictionary words by connecting letters through neighboring grid positions.

Step 3: Select a Solving Mode

The application provides three menu options:

text
1. Solve by User
2. Auto Solve
3. Exit

Mode 1: User Solve

Select option 1 to solve the puzzle manually.

Enter the required grid coordinates.
Select letters to construct a word.
The application checks the selected sequence.
Valid words are checked against the dictionary.
Mode 2: Auto Solve

Select option 2 to activate the automated solver.

The program:

Explores possible paths in the grid.
Uses DFS to traverse neighboring cells.
Checks possible letter combinations against the Trie.
Uses backtracking to explore alternative paths.
Identifies valid dictionary words.
Mode 3: Exit

Select option 3 to terminate the application.

🔍 Algorithmic Workflow
Automated Word Search

The automated solver follows a recursive grid-search approach.

General workflow:

Start from an available grid position.
Read the current letter.
Traverse the corresponding Trie node.
Stop exploring if the current prefix is invalid.
Record a word if a complete dictionary word is found.
Explore neighboring positions.
Mark positions as visited during traversal.
Backtrack and restore the previous state.
Continue until all possible starting positions have been explored.
Complexity Analysis

Let:

𝑅
 = number of grid rows.
𝐶
 = number of grid columns.
𝐾
 = maximum number of letters explored in a path.
𝐴
 = number of possible neighboring directions.

The grid contains 
𝑅
×
𝐶
 starting positions.

A naive exhaustive search can have exponential growth in path length.

The Trie improves practical search efficiency by pruning paths that cannot form dictionary words.

The exact runtime depends on the dictionary, grid configuration, and search implementation.

📚 Learning Outcomes

This project provides practical experience with:

Implementing custom data structures.
Understanding Trie insertion and searching.
Applying recursive DFS algorithms.
Using backtracking for combinatorial search problems.
Managing multidimensional arrays and vectors.
Implementing abstract classes and inheritance.
Separating application logic into modular components.
Integrating multiple data structures into one application.
📄 Project Documentation

The repository includes an academic report:

DSA FINAL REPORT.pdf

It provides additional information about the project's design, implementation, and academic objectives.

🔮 Future Improvements

Potential enhancements include:

Graphical user interface (GUI).
Puzzle difficulty selection.
Score calculation based on word length.
Timer-based gameplay.
Leaderboard and player statistics.
Highlighting valid words on the grid.
Cross-platform compatibility.
Improved input validation.
Unit testing for Trie and grid-search functionality.
🤝 Contributing

Contributions and suggestions are welcome.

Fork this repository.
Create a new feature branch.
Implement your changes.
Test the updated functionality.
Submit a pull request.
📜 License

No license is currently specified in this repository. Please contact the repository owner for permissions regarding reuse, modification, and distribution.

👨‍💻 Author

Project: Boggle Word Puzzle Game

Repository: betamaro/DSA-PROJECT

⭐ Final Note

This project demonstrates how fundamental Data Structures and Algorithms can be combined to solve a real-world-style word-search problem.

By integrating Trie-based dictionary searching, DFS, recursion, backtracking, and object-oriented programming, the application provides an interactive and practical exploration of core DSA concepts.

Think recursively. Search intelligently. Solve efficiently.
