# `typewriter()` and `typewriterColored()`

**typewriter()**

Usage: `type(string, speed=5, linebreak=True)`

This function types a string across the screen. Example usage:
```python
import texttoolspy as ttp
ttp.typewriter("Hi! This will be typed across the screen")
```
This prints the string letter by letter at speed 5.

- `string:` the string that will be printed

- `speed:` the speed at which the text will be typed

- `linebreak:` whether a linebreak will be put at the end or not. This is useful if also using `typewriterColored()`

**typewriterColored()**

Usage: `typewriterColored(string, color="white", speed=5, linebreak=True)`
This has the same functionality as `typewriter()` but has the ability to have different colors.

Example:
```python
import texttoolspy as ttp

ttp.typewriterColored("Hi! ", 5, "white", False)
ttp.typewriterColored("Hello! ", 5, "blue", False)
ttp.typewriterColored("Bye! ", 5, "magenta", True)
```
Output:

![image](https://github.com/MilesWK/texttoolspy/assets/121042782/dccc7938-d070-4abe-b70f-a0e0a25847c0)

Since we have linebreak on the first two functions set to false, it will not start a new line when printing the next text. This allows us to type strings with different color mixed in. 

- `string:` the string that will be printed
- `speed:` the speed at which the text will be typed
- `color:` the color at which the string will be printed. See the "Available colors" list below.
- `linebreak:` whether a linebreak will be put at the end or not. This is useful if also using `typewriterColored()`

Available colors: 

- Red 
- Orange 
- Yellow 
- Green 
- Blue 
- Magenta 
 