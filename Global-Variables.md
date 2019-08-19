To use global variables in the code, use the `period.public` module:

```python
period.public.var1 = 'Hello, '
period.public.var2 = 'world'
period.public.var3 = period.public.var1 + period.public.var2
```

Like that:

```python
import period

@period.on_start
def on_load():
  # Init code here...
  period.public.username = 'Debil'

@period.on_tick
def on_frame():
  period.graphics.alert(text=period.public.username)

if __name__ == '__main__':
  period.run_app()
```