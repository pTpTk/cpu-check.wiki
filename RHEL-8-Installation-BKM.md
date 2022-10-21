# cpu-check installation on RHEL 8
* cmake
```
mkdir <libdir>/cmake
cd <libdir>/cmake
# make sure the version is correct
wget https://github.com/Kitware/CMake/releases/download/v3.24.2/cmake-3.24.2-linux-x86_64.sh
./cmake-3.24.2-linux-x86_64.sh
```
'y' to user agreement, I did 'n' for subdir. Add directory to PATH varaible.
```
export PATH=$PATH:<libdir>/cmake
```
* zlib
```
cd <libdir>
wget https://zlib.net/zlib-1.2.13.tar.gz
mkdir zlib
tar -xf zlib-1.2.13.tar.gz -C zlib/
cd zlib/zlib-1.2.13
./configure;make test
make install
```
* OpenSSL
```
wget https://www.openssl.org/source/openssl-3.0.5.tar.gz
mkdir openssl
tar -xf openssl-3.0.5.tar.gz -C openssl
dnf install perl
dnf install perl-core
cd openssl/openssl-3.0.5
./Configure
make
make test
make install
```
* Abseil
```
cd <libdir>
git clone https://github.com/abseil/abseil-cpp.git
mkdir build && cd build
cmake -DABSL_BUILD_TESTING=ON -DABSL_USE_GOOGLETEST_HEAD=ON -DCMAKE_CXX_STANDARD=14 .. -DCMAKE_INSTALL_PREFIX=<libdir>/abseil-cpp/install
cmake --build . --target install
ctest
```
* cpu-check
Right now there is an issue with the google repo. If the original repo is used, on line 88 of CMakeList.txt, change "target_link_libraries(crypto absl::status absl::strings)" to "target_link_libraries(crypto absl::status absl::strings dl)".
```
git clone git@github.com:pTpTk/cpu-check.git
cmake .. -DCMAKE_PREFIX_PATH=<libdir>/abseil-cpp/install
make
```