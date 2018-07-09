# What is Ionic JSON File Browser?
Ionic JSON File Browser is a custom Ionic module that can render a file browser. 
## Installation
```sh
$ npm install ionic-json-file-browser
```
## Setup
Importing Module:
```typescript
import { FileBrowserModule } from 'ionic-json-file-browser';

@NgModule({
    imports: [
        ...
        FileBrowserModule
        ...
    ]
})
```
Using in template:
```html
<file-browser></file-browser>
```