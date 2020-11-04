- Currently no white space trimming is implemented so there must be no white spaces after commas

The format of a UI entry is as follows:
> name,width,height,anchor,x-offset,y-offset,parent,type,<data...>

the <data...> field depends on the type of the UI entry, the engine currently supports the following types:

|Type|Data|
|---|---|
|Background|borderwidth,background-colour(r\|g\|b),border-colour(r\|g\|b)|
|Text|text,colour(r\|g\|b),font|
|Texture|texture-path|
|Dynamic text|format-string,colour(r\|g\|b),font|

Some useful references for integer representations of enums can be found here

|Int|Font|
|---|---|
|0|DEFAULT|
|1|SMALL|
|2|NONE|

|Int|UIType|
|---|---|
|0|NONE|
|1|BACKGROUND|
|2|TEXT|
|3|TEXTURE|

|Int|UIAnchor|
|---|---|
|0|TOP-LEFT|
|1|TOP-RIGHT|
|2|BOTTOM-LEFT|
|3|BOTTOM-RIGHT|
|4|CENTER|