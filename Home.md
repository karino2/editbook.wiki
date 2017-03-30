Welcome to the editbook wiki!

### NYI for LSP

- Go to definition
- Find all References

Both working if the result is the same file.

### Supported

- hover
- intellisence


### How to enable trace

In lsconf.json, add -trace

>   "go": {
>     "commands": ["go-langserver", "-trace"],
>     "protocol": "LS"
>   },