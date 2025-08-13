# Sun-as-a-Star OpenGL Demo
Aasiya Qadri 40263011 Uroosa Lakhani 40227274 Ashraqat Mansour 40276570



Single-file C++ OpenGL 3.3 Core demo rendering a realistic **Sun** with limb darkening, animated granulation/sunspots, corona sprite, HDR bloom, and an FPS-style camera. Also includes Earth, Moon, an astronaut OBJ, shooting stars, projectiles, and a crisp crosshair overlay.

---

##  Features
- **Realistic Sun shading**
  - Limb darkening based on view angle
  - Animated granulation + sunspots using two noise textures
  - Warm-to-white color ramp from rim to center
- **Corona billboard**
  - Radial falloff with animated filament structures
  - Additive blending
- **HDR + Bloom pipeline**
  - RGBA16F HDR rendering
  - Bright-pass filter → Gaussian blur (ping-pong) → ACES-like tonemapping
- **Scene content**
  - Textured Earth and Moon (sRGB)
  - Lit astronaut OBJ model
  - Shooting-star particle effects
  - Projectiles that hide scene objects on hit
- **Crosshair overlay**
  - Opaque center plate for visibility
  - Black outline + red arms
- **GL 3.3 Core profile**
  - Uses GLEW, GLFW, GLM

---

##  Controls
| Action | Key/Mouse |
|--------|-----------|
| Look around | Mouse (cursor locked to center) |
| Move forward/back | W / S |
| Move left/right | A / D |
| Move up/down | E / Q |
| Fire projectile | Left Mouse Button |
| Quit | ESC |

---

##  Dependencies
- OpenGL 3.3 Core
- [GLEW](http://glew.sourceforge.net/) (static)
- [GLFW](https://www.glfw.org/)
- [GLM](https://github.com/g-truc/glm)
- [stb_image.h](https://github.com/nothings/stb) (included in repo under `stb/stb_image.h`)
- `OBJloader.h` (minimal OBJ loader header)



