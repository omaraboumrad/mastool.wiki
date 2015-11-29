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