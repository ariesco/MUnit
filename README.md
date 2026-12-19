MUnit: A Unit testing framework for Maude
=========================================

Getting the tool
----------------

The code of 'MUnit' is contained in a GIT repository on GitHub, whose URL is
https://github.com/ariesco/MUnit. To get a copy of the repository you only
have to write in your Linux/MacOS console:

    $ git clone https://github.com/ariesco/MUnit

This will create a MUnit folder containing the source code of the tool as well as
several examples.

Syntax and use
--------------
Unit tests are defined in modules with syntax **munit MODULE is ASSERTIONS endu**,
where **MODULE** is the name of the module that will be tested and **ASSERTIONS**
is a list of assertions following the syntax described below.
A file can contain several **munit** modules, possibly for different modules
under test; their results are added up.
Line comments starting with **\*\*\*** or **---** can be used inside the module.

Take into account the following instructions when using the tool:
- Maude must be started with the **-allow-files** option, so external files
can be used.
- Modules under test must be loaded before the **munit.maude** file, which starts
the I/O loop.

Example
-------

We show how to test the **add_even.maude** module, available in the **examples**
folder. The tool is first started as:

```
$> maude examples/add_even.maude -allow-files io.maude
```

The unit tests are defined in the file **add_even_test.maude**, which is loaded with
the following command:

```
MUnit> open examples/add_even_test.maude
```

This file contains 8 test cases, where 6 of them are correct and 2 of them are
prepared to fail. The tool presents the following information:

```
8 test cases were executed.

2 failures.

assertEqual (3, 4) failed.
First term reduced to 3
Second term reduced to 4

assertEqual (3, add(1, 2)) passed.

assertEqual(add(2, 1), 2 + 1) passed.

assertEqual(3, 3) passed.

assertTrue(even(7)) failed.
Term reduced to false

assertTrue(even(8)) passed.

hasSolution(1, 0, *, unbounded, true = true /\ 8 > 4 = true) passed.

hasSolution(2, 0, *, 7, true = true /\ 9 > 4 = true) passed.
```



Non-interactive mode
--------------------

To run a test file without the interactive loop, load **munitIO.maude** instead
of **io.maude** and use one of these functions:

- **runTests(path)** receives the path of a test file, prints the same report as the **open** command and finishes.

  ```
  $> maude -allow-files examples/add_even.maude munitIO.maude
  Maude> erew runTests("examples/add_even_test.maude") .
  ```

- **runTestsResult(path)** receives the path of a test file, prints nothing and finishes with the result as a tuple:

  ```
  Maude> erew runTestsResult("examples/add_even_test.maude") .
  result Configuration: <> munitResult(< 6, 2, RESULTS >)
  ```

  The first component is the number of tests that passed, the second the
  number of tests that failed, and **RESULTS** has one entry per assertion (see
  *Structured results* below). If the file cannot be opened, is not a valid
  **munit** module or the module under test is not loaded, the result is
  **munitResult(munitError(MSG))**, with **MSG** a string explaining the problem.

- **runTestsString(text)** receives the **munit** module itself as a string, so
  it needs neither files nor **-allow-files**. It is a function, so it is used
  with **red**, and returns the same tuple (or **munitError(MSG)**):

  ```
  Maude> red runTestsString("munit FOO+ is assertEqual(3, add(1, 2)) endu") .
  result UnitResult: < 1, 0, RESULTS >
  ```

In the first two functions, relative paths are resolved from the directory of the file that contains the
command.

Structured results
------------------

Each entry of **RESULTS** is one of:
- **passed(A, ARGS, INFO)** and **failed(A, ARGS, INFO)**, where **A** is the name
of the assertion (a **Qid**), **ARGS** its terms as meta-terms and **INFO** a list
of items that explain the result.
- **noParse(A, TEXT, INFO)** when a term of the assertion cannot be parsed in the
module under test.
- **invalid(A, MSG)** when an argument is not valid (search arrow, bound, condition).

