# 🎮 First Game: Your First Screen 🚀  

Now that we've set up our development environment, it's time to **create our first Game Boy Color program!** 🕹️  

Our goal in this section is simple: **Display text on the Game Boy Color screen.** 📺✨  

---

## 🏗️ What Are We Going to Do?  

1️⃣ Create a **new project** and write some **assembly code**.  
2️⃣ Use **RGBDS** to **convert** our code into a Game Boy Color ROM file.  
3️⃣ Run it in the **BGB emulator** to see our text on the screen! 🎉  

By the end, you'll see something like this on your Game Boy screen:  

```
HELLO, GAME BOY!
```

---

## 📁 Setting Up the Project  

Before writing code, let's **organize our files**.  

🔹 Open your `GBC_Project` folder.  
🔹 Inside the `code` folder, **create a new file** called **`main.asm`**.  

📌 **File Structure:**  
```
GBC_Project
 ├── code
 │    ├── main.asm  👈 (This is where we'll write our code!)
 ├── build
 ├── tools
```

---

## ✍️ Writing Your First Code in Assembly  

Let's write our **first Game Boy Color program!** ✨  

📌 **Open `main.asm` in your text editor (Notepad++, VS Code, etc.)** and type the following:  

```assembly
SECTION "Header", ROM0[$100]
    nop
    jp Start

SECTION "Main", ROM0[$150]
Start:
    ld a, 0x01         ; Load value into A (hex format)
    ld [rLCDC], a      ; Turn on LCD display

    ld hl, Text       ; Load address of the text
    ld de, $9800      ; Load tilemap location in VRAM
    call PrintText    ; Call the PrintText function

    jp .loop          ; Jump to infinite loop

.loop:
    jp .loop          ; Stay here forever (prevents crashing)

PrintText:
    ld a, [hl]        ; Load character from Text
    cp 0              ; Check if it's the end of the text
    ret z             ; If yes, return
    ld [de], a        ; Copy character to screen memory
    inc hl            ; Move to the next character
    inc de            ; Move to the next screen position
    jp PrintText      ; Repeat for next character

Text:
    db "HELLO, GAME BOY!", 0  ; Our text, ending with 0

```

---

## 🔍 **Code Breakdown (Step-by-Step)**  

📌 **Game Boy Memory and Registers**  
- `$100` is where the Game Boy starts running the program.  
- `$150` is where we put our actual game code.  

📌 **Turning On the Screen**  
- `ld a, $01` → Loads the value `$01` (Game Boy Color mode) into register `A`.  
- `ld [rLCDC], a` → Sends that value to `rLCDC`, which turns on the Game Boy screen.  

📌 **Printing Text on Screen**  
- We **load the text into memory** using `Text: db "HELLO, GAME BOY!", 0`.  
- The `PrintText` function **copies each letter** from our text into the Game Boy's **VRAM** (video memory).  
- `$9800` is where we put text on the screen.  

📌 **Infinite Loop**  
- `jp $` keeps the game running forever (so it doesn’t crash).  

---

## ⚙️ Compiling and Running the Code  

Now that we have our code, we need to **turn it into a Game Boy Color ROM** and **run it in the emulator**! 🎮  

### ✅ **Step 1: Open Command Prompt or Terminal**  
1. Go to your `code` folder in Command Prompt:  
   ```bash
   cd path/to/GBC_Project/code
   ```  

### ✅ **Step 2: Assemble the Code**
2. Run this command to **assemble** the code:  
   ```bash
   rgbasm -o main.o main.asm
   ```  
   🔹 This creates an **object file** (`main.o`).  

### ✅ **Step 3: Link the Object File**  
3. Link it into a **Game Boy ROM** file:  
   ```bash
   rgblink -o ../build/game.gb main.o
   ```  
   🔹 This creates `game.gb` in the `build` folder! 🎉  

### ✅ **Step 4: Fix the ROM Header**
4. Run this command to finalize the ROM:  
   ```bash
   rgbfix -v ../build/game.gb
   ```  

### ✅ **Step 5: Run the Game in BGB Emulator!**  
5. Open **BGB Emulator** and **drag-and-drop `game.gb` into it!**  

🎉 **You should see "HELLO, GAME BOY!" on the screen!** 🎉  

