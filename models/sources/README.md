# Sources

General idea with examples can be found [here](https://docs.getdbt.com/docs/build/sources#related-reference-docs).

> *Note*: Try to use [cross-project reference](https://docs.getdbt.com/docs/collaborate/govern/project-dependencies#how-to-write-cross-project-ref) instead of sources if possible.

Example:
```
   {{ ref('<project_name>', '<table_name>') }} 
```