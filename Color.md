## Overview
Color is used in various places in Garnet - Changing how the background is drawn, sprites are tinted and lines and rectangles are drawn.

- The underlying color format used is 32 bit integer RGBA.
- RGBA means each color is made up of 4 components: Red, Green, Blue and Alpha.
- Each component has 8 bits of precision

The 32 bits of the RGBA integer value are composed as follows, each letter indicates one bit of the color.
`RRRRRRRRGGGGGGGGBBBBBBBBAAAAAAAA`

To extract each component programmatically from an RGBA value:
```
int red = (rgba >> 24) & 0xff;
int green = (rgba >> 16) & 0xff;
int blue = (rgba >> 8) & 0xff;
int alpha = (rgba) & 0xff;
```

And to build an RGBA value programmatically:
```
int rgba = 0;
rgba |= (r & 0xff) << 24;
rgba |= (g & 0xff) << 16;
rgba |= (b & 0xff) << 8;
rgba |= (a & 0xff);
```

The Utils class contains several color helper functions for creating RGBA values from a range of input types.

```
public static int floatToRgb(float[] f)
public static int floatToRgb(float r, float g, float b, float a)

public static int rgb(int r, int g, int b, int a)

public static float[] rgbToFloat(int rgba)
public static void rgbToFloat(int rgba, float[] outFloats)
```