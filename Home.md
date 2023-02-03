# Welcome to SkMaps.

## This is an addon for [Skript](https://github.com/SkriptLang/Skript) addon that aims to add ways to create custom maps.
## You can find this plugin on [SpigotMC](https://www.spigotmc.org/resources/skmaps.107777/)

### **Create a map**
+ **Syntax:** `create [a] [new] map (named|with name) %string% with [map] [[with] background [color|colour] %-colorrgba%]`
+ **Example:** `create new map named "bob" with background colour 20,20,20,255`

### **Removing a map**
+ **Syntax:** `remove [map] %string% %-boolean%`
+ **Example:** `remove "bob" true (true is for deleting the file)`

### **Load a map**
+ **Syntax:** `load [the] map [named|with name] %string%`
+ **Example:** `load map named "bob"`

### **Save a map**
+ **Syntax:** `save [the] map [named|with name] %string%`
+ **Example:** `save map named "bob"`

### **Set background**
+ **Syntax:** `set (background|full) [colour|color] of [map] %string% to [%-colorrgba%|%-boolean%]`
+ **Example:** `set background colour of map "bob" to 20,20,20,255`
+ **Example:** `set background colour of map "bob" to true (Randomised colours)`

### **Draw a circle**
+ **Syntax:** `draw circle at %pixelloc% with radius %number% with [color|colour] %colorrgba% on [map] [named|with name] %string%`
+ **Example:** `draw circle at 64,64 with radius 5 with colour 20,20,20,255 on map named "bob"`

### **Draw a line**
+ **Syntax:** `draw line (from|between) %pixelloc% [to] %pixelloc% with [color|colour] %colorrgba% on [map] [named|with name] %string%`
+ **Example:** `draw line from 1,1 to 127,127 with color 20,20,20,255 on map named "bob"`

### **Draw a pixel**
+ **Syntax:** `draw pixel [at] %pixelloc% with [color|colour] %colorrgba% on [map] [named|with name] %string%`
+ **Example:** `draw pixel at 1,1 with color 20,20,20,255 on map named "bob"`

### **Draw a pixels**
+ **Syntax:** `draw pixels (from|between) %pixelloc% [to] %pixelloc% with [color|colour] %colorrgba% on [map] [named|with name] %string%`
+ **Example:** `draw pixels from 1,50 to 50,100 with color 20,20,20,255 on map "bob"`

### **Draw Text**
+ **Syntax:** `draw text %string% at %pixelloc% [with font %-string%] [with size %-number%] [with color|colour] %colorrgba% on [map] [named|with name] %string%`
+ **Example:** `draw text "uwu" at 64,64 with font "Arial" with size 32 with color 20,20,20,255 on map "bob"`

### **Load map**
+ **Syntax:** `load [the] map [named|with name] %string%`
+ **Example:** `load map named "bob"`

### **Remove map**
+ **Syntax:** `remove [map] %string% %-boolean%`
+ **Example:** `remove map named "bob"`

## **Subject to change (SkBee blockface type is being used here.)**
### **Render map**
+ **Syntax:** `render map [named] %string% at %location% facing %blockface%`
+ **Example:** `render map named "bob" at target block's location facing NORTH`
## **Subject to change (SkBee blockface type is being used here.)**

### **Remove map**
+ **Syntax:** `save [the] map [named|with name] %string%`
+ **Example:** `save map named "bob"`