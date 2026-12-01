---
"everystate": minor
---

`-coverage N` prints TLC's coverage statistics instead of being ignored: when the check ends, one line per action definition with the distinct states it found first and the states it generated (`<Inc line 5, col 1 to line 5, col 6 of module M>: 4:12`), plus the initial predicate, with TLC's `-tool` codes (2201, 2773, 2772, 2202). `-json` gains a `coverage` array. An action that never fires is listed with `0:0`, so a model whose rules hold only because part of it never ran can be told apart from one that was explored. The counts are the same with any number of workers. Counts per subexpression are not printed.
