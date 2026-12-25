# UI example

A Hilen window with a text field and two buttons. **Show** copies the
input to the preview. **Clear** empties the input and the preview.

Keep the UI source checkout beside this repository and use the matching
Hilen compiler and native graphics runtime. The other source dependencies
follow the [Hilen development layout](https://github.com/hilen/hilen/blob/main/docs/self-hosting.md#graphics-toolchains).

Run with `hl run .` on a machine with the toolchain. On m1,
`far hl run main.hl` builds on m5 and opens the window on m1.
Run the interaction test with `far hl test . --filter show_and_clear_text` on m1.
