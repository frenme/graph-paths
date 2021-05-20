Reads a graph from a text file and runs one thing on it: bfs, dfs, path or components. path takes a start and a goal.

    mvn -q package
    java -jar target/graphs-1.0.jar examples/sample.txt bfs A
    java -jar target/graphs-1.0.jar examples/sample.txt components

The first line of the file says directed or undirected, then one edge per line, like A B. Lines starting with a hash are comments. For a directed graph the components are the weak ones.
