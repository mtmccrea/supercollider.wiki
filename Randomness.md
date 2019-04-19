_A temporary dumping ground for odds 'n ends._

### Xcode key bindings
**Duplicate Current Lines Up/Down**

Locate and open the file:
`/Applications/Xcode.app/Contents/Frameworks/IDEKit.framework/Versions/A/Resources/IDETextKeyBindingSet.plist`

Copy this into the `<dict>` entry:
```
    <key>User</key>
    <dict>
        <key>Duplicate Current Lines Down</key>
        <string>selectParagraph:, delete:, yank:, moveToBeginningOfParagraph:, yankAndSelect:</string>
        <key>Duplicate Current Lines Up</key>
        <string>selectParagraph:, delete:, yankAndSelect:, moveToBeginningOfText:, yankAndSelect:</string>
        <key>Delete Current Line</key>
        <string>deleteToBeginningOfLine:, moveToEndOfLine:, deleteToBeginningOfLine:, deleteBackward:, moveDown:, moveToBeginningOfLine:</string>
    </dict>
```
Then open Xcode `Preferences > Key Bindings`, search "Duplicate Current" and set the desired key bindings for both copy up and down.
Every time Xcode updates you'll need to do this :(
[original post](https://gist.github.com/emotality/b1bcb2bb8a07921f9c8cad1c969daedf)