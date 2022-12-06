## Overview

- `/shader` [Load layer shader](#shader-load)
- `/shader/var` [Set layer shader variable](#shader-var)
- `/shader/texture` [Set layer shader texture](#shader-texture)
- `/shader/set` [Set layer shader property](#shader-set)

## Reference

### Shader load

`/shader`

Arguments:
- **target** (int|string) layer index or wildcard, e.g. "*"
- **path** (string) path

Examples:
```supercollider
~visuals.sendMsg('/shader', 0, "
#version 150
uniform float time;
uniform vec2 resolution;
out vec4 fragColor;
void main() {
  vec2 uv = gl_FragCoord.xy / resolution.xy;
  fragColor = vec4(mod(time/10.f, 1.f), mod(uv.x+time/10.f, 1.f), mod(uv.y+time/10.f, 1.f), 1.0);
}
"); // load a basic shader from source into first layer
~visuals.sendMsg('/tex', 0, "shaders/shadertoy/Water.frag"); // load water shader into first layer
```

### Shader var

`/shader/var`

Arguments:
- **target** (int|string) layer index or wildcard, e.g. "*"
- **name** (string) variable name
- **value1** (mixed) value
- value2 (mixed) value
- value3 (mixed) value

### Shader texture

`/shader/texture`

Arguments:
- **target** (int|string) layer index or wildcard, e.g. "*"
- **name** (string) uniform name
- **value** (mixed) texture load path or shared texture name

### Shader set

`/shader/set`

Arguments:
- **target** (int|string) layer index or wildcard, e.g. "*"
- **name** (string) property name
- **value** (mixed) property value

Examples:
```supercollider
~visuals.sendMsg('/shader/set', 0, "geomInputType", 0x0001); // set first layer shader geomInputType to GL_LINES
~visuals.sendMsg('/shader/set', 0, "geomOutputType", 0x0005); // set first layer shader geomOutputType to GL_TRIANGLE_STRIP
~visuals.sendMsg('/shader/set', 0, "geomOutputCount", 14); // set first layer shader geomOutputCount to 14
```