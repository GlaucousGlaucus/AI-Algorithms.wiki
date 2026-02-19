# Directory: `Prolog/5 Feb`

## `arithmetic.pl`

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
Add: 15
Sub: 5
Mul: 50
Div: 2

[Exit Code: 0]

```

## `families.pl`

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
[ana,ana,john,cathy,ian,ian]

[Exit Code: 0]

```

## `foodies.pl`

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
Priya likes: [coffee,cakes,pickles,biryani]
Prakash likes: [pickles]

[Exit Code: 0]

```

