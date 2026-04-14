### Syntax
```css
overflow: visible | hidden | clip | scroll | auto | overlay;

/* Shorthand for both axes */
overflow: <value>;

/* Different values for each axis */
overflow: <overflow-x> <overflow-y>;

/* Individual control */
overflow-x: ...;
overflow-y: ...;
```

**One value** → applies to both horizontal and vertical.  
**Two values** → first = x (horizontal), second = y (vertical).

### Values & What They Do

| Value      | Behavior                                      | Scrollbars?          | Scroll Container? | Best For |
|------------|-----------------------------------------------|----------------------|-------------------|----------|
| `visible`  | Content spills out visibly (default)          | Never                | No                | Default, when you want everything shown |
| `hidden`   | Content is clipped (hidden)                   | Never                | Yes               | Hiding overflow, modals, image masks |
| `clip`     | Content is strictly clipped (newer)           | Never                | No                | Precise clipping without scrolling |
| `scroll`   | Content clipped + scrollbars **always** shown | Always (both axes)   | Yes               | When you want consistent scrollbars |
| `auto`     | Content clipped + scrollbars **only if needed** | Only when overflowing | Yes            | Most common for scrollable areas |
| `overlay`  | Same as `auto` but scrollbars overlay content (legacy) | Only when needed | Yes          | Rare, mostly for old macOS-style UI |

### Quick One-Liners (Copy-Paste Ready)

```css
/* Most useful combinations */
.overflow-auto     { overflow: auto; }                    /* Smart scrolling */
.overflow-hidden   { overflow: hidden; }                  /* Clean clipping */
.overflow-scroll   { overflow: scroll; }                  /* Always show bars */

/* Hide horizontal, scroll vertical (very common) */
.no-horizontal-scroll {
  overflow-x: hidden;
  overflow-y: auto;
}

/* Hide vertical, allow horizontal scroll */
.overflow-x-auto {
  overflow-x: auto;
  overflow-y: hidden;
}

/* Strict clip (modern) */
.strict-clip {
  overflow: clip;
  /* You can control how much it clips with: */
  overflow-clip-margin: 10px;
}

/* Text truncation (combine with these) */
.truncate {
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}
```

### Common Real-World Examples

```css
/* Scrollable card with max height */
.card {
  max-height: 300px;
  overflow-y: auto;           /* Only vertical scroll when needed */
  overflow-x: hidden;         /* Prevent horizontal scroll */
  border-radius: 12px;
}

/* Modal body that scrolls */
.modal-body {
  overflow: auto;
  max-height: 70vh;
}

/* Hide overflowing images or content cleanly */
.image-container {
  overflow: hidden;
  border-radius: 8px;
}

/* Always visible scrollbars (good for consistency) */
.always-scroll {
  overflow: scroll;
  height: 200px;
}

/* Creative clipping */
.clip-example {
  overflow: clip;
  overflow-clip-margin: 20px;   /* Allows slight overflow before clipping */
}
```

### Pro Tips
- To make scrolling work, you usually need to set a **fixed height** or `max-height`.
- `overflow: hidden` + `border-radius` = nicely rounded containers with clipped content.
- `overflow: auto` is usually the best choice for user-friendly scrollable areas.
- `clip` is stricter than `hidden` and doesn't create a scroll container (better performance in some cases).
- For long unbreakable words: combine with `overflow-wrap: break-word;` or `word-break: break-all;`.
- **Accessibility**: Add `tabindex="0"` and proper ARIA labels if the scrollable area contains important content.

### Combine with Previous Cheat Sheets
Beautiful modern cards often use:
```css
.card {
  border-radius: 16px;
  box-shadow: 0 10px 15px -3px rgb(0 0 0 / 0.1);
  overflow: hidden;           /* Clean edges */
}
```
