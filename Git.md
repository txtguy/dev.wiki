## Sparse Checkout

// https://stackoverflow.com/a/62999760

- `gh_sparse-checkout.sh`:

```sh
#!/usr/bin/env bash

<< COMMENT
https://stackoverflow.com/a/62999760

  git clone --sparse <URL> <directory>
  cd <directory>
  git sparse-checkout init --cone # to fetch only root files
  git sparse-checkout add apps/my_app
  git sparse-checkout add libs/my_lib
COMMENT


wip() {
  local url=$1; shift
  local dir=$1; shift

  git clone --depth 1 --sparse "$url" "$dir"
  cd "$dir"

  git sparse-checkout init --cone
}


wip https://github.com/pallets/flask flask-sparse
```