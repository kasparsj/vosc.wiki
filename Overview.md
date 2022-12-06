# osc_vj

2D/3D OSC VJing software built on openFrameworks. **This is work in progress!**

See [SuperCollider](SuperCollider) folder for examples.

# Installation

**For MacOS:** download pre-compiled [version Alpha binary](https://github.com/kasparsj/osc_vj/releases/tag/alpha).

**For all other OS:** clone the repository into your openFrameworks apps folder, then use project generator to generate project files, then build.

# Keyboard shortcuts

- `f` toggle fullscreen

- `d` toggle debug view

- `g` toggle OpenGL info

# Command overview

## Setup
- `/mic` [Setup microphone input](#setup-microphone)
- `/sound/data` [Update sound data from SC](#sound-data)
- `/layers` [Setup layers](#setup-layers)
- `/layers/layout` [Change layout](#change-layout)

## Camera
- `/cam` [Use camera](#use-camera)
- `/cam/pos` [Camera position](#camera-position)
- `/cam/look` [Camera look at](#camera-look)
- `/cam/orbit` [Orbit camera](#camera-orbit)
- `/cam/set` [Set camera property](#camera-set)

## Textures
- `/tex` [Load texture](#texture-load)
- `/tex/reload` [Reload texture](#texture-reload)
- `/tex/unload` [Unload texture](#texture-unload)
- `/tex/choose` [Choose texture at random](#texture-choose)
- `/tex/clear` [Clear texture](#texture-clear)
- `/tex/var` [Set texture variable](#texture-variable)
- `/tex/set` [Set texture property](#texture-set)
- `/tex/size` [Set texture size](#texture-size)
- `/tex/color` [Set texture color](#texture-color)
- `/tex/tint` [Set texture tint](#texture-tint)
- `/tex/speed` [Set texture playback speed](#texture-speed)
- `/tex/seek` [Seek texture playback position](#texture-seek)
- `/tex/fbo` [Configure texture FBO](#texture-fbo)
- `/tex/looper` [Enable texture looper](#texture-looper)

## Geometry
- `/geom` [Load geometry](#geometry-load)
- `/geom/set` [Set geometry property](#geometry-set)

## Shaders
- `/shader` [Load layer shader](#shader-load)
- `/shader/var` [Set layer shader variable](#shader-var)
- `/shader/texture` [Set layer shader texture](#shader-texture)
- `/shader/set` [Set layer shader property](#shader-set)

## Layers
- `/layer/visible` [Show/hide layer](#layer-visible)
- `/layer/solo` [Hide all other layers](#layer-solo)
- `/layer/pos` [Set layer position](#layer-position)
- `/layer/size` [Set layer size](#layer-size)
- `/layer/scale` [Set layer scale](#layer-scale)
- `/layer/rot` [Set layer rotation](#layer-rotation)
- `/layer/pivot` [Set layer pivot point](#layer-pivot-point)
- `/layer/reset` [Reset layer](#layer-reset)
- `/layer/color` [Set layer color](#layer-color)
- `/layer/tint` [Set layer tint](#layer-tint)
- `/layer/alpha` [Set layer alpha](#layer-alpha)
- `/layer/bri` [Set layer brightness](#layer-brightness)
- `/layer/delay` [Set layer delay](#layer-delay)

## Variables

- `/var` [Set variable](#variable-set)
- `/var/range` [Set variable range](#variable-range)
- `/var/speed` [Set variable speed](#variable-speed)

## Lights

- `/light` [Set light](#light-set)
- `/light/remove` [Remove a light](#light-remove)

## Materials
- `/mat/diffuse` [Set material diffuse color](#diffuse)
- `/mat/ambient` [Set material ambient color](#ambient)
- `/mat/specular` [Set material specular color](#specular)
- `/mat/emissive` [Set material emissive color](#emissive)
- `/mat/shininess` [Set material shininess](#shininess)