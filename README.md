Spectral Community Detection (Karate Club)

📋 Project Summary

This software implements a Recursive Spectral Modularity Optimization algorithm to detect communities within complex networks. Applied here to Zachary's Karate Club dataset as part of the DSC212 Graph Theory curriculum, the system utilizes eigenvalue decomposition of the modularity matrix to identify optimal network partitions without prior knowledge of the group count.

📐 Theoretical Framework

The core logic relies on maximizing Modularity ($Q$), a scalar value representing the quality of a network division.

The Modularity Matrix ($B$)

The algorithm constructs a matrix representing the deviation between the actual network topology and a random null model (Configuration Model):

$$B_{ij} = A_{ij} - \frac{k_i k_j}{2m}$$

$A$: Adjacency matrix

$k$: Degree vector

$m$: Total edge count

Spectral Bisection

Community splits are determined by the Leading Eigenvector ($u_1$) of matrix $B$. The sign of the vector elements ($+ / -$) dictates which community a node is assigned to during a split.

Recursive Stopping Condition

The partitioning is recursive. A subgraph is treated as a leaf node (indivisible community) when the leading eigenvalue of its specific modularity matrix becomes non-positive:


$$\lambda_1 \leq 0$$

🛠️ Implementation Architecture

1. Core Algorithm

Matrix Construction: Generates $B$ matrices for the current graph state using NumPy.

Eigen-Analysis: Computes spectral properties using scipy.linalg.eigh to find the optimal cut.

Recursive Engine: A Depth-First Search (DFS) mechanism that continues splitting clusters until the modularity gain is exhausted.

2. Metric Analysis

The system calculates and logs the evolution of four primary centrality measures after every split to track network dynamics:

Degree Centrality: Local connectivity.

Betweenness Centrality: Critical bridge identification.

Closeness Centrality: Geodesic efficiency.

Clustering Coefficient: Local triangulation.

3. Visualization Pipeline

Evolution Grid: Generates a frame-by-frame grid of the graph's partitioning process.

Fixed Topology: Maintains a static spring layout to ensure visual continuity of nodes across time steps.

Performance Plots: Renders time-series data for all centrality metrics to analyze node behavior during fragmentation.

📦 Dependencies

Python 3.x

NetworkX: Graph data structures and standard metric algorithms.

NumPy: Dense matrix operations and linear algebra.

SciPy: Advanced eigenvalue decomposition.

Matplotlib: Data visualization and plotting.

📊 Results

The implementation successfully reconstructs the historical social divide of the Karate Club. Analysis of the centrality metrics reveals that "bridge nodes" (high betweenness) rapidly lose influence as communities are severed, while "hub nodes" (high degree) maintain their status within their local clusters.
