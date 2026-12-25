# UI example

A Hilen window with a text field and two buttons. **Show** copies the
input to the preview. **Clear** empties the input and the preview.

The buttons connect to methods in `setup` through `on_tap`. Each view
inherits heap storage from `View`.

Place this repository inside the Hilen checkout. Keep the UI source
checkout beside Hilen. Use a compiler with `in Heap` support and the
matching native graphics runtime. The other dependencies follow the
[Hilen development layout](https://github.com/hilen/hilen/blob/main/docs/self-hosting.md#graphics-toolchains).

Run with `hl run .` on a machine with the toolchain. On m1,
`far hl run main.hl` builds on m5 and opens the window on m1.
