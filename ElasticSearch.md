in iTerm:

`brew install elasticsearch`
`brew services start elasticsearch`

### Queries

1.

`{`
   `"query": {`
        `"match": {`
         `"quote": "id"`
        `}`
    `} `
`}`

### update using script using js API:
```let remFields = "'" + testArr.join("','") + "'";```
```let scr1 =  `String[] arr = new String[] {${remFields}};\n```
```for(int i = 0; i < ${remFieldsLength}; i++)\n```
```{ctx._source.remove(arr[i]);} `;```
