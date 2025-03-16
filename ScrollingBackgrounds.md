# **🎮 Creating & Moving Backgrounds on Game Boy! 🌄🚀**  

In this tutorial, we will learn **how to create a background** for our Game Boy game using two tools:  

- **GB Tile Designer (gbtd22_splitemaker)** → To create individual tiles (small blocks of graphics).  
- **GB Map Builder (gbmb18_gameboyMapBuilder)** → To arrange tiles into a complete background.  

We will also **write C code** to load and scroll the background using **GBDK (Game Boy Development Kit)**.

<img src="https://github.com/potatoscript/gameboy/blob/main/assets/backgroundtiles.png" width="250">
<img src="https://github.com/potatoscript/gameboy/blob/main/assets/backgroundmap.png" width="350">
<img src="https://github.com/potatoscript/gameboy/blob/main/assets/MovingBackground.gif" width="250">


---

# **🛠️ Step 1: Creating Background Tiles with GB Tile Designer**  

## **What is a Tile?**  
On a Game Boy, everything you see on the screen is made up of **8x8 pixel squares** called **tiles**. Instead of drawing a full image, we build graphics using **small reusable tiles**. This helps save memory!  

---

## **🔧 How to Use GB Tile Designer (gbtd22_splitemaker)**  

1️⃣ **Open** `gbtd22_splitemaker.exe`.  
2️⃣ Click **File → New** to create a new tile set.  
3️⃣ Set the **Tile Size** to **8x8 pixels** (Game Boy graphics are built from these small squares).  
4️⃣ Use the **Pixel Editor** (the black-and-white grid) to **draw different parts** of your background (e.g., sky, grass, walls, etc.).  
5️⃣ Click **Tile → Add Tile** to create more tiles as needed.  
6️⃣ When finished, click **File → Save As**, and save your tile set as **`simplebackground.gbr`**.  

✅ **This file contains our small tiles but NOT the full background yet!**  

---

## **🔄 Exporting Tiles for GBDK (Game Boy Programming Kit)**  

Now, we need to convert our tiles into a format that can be used in our C program.  

1️⃣ Click **File → Export** → **GBDK (.c / .h)**  
2️⃣ In the export settings:  
   - **Data Name:** `backgroundtiles` (this is how our code will recognize the tiles).  
   - **Save as:** `simplebackground.c`  
3️⃣ Click **Export** and save the files in your project folder.  

✅ Now we have our **tile data ready!**  

---

# **📌 Step 2: Creating the Background Map with GB Map Builder**  

## **What is a Map?**  
A **tile** is a small **8x8** block. A **map** is a **bigger image made by arranging tiles** together.  

Instead of drawing everything pixel by pixel, we arrange our small **tiles** into a **large background map** using **GB Map Builder**.

---

## **🔧 How to Use GB Map Builder (gbmb18_gameboyMapBuilder)**  

1️⃣ **Open** `gbmb18_gameboyMapBuilder.exe`.  
2️⃣ Click **File → New Map**.  
3️⃣ Set the **Map Width** to **40 tiles** and **Height** to **18 tiles**.  
   - 🔹 **Why 40 x 18?** → The Game Boy screen is **20 x 18 tiles**, so we make it **wider** to allow scrolling.  
4️⃣ Click **File → Load Tileset**, and select `simplebackground.gbr` (our tiles from GB Tile Designer).  
5️⃣ Use the **Tile Selector** (right side) to place tiles on the map grid.  
6️⃣ When done, click **File → Save As**, and save it as `simplebackground.map`.  

✅ **Now we have a full background image, but it's still inside the tool!**  

---

## **🔄 Exporting the Background Map for GBDK**  

We need to **convert the map into code** that our Game Boy can understand.  

1️⃣ Click **File → Export** → **GBDK (.c / .h)**  
2️⃣ In the export settings:  
   - **Data Name:** `background` (this is how our code will recognize the map).  
   - **Save as:** `simplebackgroundmap.c`  
3️⃣ Click **Export** and save the files in your project folder.  

✅ Now we have our **map data ready!**  

---

# **📌 Step 3: Writing the Code to Display the Background**  

## **🔧 Full Code Explanation**  

```c
#include <gb/gb.h>  // Include Game Boy development library
#include "simplebackground.c"  // Load the tile graphics
#include "simplebackgroundmap.c"  // Load the background map

void main()
{
    set_bkg_data(0, 7, backgroundtiles); // Load the tile graphics into Game Boy memory
    set_bkg_tiles(0, 0, 40, 18, background); // Place the tiles on the background map

    SHOW_BKG; // Show the background
    DISPLAY_ON; // Turn on the Game Boy screen

    while (1) // Infinite loop to keep the game running
    {
        scroll_bkg(1, 0); // Move the background to the left
        delay(100); // Slow down the movement
    }
}
```

---

# **📌 Function Breakdown (Super Detailed) 🔬**  

### **1️⃣ `set_bkg_data(0, 7, backgroundtiles);`**  
➡️ This function **loads tile graphics** into the Game Boy's memory.  

📌 **Breaking it down:**  
- `0` → **Start index in Game Boy memory** (where tiles will be stored).  
- `7` → **Number of tiles to load** (this depends on how many tiles we created).  
- `backgroundtiles` → **Tile data we exported from GB Tile Designer.**  

💡 This function tells the Game Boy: **"Hey! Load these tiles so we can use them in our background."**  

---

### **2️⃣ `set_bkg_tiles(0, 0, 40, 18, background);`**  
➡️ This function **places our tiles onto the Game Boy screen**.  

📌 **Breaking it down:**  
- `0, 0` → **Where to start placing tiles** (top-left corner).  
- `40, 18` → **Map size (width & height in tiles).**  
- `background` → **The map data we exported from GB Map Builder.**  

💡 This function tells the Game Boy: **"Hey! Arrange these tiles on the screen to form a background."**  

---

### **3️⃣ `SHOW_BKG;`**  
➡️ This tells the Game Boy to **display the background layer**.  
💡 Without this, the background would exist **but be invisible**.  

---

### **4️⃣ `DISPLAY_ON;`**  
➡️ This turns on the Game Boy's screen.  

💡 Without this, **nothing would appear!**  

---

### **5️⃣ `while (1) { ... }` (Game Loop)**  
➡️ This keeps the game **running forever**.  

💡 If we **don’t loop**, the game would run once and stop immediately.  

---

### **6️⃣ `scroll_bkg(1, 0);` (Move Background!)**  
➡️ This function moves the background to **create a scrolling effect**.  

📌 **Breaking it down:**  
- `1` → **Move right by 1 pixel**  
- `0` → **Do NOT move up/down**  

💡 This makes the background **continuously scroll to the left**, simulating movement.  

---

### **7️⃣ `delay(100);` (Slow Down the Scroll)**  
➡️ This makes sure the background **doesn’t move too fast**.  
💡 The number `100` means **"wait for a short time"** before moving again.  

---

# **🎮 Final Step: Running the Game!**  

To compile & run your Game Boy game:  

1️⃣ **Open Command Prompt** in your project folder.  
2️⃣ Run:  
   ```sh
   lcc -o game.gb main.c
   ```  
3️⃣ Open `game.gb` in **BGB Emulator** to see your scrolling background! 🚀  

---

# **🎉 Summary & What’s Next?**  

✅ We created **tiles** with **GB Tile Designer**.  
✅ We built a **background map** with **GB Map Builder**.  
✅ We wrote **C code** to load and **scroll the background**.  