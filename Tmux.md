- Fix openssl issue
  ```shell
  # https://stackoverflow.com/a/59184347
  brew install rbenv/tap/openssl@1.0
  ln -sfn /usr/local/Cellar/openssl@1.0/1.0.2t /usr/local/opt/openssl
  ```