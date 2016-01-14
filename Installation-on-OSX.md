# via [Brew](http://brew.sh/)

```
brew update
brew install lua # Install lua and luarocks
brew install openssl
luarocks install cqueues CC=cc LDFLAGS=-L/usr/local/opt/openssl/lib CPPFLAGS=-I/usr/local/opt/openssl/include
```