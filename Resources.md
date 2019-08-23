### Types

- `bitmap_image` - Image file with `.png` extention

### Block

```json
"resources": [
  {"type": "bitmap_image", "file": "cat.png", "name": "cat"}
]
```

### Using

To use your resources in the project call `resources`.

```python
import period
period.resources.media.get('cat')
```