The items of **INFO** are:
- **reducedTo(T)**: normal form of the term (**assertTrue**, **assertFalse**,
**assertTrueMsg**, **assertDifferent**).
- **firstReducedTo(T)** and **secondReducedTo(T)**: normal forms in **assertEqual**.
- **expectedSort(S)**, **normalForm(T)** and **hasSort(S)**: sort given in the
assertion, normal form and its least sort (**assertSort**, **assertNoSort**,
**assertLeqSort**).
- **searchMode(Q)**, **searchBound(B)** and **searchCond(C)**: arguments of the
searches (**hasSolution**, **noSolution**, **assertReachableBnd**,
**assertUnreachableBnd**) and condition of **assertMatchesCond**.
- **matchedWith(SB)**: substitution found by **assertMatches** and
**assertMatchesCond** when they pass.
- **usingStrategy(S)** and **results(TL)**: strategy of the strategy assertions and,
when they fail, the results it produced.
- **message(Q)**: message of **assertTrueMsg**.
- **note(MSG)**: any other explanation.

For example:

```
Maude> red runTestsString("munit FOO+ is assertEqual(3, 4) endu") .
result UnitResult: < 0, 1, failed('assertEqual, ('s_^3['0.Zero], 's_^4['0.Zero]),
    firstReducedTo('s_^3['0.Zero]) secondReducedTo('s_^4['0.Zero])) >
```

**printTests(M, RESULTS)** turns the results into the text report, using the
module **M** (for example, **upModule('FOO+, true)**) to print the terms.

Available commands:
-------------------
* **open path**, which loads the file stored in **path**.
* **q** or **quit**, which finish the current session.

Available assertions:
---------------------
* **assertEqual(t, t')** passes if both **t** and **t'** are reduced to the same
normal form by means of equations.
* **assertDifferent(t, t')** passes if the normal forms of **t** and **t'** are
different.
* **assertTrue(t)** passes if the normal form of **t** is **true**.
* **assertTrueMsg(t, msg)** is like **assertTrue(t)**, but also prints the message **msg**.
* **assertFalse(t)** passes if the normal form of **t** is **false**.
* **assertSort(t, s)** passes if the normal form of **t** has exactly sort **s**.
* **assertNoSort(t)** passes if the normal form of **t** is defined at the kind level.
* **assertLeqSort(t, s)** passes if the normal form of **t** has sort **s'**, with **s' <= s**.
* **assertReachable(t, t')** passes if **t'** is reachable from **t** within an
unbounded number of steps.
* **assertUnreachable(t, t')** passes if **t'** is not reachable from **t** within
an unbounded number of steps.
* **assertReachableBnd(t, t', bnd)** passes if **t'** is reachable from **t** within
**bnd** steps.
* **assertUnreachableBnd(t, t', bnd)** passes if **t'** is not reachable from **t**
within **bnd** steps.
* **assertMatches(t, pat)** passes if the normal form of **t** matches the pattern
**pat**, which may contain variables (e.g., **s(N:Nat)**).
* **assertMatchesCond(t, pat, cond)** passes if the normal form of **t** matches
**pat** with a substitution that fulfills the condition **cond**.
* **assertStratResult(t, s, t')** passes if **t'** is one of the results of
rewriting **t** with the strategy **s** (as in **srewrite t using s**).
* **assertStratOnly(t, s, t')** passes if the strategy **s** produces at least one
result from **t** and all of them are **t'**.
* **assertStratNoResult(t, s, t')** passes if **t'** is not one of the results of
rewriting **t** with **s**.
* **assertStratFails(t, s)** passes if rewriting **t** with **s** produces no results.
* **hasSolution(t, pat, mode, bound, cond)** passes when there exists at least one
reachable term that, starting from **t**, matches the pattern **pat** and fulfills the
condition **cond** in at most **bound** (either **unbounded** or a natural
number) steps. The **mode** can be either *, for 0 or more steps; +, for 1
or more steps; and !, for final states.
* **noSolution(t, pat, mode, bound, cond)** passes when no reachable solution was expected
from **t**, matching the pattern **pat** and fulfilling the
condition **cond** in at most **bound**.

Strategies
----------

The strategy assertions can be used with any module with rules; strategies
declared with **strat** and **sd** require a strategy module (**smod**). The
files **examples/counter.maude** and **examples/counter_test.maude** show them:

```
$> maude -allow-files examples/counter.maude munitIO.maude
Maude> erew runTests("examples/counter_test.maude") .
```

Take into account that **assertStratOnly**, **assertStratNoResult** and
**assertStratFails** compute all the results of the strategy, so they do not
finish if the strategy has infinitely many results. Rule labels and strategy
names that are Maude keywords (such as **inc** or **pr**) cannot be used inside
assertions.
