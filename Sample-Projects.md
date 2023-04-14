
## SpaceCadetPinball

```
git clone https://github.com/k4zmu2a/SpaceCadetPinball.git
cd SpaceCadetPinball && mkdir build && cd build
cmake -DARCH=arm -DCMAKE_TOOLCHAIN_FILE=/opt/rg35xx/share/buildroot/toolchainfile.cmake -DCMAKE_CXX_FLAGS="-Os -marm -mtune=cortex-a9 -mfpu=neon-fp16 -mfloat-abi=hard -march=armv7-a" ..
cmake --build .
```
