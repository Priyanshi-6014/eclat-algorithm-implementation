# ECLAT Algorithm Implementation

This repository contains a simple implementation of the ECLAT (Equivalence Class Clustering and bottom-up Lattice Traversal) algorithm for frequent itemset mining.

The ECLAT algorithm is a depth-first search approach used in data mining to find frequent itemsets using a vertical database format. It improves efficiency compared to Apriori by reducing the number of database scans.

## Features
- Implementation of ECLAT from scratch
- Uses vertical data representation (TID sets)
- Efficient frequent itemset generation
- Easy-to-understand and well-structured code

## How It Works
1. Convert dataset into vertical format (item → transaction IDs)
2. Recursively intersect transaction ID sets
3. Generate frequent itemsets based on minimum support threshold

## Usage
- Modify the dataset inside the script
- Set the minimum support value
- Run the script to get frequent itemsets

## Applications
- Market basket analysis
- Recommendation systems
- Pattern mining in large datasets

