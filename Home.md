#Problem statement
Given the sample graphs (as attached, each line starts with the nodeid + its adjacency list),.
Develop an iterative MapReduce program to implement PageRank using your own Hadoop cluster (two out of AWS or Google Cloud or local Docker containers) to achieve the following objectives:

##[Task 1](Task 1): For each of the sample graphs (small, medium, large), list the top ten nodes in order of descending PageRank value. In addition, list a summary of each graph property, e.g., number of nodes, number of edges, and (min, max, avg) of out-degree for each node; list the total number of MapReduce iterations for convergence.
##[Task 2](Task 2): Run the same program on your own Hadoop cluster (two out of AWS or Google Cloud or local Docker containers) and compare their performance, e.g. total execution time, execution times for the first 10 iterations, draw curves for time vs. iterations.