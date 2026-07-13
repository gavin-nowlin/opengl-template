# OpenGL Template

A minimal C++ OpenGL starter template for new projects.

## Includes
- CMake build
- OpenGL context setup
- Basic render loop
- Starter shader/assets structure

## Build
From the project root, run:

```powershell
cmake -S . -B build
cmake --build build
```

## Run
After the build completes, run the executable from the project root:

```powershell
.\build\OpenGLTemplate.exe
```

## After creating a new repo from this template
1. Rename the repository
2. Replace `OpenGLTemplate` in CMake and source files
3. Change the window title
4. Start building your project