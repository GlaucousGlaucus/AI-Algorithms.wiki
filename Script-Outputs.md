# Script Outputs

## `Prolog/5 Feb/arithmetic.pl`

### Source Code

```prolog
start :-
    write('X= '), read(X),
    write('Y= '), read(Y),
    arith(X, Y).

arith(X, Y) :-
    add(X, Y),
    subt(X, Y),
    mult(X, Y),
    div(X, Y).

add(X, Y) :-
    R is X + Y,
    write('Add: '), writeln(R).

subt(X, Y) :-
    R is X - Y,
    write('Sub: '), writeln(R).

mult(X, Y) :-
    R is X * Y,
    write('Mul: '), writeln(R).

div(X, Y) :-
    Y =\= 0,
    R is X / Y,
    write('Div: '), writeln(R).

main :-
    X = 10,
    Y = 5,
    arith(X, Y).

```

### Output

```text
[ERROR executing] [Errno 2] No such file or directory: 'swipl'

```

## `Prolog/5 Feb/families.pl`

### Source Code

```prolog
parent(ana, john).
parent(ana, pauline).
parent(john, ian).
parent(cathy, ian).
parent(ian, lucy).
parent(ian, peter).

female(ana).
female(pauline).
female(cathy).
female(lucy).

male(john).
male(ian).
male(peter).

mother(X,Y):- parent(X,Y),female(X).
father(X,Y):- parent(X,Y),male(X).
grandfather(X,Z):- parent(X,Y),parent(Y,Z),male(X).

children(X,Y):- parent(Y,X).
sibling(X,Z):- parent(Y,X),parent(Y,Z).
brother(X,Z):- parent(Y,X),parent(Y,Z),male(X).

main :-
    findall(X, parent(X, _), L),
    writeln(L).

```

### Output

```text
[ERROR executing] [Errno 2] No such file or directory: 'swipl'

```

## `Prolog/5 Feb/foodies.pl`

### Source Code

```prolog
delicious(cakes).
delicious(pickles).
delicious(biryani).

spicy(pickles).

likes(priya, coffee).

likes(priya, Y) :-
    delicious(Y).

likes(prakash, Y) :-
    delicious(Y),
    spicy(Y).

main :-
    findall(Y, likes(priya, Y), PriyaLikes),
    write('Priya likes: '), writeln(PriyaLikes),

    findall(Y, likes(prakash, Y), PrakashLikes),
    write('Prakash likes: '), writeln(PrakashLikes).

```

### Output

```text
[ERROR executing] [Errno 2] No such file or directory: 'swipl'

```

## `lab1.py`

### Source Code

```python
def dfs(graph, start, target):
    stack, visited = [start], set()
    while stack:
        node = stack.pop()
        if node == target:
            print("DFS:", node)
            return
        visited.add(node)
        stack.extend(n for n in graph[node] if n not in visited and n not in stack)
    print("DFS: Not Found")


def bfs(graph, start, target):
    queue, visited = [start], set()
    while queue:
        node = queue.pop(0)
        if node == target:
            print("BFS:", node)
            return
        visited.add(node)
        queue.extend(n for n in graph[node] if n not in visited and n not in queue)
    print("BFS: Not Found")


def steepest_hill_climbing(graph, h, start, goal):
    current, visited = start, set()
    while True:
        print("HC:", current)
        if current == goal:
            print("HC: Found Goal")
            return
        visited.add(current)
        candidates = [n for n in graph[current] if n not in visited]
        if not candidates:
            print("HC: local minimum")
            return
        best = min(candidates, key=lambda n: h[n])
        if h[best] >= h[current]:
            print("HC: local minimum")
            return
        current = best


graph = {
    'A': ['B', 'C', 'D'],
    'B': ['A'],
    'C': ['E', 'F'],
    'D': ['A'],
    'E': ['C', 'G'],
    'F': ['C', 'G'],
    'G': []
}

heuristic = {
    'A': 15,
    'B': 13,
    'C': 9,
    'D': 12,
    'E': 7,
    'F': 8,
    'G': 0
}

dfs(graph, 'A', 'G')
bfs(graph, 'A', 'G')
steepest_hill_climbing(graph, heuristic, 'A', 'G')

```

### Output

```text
DFS: G
BFS: G
HC: A
HC: C
HC: E
HC: G
HC: Found Goal

[Exit Code: 0]

```

## `lab2.py`

### Source Code

