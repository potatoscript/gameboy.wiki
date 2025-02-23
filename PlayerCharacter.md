# 🎮 **Creating the Player Character in C (Game Boy Color)**  

Welcome to the next step in our Game Boy Color journey! In this tutorial, we’ll **create a player character** that can move around the screen. 💪  

### **📌 What We’ll Learn**
✅ How to load a **sprite** (a small image for our character) 🎨  
✅ How to make the **character move** using arrow keys 🎮  
✅ How to compile and play the game in an emulator 🚀  

By the end, you’ll have a working **movable character** on the screen! 🎉  

---

## **🛠️ Step 1: Setting Up Your Project**
Before we start coding, let’s set up the project folder.  

### **📂 1️⃣ Create a New Folder**
- Open your computer’s file explorer.  
- Create a new folder and name it **`MyCharacterGame`**.  
- Inside this folder, create two subfolders:  
  - `code` (for your C code)  
  - `assets` (for your character sprite)  

### **📜 2️⃣ Install Required Tools**
Make sure you have the **GBC development tools** installed:  
- **lcc** (for compiling C code into a Game Boy game)  
- **GGBDK** (Game Boy Development Kit, includes necessary libraries)  
- **Emulator** (like **BGB** or **SameBoy** to test your game)  

---

## **🖥️ Step 2: Writing the Game Code**
Now, let’s write the C code that displays and moves our player.  

### **📝 1️⃣ Create a New C File**
Inside the `code` folder:  
- Create a new file named **`main.c`**  
- Open it in a text editor (like **Notepad++**, **VS Code**, or **Sublime Text**).  

---

### **💻 2️⃣ Write the Player Character Code**
Copy and paste the following **C code** into `main.c`:  

```c
#include <gb/gb.h>  // Include Game Boy library
#include <stdio.h>   // For text printing
#include "player_sprite.c"  // Include player sprite data

// Player position variables
UINT8 player_x = 80;  // Start at (80, 72)
UINT8 player_y = 72;  

// Function to update player position
void move_player(UINT8 x, UINT8 y) {
    move_sprite(0, x, y);  // Move sprite ID 0 to (x, y)
}

void main() {
    // Load player sprite into memory
    set_sprite_data(0, 1, player); // Load one sprite from player_sprite.c
    set_sprite_tile(0, 0); // Use the first sprite tile for ID 0

    move_player(player_x, player_y); // Place player at initial position

    SHOW_SPRITES; // Display sprites on screen

    // Game loop (runs forever)
    while(1) {
        if(joypad() & J_LEFT) {  // If left arrow is pressed
            player_x -= 2;  // Move left
        }
        if(joypad() & J_RIGHT) { // If right arrow is pressed
            player_x += 2;  // Move right
        }
        if(joypad() & J_UP) {  // If up arrow is pressed
            player_y -= 2;  // Move up
        }
        if(joypad() & J_DOWN) { // If down arrow is pressed
            player_y += 2;  // Move down
        }

        move_player(player_x, player_y); // Update player position

        delay(20); // Small delay to control speed
    }
}
```

---

### **🔍 Understanding the Code**
| **Line** | **What It Does** |
|----------|-----------------|
| `#include <gb/gb.h>` | Includes Game Boy functions (like moving sprites). |
| `UINT8 player_x = 80;` | Sets the player's starting X position (left-right). |
| `UINT8 player_y = 72;` | Sets the player's starting Y position (up-down). |
| `void move_player(UINT8 x, UINT8 y)` | Moves the player to the given position. |
| `set_sprite_data(0, 1, player);` | Loads the sprite image into memory. |
| `set_sprite_tile(0, 0);` | Assigns the sprite to ID 0. |
| `SHOW_SPRITES;` | Displays the sprite on the screen. |
| `joypad() & J_LEFT` | Detects if the **left arrow key** is pressed. |
| `player_x -= 2;` | Moves the player **left** by 2 pixels. |
| `delay(20);` | Adds a small delay to control movement speed. |

---

## **🎨 Step 3: Creating the Player Sprite**
The **player sprite** is the small character we’ll use.  

### **🎨 1️⃣ Create the Sprite Image**
- Open **Aseprite** or **GIMP** (or any pixel art tool).  
- Create a **8x8 pixel image** (Game Boy sprites are 8x8).  
- Draw a simple **character** (like a small smiley face or stick figure).  
- Save it as **`player.png`** inside the `assets` folder.  

### **🛠️ 2️⃣ Convert the Image to Code**
We need to **convert** the image into **Game Boy data**.  
1. Download **Grit (Game Boy Image Converter)**:  
   - [📥 Download Here](https://www.coranac.com/projects/grit/)  
2. Run this command to convert `player.png` to Game Boy format:  
   ```cmd
   grit assets/player.png -fh -ftc
   ```
3. This will generate a **`player_sprite.c`** file.  

---

## **🛠️ Step 4: Compiling the Game**
Now, let’s turn our code into a real Game Boy game! 🎮  

### **💻 1️⃣ Compile the Code**
1. Open **Command Prompt (Windows)** or **Terminal (Mac/Linux)**.  
2. Navigate to your `code` folder:  
   ```cmd
   cd path\to\MyCharacterGame\code
   ```
3. Compile the game using **lcc**:  
   ```cmd
   lcc -o game.gb main.c player_sprite.c
   ```

If no errors appear, you’ve successfully compiled the game! 🎉  

---

## **🕹️ Step 5: Playing the Game on an Emulator**
Now, let’s **test the game**!  

### **📥 1️⃣ Download an Emulator**
If you don’t have an emulator, download one here:  
- [📥 **BGB (Windows)**](https://bgb.bircd.org/)  
- [📥 **SameBoy (Mac/Linux)**](https://sameboy.github.io/)  

### **🎮 2️⃣ Load the Game**
1. Open your **emulator**.  
2. Click **File > Load ROM**.  
3. Select your **`game.gb`** file.  
4. **Press Arrow Keys** to move your character! 🎉  

---

## **🎯 Next Steps!**
✅ We now have a **movable character**! 🎮  
Next, we’ll add:  
- **Backgrounds** 🏡  
- **Enemies** 👾  
- **Collisions** 🚧  