## Motivation

The purpose of this project was to improve my skills in C++ and OpenGL, while also learning about rendering techniques and basic engine architecture. 
This engine utilizes an entity component system, GPU resource management, and automatic shader generation to reduce CPU-side rendering overhead.

Development on the engine is currently paused due to my focus on other projects, but I plan to use this engine as a foundation for future projects exploring computer graphics and C++ development.

## Installation

To build the engine, you will need to have CMake installed. Clone the repository and run the following commands:

```bash
cmake -B build -G Ninja -DCMAKE_CXX_COMPILER=/usr/bin/clang++
cmake --build build
```

## Dependencies

- Glad
- GLFW
- GLM
- stb_image
- Assimp
- EnTT

## Features

### Entity Component System

This engine creates a wrapper around the EnTT library, allowing developers to simply create entities and attach desired components.

### Rendering

This engine utilizes OpenGL 4.5 and Direct State Access (DSA) for GPU resource management. The renderer automatically groups entities based on their component bitmasks and supports both indexed and non-indexed rendering.

When entities within a group share identical uniform values, the renderer batches their draw submissions using `glMultiDrawElementsBaseVertex` or `glMultiDrawArrays` to reduce CPU-side rendering overhead.

### Automatic Shader Generation

Potentially the most notable aspect of this engine is its ability to dynamically generate GLSL shaders from the internal registry. Creating vertex attributes, uniforms, and transformations are generated automatically at runtime. Entities with matching component bitmasks can share the same shader program.

### Camera System

This engine implements an interactive first-person-camera with wasd constrols and mouse movement. View and projection matrices are efficiently passed to the shaders through UBOS.
