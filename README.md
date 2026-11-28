# Lab for the Algorithms and Data Structures course: exam rules, general guidelines and suggestions, exercise assignments

# Exam rules

---

**Important**: students whose study plan includes the Algorithms course with a number of credits (CFU) **other than 9** are asked to contact the teacher as soon as possible, in order to agree on an exam programme proportionate to the credits.

---

The lab project can be done individually or in a group (at most 3 people). **The members of a group must all belong to the same lab shift**.

The lab project must be handed in through Git (see below) no later than the date of the written exam you intend to take. Taking the written exam without having handed in the lab project is not allowed. If the written exam is passed, the oral exam (discussion of the lab) must be taken, after booking it through the procedure that will be made available on the course's i-learn page, **in the same session as the passed written exam** (remember that the sessions are June-July 2022, September 2022, December 2022 and January-February 2023).

Note that only the June-July session will have two exam dates and, therefore, there will be two chances for the lab discussion (first or second date of the session). In the other sessions there is a single date. For example, if student X passes the written exam in December 2022, they must take the lab discussion with the oral exam of December 2022 (it will not be possible to discuss it in January-February 2023).

Example:

- student X takes the written exam on the first June date;
- student X must make sure that the project on GitLab, at the date of the written exam they intend to take (in this example, the first June date), is updated to the version they want to present to the lab teacher;
- if student X passes the written exam on the first June date, they must (or lose the grade obtained in the written exam) register for one of the June or July oral exams, book on i-learn one of the slots made available by the teacher of their shift, and take the oral exam in the booked time slot.

The rules above apply to each individual student. To access the lab discussion, registration for the corresponding oral exam on myunito is required in any case.

Different students belonging to the same group can take the **written** exam on the same date or on different dates. If different students belonging to the same group pass the written exam on the same date, they **must** take the **oral** exam on the same oral date. If different students belonging to the same group pass the written exam on different dates, they **can** take the **oral** exam on different dates.

For example, consider a lab group made of students X, Y and Z, and suppose that only X and Y take the written exam on the first June date, X successfully, while Y fails. The following conditions must be met:

- at the date of the written exam of the first June date, the group's lab project must be updated to the version they intend to present;
- only student X must take the oral exam in the June-July session, proceeding as shown in the example above, while Y and Z will take the discussion once they have passed the written exam.
- Suppose that Y and Z pass the written exam on the January date: they will have to take the oral exam in the January-February session.
- Students Y and Z will, as a rule, have to discuss the same version of the lab project that student X discussed; i.e., any change to the lab made after X's discussion must be properly documented (i.e., the log of the changes must appear on GitLab) and justified.

**Validity of the lab project** : the specifications for the lab project described in this document will remain valid until the last exam date of the January-February session of the current academic year **(that is, January-February 2023)** and no later! Exams in the sessions after this one will have to be taken according to the specifications that will be described in the next edition of the algorithms lab.


# General guidelines and suggestions

## Using Git

While writing the code you are required to use the Git versioning system properly. This requirement implies the following:

- the lab project must be initialised by "cloning" the lab repository as described in the file Git.md;
- as is common practice in modern development environments, you are required to commit often. The ideal is one commit for each finished block of work (e.g. creating and testing a new function, fixing a bug, creating a new interface, ...);
- each group member should commit the changes for which they were the main developer;
- at the end of the work, the whole repository must be handed in.

The file Git.md contains an example of how to use Git to develop the exercises proposed for this lab.

---

**Important note**: only the source code must be uploaded to git; in particular, no data file must be committed!

---

Remember that the evaluation of the lab project will also take into account the proper use of git by each group member.

## Language for the lab

The exercises must be implemented in C or Java as specified below:

- Exercise 1: C
- Exercise 2: C
- Exercise 3: Java
- Exercise 4: Java

As indicated below, some exercises ask you to implement generic code. Here are some suggestions on how to write code with this property in the two accepted languages.