```python
graph = {
    "Arad": [
        ("Zerind", 75),
        ("Sibiu", 140),
        ("Timisoara", 118)
    ],
    "Zerind": [
        ("Arad", 75),
        ("Oradea", 71)
    ],
    "Oradea": [
        ("Zerind", 71),
        ("Sibiu", 151)
    ],
    "Sibiu": [
        ("Arad", 140),
        ("Oradea", 151),
        ("Fagaras", 99),
        ("Rimnicu Vilcea", 80)
    ],
    "Timisoara": [
        ("Arad", 118),
        ("Lugoj", 111)
    ],
    "Lugoj": [
        ("Timisoara", 111),
        ("Mehadia", 70)
    ],
    "Mehadia": [
        ("Lugoj", 70),
        ("Dobreta", 75)
    ],
    "Dobreta": [
        ("Mehadia", 75),
        ("Craiova", 120)
    ],
    "Craiova": [
        ("Dobreta", 120),
        ("Rimnicu Vilcea", 146),
        ("Pitesti", 138)
    ],
    "Rimnicu Vilcea": [
        ("Sibiu", 80),
        ("Craiova", 146),
        ("Pitesti", 97)
    ],
    "Fagaras": [
        ("Sibiu", 99),
    ],
    "Pitesti": [
        ("Rimnicu Vilcea", 97),
        ("Craiova", 138),
        ("Bucharest", 101)
    ],
    "Bucharest": [
        ("Fagaras", 211),
        ("Pitesti", 101),
        ("Giurgiu", 90),
        ("Urziceni", 85)
    ],
    "Giurgiu": [
        ("Bucharest", 90)
    ],
    "Urziceni": [
        ("Bucharest", 85),
        ("Hirsova", 98),
        ("Vaslui", 142)
    ],
    "Hirsova": [
        ("Urziceni", 98),
        ("Eforie", 86)
    ],
    "Eforie": [
        ("Hirsova", 86)
    ],
    "Vaslui": [
        ("Urziceni", 142),
        ("Iasi", 92)
    ],
    "Iasi": [
        ("Vaslui", 92),
        ("Neamt", 87)
    ],
    "Neamt": [
        ("Iasi", 87)
    ]
}

heuristic = {
    "Arad": 366,
    "Bucharest": 0,
    "Craiova": 160,
    "Dobreta": 242,
    "Eforie": 161,
    "Fagaras": 176,
    "Giurgiu": 77,
    "Hirsova": 151,
    "Iasi": 226,
    "Lugoj": 244,
    "Mehadia": 241,
    "Neamt": 234,
    "Oradea": 380,
    "Pitesti": 100,
    "Rimnicu Vilcea": 193,
    "Sibiu": 253,
    "Timisoara": 329,
    "Urziceni": 80,
    "Vaslui": 199,
    "Zerind": 374
}

def best_first(graph, heuristic, start, goal):
    open_list = [(start, [start])]
    closed = []

    while open_list:
        open_list.sort(key=lambda x: heuristic[x[0]])
        current, path = open_list.pop(0)

        if current == goal:
            return path

        closed.append(current)

        for neighbor, _ in graph[current]:
            if neighbor not in closed:
                open_list.append((neighbor, path + [neighbor]))

    return None

def a_star(graph, heuristic, start, goal):
    open_list = [(start, 0, [start])]
    closed = []

    while open_list:
        open_list.sort(key=lambda x: x[1] + heuristic[x[0]])
        current, g_cost, path = open_list.pop(0)

        if current == goal:
            return path, g_cost

        if current in closed:
            continue

        closed.append(current)

        for neighbor, cost in graph[current]:
            if neighbor not in closed:
                open_list.append(
                    (neighbor, g_cost + cost, path + [neighbor])
                )

    return None, None


import random
import math

def simulated_annealing(graph, heuristic, start, goal,
                        T=1000.0, cooling=0.995, Tmin=1e-3):

    def path_cost(path):
        c = 0
        for i in range(len(path) - 1):
            u, v = path[i], path[i + 1]
            for n, w in graph[u]:
                if n == v:
                    c += w
                    break
        return c

    current = [start]
    current_cost = heuristic[start]
    best = current
    best_cost = float("inf")

    while T > Tmin:
        if current[-1] == goal:
            g = path_cost(current)
            if g < best_cost:
                best, best_cost = current, g
            break

        next_nodes = [
            current + [n]
            for n, _ in graph[current[-1]]
            if n not in current
        ]
        if not next_nodes:
            break

        candidate = random.choice(next_nodes)
        g = path_cost(candidate)
        f = g + heuristic[candidate[-1]]

        delta = f - current_cost
        if delta < 0 or random.random() < math.exp(-delta / T):
            current = candidate
            current_cost = f

        T *= cooling

    return best, best_cost


if __name__ == '__main__':
    path = best_first(graph, heuristic, "Arad", "Bucharest")
    print(path)

    path, total_cost = a_star(graph, heuristic, "Arad", "Bucharest")
    print(path)
    print(total_cost)

    graph = {
        "A": [("B", 1), ("C", 4)],
        "B": [("A", 1), ("C", 2), ("D", 5)],
        "C": [("A", 4), ("B", 2), ("D", 1)],
        "D": []
    }

    heuristic = {
        "A": 4,
        "B": 3,
        "C": 1,
        "D": 0
    }

    start = "A"
    goal = "D"

    best_path, best_cost = simulated_annealing(
        graph,
        heuristic,
        start,
        goal,
        T=100,
        cooling=0.9,
        Tmin=0.01
    )

    print(best_path)
    print(best_cost)

    # path, cost = simulated_annealing(graph, heuristic, "Arad", "Bucharest")
    # print(path)
    # print(cost)

```

### Output

```text
['Arad', 'Sibiu', 'Rimnicu Vilcea', 'Pitesti', 'Bucharest']
['Arad', 'Sibiu', 'Rimnicu Vilcea', 'Pitesti', 'Bucharest']
418
['A', 'C', 'B', 'D']
11

[Exit Code: 0]

```

