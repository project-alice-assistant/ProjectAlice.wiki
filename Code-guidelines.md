### An intro to our code style

Yes, we will enforce it and won't accept Pull Requests that don't follow them! We do not follow PEP rules of engagement and

- **We use tabs and not spaces for indentation**
- We prefix private class variables with an underscore
- We prefix private methods with an underscore
- We use camelCase for variables, not underscoring:
  - `self._myVariableName`
- We use UPPER_CASE for class static vars or final vars:
  - `LIGHT_SPEED = 299792458`
- We use PascalCase for class names
- We use 2 spaces around methods
- We strong type method variables
- We strong type method returns:
  - Return '-> None' is not mandatory
- We speak English
- We use properties getters and setters, not getters and setters
- We really care for anti patterns: https://docs.quantifiedcode.com/python-anti-patterns/
- We use fstrings and dropped the usage of .format():
  - `print(f'Hi! my name is {name}')`instead of `print('My name is {}'.format(name)`
- Python 2 is dead
- Init dictionaries and lists with dict() and list() and not with {} and []


### Don'ts
- Do never shadow a builtin var or method
- We don't copyright the files themselves. We believe in sharing and the main file contains authors. The project is licensed under GPLv3


Here's an exemple
```python
import foo
from bar import baz

class FooBar(baz):

    LIGHT_SPEED = 299792458

    def __init__(self, name: str)
        self._name = name # private var
        self._bar = list() # Don't init with []
        super().__init__(name) # Python 3 doesn't take args for super


    # Specify method arguments types and method return type
    def fooBar(self, foo: list = None) -> list
        if not foo:
            foo = list()
        
        return foo + bar


    # Private method
    def _privateMethod(self, foo: str = 'bar') -> str:
        return foo.title()


    # Python getter
    @property
    def name(self) -> str
        return self._name


    # Python setter
    @name.setter
    def name(self, string: str)
        # The temptation to use str for the var name is big, but never shadow builtins
        self._name = string
```