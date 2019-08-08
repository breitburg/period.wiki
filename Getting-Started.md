1. Let\`s import `tiny` library

```python
import tiny
```

2. Define a function that will be called when the application starts

```python
@tiny.on_start
def on_start():
    pass
```

3. Define a function that will be called on every frame update

```python
@tiny.on_update
def on_frame():
    pass
```

4. Write entry point

```python
if __name__ == '__main__':
    tiny.run_app()
```

5. Enjoy!