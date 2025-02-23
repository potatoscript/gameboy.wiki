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

