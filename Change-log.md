## Change log:  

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

__v1.9.9__  

- `auto-complete` of `Object` methods  

__v1.9.8__  

- `auto-complete` of `DataView` and `TypedArray` methods  
- `auto-complete` sorter bubbles up exact matches of prefix and length  

__v1.9.7__  

- `autocomplete-providers` source optimization  

__v1.9.6__  

- `auto-complete` of `Date` methods  

__v1.9.5__  

- `auto-complete` implements sorter in words and hierarchy [exact match, pattern index]  

__v1.9.4__  

- `auto-complete` of `Math` methods  
- exclude circular JSON of self in `auto-complete` mode  

__v1.9.3__  

- `auto-complete` of `String` methods  

__v1.9.2__  

- `push notification` optimization  

__v1.9.1__  

- `F8` guesses rotational filenames, if current editor is the same or `protossdox.json` auto `ext` array is provided or another `namespace` is built  
- ProtoSS project build list stacks no `namespace` occurrences by name  

__v1.9.0__  

- automatic extension detection based on `protossdox.json` `"ext":[...]` definition, use with extended descriptors  
- `F8` resolves `supername` from unknown file extension using ProtoSS project `ext` list  

__v1.8.9__  

- `multityping` support in resolve `supername` by token, pipe separator `|`  

__v1.8.8__  

- use `Ignored Names` from core settings during project scan  
- `supername` and `hyperlink` refined in `F8` resolve token cases  

__v1.8.7__  

- `console.log` in `ide-protoss` catch cases, use with `Console` setting to trace issues during development, including JSON parse failure  
- additional `F8` resolve token cases, including `namespace` and `hyperlink` (resolve in shell to open in external browser)  

__v1.8.6__  

- optimize source & UI  

__v1.8.5__  

- improve guess accuracy of `F8` resolve token, including cursor match within token  

__v1.8.4__  

- implemented unbound `protossdox.json`, project folder space marked with `"bind": false` will not be included in project paths upon building, and will remain detected  

__v1.8.3__  

- auto build project setting  
- guess resolved path name in project by closest `namespace` in case of no file existence  

__v1.8.2__  

- system separators in paths of build project and another `namespace`  

__v1.8.1__  

- auto complete support after building project of inherits/imports  
- additional `F8` resolve token cases after building project based on `supername`  

__v1.8.0__  

- auto complete of `Array` methods added  
- build ProtoSS project based on all `protossdox.json` from `Atom Project` panel  
- build project commands, menu and keymap `CTRL`+`SHIFT`+`ALT`+`F8`  
- inherits support after building project, resolves supers from another `namespace`  

__v1.7.9__  

- auto complete of `supername` is sorted by property/method `keyname` match, and then `namespace`  

__v1.7.8__  

- auto complete of `supername` setting  

__v1.7.7__  

- update titles and notifications  

__v1.7.6__  

- optimize UI and source  
- open ProtoSS projects with `protossdox.json` from context menu in `Atom Project Tree`  

__v1.7.5__  

- optimize `readers.js`  
- resolve token `supername` from unknown locations in the project, open folders in file explorer  

__v1.7.4__  

- resolve `supername` in token utility  

__v1.7.3__  

- duplicate check in `async` provider  

__v1.7.2__  

- `Extend descriptors` setting  
- `imports` in `async` provider  

__v1.7.1__  

- optimize source  
- load the entire ProtoSS inheritance tree in `autocomplete` async provider  

__v1.7.0__  

- `autocomplete` file provider browses only inside project paths  
- `file` provider prefix extends more path breakers  
- `async` provider reads current source file descriptor `JSON` and suggests properties and methods with descriptions  

__v1.6.9__  

- `autocomplete-data.js` update  

__v1.6.8__  

- `autocomplete` merged dictionary function with external modules  
- all providers lock by grammar name and match fuzzy RegExp pattern  
- additional data, labels and lockers  

__v1.6.7__  

- `context menu` added in text editor  

__v1.6.6__  

