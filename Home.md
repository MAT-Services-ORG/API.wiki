Welcome to MAT API documentation!
MAT API was originally created to provide templates and improvement to websites.

# CarouBuilder
_Implanted in MAT API 2.0_
## Description
Build HTML carousels in seconds with some JS functions.

# WinMan
_Implanted in MAT API 2.0_
## Description
Ensemble of functions for window management.

# MDMark
_Implanted in MAT API 1.0_
## Description
MDMark is a JavaScript3 & CSS4 library designed to simplify integration of text, specially MarkDown.
It provides a new new mark `<MD>` where we can directly insert MarkDown, a MarkDown translator and pre-installed styles.
## Example
Using Exemple: HTML 
```MD
<md>
# test
[Everithing's here!](example.com)
![Images too!]("", )
</md>
```
Result: HTML (Head content not showed.)
```HTML
<md>
<h1>test</h1>
<a href="https://example.com">Everithing's here!</a>
<img src="" ></src>
```
To that's no more hard than that!
## Download / Get
_Implanted in MAT API 1.0_
- Library link: `https://mat-services-org.github.io/API/lib/mdmark/MDMark.js`
- [Download library.](https://mat-services-org.github.io/API/lib/mdmark/download.html)
- [See source code.](https://github.com/MAT-Services-ORG/API/blob/main/lib/mdmark/example.html)

# XHTTPReq
(Obsolette. Now in WinMan.)
_Implanted in MAT API 1.0_
## Description
HTTPreq.js is a JavaScript library designed to simplify xHTTP requests in JS3 projects.
It provides an easy acces to methods and JavaScript adaptations for adapting it to every requests types.
## Example
Function: `XHTTPReq(elementId, file, callback)`

Using Exemple: HTML 
```HTML
<div id="EmbedId"></div> 
<script>XHTTPReq("EmbedId", "Path/To/File");</script>
```
To obtanin the content of a file and embed it in any elements with the indiqued ID. (Here, EmbedId.)

## Download / Get 
- Library link: `https://MAT-Services-ORG.github.io/API/lib/httpreq/HttpReq.js`
- [Download library.](https://mat-services-org.github.io/API/lib/httpreq/download.html)
- [See source code.](https://github.com/MAT-Services-ORG/API/blob/main/lib/httpreq/HttpReq.js)
# Downloader
(Obsolette. Now in WinMan.)
## Description
_Implanted in MAT API 1.0 INDEV and 1.1_
Downloader is a simple JavaScript x HTML library with who you can download a file with a simple JavaScript function:
```js
download("https://filetodownload.com", "filename.ex")
```
## Download / Get 
- Library link: `https://MAT-Services-ORG.github.io/API/lib/MUI/MUI.js`
- [Download library.](https://mat-services-org.github.io/API/lib/MUI/download.html)
- [See source code.](https://MAT-Services-ORG.github.io/API/lib/MUI/MUI.js)
# MAT UI (indev)
Restoration of old functionalities and improvements.
## Download / Get 
- Library link: `https://MAT-Services-ORG.github.io/API/lib/downloader/downloader.js`
- [Download library.](https://mat-services-org.github.io/API/lib/downloader/download.html)
- [See source code.](https://MAT-Services-ORG.github.io/API/lib/downloader/downloader.js)