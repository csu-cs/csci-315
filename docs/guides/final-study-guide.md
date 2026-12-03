Final Exam Study Guide
======================

See [the syllabus](/syllabus#tentative-weekly-schedule) for the deadline.

> [!NOTE]
> In-person students must take the exam in
> class during the last class period and the official exam time.

This exam shall have 2 sections, each worth 50%:

1.  a GitHub/Auto-Grader with four programming problems (the lowest scoring problem will be dropped) and

2.  a Blackboard section with short answer and essay questions.

Both sections will be timed and cannot be paused. Blackboard will allow you to
reconnect if you lose your connection. Each Auto-Graded problem will have a
separate time limit, as stated in its instructions.

The final will consist of programming problems and stepping through the
iterations of algorithms (showing the state at each step). Big-O will also be a
significant topic during your final. Your Auto-Grader grade is based on the
percentage of passing test cases.

Included Topics
---------------

1.  **Data Structures**:

    -   Array and Vector

    -   Linked List (singly- and doubly-linked)

    -   Stack, Queue, Circular Buffer

    -   Trees:
        +   Binary Search Tree (a.k.a., Ordered Sets, Ordered Maps)
        +   Binary Heap
        +   Priority Queue
        +   B-tree
        +   Quadtree

    -   Hash Table implemented via Chaining and Linear Probing: (a.k.a.,
        Unordered Set, Unordered Map)

    -   Graph (Adjacency List, Adjacency Matrix)
        +   Types: Directed, Undirected, Simple (no loops or parallel edges),
            and strongly connected (all vertices are connected)

2.  **Algorithms**:

    -   Sorting: Bubble, Selection, Insertion, Quick, Merge, Heap

    -   Searching: Linear, Binary, Depth-first search (DFS), Breadth-first
        search (BFS)

    -   Traversing trees and graphs: preorder, inorder (for trees), postorder

    -   Graphs: DFS, BFS, Dijkstra's Shortest Path, Prim's Minimum Spanning Tree

    -   Deleting and inserting into each data structure

    -   Copy constructor for each data structure

3.  **Other**:

    -   Compare/contrast, with *space complexity* and *runtime complexity* in Big-O
        notation.

    -   Know what each data structure does and how it does it.

    -   Recursive and iterative solutions to the above algorithms

    -   Function pointers and function objects

    -   Memory Allocation: Dynamic/Heap, Stack, and Static memory

    -   Templates

    -   Operator Overloading

Example Question
----------------

You may reference the [Midterm Study Guide](midterm-study-guide) for example
questions. The format will be very similar.

I have provided an example problem in the `exam2-0/` directory that you can try
before starting the real exam problems. Use it to understand the procedure
before you focus on problem-solving when timed.


Disabling AI on Your Computer
-----------------------------

If the `start.sh` won't work because it says you are using Copilot (or other AI), try adding these settings to your VSCodium config file. To access this file, select the Preferences: Open User Settings (JSON) command in the Command Palette (Ctrl+Shift+P).

```json
"chat.disableAIFeatures":true,
"chat.agent.enabled": false,
"terminal.integrated.initialHint": false,
"terminal.integrated.shellIntegration.enabled": false,
```

Also, try this command in your Linux terminal:

```shell
killall -r 'copilot.*'
```

If you are still stuck, let me know.