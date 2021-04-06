## Change log:  

__v1.24.2__  

- `Process Kill Signal` setting added  
- `Process Create Method` setting added  
- optimization of `SIGINT` and `EXECFILE` creation and kill process  

__v1.24.1__  

- `exekill` command added  
- add push notifications of exe commands  
- implement priority buffer of exe `ChildProcess` for future use  

__v1.24.0__  

- `exefile` command added  
- `Exe Options` setting added  

__v1.23.3__  

- add `emitter` to `tokenize` service  
- optimize `observers` and `tokenization` slightly  
- emit status of token processor in footer terminal  

__v1.23.2__  

- `Footer Options` setting added  
- footer panel added with visibility and priority setting  

__v1.23.1__  

- `process` and `refresh` time of tokenize line separated in `Async Options` setting  

__v1.23.0__  

- `Async Options` setting added  
- `retoken` command changed to async method  
- `stopasync` command added to stop all asynchronous operations  

__v1.22.7__  

- optimize source in `writers.js`  
- convert some `<` and `>` to html encoded in properties and methods popups  

__v1.22.6__  

- add `CTOR` and `Static` to `TypeScript` export  

__v1.22.5__  

- add commands of `MouseEvent` based functionality of JSON Descriptor - `cmdsupername`, `cmdts`  
- optimize `TypeScript` auto-declaration  
- update `README.md`  

__v1.22.4__  

- reorder context & packages menu  
- add `writers` to `lib` folder  
- `ALT + Click` on JSON Descriptor outputs `TypeScript` namespace and interface declaration in `Clipboard`  

__v1.22.3__  

- add `Terminate Build Project` command  

__v1.22.2__  

- `protossdox.json` UI access changed  
- build project tooltip appears on `CLICK` as fully qualified component, lists all projects and adds access to them  

__v1.22.1__  

- add `Promise` templates to `snippets.cson`  
- add `TypeScript` source to `snippets.cson`  

__v1.22.0__  

- check scanned files in `ExternalUtil` by `fs.Stats`  
- try resolve token by module folder index  

__v1.21.5__  

- add to `snippets.cson` ProtoSS Server module templates  

__v1.21.4__  

- add to `snippets.cson` template of `module.exports`  
- update `RequireSupername` snippet  

__v1.21.3__  

- add to `snippets.cson` initialization example of `RequireSupername`  
- add to `snippets.cson` import module variations  

__v1.21.2__  

- `SHIFT + Click` on `JSON` descriptor button will copy `Supername` to `Clipboard`  

__v1.21.1__  

- optimize account of word match  

__v1.21.0__  

- account word match in `Word Provider` autocomplete service, add setting  

__v1.20.7__  

- format `snippets.cson` ProtoSS Package  
- add to `snippets.cson` abstract/interface  
- add to `snippets.cson` ProtoSS extension static header methods headerImplement/headerSuper/headerSuperList  

__v1.20.6__  

- capitalize `prefix` in `snippets.cson`  
- add `AccessAttribute` CRUD and Get/Use snippets  
- add `Promise.all` method to snippets  

__v1.20.5__  

- update `snippets.cson` to include default name in template tab stops  
- add to `snippets.cson` reference capsule using `AccessAttribute` and ProtoSS Package Class  

__v1.20.4__  

- add to `snippets.cson` async/promised methods and await const  

__v1.20.3__  

- check prefix against `noSortChars` in all `autocomplete` providers  

__v1.20.2__  

- add to `snippets.cson` strict Class/Extends structure as ProtoSS Package template  
- update `autocomplete` dollyData types  

__v1.20.1__  

- add to `snippets.cson` ProtoSS Class Package template  

__v1.20.0__  

- optimize `Info` at `ProtoSS Panel`  
- add `package` icon to `imports`  
- update UI of properties, methods, imports  

__v1.19.2__  

- remove `whitespace` from custom Unicode range of `Word RegExp Options`  

__v1.19.1__  

- update `package.json` description  

__v1.19.0__  

- update `README.md`  
- `Word RegExp Options` added to settings  
- read prefix based on `RegExp` configuration in `Word Provider`  
- `Merger Provider` with `Word Provider` uses `Word Prefix` configuration  
- sorting escapes first special character, instead of regular expression non-word  

__v1.18.0__  

- optimize `FileProvider`  
- optimize `Breadcrumbs`  

__v1.17.6__  

- remove accent symbols of `autocomplete` descriptions, producing glyph effects  
- add more HTML classes in extraction   

__v1.17.5__  

- update extraction in `autocomplete-html`  
- add `prototype chain` in `autocomplete-html` of extracted classes  

