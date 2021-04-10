Here's the current roadmap for a v2.0.0 release of the package:

1. Switch all controls to native controls, rather than using the webview

   - This may require removing the Summernote editor and instead creating a custom `contentEditable`. If this is the case, all plugins will be removed and they will not be migrated.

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
