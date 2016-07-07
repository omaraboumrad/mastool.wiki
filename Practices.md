Code | Message
--- | ---
M001 | looping against dictionary keys

    for x in d.keys():
        ...

Code | Message
--- | ---
M002 | simplifiable if condition

    if cond:
        return True
    else:
        return False

Code | Message
--- | ---
M003 | joining path with plus

    path1 + '/' + path2

Code | Message
--- | ---
M004 | assigning to built-in

    id = 1

Code | Message
--- | ---
M005 | catching a generic exception

    try:
        xyz
    except:
        abc

Code | Message
--- | ---
M006 | catching a generic exception and passing it silently

    try:
        xyz
    except:
        pass

Code | Message
--- | ---
M007 | use of import star

    from a import *

Code | Message
--- | ---
M008 | comparing to True or False

    a == True

Code | Message
--- | ---
M009 | use of list as a default arg

    def foo(x, y=[]):
        pass

Code | Message
--- | ---
M010 | use of "if" expression as statement

    a if b else c

Code | Message
--- | ---
M011 | use of a comprehension as statement

    [a for a in b]
    {a:b for a, b in c}
    {a for a in b}

Code | Message
--- | ---
M012 | use of a generator as statement

    (a for a in b)