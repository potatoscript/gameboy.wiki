# **Tutorial 02: Creating `make.bat` to Compile & First Game (Smileface) 🎮😃**  

In this tutorial, we’ll **write our first Game Boy program**, create a **sprite (smile face)** using **GB Tile Designer (GBTD)**, and compile it using a **batch script (`make.bat`)**. By the end, you’ll be able to run your first game on the BGB emulator! 🚀  

---

## **1️⃣ Creating a Batch Script (`make.bat`) for Compilation 🛠️**  

### **Why Do We Need a Batch File? 🤔**  
A batch file (`.bat`) allows us to **automate** the compilation process with just one double-click. Instead of typing commands in the terminal every time, we create a file that does it for us!  

### **Steps to Create `make.bat`**  
1. Open **Notepad** 📝.  
2. Copy and paste the following code:  

   ```batch
   @echo off
   lcc -o game.gb main.c
   pause
   ```
   
3. Click **File → Save As…** 💾  
4. Choose **"All Files"** as the file type.  
5. Name the file **`make.bat`** and save it in the same folder as your `main.c` file.  

### **Explanation of `make.bat`**  
| Code | Explanation |
|------|------------|
| `@echo off` | Hides command execution details for a cleaner look. |
| `lcc -o game.gb main.c` | Uses **GBDK’s compiler (`lcc`)** to compile `main.c` and output a Game Boy ROM file named `game.gb`. |
| `pause` | Keeps the command window open so you can see any errors or success messages. |

---

## **2️⃣ Creating a Smile Face Sprite Using GB Tile Designer (GBTD) 🎨**  

Before we write the game code, we need a **sprite** (a graphical object in the game).  

### **Steps to Create a Smile Face Tile**  
1. **Open GB Tile Designer (`gbtd.exe`)**.  
2. **Create a New Tile File**:  
   - Click **File → New**.  
   - Set **Tile Size** to **8x8 pixels** (Game Boy standard).  
   - Set **Number of Tiles** to **2** (one for smile, one for blank).  
3. **Draw the Smile Face**:  
   - Use the **pencil tool 🖊️** to draw a simple smiley face.  
   - Click **Tile 2** and leave it blank (for switching animation).  
4. **Save the Tile Data**:  
   - Click **File → Save As…**, name it **`smileface.gbr`**.  
   - Click **Export → Export as C**.  
   - Save as **`smileface.c`** in the same folder as `main.c`.  
   
---

## **3️⃣ Writing the First Game (Smileface) 👾**  

### **Creating `main.c`**
Now let’s write the game code! Create a new file `main.c` in the same folder as `make.bat` and copy this:  

```c
#include <gb/gb.h>
#include <stdio.h>
#include "smileface.c"

void main()
{
    UINT8 currentspriteindex = 0;

    set_sprite_data(0, 2, TileLabel);
    set_sprite_tile(0, 1);
    move_sprite(0, 88, 78);
    SHOW_SPRITES;

    while (1)
    {
        if (currentspriteindex == 0)
        {
            currentspriteindex = 1;
        }
        else
        {
            currentspriteindex = 0;
        }
        set_sprite_tile(0, currentspriteindex);
        delay(1000);
    }
}
```

### **Deep Explanation of Every Line**
| Code | Explanation |
|------|------------|
| `#include <gb/gb.h>` | Includes the **GBDK library**, which provides Game Boy programming functions. |
| `#include <stdio.h>` | Includes the standard **input/output library**, mainly used for debugging. |
| `#include "smileface.c"` | Loads the **smile face sprite data** we created with GBTD. |
| `void main()` | The main function where our game starts. |
| `UINT8 currentspriteindex = 0;` | Creates a variable to keep track of which sprite is currently displayed. `UINT8` means an **8-bit unsigned integer** (0-255). |
| `set_sprite_data(0, 2, TileLabel);` | Loads **2 tiles** from `smileface.c` into the Game Boy’s memory. |
| `set_sprite_tile(0, 1);` | Sets **sprite 0** to use the first tile (smile face). |
| `move_sprite(0, 88, 78);` | Moves **sprite 0** to **(88,78)** on the screen. |
| `SHOW_SPRITES;` | Makes the sprite visible on the screen. |
| `while (1) { ... }` | A **loop that runs forever**, updating the sprite every second. |
| `if (currentspriteindex == 0) { currentspriteindex = 1; } else { currentspriteindex = 0; }` | Flips between the smile face and blank tile every second. |
| `set_sprite_tile(0, currentspriteindex);` | Updates the sprite to show the selected tile. |
| `delay(1000);` | Waits **1 second** before switching the sprite. |

