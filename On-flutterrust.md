## About Flutterust
https://github.com/shekohex/flutterust and
https://dev.to/sunshine-chain/dart-meets-rust-a-match-made-in-heaven-9f5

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

Needed for https://apt.llvm.org/
I have Pop!_Linux, direct download from packages from ubuntu.
#### Part # LLVM
* libpfm4
* python3-pygments
* libjs-underscore
* libtinfo-dev
* libncurses-dev

#### Part # Clang and co (without python-clang..)
* lib32stdc++6
* lib32gcc1
* libc6-i386
* lib32gcc-s1

cargo install --force dart-bindgen --features cli