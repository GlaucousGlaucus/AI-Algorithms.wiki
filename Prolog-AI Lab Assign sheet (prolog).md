# Directory: `Prolog/AI Lab Assign sheet (prolog)`

## `Q10.pl`

### Source Code

```prolog
% Base case: factorial of 0 is 1.
factorial(0, 1).

% Recursive rule:
factorial(N, F) :-
    N > 0,               % Ensure N is positive
    N1 is N - 1,         % Decrement N
    factorial(N1, F1),   % Recursive call to find (N-1)!
    F is N * F1.         % Multiply N by the result of (N-1)!
```

### Output

```text
ERROR: -g main: catch/3: Unknown procedure: main/1
ERROR:   However, there are definitions for:
ERROR:         main/0

[Exit Code: 2]

```

## `Q11.pl`

### Source Code

```prolog
fibonacci(1,1).
fibonacci(2,1).

fibonacci(N,Result) :-
        N>2,
        N1 is N-1,
        N2 is N-2,
        fibonacci(N1, R1),
        fibonacci(N2, R2),
        Result is R1 + R2.
```

### Output

```text
ERROR: -g main: catch/3: Unknown procedure: main/1
ERROR:   However, there are definitions for:
ERROR:         main/0

[Exit Code: 2]

```

## `Q12.pl`

### Source Code

```prolog

gcd(M, N, G) :- N > M, gcd(N, M, G).

% Case 2: Base case - If N is 0, the GCD is M

gcd(M, 0, M).

% Case 3: If N > 0, find the remainder and recurse

gcd(M, N, G) :- 
    N > 0, 
    Rem is M mod N, 
    gcd(N, Rem, G).
```

### Output

```text
ERROR: -g main: catch/3: Unknown procedure: main/1
ERROR:   However, there are definitions for:
ERROR:         main/0

[Exit Code: 2]

```

## `Q13.pl`

### Source Code

```prolog
% --- Physical Facts (from the table) ---
ontable(a).
ontable(c).
on(d, c).
on(b, a).
on(e, b).
heavy(b).
heavy(d).
clear(e).
clear(d).
wooden(b).

% --- Logical Rules (from Other Information) ---

% 1. Every big blue block is on a green block.
on(X, green_block) :- big(X), blue(X).

% 2. Each heavy, wooden block is big.
big(X) :- heavy(X), wooden(X).

% 3. All blocks with clear tops are blue.
blue(X) :- clear(X).

% 4. All wooden blocks are blue.
blue(X) :- wooden(X).
```

### Output

```text
Warning: /home/runner/work/AI-Algorithms/AI-Algorithms/Prolog/AI Lab Assign sheet (prolog)/Q13.pl:16:
Warning:    Clauses of on/2 are not together in the source-file
Warning:    Earlier definition at /home/runner/work/AI-Algorithms/AI-Algorithms/Prolog/AI Lab Assign sheet (prolog)/Q13.pl:4
Warning:    Current predicate: wooden/1
Warning:    Use :- discontiguous on/2. to suppress this message
ERROR: -g main: catch/3: Unknown procedure: main/1
ERROR:   However, there are definitions for:
ERROR:         main/0

[Exit Code: 2]

```

## `Q6.pl`

### Source Code

```prolog
delicious(cake).
delicious(pickles).
delicious(biryani).
spicy(pickles).

likes(priya,coffee).

likes(priya,Food) :- delicious(Food).

likes(prakash,Food) :- delicious(Food), spicy(Food).


```

### Output

```text
ERROR: -g main: catch/3: Unknown procedure: main/1
ERROR:   However, there are definitions for:
ERROR:         main/0

[Exit Code: 2]

```

## `Q7.pl`

### Source Code

```prolog
fruit(apple).
cooked(apple).
fruit(mango).

tasty(X) :- fruit(X), \+ cooked(X).
```

### Output

```text
Warning: /home/runner/work/AI-Algorithms/AI-Algorithms/Prolog/AI Lab Assign sheet (prolog)/Q7.pl:3:
Warning:    Clauses of fruit/1 are not together in the source-file
Warning:    Earlier definition at /home/runner/work/AI-Algorithms/AI-Algorithms/Prolog/AI Lab Assign sheet (prolog)/Q7.pl:1
Warning:    Current predicate: cooked/1
Warning:    Use :- discontiguous fruit/1. to suppress this message
ERROR: -g main: catch/3: Unknown procedure: main/1
ERROR:   However, there are definitions for:
ERROR:         main/0

[Exit Code: 2]

```

## `Q8.pl`

### Source Code

```prolog
easy_course(hardware).
books_available(hardware).
easy_course(graphics).
credits(graphics,8).
has_lab(graphics).
books_available(database).

takes(mary,compiler).

takes(X,Y) :- easy_course(Y), books_available(Y).

takes(X,Y) :- credits(Y,8), has_lab(Y).
```

### Output

```text
Warning: /home/runner/work/AI-Algorithms/AI-Algorithms/Prolog/AI Lab Assign sheet (prolog)/Q8.pl:3:
Warning:    Clauses of easy_course/1 are not together in the source-file
Warning:    Earlier definition at /home/runner/work/AI-Algorithms/AI-Algorithms/Prolog/AI Lab Assign sheet (prolog)/Q8.pl:1
Warning:    Current predicate: books_available/1
Warning:    Use :- discontiguous easy_course/1. to suppress this message
Warning: /home/runner/work/AI-Algorithms/AI-Algorithms/Prolog/AI Lab Assign sheet (prolog)/Q8.pl:6:
Warning:    Clauses of books_available/1 are not together in the source-file
Warning:    Earlier definition at /home/runner/work/AI-Algorithms/AI-Algorithms/Prolog/AI Lab Assign sheet (prolog)/Q8.pl:2
Warning:    Current predicate: has_lab/1
Warning:    Use :- discontiguous books_available/1. to suppress this message
Warning: /home/runner/work/AI-Algorithms/AI-Algorithms/Prolog/AI Lab Assign sheet (prolog)/Q8.pl:10:
Warning:    Singleton variables: [X]
Warning: /home/runner/work/AI-Algorithms/AI-Algorithms/Prolog/AI Lab Assign sheet (prolog)/Q8.pl:12:
Warning:    Singleton variables: [X]
ERROR: -g main: catch/3: Unknown procedure: main/1
ERROR:   However, there are definitions for:
ERROR:         main/0

[Exit Code: 2]

```

## `Q9.pl`

### Source Code

```prolog
% Rule 1: X is the max if X is greater than or equal to Y.
max_of_two(X, Y, X) :- X >= Y.

% Rule 2: Y is the max if Y is greater than X.
max_of_two(X, Y, Y) :- Y > X.
```

### Output

```text
ERROR: -g main: catch/3: Unknown procedure: main/1
ERROR:   However, there are definitions for:
ERROR:         main/0

[Exit Code: 2]

```