**Note** : "generic code" means code that must be able to run with data types that are not known at compile time.

**Suggestions (C)**: In C, you need to understand how best to approximate the idea of generic code using what the language allows. A common approach is to have the functions and procedures in the code take `void` pointers as input and use some function provided by the user to access the needed components.

Note: those who are able to build abstract data types through opaque types are encouraged to go in this direction.

**Suggestions (Java)**: Although in Java the solution most in line with modern use of the language would require parametric classes, all implementation choices (including the decision whether or not to use parametric classes) are left to the students. Moreover, it is possible (and recommended) to use ArrayList instead of native arrays to make writing generic code easier.

## Use of external libraries and/or libraries native to the chosen language

It is forbidden (both in Java and in C) to use data structures native to the chosen language or provided by external libraries, when their implementation is required by one of the proposed exercises.

It is, instead, allowed to use data structures native to the language or provided by external libraries, if their implementation is not required by any of the proposed exercises.

E.g.: when developing in Java, using ArrayList is allowed, if no exercise asks for the implementation of a dynamic array in Java.

## Quality of the implementation

Writing good quality code is part of the exercises' mandate.

By "good quality" we mean code that is well modularised, well commented and well tested.

**Some suggestions:**

- check that the code is correctly split into packages or modules;
- add a comment before a definition, explaining how the defined object works. Avoid, when possible, commenting the code inside the implemented functions/methods directly (if the code is well written, comments are usually not needed);
- the length of a method/function is usually a warning sign: if it grows too much, the code probably needs to be refactored by splitting the function into several parts. As a rule of thumb, you should act when the function grows over 30 lines (counting comments and blank lines too);
- comments in Italian are acceptable, although English ones are preferable;
- all names (e.g., names of variables, methods, classes, etc.) *must* be meaningful and in English;
- the code must be correctly indented; set the indentation to 2 characters (an indentation of 4 characters is allowed but discouraged) and set the editor to insert "soft tabs" (that is, it must insert the right number of spaces instead of a tab character);
- to name identifiers, follow the conventions of the chosen language:
    - Java: package names are all lowercase with no separation between words (e.g. thepackage); type names (classes, interfaces, etc.) start with an uppercase letter and continue in camel case (e.g. TheClass), method and variable names start with a lowercase letter and continue in camel case (e.g. theMethod), constant names are all uppercase in snake case (e.g. THE\_CONSTANT);
    - C:  macros and constants are all uppercase in snake case (e.g. THE\_MACRO, THE\_CONSTANT); type names (e.g.  struct, typedefs, enums, ...) start with an uppercase letter and continue in camel case (e.g., TheType, TheStruct); function names start with a lowercase letter and continue in snake case (e.g., the\_function());
- files must be saved in UTF-8 format.

# Exercise assignments

**Note** : this section contains some formulas written with \LaTeX syntax. You can convert the whole document to pdf - easier to read - with the pandoc utility. From the command line (Unix):

pandoc README.md -o README.pdf

---

**Important**: The exercises require (among other things) writing generic code. When writing this part, you must assume you are developing a generic library meant as the foundation of future programs. Simplifying assumptions are therefore not allowed; in general, the implementation of the generic library must stay separate and must not be influenced in any way by the uses of it that the exercises may require (for example, if an exercise required the implementation of the graph data structure and that same or another exercise required the implementation, on top of that data structure, of an algorithm computing the connected components of a graph, the implementation of the data structure should be separate from the algorithm computing the connected components and should *not* contain elements – variables, procedures, functions, methods, etc. – that might be useful to that algorithm but are not essential to the data structure; similarly, if an exercise required working on graphs with string nodes, the implementation of the graph data structure should stay generic and could not therefore assume the string type only for the nodes).

---

