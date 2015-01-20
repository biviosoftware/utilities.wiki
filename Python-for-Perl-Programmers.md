Perl programmers are used to certain behaviors. Python does things differently. Here are some
differences (and gotchas) we've found.

This page uses Python 3. There are some significant differences between Python 2 and 3, too. 
See Sebastian Raschka's [Key differences between Python 2.7.x and Python 3.x](http://nbviewer.ipython.org/github/rasbt/python_reference/blob/master/tutorials/key_differences_between_python_2_and_3.ipynb) 
for info on this.

### Strings are Iterables

The fact that strings are iterables is very convenient. In Perl, you would:

```perl
for my $x (split('', 'abc')) {
    print("$x\n");
}
```

In Python, this is simply:

```python
for x in 'abc':
    print(x)
```

Nice. This can be useful, but it can also be a gotcha.

### Single Elements are not Tuples:

This is obvious:

```python
for c in ('abc', 'def', 'ghi'):
    print(c)
```
```
abc
def
ghi
```

This is not:

```python
for c in ('abc'):
    print(c)
```
```
a
b
c
```

A single element tuple is not a tuple, it's a parenthesized expression.  Perl has this issue, too, but
Perl defines the evaluation of an expression in terms of the context in which it is evaluated.  

In Python, to turn a single expression into a tuple, follow it with a comma (note the parens on tuples are optional):

```python
for c in 'abc',:
    print(c)
```
```
abc
```

However, the safer code is probably just to make it a list if you are iterating over a constant list:

```python
for c in ['abc']:
    print(c)
```

### nonlocal and global are implicit read

`nonlocal` or `global` variables are implicitly read, but must be explicitly specified for write.  For example, No assertion is raised in this case:

```python
def outer():
    x = 0
    y = 1
    def inner():
        x = 1
        return 1 + y
    assert inner() == 2
    assert x == 0
outer()
```

This can be confusing, because usually, you are not modifying the outer variables in a closure, just 
reading them. If you are using a variable as a sentinel in the closure, you will not get the proper
behavior unless you initialize it first in the outer scope and reference it as a `nonlocal`.

In Perl, variables are implicitly read or written across scopes.
