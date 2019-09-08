## ProtoSS IDE for Atom  

### Settings:  

Settings allow to customize appearance and toggle key bindings.

__Console__ feature allows tracking changes in editor and its token database, cursor buffer position, current/next/previous token of the same kind. Token value is always trimmed of whitespace during search, and might use case insensitive string comparison.  
Open __Developer tools__ or use keyboard shortcut __CTRL + SHIFT + I__.  
During console development reload of atom may be required due to debugging overload of memory, shortcut is __CTRL + SHIFT + F5__.  

Breadcrumbs will automatically appear for supported files only. You may choose to have them otherwise in order to view count of file lines or absolute path, usually positive for MD and JSON files.  

### Key Bindings:

- __F7__ - locate current token and navigate to next token in editor  
- __CTRL + F7__ - locate current token and navigate to previous token in editor  
- __SHIFT + F7__ - locate current token and execute selection from start to end of its buffer position, you may chain selection of tokens to trace them visually  
- __ALT + F7__ - refresh token database and line count  
- __CTRL + ALT + F7__ - refresh ProtoSS IDE  
- __CTRL + SHIFT + F7__ - open JSON descriptor of current file  
- __ALT + SHIFT + F7__ - open MD documentation of current file  
- __CTRL + SHIFT + ALT + F7__ - access ProtoSS project protossdox.json  
- __CTRL + SHIFT + F8__ - open all files of class supers from inheritance in the current hierarchy, requires JSON descriptor  

### JSON data format export of file tokens:  
1. Open __ide-protoss__ settings  
2. Turn on __Console__  
3. Open file tab and developer tools [CTRL + SHIFT + I]  
4. Editor info appears in the console as follows:  
change editor: FILE_PATH  
editor tokens:  
> `Array (XXX)` or `(XXX) [Array(XX)...]`  
5. Store as global variable by opening a context menu over Array object in the console  
6. console will assign global variable name using template `tempX` and will output object immediately  
7. type __JSON.stringify(tempX)__ in console input and hit __ENTER__, tokens will appear as JSON string format, copy-paste for external use  

### Advanced text editing  
Plain text and Markdown format files use simple grammar colors and tokens. You can change grammar per file __CTRL + SHIFT + L__ and refresh ProtoSS IDE (__CTRL + ALT + F7__ or Click on ProtoSS icon button). Omnipotent mode must ne enabled in ProtoSS package settings to work on any file extension.  
If you choose your own grammar, including __Auto__ grammar in ProtoSS settings, the file will be colorized and tokenized automatically.  
If you enforce specific grammar for tokenization purposes from ProtoSS settings (__TypeScript__ is the best known for text, due to its whitespace understanding), will be able to navigate with __F7__ key combination and move from token to token by word.  