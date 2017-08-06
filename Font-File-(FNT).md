Pattern: PersonaEditor.exe FNT "FNTname" [command] + [command params]

[command]:
1. **ExportWT** - Export width table from FNT to xml-file.

[command params]: "XMLname" - File name of xml-file (optional). Default: Font's name with ".xml" extentions. 
Example: PersonaEditor.exe FNT "FONT0.FNT" ExportWT "Table.xml"

2. **ExportImg** - Export font image from FNT to bmp-file.

[command params]: "BMPname" - File name of bmp-file (optional). Default: Font's name with ".bmp" extentions. 
Example: PersonaEditor.exe FNT "FONT0.FNT" ExportImg "image.bmp"