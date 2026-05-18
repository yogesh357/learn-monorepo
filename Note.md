## For Creating new packages
```
 - for exporting  
 "exports":{
        ".":{
            "import":"./src/index.ts",
            "require":"./src/index.ts",
            "default":"./src/index.ts"
        }
    }

```

## For importing package :
```

   1. add this to package.json -> dependencies in the your app 
    "@myapp/utils":"*",

    2. do npm install in that app folder

```