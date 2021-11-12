## Introduction

This file contains all the redux reducers for images. [Immer](https://immerjs.github.io/immer/) is used to handle immutable state.

### ADD_IMAGE
If `action.payload.type` is `CAMERA || GALLERY` the shape of image object is same
```
 id:
 lat:
 lon:
 uri: 
 filename: 
 date:
 type:    -->  CAMERA || GALLERY || WEB
 selected:
 tags: 
 pickedUp: 

```