__v1.17.4__  

- add `Merger Provider` to `auto-completion` service  

__v1.17.3__  

- add `Event` classes in `autocomplete-html`  
- separate `File/Module` and `Folder` in `File Provider` auto-completion  

__v1.17.2__  

- `Word Provider` auto-complete service + settings  

__v1.17.1__  

- `Enable File Provider` setting  
- `Enable Basic Provider` setting  
- `Enable Async Provider` setting  

__v1.17.0__  

- `Options of Auto-completion` in settings  
- use method snippets of `JSON` descriptors  
- change suggestion priority of `auto-complete` service providers  

__v1.16.7__  

- add icons to `breadcrumbs` browse UI, bind to `Breadcrumbs Options` Icons setting  

__v1.16.6__  

- add hover `title` to `breadcrumbs` browse  

__v1.16.5__  

- `panel` is completely hidden on `breadcrumbs` `no/auto` setting  

__v1.16.4__  

- optimized UI in `breadcrumbs`  
- parse pipes `|` in `JSON` descriptors as `MD` format  

__v1.16.3__  

- browse breadcrumbs folder in UI by `CLICK` on path segment, `SHIFT + CLICK` will open file/folder in shell explorer  

__v1.16.2__  

- change `defaultData` in module to function  
- optimize `readers` tooltips  

__v1.16.1__  

- add `imports` to `readers` and descriptor info  
- add `ms` in `auto-async tokens` setting  

__v1.16.0__  

- optimize source  
- `Breadcrumbs Options` in settings  

__v1.15.7__  

- skip punctuation in marker search setting  

__v1.15.6__  

- optimize markers  
- search range of additional occurrences setting  

__v1.15.5__  

- find additional markers setting  

__v1.15.4__  

- changes are taken from the `TextEditor.buffer`  

__v1.15.3__  

- add marker zero opacity of background and border  
- add border style setting [solid, dashed, dotted]  

__v1.15.2__  

- optimize markers  
- add marker trim setting  

__v1.15.1__  

- required atom version is `1.40` now to reflect on new `Electron`  
- async loading of `auto-complete` data and dictionaries to improve package load time  
- `Marker Styles` introduced in settings, based on `Atom` Decoration/DisplayMarker API  

__v1.15.0__  

- add `version` and `license` support of `protossdox.json` view  

__v1.14.7__  

- add `Canvas API` to `auto-complete` of `HTML`  

__v1.14.6__  

- update texts and classes in `auto-complete` of `CSS` and `HTML`  

__v1.14.5__  

- updated `README.md`  
- load auto-complete dictionaries at once  

__v1.14.4__  

- `HTML` auto-complete service provider as setting in Grammar [`HTML`, `JavaScript`, `TypeScript`]  
- basic auto-complete uses lower case for all words and sorting  
- optimize `auto-complete`  

__v1.14.3__  

- file/directory listing in `auto-complete` uses sorting algorithm  

__v1.14.2__  

- `auto-complete` sorting setting  

__v1.14.1__  

- `auto-complete` sorting respects word length, shorter words appear first  

__v1.14.0__  

- optimize source  

__v1.13.5__  

- separate functions, pseudo-classes/elements, keywords and values in `CSS` auto-complete service provider  

__v1.13.4__  

- update `README.md`  
- open ProtoSS settings view from panel button  

__v1.13.3__  

- group `CSS` auto-complete values of different keywords  

__v1.13.2__  

- optimize `CSS` auto-complete  

__v1.13.1__  

- `auto-complete` service uses `Map` objects in merged dictionary to allow same word from another provider  
- `CSS` auto-complete implements `Map` and keyword values  

__v1.13.0__  

- `CSS` auto-complete service provider as setting in Grammar [`CSS`, `HTML`, `JavaScript`, `TypeScript`]  
- File and Token timeout settings added  
- settings reordered  

__v1.12.3__  

- `Use Multiviews` setting added  

__v1.12.2__  

- support of `multiviews` in `F8` resolve file token without extension, check current editor extension, `protossdox.json` ext list or first directory matched file  

__v1.12.1__  

- `metaKey` support of `MouseEvent.ctrlKey` combinations  

__v1.12.0__  

- `include auto-complete types` setting added  
- ProtoSS classes as fully qualified name appearance in `auto-complete`  

__v1.11.1__  

- `auto-complete` sorter is activated only by word match  

__v1.11.0__  

- bump minor  
- adhoc descriptor readers  

__v1.10.0__  

- `F8` resolve token attempts additional `json` descriptor cases  

[__Changes upto v1.10.0__](./Change-log,-1.0-to-1.10)  