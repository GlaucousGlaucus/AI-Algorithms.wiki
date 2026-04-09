# Directory: `Prolog/19 Feb`

## `courses.pl`

### Source Code

```prolog
% facts
easy(hardware).
easy(graphics).
student(mary).

not_easy(logic).

books_available(hardware).
books_available(database).

eight_credits(graphics).
lab(graphics).

takes(mary, compiler).


takes(X, Y) :-
    student(X),
    easy(Y),
    books_available(Y).

takes(X, Y) :-
    student(X),
    eight_credits(Y),
    lab(Y).
    
% Tests:
% Does Mary take graphics?
% takes(mary, graphics)
% Output: true

% Which course does Mary take?
% takes(mary, C)
% Output:
% C = compiler
% C = hardware
% C = graphics

% Who takes graphics?
% takes(X, graphics)
% Output:
% X = mary

```

### Output

```text
ERROR: -g main: catch/3: Unknown procedure: main/1
ERROR:   However, there are definitions for:
ERROR:         main/0

[Exit Code: 2]

```

## `fibb.pl`

### Source Code

```prolog
fib(0, 0).
fib(1, 1).
fib(N, F) :-
    N > 1,
    N1 is N - 1,
    N2 is N - 2,
    fib(N1, F1),
    fib(N2, F2),
    F is F1 + F2.

```

### Output

```text
ERROR: -g main: catch/3: Unknown procedure: main/1
ERROR:   However, there are definitions for:
ERROR:         main/0

[Exit Code: 2]

```

