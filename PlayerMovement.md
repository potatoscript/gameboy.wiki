# 📘 **Creating a Simple Moving Sprite Game**  

## 🖌 **Creating a Sprite (Smiley Face) in GB Tile Designer**  

Now, let's create a simple smiley face sprite. 😃  

1️⃣ Open **GB Tile Designer (GBTD)**.  
2️⃣ Click **File → New**, and set the **tile size to 8x8 pixels**.  
3️⃣ Use the drawing tools to create a smiley face.  
4️⃣ Click **File → Save As**, and save it as `smileface.c`.  

🎉 Now we have our sprite ready for use in our game!  

---

## 📝 **Writing the Game Code**  

Let's write the C code for our game. Open a text editor and create a new file named **main.c**, then paste the following code:  

```c
#include <gb/gb.h>
#include <stdio.h>
#include "smileface.c"

void main()
{
    UINT8 currentspriteindex = 0;

    set_sprite_data(0, 2, TileLabel);  // Load sprite data
    set_sprite_tile(0, 0);             // Set initial sprite tile
    move_sprite(0, 88, 78);            // Position sprite at (88,78)
    SHOW_SPRITES;                      // Show the sprite on screen

    while (1)
    {
        switch (joypad())  // Check for button presses
        {
        case J_LEFT:
            scroll_sprite(0, -5, 0); // Move left
            break;
        case J_RIGHT:
            scroll_sprite(0, 5, 0); // Move right
            break;
        case J_UP:
            scroll_sprite(0, 0, -5); // Move up
            break;
        case J_DOWN:
            scroll_sprite(0, 0, 5); // Move down
            break;
        }

        // Toggle sprite animation
        if (currentspriteindex == 0)
        {
            currentspriteindex = 1;
        }
        else
        {
            currentspriteindex = 0;
        }
        set_sprite_tile(0, currentspriteindex);
        delay(100);  // Slow down the movement
    }
}
```

### 🔍 **Code Explanation**
- `#include <gb/gb.h>` → Includes the Game Boy development library.  
- `set_sprite_data(0, 2, TileLabel);` → Loads sprite data into memory.  
- `move_sprite(0, 88, 78);` → Places the sprite at **(88, 78)** on the screen.  
- `SHOW_SPRITES;` → Makes the sprite visible.  
- `joypad()` → Detects which button is pressed.  
- `scroll_sprite()` → Moves the sprite in different directions.  
- `delay(100);` → Adds a small delay to slow down movement.  

---

## 🏗 **Compiling the Game**  

Now we need to convert our C code into a Game Boy ROM (`.gb` file).  

1️⃣ Open **Notepad** and create a new file named `make.bat`.  
2️⃣ Add the following line to compile the game:  

```bat
@echo off
lcc -o game.gb main.c
pause
```

3️⃣ Save it in the same folder as your `main.c` file.  
4️⃣ Double-click `make.bat` to compile. If successful, you will see `game.gb` in the folder.  

---

## 🎮 **Running the Game on an Emulator**  

1️⃣ Open **BGB Emulator** (`bgb.exe`).  
2️⃣ Drag and drop `game.gb` into the emulator window.  
3️⃣ Use arrow keys **⬅️➡️⬆️⬇️** to move the smiley face!  

