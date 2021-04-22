Here's the current roadmap for a v2.0.0 release of the package:

***

### Released on 4/22/2021!

***


1. Switch all controls to native controls, rather than using the webview

   - ~~This may require removing the Summernote editor and instead creating a custom `contentEditable`. If this is the case, all plugins will be removed and they will not be migrated.~~ At the moment this does not appear to be necessary. ~~however plugins will likely be removed. I will try to support as many as possible natively.~~ Most plugins are now supported natively.

#### Buttons to be switched (Summernote) **DONE**

   - [x] style

   - [x] font name

   - [x] font size

   - [x] font size unit

   - [x] bold

   - [x] italic

   - [x] underline

   - [x] clear style

   - [x] strikethrough

   - [x] superscript

   - [x] subscript

   - [ ] ~~color~~ *Will not switch*

   - [x] foreground color

   - [x] background color

   - [x] unordered list

   - [x] ordered list

   - [x] paragraph

   - [x] line height

   - [x] insert link

   - [x] insert picture

   - [x] insert video

   - [x] insert table

   - [x] hr

   - [x] codeview

   - [x] undo

   - [x] redo

   - [x] help

#### Buttons to be switched (Summernote Plugins) **DONE**

   - [ ] ~~emoji~~ *Will not switch*

   - [x] case converter

   - [x] ltr

   - [x] rtl

   - [ ] ~~code~~ *Did not add separate button as its purpose was fulfilled with the styles dropdown*

   - [x] file

   - [x] list styles


2. Improve height detection for the editor. This will be much easier because the webview based controls will be hidden. **DONE**

3. Remove copy and paste toolbar **DONE**

   - [x] potentially add these buttons into the toolbar?

4. Add support for much more granular styling/control over the toolbar **DONE**

   - [x] `ToolbarOptions` class
   
   - [x] `EditorOptions` class

   - [x] `MiscOptions` class

   - [x] add support for custom toolbar buttons

   - [x] add support for adjusting what certain toolbar buttons do `onTap`, e.g. help, link, picture, video, and table dialogs

   - [x] add support for changing the toolbar location (above or below the editor)

   - [x] add support for changing the toolbar display style (scrollable one-line list or static multi-line grid)\

   - [x] add support for setting MIME types on image/file insertion

   - [x] add interceptors for link, picture, video dialogs

   - [x] add support for toolbar styling

   - [x] add support for customizing custom toolbar button insertion

5. Update docs to reflect new changes **DONE**

6. Create migration guide **DONE**
