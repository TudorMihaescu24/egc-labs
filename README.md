# EGC labs

Lab work for the Computer Graphics course (Elemente de Grafică pe Calculator) at the Technical University of Cluj-Napoca. Everything is C++ with SDL2, and the math library (vectors, matrices, transforms) is written from scratch and extended from one lab to the next.

| Lab | Topic |
|---|---|
| Lab 1 | SDL2 setup: window, event loop, drawing a rectangle with the mouse |
| Lab 2 | `vec2`, `vec3`, `vec4` classes with tests |
| Lab 3 | `mat3` and `mat4` classes with tests |
| Lab 4 | Transformation matrices: translate, scale and rotate in 2D (`mat3`) and 3D (`mat4`) |
| Lab 5 | Interactive transforms: scaling and rotating a shape around a point with the keyboard |
| Lab 6 | Bresenham line rasterization |
| Lab 8, week 1 | Cohen-Sutherland line clipping |
| Lab 8, week 2 | Cyrus-Beck line clipping |

## Building

Each lab is a Visual Studio solution (`.sln`) with SDL2 included in the project folder. Open the solution for the lab you want and build it for x64.
