Pattern: PersonaEditor.exe FNT "FNTname" [command] [params]

## **[command]**:
### 1. **"ExportWT"** - Export width table from FNT to xml-file.

**[params]**: "XML"

* "XML" - File name of xml-file (optional). **_Default_**: Font's name with ".xml" extentions. 

**_Example_**: PersonaEditor.exe FNT "FONT0.FNT" ExportWT "Table.xml"

### 2. **"ExportImg"** - Export font image from FNT to bmp-file.

**[params]**: "BMP"

* "BMP" - File name of bmp-file (optional). **_Default_**: Font's name with ".bmp" extentions. 

**_Example_**: PersonaEditor.exe FNT "FONT0.FNT" ExportImg "Image.bmp"

### 3. **"ImportWT"** - Import width table from xml-file to FNT.

**[params]**: "XML" "newFNT"

* "XML" - File name of xml-file (optional). **_Default_**: Font's name with ".xml" extentions. 

* "newFNT" - File name of new fnt-file (optional). **_Default_**: Font's name with "_NEW.FNT" ending. 

**_Example_**: PersonaEditor.exe FNT "FONT0.FNT" ImportWT "Table.xml" "FontNew.FNT"

### 4. **"ImportImg"** - Importfont image from bmp-file to FNT.

**[params]**: "BMP" "newFNT"

* "BMP" - File name of bmp-file (optional). **_Default_**: Font's name with ".bmp" extentions. 

* "newFNT" - File name of new fnt-file (optional). **_Default_**: Font's name with "_NEW.FNT" ending. 

**_Example_**: PersonaEditor.exe FNT "FONT0.FNT" ImportImg "Image.bmp" "FontNew.FNT"