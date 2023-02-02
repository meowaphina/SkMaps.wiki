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

### **Get the map as item**
+ **Syntax:** `[the] map with name %string%`
+ **Example:** `give player map with name "bob"`