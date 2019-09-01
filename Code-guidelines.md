### An intro to our code style

Yes, we will enforce it and won't accept Pull Requests that don't follow them! We do not follow PEP8 and

- **We use tabs and not spaces for indentation**
- We use lower camelCase for variables, not underscoring: self._myVariableName
- We use CAPITAL and underscores for class static vars or final vars: LIGHT_SPEED = 299792458
- Class names are upper CamelCase
- We use 2 spaces arount methods
- We strong type method variables
- We strong type method returns. Return -> None is not mendatory
- We speak english
- We use properties getters and setters, not getters and setters
- We really care for anti patterns: https://docs.quantifiedcode.com/python-anti-patterns/
- Python 2 is dead
- Init dicts and lists with dict() and list() and not with {} and []


### Don'ts
- Do never shadow a builtin var or method
- We don't copyright the files themselves. We believe in sharing and the main file contains authors. The project is licensed under GPLv3


Here's an exemple
```python
# -*- coding: utf-8 -*-
import foo
from bar import baz

class FooBar(baz):

    LIGHT_SPEED = 299792458

    def __init__(self, name: str)
        self._name = name
        self._bar = list() # Don't init with []
        super().__init__(name) # Python 3 doesn't take args for super


    # Specify method arguments types and method return type
    def fooBar(self, foo: list = None) -> list
        if not foo:
            foo = list()
        
        return foo + bar


    @property
    def name(self) -> str
        return self._name


    @name.setter
    def name(self, string: str)
        # The temptation to use str for the var name is big, but never shadow builtins
        self._name = string
```