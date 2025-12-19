# Quick & Dirty JSON Documentation
_(italicized tags are optional)_

### Root {
* **`height`**: Default height of characters, in pixels. Also used to adjust spacing.
* **`origin`**:
  * **`x`**: X coordinate on -blank.png where to begin drawing characters
  * **`y`**: Y coordinate on -blank.png where to begin drawing characters
* ***`explicit-origins`***:
    * ***`0`***:
        * ***`x/y`***:
* ***`dynamic-size`***:
    * ***`w`***: Custom JS that returns the desired width (e.g., "Math.max(256, textbox.w+88)")
    * ***`h`:*** Custom JS that returns the desired height (e.g., "Math.max(112, textbox.h+80)")
* ***`case-fold`***: `upper` or `lower` to convert all characters to that respective case
* ***`justify`***: How to justify the text: `center`, `all-center`, `left` or `right`
* ***`justify-resolution`***: For scaling? How is this different from Height?
* ***`hooks`***: Anonymous JS functions `{...}` executed when certain events occur
    * ***`pre-overlays`***: Executed before overlay is rendered?
    * ***`pre-text`***: Executed before text is rendered?
    * ***`font`***: Sometimes used to change internal variables like `originx`, `mainFont`, `fontInfo[]` and to execute `switchFont()`
    * ***`change-scene`***: Executed when drop-down is changed
* ***`notes`***: Text to be added to the upper-right of the generator screen
* ***`shiftfonts`***: Font variants
    * ***`NAME`***: shift in Y axis on -font.png where the NAME font is defined
* ***`subfonts`***: ? (see wizball for an example)
* ***`wrap-width`***: X coordinate on -blank.png at which to wrap the text?
* ***`gif`***: If GIF mode is supported (`true` or `false`) (default: false)
* ***`script`***: If there is a XXX.js file to execute (`true` or `false`) (default: false)
* ***`overlays`***:
    * ***`DROPDOWN-TYPE`***: e.g., "characters", "portrait"...  Special types are "cover"?
        * ***`x`***: X coordinate on -blank.png where to begin drawing the asset
        * ***`y`***: Y coordinate on -blank.png where to begin drawing the asset
        * ***`title`***: The text to display next to the drop-down menu (typically same as DROPDOWN-TYPE)
        * ***`default`***: The name of the default to use (one of the children keys of "options")
        * ***`options`***: Can contain `n` of the following:
            * **`name_displayed_in_drop_down`**: what will be displayed in the drop-down menu (convention is to have these lowercase)
                * **`x`**: Location of the left edge of the asset in -font.png (Hint: you can use a negative number to move it off the screen entirely)
                * **`y`**: Location of the top edge of the asset in -font.png
                * **`w`**: Width of the asset in -font.png
                * **`h`**: Height of the asset in -font.png
                * ***`font`***: the font type to use, as defined in "shiftfonts" (default: "main")
                * ***`info`***: Holds set of custom key/value pairs to be used in `hooks`.  Examples include `x/y`, `height`, `text`.
* ***`border`***: Used with `dynamic-size` to have an appropriate border no matter the text length.
    * ***`tl`***: top-left
        * ***`x/y/w/h`***: Its attributes on -font.jpg
    * ***`t`***: top
        * ***`x/y/w/h`***:
    * ***`tr`***: top-right
        * ***`x/y/w/h`***:
    * ***`l`***: left side
        * ***`x/y/w/h`***: 
    * ***`c`***: center?
        * ***`x/y/w/h`***: 
    * ***`r`***: right side
        * ***`x/y/w/h`***: 
    * ***`bl`***: bottom-left
        * ***`x/y/w/h`***: 
    * ***`b`***: bottom
        * ***`x/y/w/h`***: 
    * ***`br`***: bottom-right
* **`null-character`**: The ASCII character to display for... blank? (default: 32--space)
* **`default`**: Properties to be applied to all ASCII characters
    * ***`x/y/w/h`***: default values to be applied to all ASCII characters
* **NUMERIC ASCII CHARACTER CODE**:
    * **`x`**: Location of the left edge of the character in -font.png. If font is layed out horizontally (and monospaced), this is the only per-character value you need defined.
    * ***`y`***: Location of the top edge of the character in -font.png  (default: 0)
    * ***`w`***: You can define widths on a per-character basis if desired
    * ***`h`***: You can define heights on a per-character basis if desired
### }