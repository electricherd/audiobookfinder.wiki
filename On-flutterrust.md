

## must be nightly 
rustup default nightly
## cargo targets needed 
rustup target add
 * aarch64-linux-android
 * wasm32-unknown-unknown
 * armv7-linux-androideabi
 * i686-linux-android  
 * x86_64-linux-android

## additional software
 * cargo install wasm-bindgen-cli
 * cargo install cargo-make

### cbindgen
cargo install --force cbindgen

###  dart bindgen
https://lib.rs/crates/dart-bindgen
llvm
+ libs from ubuntu (have pop_linux)
* libpfm4
* python3-pygments
* libjs-underscore
* libtinfo-dev
* libncurses-dev
https://apt.llvm.org/

cargo install --force dart-bindgen