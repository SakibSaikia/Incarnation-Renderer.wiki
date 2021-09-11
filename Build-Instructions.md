Not final.

1. git clone https://github.com/SakibSaikia/Incarnation-Renderer.git
2. cd Incarnation-Renderer
3. git submodule update --init --recursive
4. cmake -B build -DCMAKE_BUILD_TYPE=RelWithDebInfo -DCMAKE_SYSTEM_VERSION="10.0.18362.0"
5. cmake --build build --config RelWithDebInfo