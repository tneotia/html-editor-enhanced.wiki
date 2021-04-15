Here's the current roadmap for a v2.0.0 release of the package:

1. Switch all controls to native controls, rather than using the webview

   - ~~This may require removing the Summernote editor and instead creating a custom `contentEditable`. If this is the case, all plugins will be removed and they will not be migrated.~~ At the moment this does not appear to be necessary, however plugins will likely be removed. I will try to support as many as possible natively.

#### Buttons to be switched (Summernote)

   - [ ] style

   - [ ] font name

   - [ ] font settings

   - [ ] font size

   - [ ] font size unit

   - [ ] bold

   - [ ] italic

   - [ ] underline

   - [ ] clear style

   - [ ] strikethrough

   - [ ] superscript

   - [ ] subscript

   - [ ] color

   - [ ] foreground color

   - [ ] background color

   - [ ] unordered list

   - [ ] ordered list

   - [ ] paragraph

   - [ ] line height

   - [ ] insert link

   - [ ] insert picture

   - [ ] insert video

   - [ ] insert table

   - [ ] hr

   - [ ] codeview

   - [ ] undo

   - [ ] redo

   - [ ] help

#### Buttons to be switched (Summernote Plugins)

   - [ ] emoji

   - [ ] case converter

   - [ ] ltr

   - [ ] rtl

   - [ ] code

   - [ ] file

   - [ ] list styles


2. Improve height detection for the editor. This will be much easier because the webview based controls will be hidden.

3. Remove copy and paste toolbar

   - [ ] potentially add these buttons into the toolbar?

4. Add support for much more granular styling/control over the toolbar

   - [ ] `ToolbarOptions` class
   
   - [ ] `EditorOptions` class

   - [ ] `MiscOptions` class

   - [ ] add support for custom toolbar buttons

   - [ ] add support for adjusting what certain toolbar buttons do `onTap`, e.g. help, link, picture, video, and table dialogs

   - [ ] add support for changing the toolbar location (above or below the editor)

   - [ ] add support for changing the toolbar display style (scrollable one-line list or static multi-line grid)

5. Update docs to reflect new changes

6. Create migration guide
