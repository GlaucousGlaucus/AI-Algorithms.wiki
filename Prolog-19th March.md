# Directory: `Prolog/19th March`

## `blocks.pl`

### Source Code

```prolog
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

big(X) :- heavy(X), wooden(X).
blue(X) :- clear(X).
blue(X) :- wooden(X).

green(Y) :- on(X, Y), big(X), blue(X).

```

### Output

```text
ERROR: -g main: catch/3: Unknown procedure: main/1
ERROR:   However, there are definitions for:
ERROR:         main/0

[Exit Code: 2]

```

