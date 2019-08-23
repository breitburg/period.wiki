## Getting Started

1. Let\`s import `period` library

```python
import period
```

2. Define a function that will be called when the application starts

```python
@period.on_start
def on_start():
    pass
```

3. Define a function that will be called on every frame update

```python
@period.on_tick
def on_frame():
    pass
```

4. Enjoy!