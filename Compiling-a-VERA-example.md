VERA is a C++ library, so in order to try it you will need to do it through a project that use it. In this case we will download and compile [this HELLO WORLD project](https://github.com/patriciogonzalezvivo/vera_hello_world)

### For windows managers like MacOS, Windows or Linux (with X11/wayland Window Manager) (all through GLFW) 

```bash
git clone --recursive https://github.com/patriciogonzalezvivo/vera_hello_world.git
cd vera_hello_world
mkdir build
cd build
cmake ..
make
./hello_3d_world
```

### For Linux with no X11 Window Manager

```bash
git clone --recursive https://github.com/patriciogonzalezvivo/vera_hello_world.git
cd vera_hello_world
mkdir build
cd build
cmake -DNO_X11=TRUE ..
make
./hello_3d_world
```

### As a Emscripten WebAssembly project

```bash
git clone --recursive https://github.com/patriciogonzalezvivo/vera_hello_world.git
cd vera_hello_world
cd build
cmake .. -DCMAKE_TOOLCHAIN_FILE=$EMSDK/upstream/emscripten/cmake/Modules/Platform/Emscripten.cmake
make

python3 -m http.server 
```
Then open http://localhost:8000/
