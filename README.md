# BinarySearchTree
## STudent Information
Name:Tasmim Jannat
ID:26002159
Course:BSC in CSE
## Experiment Title
Binary Search Tree
## Objective
•	To understand and implement a Binary Search Tree (BST) using C programming.
•	To construct a BST by inserting given integers in the specified order.
•	To perform Inorder, Preorder, and Postorder traversals.
•	To find the minimum and maximum values in the BST.
•	To calculate the height of the tree.
•	To count the total number of leaf nodes.
•	To understand the basic operations and properties of a Binary Search Tree.
## Problem Analysis
The program takes N distinct integers as input and constructs a Binary Search Tree (BST) by inserting them in the given order. Smaller values are placed in the left subtree, while larger values are placed in the right subtree. After constructing the tree, the program performs Inorder, Preorder and Postorder traversals. It also finds the minimum and maximum values, calculates the height of the tree and counts the total number of leaf nodes. These operations help us understand the structure and basic properties of a Binary Search Tree.
## Solution Approach
First we create a BST node using a structure containing data and two child pointers (left and right). Then we insert the given integers one by one according to the BST properties. After building the tree we use recursive functions to perform Inorder, Preorder, and Postorder traversals. We find the minimum and maximum values by moving to the leftmost and rightmost nodes. Finally we calculate the tree height using recursion and count the leaf nodes by checking which nodes have no children. The results are then displayed as output.
## Algorithm
Step 1: Start the program.
Step 2: Define a structure for the BST node containing data, left pointer, and right pointer.
Step 3: Read the number of nodes (N) and the given N integers.
Step 4: Create the BST by inserting each integer according to BST properties.
Step 5: Perform Inorder traversal (Left, Root, Right).
Step 6: Perform Preorder traversal (Root, Left, Right).
Step 7: Perform Postorder traversal (Left, Right, Root).
Step 8: Find the minimum value by moving to the leftmost node.
Step 9: Find the maximum value by moving to the rightmost node.
Step 10: Calculate the height of the tree using recursion.
Step 11: Count the leaf nodes (nodes with no children).
Step 12: Display all results.
Step 13: Stop the program.
## Implementation
code
#include <stdio.h>
#include <stdlib.h>

struct Node{
    int data;
    struct Node *left;
    struct Node *right;
};

struct Node* createNode(int value){
    struct Node* newNode=(struct Node*)malloc(sizeof(struct Node));
    newNode->data=value;
    newNode->left=NULL;
    newNode->right=NULL;
    return newNode;
}

struct Node* insert(struct Node* root,int value) {
    if (root==NULL) {
        return createNode(value);
    }
    if (value<root->data) {
        root->left=insert(root->left,value);
    }
    else {
        root->right=insert(root->right, value);
    }
    return root;
}

void inorder(struct Node* root){
    if(root!=NULL){
        inorder(root->left);
        printf("%d ",root->data);
        inorder(root->right);
    }
}
void preorder(struct Node* root){
    if(root!=NULL){
        printf("%d ",root->data);
        preorder(root->left);
        preorder(root->right);
    }
}

void postorder(struct Node* root){
    if(root != NULL){
        postorder(root->left);
        postorder(root->right);
        printf("%d ",root->data);
    }
}

int findMin(struct Node* root) {
    while (root->left!=NULL) {
        root=root->left;
    }
    return root->data;
}

int findMax(struct Node* root) {
    while(root->right!=NULL) {
        root=root->right;
    }
    return root->data;
}

int height(struct Node* root){
    if(root==NULL){
        return -1;
    }
    int leftHeight=height(root->left);
    int rightHeight=height(root->right);

    if(leftHeight > rightHeight){
        return leftHeight + 1;
    }
    else{
        return rightHeight + 1;
    }
}

int countLeaf(struct Node* root){
    if(root==NULL){
        return 0;
    }
    if(root->left==NULL && root->right==NULL){
        return 1;
    }
    return countLeaf(root->left)+countLeaf(root->right);
}

int main() {
    struct Node *root=NULL;
    int n,value;

    scanf("%d", &n);
    for (int i=0;i<n;i++){
        scanf("%d",&value);
        root=insert(root,value);
    }
    // Display
    printf("Inorder: ");
    inorder(root);
    printf("\nPreorder: ");
    preorder(root);
    printf("\nPostorder: ");
    postorder(root);
    printf("\n\nMinimum: %d",findMin(root));
    printf("\nMaximum: %d",findMax(root));
    printf("\nHeight: %d",height(root));
    printf("\nLeaf Nodes: %d\n",countLeaf(root));

    return 0;
}

## Result
Case#1Input:
7
40 20 60 10 30 50 70
Case#1Output:
Inorder: 10 20 30 40 50 60 70
Preorder: 40 20 10 30 60 50 70
Postorder: 10 30 20 50 70 60 40
Minimum: 10
Maximum: 70
Height: 2
Leaf Nodes: 4

Case#2Input:
5
10 20 30 40 50
Case#2Output:
Inorder: 10 20 30 40 50
Preorder: 10 20 30 40 50
Postorder: 50 40 30 20 10
Minimum: 10
Maximum: 50
Height: 4
Leaf Nodes: 1

The program successfully constructs a Binary Search Tree (BST) and performs all the required operations. It displays the Inorder, Preorder and Postorder traversals finds the minimum and maximum values, calculates the height of the tree and counts the total number of leaf nodes. All operations produce the expected output.
## Complexity Analysis
The time required for insertion depends on the structure of the BST. Inorder, Preorder, and Postorder traversals visit every node once. Finding the minimum and maximum values depends on the height of the tree. Height calculation and leaf node counting require checking all nodes. Overall, the program takes more time for an unbalanced tree and less time for a balanced tree.
## Discussion
In this experiment we successfully implemented a Binary Search Tree (BST) using C programming. We learned how to insert nodes and perform different tree traversals. We also implemented functions to find the minimum, maximum, height and number of leaf nodes. The program produced the expected output for both balanced and skewed trees. This experiment helped us understand the basic operations and structure of a Binary Search Tree.
## Conclusion
Through this experiment we successfully learned how to construct and operate a Binary Search Tree using C programming. We implemented different traversal methods and learned to find the minimum, maximum, height and leaf nodes. This experiment improved our understanding of BST operations, recursion and tree structures.
