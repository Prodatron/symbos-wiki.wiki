This is a description of the **HLP hypertext format** used in the Help Browser.

[...]

```
;HLP format description
;8B "SYMHLP10"
;1W length of list data (=number of entries * 4) [a]
;1W length of list text + title text [b]
;?B list data [a]
;   1W chapter length [bit0-12, 8K max], bit13=flag, if list entry is coloured
;   1W list text offset

;?B title text, list texts (all 0-terminated) [b]

;?B chapter data
;   1B font type (0=multi, 1=system, 2=code, +128=compressed chapter text)
;   1B number of links
;   ?B link data
;      1B chapter ID
;      1B link text length
;      1W link text offset
;   ?B chapter text
```