During the exam discussion, the teacher may ask you to run the implemented algorithms on data provided by the teacher. If these data are stored in files, they will be csv files with the same structure as the datasets provided and described in the exercise text. The code you write must allow a quick and simple adaptation to the given inputs: for example, **a good implementation will allow passing as input the name of the file to run the test on**, while a worse one will require changing the source code and recompiling just because the name of the file containing the dataset changed.

## Unit Testing

As explicitly stated in the exercise texts, the lab project also includes writing suitable unit test suites.

Remember, however, that the focus of the lab is the implementation of data structures and algorithms. As for unit tests, it will therefore be enough for students to show that they have understood their purpose and that they can write a test suite good enough to cover the most common cases and the edge cases.

## Exercise 1

### Required language: C

### Text

Implement a library that offers two sorting algorithms, `Quick Sort` and `Binary Insertion Sort`. By `Binary Insertion Sort` we mean a version of the `Insertion Sort` algorithm in which the position, within the sorted section of the array, where the current element is inserted is found through binary search. In the `Quick Sort` implementation, the choice of the `pivot` must be studied and discussed in the report.

The code implementing `Quick Sort` and `Binary Insertion Sort` must be generic. Moreover, the library must allow specifying (that is, it must accept as input) the criterion by which the data are sorted.

### Unit Testing

Implement the unit tests for the library following the guidelines in the Unit Testing document.

### Using the implemented sorting library

The file `records.csv`, which you can find (compressed) at

```
https://datacloud.di.unito.it/index.php/s/X7qC8JSLNRtLxPC
```

contains 20 million records to sort.
Each record is on one line and contains the following fields:

- id: (integer) unique identifier of the record;
- field1: (string) contains words taken from the Divine Comedy,
  you can assume that the values contain no spaces or commas;
- field2: (integer);
- field3: (floating point);

The format is a standard CSV: fields are separated by commas; records are
separated by `\n`.

Using the implemented `Quick Sort` and `Binary Insertion Sort` algorithms, sort the *records* (sorting the
single fields is not enough) in the file `records.csv` in non-decreasing order by the values in the three "field" fields (therefore, the sorting must be repeated three times, once for each field).

Measure the response times while changing the `pivot` selection criterion in `Quick Sort` and write a short report with the results obtained along with a comment on them. If the sorting takes more than 10 minutes you can stop the execution and report a failure of the operation.

Are the results what you expected? If yes, why? If not, make hypotheses about why the algorithms do not work as you expect, why one algorithm performs better than the other, and how the choice of the `pivot` affects the performance of `Quick Sort`. Verify them and report your findings in the report.

**Remember that** the file `records.csv` **MUST NOT BE COMMITTED TO GIT!**

## Exercise 2 - Skip List

### Required language: C

### Text

Build a data structure called `skip_list`. The `skip_list` is a kind of linked list that stores a *sorted list* of elements.

Unlike classic linked lists, the `skip_list` is a probabilistic data structure that allows searching in `O(log n)` time. Insertion and deletion of elements can also be done in `O(log n)` time. For this reason, the `skip_list` is one of the data structures often used to index data.

Each node of a linked list contains a pointer to the next element of the list. We therefore have to scan the list sequentially to find an element in it. The `skip_list` speeds up the search by creating "express lanes" that allow skipping part of the list during the search. This is possible because each node of the `skip_list` contains not just a single pointer to the next element of the list, but an array of pointers that let us jump to several following points in the list. An example of this scheme is shown in the following figure:

![Example of a `skip_list`. From the node containing the number 6 you can jump directly to nodes 9 and 25, without visiting the other nodes.](skiplist.png)

Implement a library that provides the `skip_list` data structure. The implementation must be generic with respect to the type of the data stored in the structure. As a suggestion, a possible definition of the `skip_list` data type is the following:

```
#define MAX_HEIGHT ....

typedef struct _SkipList SkipList;
typedef struct _Node Node;

struct _SkipList {
  Node *head;
  unsigned int max_level;
  int (*compare)(void*, void*);
};

struct _Node {
  Node **next;
  unsigned int size;
  void *item;
};
```

