## Bash Prompt

(See `~/.bashrc` file - re: `PS1`.)

## Bash Strings

In a `-`-separated string `STR`: (e.g. *"x86_64-unknown-linux-musl"*)
- **`${STR%%-*}`** - is the *first* 'word'
- **`${STR##*-}`** - is the *last* 'word'.

Some notes:
- `${a#*_}` & `${tmp%_*}` - https://stackoverflow.com/a/428580
- `${data##*,}` - https://stackoverflow.com/a/22727262

ALT:
- Using `cut`: ``SUBSTRING=$(`uname -r` | cut -d'-' -f 1)`` - https://stackoverflow.com/a/428118



