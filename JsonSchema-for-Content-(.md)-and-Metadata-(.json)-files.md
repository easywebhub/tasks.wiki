### Content (.md) files to Json
> use metalsmith-matters (gray-matter) to parse Json (.md) files

```
---json
{
    "slug" : "xxx",   //show
    "title" : "xxx",  //show
    "layout" : "",    //hide
    "category" : "",  
    "tag" : [],   
    "date" : "create-of-time",    //show
    
    //page defined fields
    
}
--- 
This is wysiwyg or markdown content.
```

Metalsmith-matter convert to json
```
var matter = require('gray-matter');
matter('---\ntitle: Front Matter\n---\nThis is content.');
```
returns 
```
{ 
  orig: '---\ntitle: Front Matter\n---\nThis is content.',
  data: { title: 'Front Matter' },
  content: '\nThis is content.' 
}
```
append `data`, `content` to
```
{
 title: 'Front Matter',
 __content__: '\nThis is content'
}
```

### Metadata json 
```
global.json
{
    "title": "EasyWebHub Advanced Template",
    "url": "http://localhost:3000/",
    "github-url": "http://localhost:3000/",
    "meta-tag": {
        "keywords": "website templates, easywebhub, easyapp",
        "author": "VinaAS Co.,Ltd"
    }
}
```

### Edit form for Content and Metadata files
1. Generate JsonSchema from (.md) and (.json) files, use http://jsonschema.net/
  - filename is `xxx.schema.json` (the old is `xxx.config.json`)
1. Default formats for JsonSchema properties

  ```
     "type": "array",
     "format": "table",
  ``` 

2. Form tab:  use http://jeremydorn.com/json-editor/
 - Bootstrap 3 layout generated from JsonSchema
 - hide `Properties`, 
3. Config tab: 
 - Bootstrap 3 layout generated from JsonSchema
 - add Configuration popup when changing type of a property
 - hide Delete, Delete All items of Array
 - only add One item of Array
