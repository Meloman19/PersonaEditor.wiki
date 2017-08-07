Pattern: PersonaEditor.exe FNT "FNTname" [command] [params]

## **[command]**:
### 1. **"Export"** - Export width table from FNT to xml-file.

**[params]**: "BMP" "XML"

* "XML" - File name of xml-file (optional). **_Default_**: Font's name with ".xml" extentions. 

* "BMP" - File name of bmp-file (optional). **_Default_**: Font's name with ".bmp" extentions. 

**_Example 1_**: PersonaEditor.exe FNT "FONT0.FNT" Export "Image.bmp" "Table.xml"

**_Example 2_**: PersonaEditor.exe FNT "FONT0.FNT" Export

### 2. **"Import"** - Import width table from xml-file to FNT.

**[params]**: "BMP" "XML" "newFNT"

* "BMP" - File name of bmp-file (optional). **_Default_**: Font's name with ".bmp" extentions. 

* "XML" - File name of xml-file (optional). **_Default_**: Font's name with ".xml" extentions. 

* "newFNT" - File name of new fnt-file (optional). **_Default_**: Font's name with "_NEW.FNT" ending. 

**_Example 1_**: PersonaEditor.exe FNT "FONT0.FNT" Import "Image.bmp" "Table.xml" "FontNew.FNT"

**_Example 2_**: PersonaEditor.exe FNT "FONT0.FNT" Import