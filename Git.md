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
  local my_dir=$1; shift
  local subdirs=$1; shift
  
  # // Do `clone` with SPARSE
  git clone --depth 1 --sparse "$url" "$my_dir"
  cd "$my_dir"
  
  # // Fetch TOP-level files
  git sparse-checkout init --cone
  
  # // Fetch SUBDIRS
  echo "$subdirs" | tr ' ' '\n'  | xargs -I{}  git sparse-checkout add {}

  # // TODO: *MOVE* the SUBDIRS...
}                                                        
                                                         
                                                         
wip https://github.com/pallets/flask flask-sparse "docs tests"
```