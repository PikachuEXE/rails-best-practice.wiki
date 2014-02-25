### `preload` & `includes` & `joins`
- Sometimes when `joins` is used already (scoped methods), don't use `joins` but `preload`
- It might be due to the `joins` + `where` conditions are applied into `includes` as well

### Counter Cache
- No harm adding it if `bullet` said you should add it
- But be sure to reload records in spec