# Movie Database Management System

This project is a comprehensive **Movie Database Management System** that efficiently handles large-scale movie metadata. The system provides advanced searching, personalized movie recommendations, and relationship discovery features through proper use of various data structures like AVL Trees, Hash Tables, and Graphs.

## Authors
- **Muhammad Ahmad** (24i-2548)
- **Khadija Zaidi** (24i-6506)
- *Department of Data Science (DS-B), FAST National University, Pakistan*

## Features
- **CSV Data Loading & Parsing:** Robust processing of the IMDb movie metadata (`movie_metadata.csv`), properly handling quoted fields and escaped quotes.
- **Fast Search Operations:** $O(1)$ average time complexity searches for movies by Title, Actor, Director, Genre, and Year using Hash Tables with chaining.
- **Sorting & Display:** Sorted display of movies.
- **Movie Recommendation Engine:** Find up to 20 similar movies using a similarity graph built on shared actors and genres, traversed via Breadth-First Search (BFS).
- **Shortest Path Discovery:** Find the shortest degree of separation between any two movies using BFS.
- **Graph Traversals:** Full BFS and DFS graph traversals for movies by title or index.

## Core Data Structures Used
1. **Hash Tables (with DJB2 Hash Function & Chaining):** For $O(1)$ fast lookups across multiple indices (Title, Actor, Director, Genre, Year).
2. **AVL Trees:** Used within the project structure for maintaining balanced data segments.
3. **Undirected Graphs:** $O(n^2)$ pairwise graph construction where movies are nodes, and edges represent shared actors or genres.
4. **Queues:** For implementing standard BFS and the shortest-path tracking.

## Getting Started

### Prerequisites
- A C++ compiler (e.g., GCC, MSVC, Clang) supporting C++11 or higher.
- Ensure `movie_metadata.csv` is present in the project root directory.

### Compilation
You can compile the project using standard C++ compilation commands, for example with `g++`:

```bash
g++ *.cpp -o MovieDB
```

### Running the System
```bash
./MovieDB
```
*(On Windows Command Prompt or PowerShell, run `.\MovieDB.exe`)*

## Interactive Menu Options
When you run the compiled application, you will be greeted with an interactive console menu:
1. **Display All Movies**
2. **Display Movies Sorted by Title**
3. **Search Movies** (by Title, Actor, Director, Genre, Year, or Rating Range)
4. **Display Actor Information**
5. **Display All Actors**
6. **Display Database Statistics**
7. **BFS Traversal** (from movie index)
8. **DFS Traversal** (from movie index)
9. **Shortest Path Between 2 Movies** (by index)
10. **Shortest Path Between 2 Movies** (by title)
11. **BFS Traversal** (from movie title)
12. **DFS Traversal** (from movie title)
13. **Display Graph Structure**
14. **Get Movie Recommendations** (by genre/actors)
15. **Exit**

## Acknowledgments
- IMDb Dataset: [Kaggle IMDb 5000 Movie Dataset](https://www.kaggle.com/datasets/carolzhangdc/imdb-5000-movie-dataset)
