# Rotating ASCII Cube

A cube, spinning in your terminal, drawn with nothing but `#`.

https://github.com/user-attachments/assets/06601427-6c2b-435b-ba5b-ded2195fc7b9

There is no graphics library here. It is 120 lines of C++ and a little
trigonometry.

## Run it

```bash
git clone https://github.com/peterajhgraham/rotating-ascii-cube.git
cd rotating-ascii-cube
c++ -O2 -o rotating_cube rotating_cube.cpp
./rotating_cube
```

It needs macOS or Linux, and a terminal window at least 160 characters wide and 45
lines tall. Make the text smaller if the cube looks scrambled. **Ctrl+C** stops it.

## How to fake three dimensions

Every frame, for each of the cube's twelve edges:

**1. Spin it.** Rotate both ends of the edge, first around the X axis, then around Y.

```
y' = y·cos A − z·sin A          x' = x·cos B + z·sin B
z' = y·sin A + z·cos A          z' = −x·sin B + z·cos B
```

**2. Flatten it.** Divide by distance, so far corners move toward the middle. This one
division is all that perspective is.

```
screen x = K·x / (z + distance)        screen y = K·y / (z + distance)
```

**3. Draw it.** Bresenham's algorithm picks which characters lie on the line between
the two ends, using only whole numbers.

Then turn both angles a little further, move the cursor back to the top left, and
print again. Your eye does the rest.

## Make it yours

All of these are in `rotating_cube.cpp`:

| Change | To get |
|---|---|
| `cubeSize` | A bigger or smaller cube |
| `A += 0.02f` and `B += 0.015f` | A faster, slower or differently tilted spin |
| `usleep(8000)` | A different frame rate |
| The `'#'` in each `renderLine` call | Edges drawn with other characters |

MIT License.
