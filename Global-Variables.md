To use global variables in the code, use the `minute.globals` module:

```python
minute.global.var1 = 'Hello, '
minute.global.var2 = 'world'
minute.global.var3 = minute.global.var1 + minute.global.var2
```

Like that:

```python
import minute

@minute.on_start
def on_load():
  # Init code here...
  minute.global.username = 'Debil'

@minute.on_tick
def on_frame():
  minute.graphics.alert(text=minute.global.username)

if __name__ == '__main__':
  minute.run_app()
```