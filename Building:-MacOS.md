This page is currently being updated. It may be incomplete or wrong.

Install Xcode and tools:
```
xcode-select --install
```

Now install Homebrew:
```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

Install tools we need to build:
```
brew update
brew install pkg-config
brew tap homebrew/versions
brew install autoconf213
```

Clone the repository and build:
```
git clone --recursive https://github.com/RipcordSoftware/libjsapi.git
cd libjsapi
make
```