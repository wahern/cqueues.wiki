# via [Brew](http://brew.sh/)

```
brew update
brew install lua # Install lua and luarocks
brew install openssl
luarocks install cqueues CRYPTO_DIR=/usr/local/opt/openssl/ OPENSSL_DIR=/usr/local/opt/openssl
```