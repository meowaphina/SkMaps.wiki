# Welcome to SkMaps.

## This is an addon for [Skript](https://github.com/SkriptLang/Skript) addon that aims to add ways to create custom maps.
## You can find this plugin on [SpigotMC](https://www.spigotmc.org/resources/skmaps.107777/)

### **Create a map**
+ **Syntax:** `create [a] [new] map (named|with name) %string% with [map] [[with] background [color|colour] %-color%]
  `
+ **Example:** `create new map named "bob" with background colour rgb(255,255,255)`

### **Removing a map**
+ **Syntax:** `remove [map] %string% %-boolean% `
+ **Example:** `remove "bob" true`

### **Load a map**
+ **Syntax:** `load [the] map [named|with name] %string%`
+ **Example:** `load map named "bob"`

### **Save a map**
+ **Syntax:** `save [the] map [named|with name] %string%`
+ **Example:** `save map named "bob"`

### **Set background**
+ **Syntax:** `set (background|full) [colour|color] of [map] %string% to %color%`
+ **Example:** `set background colour of map "bob" to rgb(255,255,255)`

### **Draw a circle**
+ **Syntax:** `draw circle at %number%,[ ]%number% with radius %number% with [color|colour] %color% on [map] [named|with name] %string%`
+ **Example:** `draw circle at 64,64 with radius 5 with colour rgb(20,20,20) on map named "bob"`

### **Draw a line**
+ **Syntax:** `draw line (from|between) %number%,[ ]%number%( to | )number%,[ ]%number% with [color|colour] %color% on [map] [named|with name] %string%`
+ **Example:** `draw line from 1,1 to 127,127 with color rgb(20,20,20) on map named "bob"`

### **Draw a pixel**
+ **Syntax:** `draw pixel [at] %number%,[ ]%number% with [color|colour] %color% on [map] [named|with name] %string%`
+ **Example:** `draw pixel at 1,1 with color rgb(20,20,20) on map named "bob"`

### **Draw Text**
+ **Syntax:** `draw text %string% at %number%,[ ]%number% [with font %-string%] [with size %-number%] [with color|colour] %color% on [map] [named|with name] %string%`
+ **Example:** `draw text "uwu" at 64,64 with font "Arial" with size 32 with color rgb(32,32,32) on map "bob"`

### **Draw Bezier Curve**
+ **Syntax:** `draw bezier curve (from|between) %number%,[ ]%number% [to] %number%,[ ]%number% [with] control points %number%,[ ]%number% [and] %number%,[ ]%number% (on|of) [map] %string% with color %color%`
+ **Example:** `draw bezier curve from 32,32 to 47,76 with control points 50,40 and 80,30 on map "bob" with color rgb(128,128,128)`

### **Get the map as item**
+ **Syntax:** `[the] map with name %string%`
+ **Example:** `give player map with name "bob"`