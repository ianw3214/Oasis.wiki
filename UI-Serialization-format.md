The format of a UI entry is as follows:
> name,width,height,anchor,x-offset,y-offset,parent,type,<data...>

the <data...> field depends on the type of the UI entry, the engine currently supports the following types:

|Type|Data|
|---|---|
|Background|borderwidth,background-colour(r\|g\|b),border-colour(r\|g\|b)|
|Text|text,colour(r\|g\|b),font|
|Texture|texture-path|
|Dynamic text|format-string,colour(r\|g\|b),font|
|Button|texture-path,hover-texture-path,event_name|
|Animated Texture|texture-path,frame-width,frame-height,num-frames,fps|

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
|4|DYNAMIC TEXT|
|5|BUTTON|
|6|ANIMATED TEXTURE|

|Int|UIAnchor|
|---|---|
|0|TOP-LEFT|
|1|TOP-RIGHT|
|2|BOTTOM-LEFT|
|3|BOTTOM-RIGHT|
|4|CENTER|