# Imports
 You can import most of things that you may need while creating plugins from init file of the folder (either `addons` or `plugins`)
```python
from . import *
```

# Command Handler
[ultroid_cmd](https://github.com/TeamUltroid/pyUltroid/blob/main/pyUltroid/_misc/_decorators.py#L65) is the decorator used for handling message update (that is commands or relevant).
`ultroid_cmd` do most of the work like managing handlers for dual/bot/user mode or even manager.
### Example
```python
@ultroid_cmd(pattern="hello")
async def handler(event):
    await event.eor("Hello World!")
```

# Inline Handler
- `in_pattern` is the decorator used for Inline Assistant Updates.
### Example
```python
@in_pattern("hi")
async def inline(event):
    await event.answer(
       [
       await event.builder.article(title="Hello", text="Hello from Inline...")
       ]
     )
```

 # Callback Handler
- `@callback` is used for Callback events.
### Example
```python
@callback("query")
async def _(ult):
    await ult.answer("How are you?")
```