- `protossdox.json` lookup setting added  

__v1.6.5__  

- `ALT`+`F8` opens resolved token from electron shell in file explorer  
- `autocomplete` support in `TypeScript` and `HTML`, new words added  

__v1.6.4__  

- optimize source, editor paths and `autocomplete`  

__v1.6.3__  

- `autocomplete-data.js` external provider  

__v1.6.2__  

- `JS` reserved words, functions and classes added in `auto-complete`  

__v1.6.1__  

- `auto-complete` service provider and setting  

__v1.6.0__  

- optimize source  
- package loads as additional modules  
- new `token resolve` using `F8` or menu command  
- token resolves path to a file based on active editor path, use with require  

__v1.5.5__  

- split panel setting on two lines  

__v1.5.4__  

- path resolver using system separator  

__v1.5.3__  

- inheritance path detects documentation or descriptor  

__v1.5.2__  

- documentation and descriptor path anchor to project path  

__v1.5.1__  

- notification counter and once setting  

__v1.5.0__  

- protected properties and methods view in info panel  

__v1.4.9__  

- try catches in loaded JSON files  

__v1.4.8__  

- register ProtoSS commands  

__v1.4.7__  

- async token optimization  

__v1.4.6__  

- keywords  
- description of package  

__v1.4.5__  

- optimize source  
- author in package.json  

__v1.4.4__  

- README.md text update  

__v1.4.3__  

- null grammar selector  
- new grammars (PHP, Python, Java, JSON, XML) and color settings  

__v1.4.2__  

- token loop navigator  

__v1.4.1__  

- maximum tokens per line setting  
- README.md text update  

__v1.4.0__  

- autoUpdateOnChange setting  
- auto update tokens on change of text editor setting  
- extended descriptor support name/license  
- async tokenizer escape sequence  

__v1.3.2__  

- auto inherit file extension instead of .js  

__v1.3.1__  

- README.md image and text update  

__v1.3.0__  

- ProtoSS README.md Update with welcome notification  

__v1.2.9__  

- menu ProtoSS commands  
- command ProtoSS dispatcher  
- settings text format  
- menu ProtoSS  

__v1.2.8__  

- README.md image update  

__v1.2.7__  

- README.md image update  

__v1.2.6__  

- Active Grammar tooltip  
- format tooltips  

__v1.2.5__  

- find token case sensitivity  

__v1.2.4__  

- keywords in package.json  

__v1.2.3__  

- text updates  

__v1.2.2__  

- grammar setting  

__v1.2.1__  

- omnipotent mode setting  

__v1.2.0__  

- panel icon set  
- file stats tooltip on lines click  
- icon set  

__v1.1.1__  

- package activity  
- digit grouping  

__v1.1.0__  

- source optimization  
- UI optimization  

__v1.0.9__  

- tooltips for ProtoSS key bindings, properties, methods  
- success welcome notification  
- notifications setting  

__v1.0.8__  

- TokenUtil class  
- ExternalUtil class  
- TokenUtil/ExternalUtil to ide-protoss package for external access of methods  
- scan paths for files in workspace structure  
- jekyll-theme-slate support  
- file titles from JSON descriptor  

__v1.0.7__  

- click ProtoSS at breadcrumbs to refresh info of .js file  
- absolute file location  
- number of lines  
- number of tokens  
- number of tokens  
- name of package [click to open package json in IDE]  
- name of json descriptor [click to open json descriptor in IDE]  
- number of properties INSTANCE-STATIC  
- number of methods INSTANCE-STATIC  
- inherit supers [click on each name to open JS ProtoSS Class in IDE]  
- key bindings and pointer clicks enabled on token utility [Wiki How To](https://github.com/ZetaRet/ide-protoss/wiki/How-to)  
- protoss* snippets part of the package snippets.cson  

__v1.0.6__  

- class JSON descriptor support  
- protossdox.json support  
- atom project support  

__v1.0.5__  

- font size setting  

__v1.0.4__  

- breadcrumbs settings  
- console settings  
- textColor settings  