# 🎯 **First Game: Your First Screen**  

Now that we have set up our tools, it's time to **make your first Game Boy Color game!** 🚀  

This tutorial will guide you through:  
✅ Writing your first Game Boy assembly program 📜  
✅ Displaying text on the screen ✍️  
✅ Running your game on an emulator 🎮  

Let's go! 💪  

---

## **📜 Writing Your First Game Boy Program**  

### **1️⃣ Creating a New Project Folder**  
First, **create a new folder** for your game. You can name it something like `MyFirstGame`.  

Inside the folder, create a new file called **`main.asm`**. This is where we'll write our code!  

---

## **🖥️ 2️⃣ Writing the Game Code**  

Copy and paste the following **fixed** code into `main.asm`:  

```assembly
; 📌 Game Boy Program - Displays Text on Screen

SECTION "Header", ROM0[$100]
    nop               ; No operation (required for startup)
    jp Start          ; Jump to the start of our program

SECTION "Main", ROM0[$150]
Start:
    ld a, 0x01        ; Load value 0x01 into register A (turns on the LCD)
    ld [rLCDC], a     ; Store A into LCD control register

    ld hl, Text       ; Load the address of the text into HL
    ld de, $9800      ; Load VRAM tilemap address into DE
    call PrintText    ; Call the PrintText function

    jp .loop          ; Jump to infinite loop to keep the game running

.loop:
    jp .loop          ; Infinite loop (prevents the game from crashing)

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

### **🔍 Explanation of the Code**
| Code Line | Meaning |
|-----------|---------|
| `SECTION "Header", ROM0[$100]` | This defines the **Game Boy's startup area** (Required for all Game Boy programs). |
| `jp Start` | Jumps to the main program code. |
| `ld a, 0x01` | Loads `0x01` (hexadecimal) into register `A` to turn on the screen. |
| `ld hl, Text` | Loads the **text address** into register HL. |
| `ld de, $9800` | This is where we store our text on the screen (VRAM). |
| `call PrintText` | Calls a function that will print the text. |
| `.loop` | A **forever loop** to prevent the game from crashing. |
| `PrintText` | A function that **prints text** letter by letter. |
| `Text: db "HELLO, GAME BOY!", 0` | The actual **text data** that will be displayed on screen. |

---

## **🛠️ 3️⃣ Compiling the Code**  

Now, let’s **convert** our `main.asm` file into a Game Boy game! 🎮  

### **💻 Run These Commands**  

If you’re using **Windows (Command Prompt)**, open your `MyFirstGame` folder and run:  
```cmd
rgbasm -o main.o main.asm
rgblink -o game.gb main.o
rgbfix -v game.gb
```

For **Mac/Linux (Terminal)**, run:  
```bash
rgbasm -o main.o main.asm
rgblink -o game.gb main.o
rgbfix -v game.gb
```

---

## **🕹️ 4️⃣ Playing the Game on an Emulator**  
Now that we have created `game.gb`, let’s play it! 🎉  

### **1️⃣ Open Your Emulator**
If you don’t have an emulator yet, download **BGB** (Windows) or **SameBoy** (Mac/Linux).  

- [📥 Download BGB Emulator](https://bgb.bircd.org/) (Windows)  
- [📥 Download SameBoy Emulator](https://sameboy.github.io/) (Mac/Linux)  

### **2️⃣ Load the Game File**
1️⃣ Open your emulator  
2️⃣ Click `File > Load ROM`  
3️⃣ Select your `game.gb` file  
4️⃣ 🎉 You should see `"HELLO, GAME BOY!"` on the screen!  

---

## **🎯 Next Steps!**
Now that you can display text, we will:  
✅ Draw sprites 🎨  
✅ Make a moving character 🎮  
✅ Add bullets and shooting! 🔫  

Let’s go! 🚀