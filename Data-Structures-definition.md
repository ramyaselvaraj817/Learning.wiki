Certainly, let's explore various data structures in-depth with JavaScript examples. We'll cover common data structures and provide code examples for each one.

## 1. **Arrays:**
   - An array is a linear data structure that stores a collection of elements, each identified by an index or a key.

```javascript
// Creating an array
const fruits = ['apple', 'banana', 'cherry'];

// Accessing elements
console.log(fruits[0]); // Output: 'apple'

// Adding elements
fruits.push('date'); // Adds 'date' to the end
fruits.unshift('apricot'); // Adds 'apricot' to the beginning

// Removing elements
fruits.pop(); // Removes the last element ('date')
fruits.shift(); // Removes the first element ('apricot')
```

##  2. **Linked Lists:**
   - A linked list is a data structure in which each element (node) points to the next one, forming a sequence.

```javascript
// Creating a simple linked list
class Node {
  constructor(data) {
    this.data = data;
    this.next = null;
  }
}

const node1 = new Node('apple');
const node2 = new Node('banana');
node1.next = node2;

// Traversing a linked list
let current = node1;
while (current !== null) {
  console.log(current.data); // Output: 'apple', 'banana'
  current = current.next;
}
```

## 3. **Stacks:**
   - A stack is a linear data structure that follows the Last-In-First-Out (LIFO) principle.

```javascript
// Creating a stack
const stack = [];

// Pushing elements onto the stack
stack.push('apple');
stack.push('banana');
stack.push('cherry');

// Popping elements from the stack
const top = stack.pop(); // Removes 'cherry'
console.log(top); // Output: 'cherry'
```

## 4. **Queues:**
   - A queue is a linear data structure that follows the First-In-First-Out (FIFO) principle.

```javascript
// Creating a queue
const queue = [];

// Enqueuing elements
queue.push('apple');
queue.push('banana');
queue.push('cherry');

// Dequeuing elements
const front = queue.shift(); // Removes 'apple'
console.log(front); // Output: 'apple'
```

## 5. **Binary Trees:**
   - A binary tree is a hierarchical data structure consisting of nodes, where each node has at most two children.

```javascript
// Creating a binary tree node
class TreeNode {
  constructor(value) {
    this.value = value;
    this.left = null;
    this.right = null;
  }
}

// Building a binary tree
const root = new TreeNode(10);
root.left = new TreeNode(5);
root.right = new TreeNode(15);
root.left.left = new TreeNode(3);
root.left.right = new TreeNode(7);

// Traversing a binary tree (in-order traversal)
function inOrderTraversal(node) {
  if (node === null) return;
  inOrderTraversal(node.left);
  console.log(node.value);
  inOrderTraversal(node.right);
}

inOrderTraversal(root); // Output: 3, 5, 7, 10, 15
```
Certainly, let's continue to explore these data structures in-depth with JavaScript examples:

## 6. AVL Trees:
   - An AVL tree (Adelson-Velsky and Landis tree) is a self-balancing binary search tree. It ensures that the height difference between the left and right subtrees of any node (the balance factor) is at most 1, making it efficient for searching and inserting elements.

```javascript
// AVL Tree Node
class AVLNode {
  constructor(key) {
    this.key = key;
    this.left = null;
    this.right = null;
    this.height = 1;
  }
}

// Insertion into an AVL Tree
function insert(root, key) {
  if (!root) return new AVLNode(key);
  
  if (key < root.key) {
    root.left = insert(root.left, key);
  } else if (key > root.key) {
    root.right = insert(root.right, key);
  } else {
    return root; // Duplicate key
  }

  // Update height
  root.height = 1 + Math.max(height(root.left), height(root.right));

  // Rebalance the tree
  return balance(root);
}

// Helper function to get the height of a node
function height(node) {
  return node ? node.height : 0;
}

// Helper function to get the balance factor of a node
function getBalance(node) {
  return node ? height(node.left) - height(node.right) : 0;
}

// Balancing function (Right-Right rotation)
function rotateRight(node) {
  const newRoot = node.left;
  node.left = newRoot.right;
  newRoot.right = node;
  node.height = 1 + Math.max(height(node.left), height(node.right));
  newRoot.height = 1 + Math.max(height(newRoot.left), height(newRoot.right));
  return newRoot;
}

// Balancing function (Left-Left rotation)
function rotateLeft(node) {
  const newRoot = node.right;
  node.right = newRoot.left;
  newRoot.left = node;
  node.height = 1 + Math.max(height(node.left), height(node.right));
  newRoot.height = 1 + Math.max(height(newRoot.left), height(newRoot.right));
  return newRoot;
}

// Rebalance the tree if needed
function balance(node) {
  const balanceFactor = getBalance(node);
  if (balanceFactor > 1) {
    if (key < node.left.key) {
      return rotateRight(node);
    } else {
      node.left = rotateLeft(node.left);
      return rotateRight(node);
    }
  }
  if (balanceFactor < -1) {
    if (key > node.right.key) {
      return rotateLeft(node);
    } else {
      node.right = rotateRight(node.right);
      return rotateLeft(node);
    }
  }
  return node;
}

let root = null;
root = insert(root, 10);
root = insert(root, 20);
root = insert(root, 30);
root = insert(root, 40);
root = insert(root, 50);

console.log(root.key); // Output: 30 (root of the balanced AVL tree)
```

## 7. Heaps:
   - A heap is a specialized tree-based data structure that satisfies the heap property. In a max-heap, each parent node has a greater value than its children; in a min-heap, each parent node has a smaller value than its children.

```javascript
// Using JavaScript's built-in heap (priority queue)
const maxHeap = new MaxHeap();
maxHeap.insert(10);
maxHeap.insert(20);
maxHeap.insert(5);

console.log(maxHeap.extractMax()); // Output: 20 (max element)
```

## 8. Hash Tables:
   - A hash table is a data structure that maps keys to values. It uses a hash function to compute an index into an array of buckets or slots, from which the desired value can be found.

```javascript
// Using JavaScript's built-in hash table (object)
const hashMap = {};
hashMap['name'] = 'John';
hashMap['age'] = 30;

console.log(hashMap['name']); // Output: 'John'
```

## 9. Graphs:
   - A graph is a collection of nodes (vertices) and edges that connect pairs of nodes. It's used to represent relationships between entities.

```javascript
// Using JavaScript's built-in graph representation (adjacency list)
const graph = new Map();
graph.set('A', ['B', 'C']);
graph.set('B', ['A', 'D']);
graph.set('C', ['A']);
graph.set('D', ['B']);

console.log(graph.get('A')); // Output: ['B', 'C']
```

## 10. Sets and Maps:
    - Sets are collections of unique elements, while maps are collections of key-value pairs.

```javascript
// Set
const uniqueNumbers = new Set();
uniqueNumbers.add(1);
uniqueNumbers.add(2);
uniqueNumbers.add(1); // Ignored because it's a duplicate

console.log(uniqueNumbers); // Output: Set { 1, 2 }

// Map
const person = new Map();
person.set('name', 'Alice');
person.set('age', 25);

console.log(person.get('name')); // Output: 'Alice'
```

