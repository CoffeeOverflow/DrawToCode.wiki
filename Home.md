# Welcome to the DrawToCode wiki!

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
