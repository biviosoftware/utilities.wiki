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

To fix this, you can:

```python
for c in ['abc']:
    print(c)
```
```
abc
```
