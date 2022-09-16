# via [Brew](http://brew.sh/)

```
brew update
brew install lua # Install lua and luarocks
brew install openssl
luarocks install cqueues CRYPTO_DIR=/opt/homebrew/opt/openssl@3 OPENSSL_DIR=/opt/homebrew/opt/openssl@3
```