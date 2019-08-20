In emulator you cat simulate button pressing by pressing buttons on your keyboard:

| Keyboard Button | Code            |
|-----------------|-----------------|
| Right Arrow     | `button.right`  |
| Left Arrow      | `button.left`   |
| Up Arrow        | `button.up`     |
| Down Arrow      | `button.down`   |
| Right Ctrl.     | `button.center` |
| 1               | `button.first`  |
| 2               | `button.second` |
| 3               | `button.third`  |

To get current pressed button just use `button.get_pressed()` function.

```python
import period

@period.on_start
def on_start():
  pass

@period.on_tick
def on_tick():
  text = 'pressed' if period.button.center in period.button.get_pressed() else 'not pressed'
  period.draw.text(xy=(0, 0), text=text, fill=True)

if __name__ == '__main__':
  period.run_app()
```