Where:

- `MAX_HEIGHT`: is a constant that defines the maximum number of pointers that a single node of the `skip_list` can have. As the figure shows, each node can have a different number of pointers.

- `unsigned int size`: is the number of pointers in a given node of the `skip_list`.

- `unsigned int max_level`: is the current maximum among the various `size` values.

The library must include the two operations listed below, given in pseudo-code. Translate the pseudo-code into C.

##### insertSkipList: Inserts I into the skiplist ``list``
```
insertSkipList(list, I)

    new = createNode(I, randomLevel())
    if new->size > list->max_level
        list->max_level = new->size

    x = list->head
    for k = list->max_level downto 1 do
        if (x->next[k] == NULL || I < x->next[k]->item)
            if k < new->size {
              new->next[k] = x->next[k]
              x->next[k] = new
            }
        else
            x = x->next[k]
            k++
```

The function ``randomLevel()`` determines the number of pointers to include in the new node and must be written according to the following algorithm. Explain the advantage of this algorithm in the report to hand in with the exercise:
```
randomLevel()
    lvl = 1

    // random() returns a random value in [0...1)
    while random() < 0.5 and lvl < MAX_HEIGHT do
        lvl = lvl + 1
    return lvl
```

#####  searchSkipList: Checks whether I is in the skiplist list
```
searchSkipList(list, I)
    x = list->head

    // loop invariant: x->item < I
    for i = list->max_level downto 1 do
        while x->next[i]->item < I do
            x = x->next[i]

    // x->item < I <= x->next[1]->item
    x = x->next[1]
    if x->item == item then
        return x->item
    else
        return failure
```


The library must also include functions to create an empty `skip_list` and to completely delete an existing `skip_list`. The latter operation, in particular, must correctly free all the memory allocated for the `skip_list`.


### Unit Testing

Implement the unit tests for all the operations of the `skip_list` following the guidelines in the Unit Testing document.

### Using the implemented functions

At

```
https://datacloud.di.unito.it/index.php/s/taii8aA8rNnXgCN
```
you can find a dictionary (`dictionary.txt`) and a file to correct (`correctme.txt`).

The dictionary contains a list of words. The words are written one after the other, each on its own line.

The file `correctme.txt` contains a text to correct. Some words in this text are not in the dictionary.

Implement an application that uses the ``skip_list`` data structure to efficiently find the list of words in the text to correct that are not in the dictionary given as input to the program.

Try the application with different values of the constant ``MAX_HEIGHT``, reporting the results of the experiments in a short report (about one page).

**Remember** that the dictionary and `correctme.txt` **MUST NOT BE COMMITTED TO GIT!**

### Hand-in conditions:

-- Create a subfolder called ``ex2`` inside the repository.

-- The hand-in must contain a `Makefile`. The `Makefile` must produce, inside ``ex2/build``, an executable file called ``main_ex2``.

-- ``main_ex2`` must take as parameters the path of the dictionary to use as reference and the file to correct, in this order. The result must be printed on screen, with the words in the same order as in the file to correct. For example:

```
$ ./main_ex2 /tmp/data/dictionary.txt /tmp/data/correctme.txt 
cinqve
perpeteva
squola
domandrono
vuolessi
scrissi
corpito
wita
```

## Exercise 3

### Required language: Java

### Text

Implement a library that provides the Min Heap data structure. The data structure must:
- represent the heap internally with an array (other internal support structures can also be used, if needed);
- allow any number of elements in the heap, not known in advance;
- be generic with respect to the type of the heap elements;
- be generic with respect to the criterion used to compare heap elements.

It must also offer (at least) the following operations (next to each operation is the required
complexity, where n is the number of elements in the heap):
- creation of an empty min heap - O(1);
- insertion of an element - O(log n);
- returning the size of the heap - O(1);
- returning the parent of an element - O(1);
- returning the left child of an element - O(1);
- returning the right child of an element - O(1);
- extraction of the element with the minimum value - O(log n);
- decreasing the value of an element - O(log n).

