1. Let\`s import `minute` library

```python
import minute
```

2. Define a function that will be called when the application starts

```python
@minute.on_start
def on_start():
    pass
```

3. Define a function that will be called on every frame update

```python
@minute.on_update
def on_frame():
    pass
```

4. Write entry point

```python
if __name__ == '__main__':
    minute.run_app()
```

5. Enjoy!