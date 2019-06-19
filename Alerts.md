Alert needed to alert the user about any information. Alert contains an icon for simplified and accelerated awareness of the nature of the alert, the text that contains the very essence of the alert, and optionally you can display a progress bar that will inform you when the alert display time has elapsed. Alerts are displayed for a certain period of time, and then disappear.

## Method
The `AdvancedDraw` class contains `alert` method for displaying pretty alert boxes.

`alert` method has next parameters:
- `text` - the text you want to display in the alert
- `font` - font for text in alert
- `icon` - icon below the text
- `duration` - time in seconds for displaying alert
- `progress_bar` - enable or disable progress bar at the buttom of the screen
- `move_step` - "speed" of text entering animation (pixels count for moving at tick)

## Using
To display simple alert just call the `alert` method `AdvancedDraw` class with parameters you need.

```python
from core import *
device = Device()

while True:
    with Canvas(device) as draw:
        draw.alert(icon=icons.get('smile'),
                   text='Hello, world!',
                   progress_bar=True,
                   duration=5,
                   font=draw.text_font)
```

Code execution result:

![Alert Screencast](https://ketsu8.ru/resources/helloworld-alert.gif)