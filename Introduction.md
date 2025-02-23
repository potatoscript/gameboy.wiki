# 🎮 Introduction to Game Boy Color Programming 🎮

In this tutorial, we’re going to learn how to create our very own **Game Boy Color** game! 🕹️ We will create a shooting game where you control a character that shoots enemies. By the end of the tutorial, you’ll know how to make your game work on the real Game Boy Color! 🌟

---

## 🖥️ What is the Game Boy Color? 📱

The **Game Boy Color** is a handheld gaming console that was released in 1998. It's like a little computer inside a small box that lets you play video games. 🎮

![Game Boy Color](https://upload.wikimedia.org/wikipedia/commons/1/1d/Gameboy_Colour_GBC.png)

**Did you know?** The Game Boy Color had 56 colors on the screen! 🌈

---

## 🛠️ What Do We Need? 🛠️

To make a game for the Game Boy Color, we need a few tools, just like how you need tools to build a toy or a house. 🧰 Here are the tools we will use:

1. **Text Editor (like Notepad++)** 📝  
   This is where we write our code (instructions that tell the game what to do).
   
2. **RGBDS (A Game Boy Color Game Maker)** 👾  
   This is a special program that helps us turn our code into a real Game Boy Color game that we can play on the console.

3. **BGB Emulator** 🎮  
   This is a tool that lets us play our game on the computer to test it, before putting it on the Game Boy Color.

4. **Game Boy Color** 🎮 (Optional for testing your game on the real device)  
   Of course, if you have one, the Game Boy Color will let you play the game you create!

---

## 🔤 What Programming Language Are We Using? 🖥️

### The Language: **C Language** 💻

For Game Boy Color programming, we will use **C language**. You may have heard of programming languages like **Python** 🐍 or **Java** ☕ before, but C is widely used for programming games on the Game Boy Color.

#### 🧐 What is C Language?

C is a **high-level programming language** that is very popular for embedded systems, like the Game Boy Color. It’s a great choice because it's easier to write and understand than low-level languages like Assembly. C also gives us control over the hardware, while letting us write code more efficiently.

**Why use C language for Game Boy Color games?**  
- **Familiarity:** C is easier to learn and use compared to Assembly.
- **Efficiency:** C allows us to write efficient code that works well on the Game Boy Color, even though it doesn’t have a super-powerful processor.
- **Portability:** C code can be easily compiled and used on different platforms.

---

### 🧩 Parts of C Code for Game Boy Color

C language instructions are much more straightforward. Here’s an example of what a simple game code might look like:

```c
#include <gb/gb.h>    // Include the Game Boy library

void main() {
    // Set up the screen
    DISPLAY_ON;

    // Create a simple loop that runs the game
    while(1) {
        // Wait for input
        if(joypad() & J_A) {
            // Do something when the 'A' button is pressed
        }

        // Wait for the next frame
        delay(100);
    }
}
```

Here’s what each part does:
- **`#include <gb/gb.h>`**: Includes the Game Boy library that helps us access the Game Boy hardware.
- **`DISPLAY_ON`**: Turns on the display.
- **`while(1)`**: Starts an infinite loop that will keep the game running.
- **`joypad()`**: Checks for button presses (e.g., A, B, Start).
- **`delay(100)`**: Pauses the game for a short time to make it run at the right speed.

---

### 🧰 Why Use RGBDS? 

**RGBDS** is a set of tools that helps us turn our C code into a real Game Boy Color game that we can play on the console or in an emulator. It’s like using a translator to turn your C code into something the Game Boy Color can understand.

---

## 🚀 Step 1: Setting Up Your Tools 🛠️

Before we start making our game, let’s set up everything we need.

### 1. **Install a Text Editor** 📝

First, you need a text editor where we can write our game code. You can use **Notepad++**, which is a free and easy-to-use text editor.

1. Go to [Notepad++ Website](https://notepad-plus-plus.org/downloads/).
2. Download and install Notepad++.

Once it's installed, you can use it to create and save your game code files. 📄

### 2. **Install RGBDS** 👾

Next, we need to install **RGBDS**, a tool that helps us turn our code into a real Game Boy Color game!

1. Go to the [RGBDS GitHub page](https://github.com/gbdev/rgbds).
2. Download the latest version of RGBDS for your computer (Windows, macOS, or Linux).
3. Install it and make sure it’s ready to use! ⚙️

Now we’re ready to create games! 🕹️

### 3. **Install BGB Emulator** 🎮

Finally, we need an emulator to test our game on the computer before putting it on the Game Boy Color.

1. Go to [BGB Emulator Website](https://bgb.bircd.org/).
2. Download the emulator for your computer.
3. Install it and open it up.

---

## 📝 Step 2: Writing Our First Game Code 🖥️

Now that we have everything set up, let’s write some simple game code! This is where the fun begins! 🎉

### 1. **Create a New File** 📝

Open **Notepad++** and create a new file. Let’s write a very simple "Hello World" for Game Boy Color. This code will just display "Hello" on the screen when the game starts.

Type the following code in your text editor:

```c
#include <gb/gb.h>    // Include the Game Boy library

void main() {
    DISPLAY_ON;    // Turn on the screen

    // Display "Hello" on the screen
    printf("Hello");

    while(1) {
        // Game loop
        wait_vbl_done();
    }
}
```

### 2. **What Did This Code Do?** 🤔

- The **`#include <gb/gb.h>`** includes the necessary Game Boy Color functions.
- **`DISPLAY_ON`** turns on the display so we can see things on the screen.
- **`printf("Hello")`** outputs the message "Hello" on the screen.
- The **`while(1)`** keeps the game running in an infinite loop.

---

## ⚙️ Step 3: Turning the Code Into a Real Game 🔧

Now that we’ve written the code, we need to turn it into something that the Game Boy Color can understand!

1. Save the file with a `.c` extension, like `hello.c`.
2. Open **Command Prompt** or **Terminal** (on macOS/Linux) and navigate to the folder where you saved your `.c` file.
3. Type the following command to turn the code into a real Game Boy Color file:

```bash
rgbcc hello.c -o hello.gb
```

- **`rgbcc`** compiles the C code into a Game Boy Color file.
- **`hello.gb`** is the output file that we can play on the Game Boy Color.

---

## 🎮 Step 4: Testing the Game in the Emulator 🧪

We now have a `.gb` file! This is the file we’ll play on the Game Boy Color. Let’s test it on the computer before using the real Game Boy Color.

1. Open the **BGB Emulator**.
2. In BGB, click **File** > **Open** and select the `hello.gb` file you just made.
3. You should see your message "Hello" on the screen! 🎉

---

## 🏁 What’s Next? 🌟

Great job! You just wrote your very first Game Boy Color game! 🎮 Now you can start adding more features like player characters, enemies, and shooting, just like in our shooting game! 💥

In the next tutorial, we’ll learn how to move your player character around the screen. Stay tuned! 🎉

---

### 🎉 Congratulations! You Did It! 🎉

You now know how to:

- Set up the tools for making a Game Boy Color game.
- Write a basic Game Boy Color program in C to display text.
- Test your game in an emulator.

