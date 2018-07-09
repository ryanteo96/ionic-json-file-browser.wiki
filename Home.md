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
Generating File Browser in page:
```typescript
import { FileBrowser } from 'ionic-json-file-browser';

export class HomePage implements OnInit {
    constructor(public fileBrowser: FileBrowser) {}

    ngOnInit() {
        this.fileBrowser.generateFileBrowser(node, entity, 0);
    }
}
```
Note: This is just a simple look at the installation and setup of Ionic JSON File Browser. Further documentation of the API can be found in the [wiki](https://github.com/ryanteo96/ionic-json-file-browser/wiki) on the Github page.