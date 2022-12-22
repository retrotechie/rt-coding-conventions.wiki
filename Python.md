# Contains

- [Function name](#function-name)
- [Variable name](#variable-name)
- [Class name](#class-name)
- [Method name](#method-name)
- [Constant name](#constant-name)
- [Object name](#object-name)
- [Module name](#module-name)
- [Package name](#package-name)

# Function name

```python
def function_name():
```

- lowecase, underscore(\_) to separate words
- Starts with a verb

# Variable name

```python
public_variable = "Public variable value"
__private_variable = "Private variable value
```

- lowercase, underscore(\_) to separate words
- Meaningful name (Ex: "student" instead of "s")

# Class name

```python
class MyClass
```

- UpperCamelCase
- MyClassError -> for exception classes

- lowercase, Underscore(\_) to separate words

# Method name

```python
class MyClass:
    def public_method(self):
        self.__privateVariable = ...

    def __private_method(self):
        self.__privateVariable = ...
        ...

obj = MyClass()
obj._MyClass__private_method()  # Calling the private method in classes through name mangling
obj._MyClass__privateVariable   # Calling the private variable in classes through name mangling
```

- lowercase
- Double underscore(\_\_) for non-public method (\_public, \_\_private)
- Name mangling for accessing private methods/variables (\_Class**method or \_Class**variable)

# Constant name

```python
PI_NUMBER = 3.14
```

- UPPERCASE, underscore(\_) to separate words

# Object name

```python
class MyClass:
    ...

object_name = MyClass()

```

- lowercase, underscore(\_) to separate words

# Module name

```shell
my_file.py
```

- lowercase, underscore(\_) to separate words

# Package name

```shell
from packagename.module_name import *
```

(A package must hold the file **init**.py)

- lowercase, NO underscore(\_) to separate words