---

## **4️⃣ Compiling and Running the Game 🚀**  

### **Compile the Game**  
1. Double-click **`make.bat`**.  
2. If successful, you’ll see **`game.gb`** in your folder.  

### **Run the Game in BGB Emulator**  
1. Open **BGB Emulator (`bgb.exe`)**.  
2. Drag and drop `game.gb` into the emulator window.  
3. 🎮 **Your smile face should appear and blink every second!** 😃  



---
---

# 🎯 **First Game: Your First Screen (Using C)**  

Now that we have set up our tools, it's time to **make your first Game Boy Color game!** 🚀  

This tutorial will guide you through:  
👉 Writing your first Game Boy **C program** 📄  
👉 Displaying text on the screen ✍️  
👉 Running your game on an emulator 🎮  

Let's go! 💪  

---

## **🖥️ 1⃣ Creating a New Project Folder**  
First, **create a new folder** for your game. You can name it something like `MyFirstGame`.  

Inside the folder, create a new file called **`main.c`**. This is where we'll write our code!  

---

## **💻 2⃣ Writing the Game Code**  

Copy and paste the following **C code** into `main.c`:  

```c
#include <gb/gb.h>
#include <stdio.h>

void main() {
    printf("HELLO, GAME BOY!\n");
    
    while(1) {
        wait_vbl_done(); // Keeps the program running
    }
}
```

### **🔍 Explanation of the Code**  
| Code Line | Meaning |
|-----------|---------|
| `#include <gb/gb.h>` | Includes the Game Boy development library. |
| `#include <stdio.h>` | Includes standard input/output functions (like `printf`). |
| `void main() {}` | The main function where the program starts. |
| `printf("HELLO, GAME BOY!\n");` | Displays text on the screen. |
| `while(1) { wait_vbl_done(); }` | An infinite loop that keeps the game running. |

---

## **🛠️ 3⃣ Compiling the Code**  

Now, let’s **convert** our `main.c` file into a Game Boy game! 🎮  

### **💻 Run These Commands**  

If you’re using **Windows (Command Prompt)**, open your `MyFirstGame` folder and run:  
```cmd
lcc -o game.gb main.c
```

For **Mac/Linux (Terminal)**, run:  
```bash
lcc -o game.gb main.c
```

---

## **🕹️ 4⃣ Playing the Game on an Emulator**  
Now that we have created `game.gb`, let’s play it! 🎉  

### **1⃣ Open Your Emulator**
If you don’t have an emulator yet, download **BGB** (Windows) or **SameBoy** (Mac/Linux).  

- [💽 Download BGB Emulator](https://bgb.bircd.org/) (Windows)  
- [💽 Download SameBoy Emulator](https://sameboy.github.io/) (Mac/Linux)  

### **2⃣ Load the Game File**  
1⃣ Open your emulator  
2⃣ Click `File > Load ROM`  
3⃣ Select your `game.gb` file  
4⃣ 🎉 You should see `"HELLO, GAME BOY!"` on the screen!  

---

## **🎯 Next Steps!**  
Now that you can display text, we will:  
👉 Draw sprites 🎨  
👉 Make a moving character 🎮  
👉 Add bullets and shooting! 🔫  

Let’s go! 🚀

