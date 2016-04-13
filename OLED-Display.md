# Syntax  
`OLED "<string>"|<variable>|<number>`  
`OLED RENDER`  
`OLED OFF`  
`OLED CLEAR`  
`OLED FONT <0-8>`  
`OLED ROW <0-7>`  
`OLED JUST L|C|R`  
`DRAWPIXEL <0-127>,<0-63>,<0|1>`  


# Description  

`OLED "<string>"|<variable>|<number>`  

The maximum length of the string depends on both the font size and row number. By default, if there is no font or row setting change before, OLED has **auto font** mode which automatically choose the appropriate font size and row number according to the total string length as well as breaking down the string to display in multiple lines by white space. However, once the font size or row number is manually set, it will not update displays on the set font and row until "`OLED RENDER`" command.  
  
  
`OLED RENDER`

When manually choose font size or row number on OLED, `RENDER` command has to be used to update display. 
  
  
`OLED OFF`  

Turn OLED screen off without clearing any data in the OLED buffer.  
  
  
`OLED CLEAR`  

Clear the OLED buffer but not updating the display until a new display is requested.  
  
  
`OLED FONT <0-8>`  
`OLED ROW <0-7>`  
`OLED JUST L|C|R`  

Font 1 is the minimum and 8 is maximum. **Font 0** is not the font size but resets the OLED display to auto font mode. Row number is the starting row for display. For example, with font 1, it could a 8-row display if row 0 is chosen but only 7-row display if row 1 is chosen. Justification is horizontal position for written string. "L" stands for left justification. "C" refers to centre and "R" means right. 
  
  
`DRAWPIXEL <0-127>,<0-63>,<0|1>`  

`drawpixel <x>,<y>,<colour>` function draws a pixel for given coordinates x and y and colour. The first parameter `<0-127>` is horizontal position and `<0-63>` is vertical position. Colour 1 means on and 0 means off.  
