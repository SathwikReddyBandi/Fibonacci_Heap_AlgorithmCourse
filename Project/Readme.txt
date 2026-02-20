Fibonacci Heap Implementation and Interactive Interface

This project implements a Fibonacci Heap data structure in Python, including an interactive interface for managing multiple heaps. Fibonacci Heaps are used in various algorithms (e.g., Dijkstra's and Prim's) for their efficiency in operations like find-minimum, insert, and merge.

Features
Core Functionality 
1.	Build a Heap: Creates a new heap.
2.	Insert a Key: Add a new key to the heap.
3.	Find Minimum: Retrieve the minimum key in the heap.
4.	Extract Minimum: Remove and return the minimum key.
5.	Decrease Key: Decrease the value of a specific node's key.
6.	Delete Key: Remove a specific key from the heap.
7.	Union Heaps: Merge two Fibonacci Heaps into one.
8.	Display Heap: Visualize the entire structure, including root nodes and child nodes.

How to Run

Prerequisites

-Python 3.x 
-Required library math


Steps
-Run the fibonacci_heap.ipynb file in google colab or Jupyter Notebook platforms.
-Now it displays main menu options

Main Menu Options

-Create a new Fibonacci Heap: By selecting option 1 it creates a new heap with a unique name that need to be given by the user which is stored into a dictionary of heaps and makes sure the name isn’t previously used.

-Select an existing Fibonacci Heap: By selecting option 2 it performs operations on a specific heap where you select the heap by the unique name given to it. The sub-menu is displayed where you get additional options to alter the heap.

-View all heaps: By selecting option 3 it lists all active heaps created by the user.

-Union two heaps: By selecting option 4 it merge two heaps into one heap, the second selected heap is merged into first selected heap and the second heap is deleted.

-Exit: By selecting option 5 it terminates the execution.

The options are selected based on the number preceding the option(which is integer format).

Sub-Menu Options (after selecting ‘2’ from main menu)

1)Insert a key: Inserts a unique key into the Fibonacci heap.
2)Find minimum: It finds the minimum key and returns the key value but do not delete it.
3)Extract minimum: It removes the minimum value of the key which is done using the minimum pointer.
4)Decrease key: It reduces the selected key to specified value if it is less than the selected key.
5)Delete key: It reduces the selected key to negative infinity and a performs Extract Minimum operation.
6)Display all nodes: Displays all the nodes that are inserted into the selected Heap.
7)Back to main menu: Takes the user back into the main menu.
