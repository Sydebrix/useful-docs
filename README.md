# Useful Docs

This is simply a collection of useful documentations and cheat-sheets made public.

## Markdown

### Codeblock-Languages in Prism
Markdown allows for easy code highlighting by using codeblocks, created by using several back-ticks:
````markdown
```python
class mathematical():
    def __init__(self):
        print("Math is ready!")
    
```
````

Which then looks like this:
```python
class mathematical():
    def __init__(self):
        print("Math is ready!")
    
```

[Prism](https://prismjs.com) is a popular implementation of it, and used by projects like [Obsidian](https://obsidian.md/), resulting in an extensive list of [supported languages](https://prismjs.com/#supported-languages). To make searching for the one needed easier, you'll find those languages grouped by category right here:
- [Variant 1](./markdown/supported-prism-languages.md)
- [Variant 2](./markdown/supported-prism-languages-alt.md)

These two are variations of the same thing, so either choice is the correct one. You can also use the (very opinionated) [core-version](./markdown/supported-prism-languages-core.md), which has much of the clutter removed. 