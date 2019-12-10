# Welcome to the DrawToCode wiki!

## Teams:
* XML to intermediary language: @Aianshay, @Arouck
* Intermediary language to Code: @Renan-Cunha, @VitorCantao

## UML
[Wikipedia - Class Diagram](https://en.wikipedia.org/wiki/Class_diagram)
![](https://upload.wikimedia.org/wikipedia/commons/thumb/9/93/Uml_classes_en.svg/300px-Uml_classes_en.svg.png)

## XML Patterns

[draw.io class diagram template](https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Class%20Diagram%20-%20Habit%20Tracker%20app#Uhttps%3A%2F%2Fdrive.google.com%2Fa%2Fseibert-media.net%2Fuc%3Fid%3D1pyTXpocApYeve1O4y0PqROruvMy_9SUO%26export%3Ddownload)

Each entity is represented by a mxCell with a **unique id** and a **parent**. We can infer what the cell is by looking at its **style**:
* **Text**: Could represent floating texts or proper classes. Further information required.
* **Line**: Just a line flying around.
* **Arrow**: Unfortunately it changes depending on the arrow properties. However, we can find *endArrow* or *startArrow* to check for its type.

## Arrows
Relevant information:
* Target
* Source
* End/startArrow
* Style

#### Arrow types (style):
* diamonThin, endFill=0: Aggregation
* diamonThin, endFill=1: Composition
* block, dashed=0: Inheritance
* block, dashed=1: Implementation
* open/openThin, dashed=0: Association
* open/openThin, dashed=1: Dependency

### Fields and Methods

Access modifiers:
* \+ Public
* \- Private
* \# Protected
* \~ Package 

Fields do not have `()` before the `:`. We can use that to distinguish between the two:
Whenever there is a `()` after the name, that's a method.

### Types of classes:

* **Class 5**: Just a bunch of HTML tags embedded inside an XML file, with a tag `<hr line=1>` that separates the class name, attributes and methods.

## Adding Programming Languages

### Create a Language Package

You need to create a package for the language on ```src/plantToCode/dataToCode```
and implement the following interfaces:

* classToCode.py
* fileNameToCode.py
* inheritanceToCode.py
* interfaceToCode.py
* languageInterface.py
* methodModifierToCode.py
* methodToCode.py

To see a practical example, go to ```src/plantToCode/dataToCode/toPython```

### Add the Language on the ```select_language()``` method

The method is located at ```src/plantToCode/write_files.py```

```python3
def select_language(language: str) -> LanguageInterface:
    language_writer: LanguageInterface
    if language == "python":
        language_writer = LanguagePython()
    elif language == "java":
        language_writer = LanguageJava()
    else:
        raise ValueError("This language is not implemented")
    return language_writer
```

### 