A description of the Heap data structure is given in the slides and lecture notes of the theory part of the course,
as well as in the book by Cormen et al, `Introduzione agli algoritmi e strutture dati` (the Italian edition of Introduction to Algorithms), McGraw-Hill, Third edition, 2010, in the chapter `Heapsort`. In particular, the book is the suggested reference for all the aspects not explicitly covered in class.

### Unit Testing

Implement the unit tests for the library following the guidelines in the Unit Testing document.

## Exercise 4

### Required language: Java

### Text

Implement a library that provides the Graph data structure so that **it is optimal for sparse data**
(IMPORTANT: your implementation choices must be justified with reference to the notions presented
in class). The structure must allow representing both directed and undirected graphs
(hint: an undirected graph can be represented using an implementation for directed graphs modified
to ensure that, for every edge (a,b), labelled w, in the graph, the edge (b,a),
labelled w, is also in the graph. Of course, the graph must keep the information that says whether it is a directed or an undirected graph.).

The implementation must be generic both for the type of the nodes and for the labels
of the edges.

The implemented data structure must offer (at least) the following operations (next to each operation is the required
complexity; n can be the number of nodes or the number of edges, depending on the context):

- Creation of an empty graph – O(1)
- Adding a node – O(1)
- Adding an edge – O(1)
- Checking whether the graph is directed – O(1)
- Checking whether the graph contains a given node – O(1)
- Checking whether the graph contains a given edge – O(1)  (*)
- Deleting a node – O(n)
- Deleting an edge – O(1)  (*)
- Getting the number of nodes – O(1)
- Getting the number of edges – O(n)
- Retrieving the nodes of the graph – O(n)
- Retrieving the edges of the graph – O(n)
- Retrieving the adjacent nodes of a given node – O(1)  (*)
- Retrieving the label associated with a pair of nodes – O(1) (*)

(*) when the graph is truly sparse, assuming that the operation is performed on a node whose adjacency list has a length in O(1).

### Unit Testing

Implement the unit tests for the library following the guidelines in the Unit Testing document.

### Using the libraries that implement the Graph and Heap data structures

Implement Dijkstra's algorithm to find the single-source shortest paths in a weighted directed graph, with all edge weights non-negative.

The implementation of Dijkstra's algorithm must work on a graph built with the library implemented according to the specifications given above and must also use internally a min priority queue represented with a heap built with the library implemented according to the specifications of Exercise 3.


### Using the library that implements the Graph data structure and Dijkstra's algorithm

Write an application that uses the implemented Dijkstra's algorithm to find the shortest paths from the city of Turin on the graph described in the file italian\_dist\_graph.csv, which you can find (compressed) at

```
https://datacloud.di.unito.it/index.php/s/PirTJpq4JMnpH3G
```

This file contains the distances in metres between some Italian
places and a fraction of the places closest to them.
The format is a standard CSV: fields are separated by commas; records are separated by the end-of-line
character (\\n).

Each record contains the following data:

- place 1: (string) name of the "source" place. The string can contain spaces, it cannot contain commas;
- place 2: (string) name of the "destination" place. The string can contain spaces, it cannot contain commas;
- distance: (float) distance in metres between the two places.

**Notes** :

- you can interpret the information in the lines of the file as undirected edges (therefore, we suggest inserting into the graph both the forward and the return edge for each line read).
- the file was created from a not very accurate dataset. The data contain errors and inaccuracies.

**Remember** the file italian\_dist\_graph.csv **MUST NOT BE COMMITTED TO GIT!**

**Checks**

A correct implementation of Dijkstra's algorithm, run on the data
in the file italian\_dist\_graph.csv, should find a shortest
path between "torino" and "catania" about 1207.68 Km long.
