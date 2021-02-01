# Using External Editors

_ucblogo_ (_Berkeley Logo_) supports using external editors via the `SETEDITOR` command.

This is supported in:

* non-_wxWidgets_ builds - **all**
* _wxWidgets_ builds - **after 2021-01-27**

If the version of _ucblogo_ you are using is relatively recent and runs in its own window
as a GUI application, it is likely a _wxWidgets_ build. If in doubt, you can check like so:

```
? SHOW :logoplatform
wxWidgets
```

The following is not a comprehensive guide to setting up external editors;
but, it is intended to give a starting point for various platforms.

## Non-wxWidgets Builds
Non-_wxWidgets_ builds will attempt to set a platform sensible default for the external editor;
however, they can be configured to use other available editors.

### Linux
Using _emacs_ in terminal mode:

```
SETEDITOR "|emacs -nw|
EDIT "foo
```

### OSX
Using _vi_:

```
SETEDITOR "vi
EDIT "foo
```

## wxWidgets Builds
_wxWidgets_ builds will default to using the internal _wxWidgets_ based editor and will not
set a default value for the external editor. The `SETEDITOR` command can be used to select
an editor available on the `$PATH`.

In order to return to using the built in _wxWidgets_ editor, the editor setting can be cleared like so:

```
SETEDITOR "
```

### Linux

#### GUI Editors
Using _emacs_

```
SETEDITOR "emacs
EDIT "foo
```

#### Console Based Editors
Using _jove_

```
SETEDITOR "|xterm -e jove|
EDIT "foo
```

### Windows

#### GUI Editors
Using _notepad_

```
SETEDITOR "notepad
EDIT "foo
```

### OSX

#### GUI Editors
Using _TextEdit_

```
SETEDITOR "|open -enW|
EDIT "foo
```

Using _emacs_

```
SETEDITOR "|open -a emacs -nW|
EDIT "foo
```
