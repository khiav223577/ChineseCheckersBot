# AI Final Project - Chinese Checkers Bot

In our project, we want to provide a Chinese checkers game which can be played by two, three, four, or six players, and try to implement an AI which has different difficulties and can play with each other or with real players. Our goal is try to make the AI have good strategy in this game and can make good decision in each turn under time pressure. Moreover, we also want to improve the performance of our AI to have the ability to beat a good real player.

Try web version [here](https://khiav223577.github.io/chinese_checkers_bot/)

## Installation

Install Gosu:

```bash
gem install gosu
```

If installation fails, your system may be missing SDL3 or other required development libraries.

### Method 1: Install SDL3 via APT

```bash
sudo apt update
sudo apt install -y build-essential pkg-config libsdl3-dev \
  libgl1-mesa-dev libfontconfig1-dev libgmp-dev
```

### Method 2: Build SDL3 from source

For Debian versions that do not provide `libsdl3-dev` (e.g. Debian 12).

1. Install dependencies:

```bash
sudo apt update
sudo apt install -y \
  build-essential git cmake ninja-build pkg-config \
  libgl1-mesa-dev libgmp-dev libfontconfig1-dev \
  libasound2-dev libpulse-dev libx11-dev libxext-dev \
  libxrandr-dev libxcursor-dev libxfixes-dev libxi-dev \
  libxss-dev libxtst-dev libxkbcommon-dev \
  libdrm-dev libgbm-dev libegl1-mesa-dev \
  libdbus-1-dev libudev-dev
```

2. Build and install SDL3 (version 3.4.20 or later):

```bash
git clone https://github.com/libsdl-org/SDL.git /tmp/SDL
cd /tmp/SDL

git fetch --tags
git checkout release-3.4.20

cmake -S . -B build \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_INSTALL_PREFIX=/usr/local \
  -DSDL_SHARED=ON \
  -DSDL_STATIC=OFF

cmake --build build -j$(nproc)
sudo cmake --install build
sudo ldconfig
```

3. Install Gosu:

```bash
gem install gosu
```

## Usage
```rb
ruby main.rb
```
And then start playing!<br>
![alt tag](https://cloud.githubusercontent.com/assets/4011729/15956354/91418044-2f1a-11e6-8424-904ef2bd7966.png)

