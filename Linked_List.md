# Linked Lists

## 1. Arrays Vs Linked Lists

- arrays:
    - fixed number of data items 
    - size specified during the declaration
    - Element location is allocated during compile time
    - Elements stored consecutively 
    - Accessing elements via indexing
    - Insertion/Deletion of elements is slow as shifting is required
    - Searching usually by binary search
    - Requeries less momory
    - Memory utilization is ineffective

- Linked List:
    - No need to specify the size. Size can grow or shirnk during executions
    - Element position is assigned during runtime.
    - Elements store randomly 
    - Accessing the elements by traversing beginning from the first node
    - Faster and more efficient
    - Searching via linear search methods
    - Requieres more memory
    - More efficient in memory utilization

## 2. Types of Linked Lists 

1. Singly Linked List
    - traversed only in one direction
    - Contains 2 parts:
        - Data 
        - address of next node or NULL (pointer)

2. Doubly Linked List
    - Traversed in both directions
    - Contains 3 parts:
        - 2 Addresses (pointer)
        - Data 

3. Circular Linked List
    - Can be both singly or doubly linked list
    - Last node pointer points to the first node

## Singly Linked List 

- The building block for a linked list is the node (green elements in the image below) 
- A singly linked list is described in the image below

![linked list](images/linkedList/linkedList_01.png)


