A --\ statement will ignore the tag portion of the statement and output the content portion of the statement to the API console log, including variable substitution.

Syntax: `--\|[Log Text]`

Produces Output: `No`

Example:
```
!script {{
  --\|The value of Roll is [$Roll]
}}
```