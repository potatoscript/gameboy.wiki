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

### The Language: **Assembly Language** 💻

For Game Boy Color programming, we use **assembly language**. You may have heard of programming languages like **Python** 🐍 or **Java** ☕ before, but assembly language is a little different!

#### 🧐 What is Assembly Language?

Assembly language is a **low-level programming language**. It’s very close to the machine language that the computer or game console can understand. In fact, assembly language is translated into machine code, which the Game Boy Color can directly run.

**Why use assembly language for Game Boy Color games?**  
- **Speed:** Assembly is fast and efficient, which is very important because the Game Boy Color doesn’t have a super-powerful processor like modern computers.
- **Control:** It gives us complete control over what happens in the game. We can directly tell the Game Boy how to display things on the screen, move objects, and make sounds.

However, assembly language is also a bit tricky because you have to tell the computer exactly what to do step-by-step.

---

### 🧩 Parts of Assembly Language

Assembly language has instructions that are very **simple**. Here are some examples of what these instructions do:

- **LD A, 02h**: This instruction loads the value `02h` (which means 2 in hex) into the `A` register. It’s like telling the computer, “Put the number 2 into box A.”
  
- **JP Start**: This tells the Game Boy to **jump** to the part of the code called **Start**. It’s like saying, “Go to the section where the game begins.”

- **CALL $0004**: This tells the Game Boy to call a special function at address `$0004`. It's like saying, “Hey Game Boy, do something special at this location.”

These instructions are all part of the **Game Boy Color’s CPU**, which understands a very simple language. When we write in assembly, we give it clear instructions that tell the system what to do!

---

### 🧰 Why Use RGBDS?

**RGBDS** is a set of tools that helps us turn our assembly language code into a real Game Boy Color game that we can play on the console or in an emulator. It’s like using a translator to turn your story written in one language into a language the Game Boy can understand.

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

```assembly
SECTION "Main", ROM0[$100]
  JP Start

Start:
  LD A, 02h
  CALL $0004
  LD HL, Message
  LD DE, $C000
  CALL $0934

Loop:
  JR Loop

Message:
  DB "Hello", 0
```

### 2. **What Did This Code Do?** 🤔

- The first part, `SECTION "Main", ROM0[$100]`, tells the Game Boy Color to start the game at a certain place in memory.
- The `LD A, 02h` and `CALL $0004` part makes sure the screen works.
- The `LD HL, Message` and `LD DE, $C000` part tells the Game Boy Color to display a message.
- The `Message:` part stores the text "Hello" that will show up on the screen when you run the game.
- The `Loop:` part just keeps the game running forever so you can see the message.

---

## ⚙️ Step 3: Turning the Code Into a Real Game 🔧

Now that we’ve written the code, we need to turn it into something that the Game Boy Color can understand!

1. Save the file with a `.asm` extension, like `hello.asm`.
2. Open **Command Prompt** or **Terminal** (on macOS/Linux) and navigate to the folder where you saved your `.asm` file.
3. Type the following command to turn the code into a real Game Boy Color file:

```bash
rgbasm -o hello.obj hello.asm
rgblink -o hello.gb hello.obj
rgbfix -v -p 0 hello.gb
```

- `rgbasm` turns the code into something the Game Boy Color can understand.
- `rgblink` combines the files together to make the game.
- `rgbfix` adds the final touches so we can play the game on the real Game Boy Color.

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
- Write a basic Game Boy Color program to display text.
- Test your game in an emulator.
