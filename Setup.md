# **Tutorial 01: Setting Up Your Game Boy Color Development Environment** 🎮✨  

This guide will walk you through setting up your Game Boy Color (GBC) development environment step by step. Even if you're a beginner, you'll be able to follow along! 🏫🔰  

---

## **1️⃣ Install GBDK (Game Boy Development Kit) 🛠️**  
GBDK is a toolset that lets you write programs for the Game Boy using C.  

### **📥 Download and Install GBDK**  
1. Go to the official **GBDK download page**:  
   👉 [https://sourceforge.net/projects/gbdk/](https://sourceforge.net/projects/gbdk/)  
2. Click **Download Latest Version** 📥  
3. Extract the downloaded ZIP file to a folder on your computer.  
4. Inside the extracted folder, find the `bin`, `include`, and `lib` folders.  

### **🔧 Set Up Environment Variables (Windows)**  
To use GBDK from the command line, we need to set environment variables:  
1. Open **File Explorer** 📁 and copy the path where you extracted GBDK (e.g., `C:\gbdk`).  
2. Open the **Start Menu** and search for **Environment Variables** ⚙️.  
3. Click **Edit the system environment variables**.  
4. In the **System Properties** window, click **Environment Variables**.  
5. Under **System Variables**, find **Path**, select it, and click **Edit**.  
6. Click **New** and paste the path to the `bin` folder inside GBDK (e.g., `C:\gbdk\bin`).  
7. Click **OK** and restart your computer 🔄.  

### **🛠️ Test GBDK Installation**  
1. Open **Command Prompt** (Windows Key + R → type `cmd` → Enter).  
2. Type `lcc -v` and press Enter.  
3. If GBDK is installed correctly, it will display version information. ✅  

---

## **2️⃣ Install BGB Emulator (To Run Your Game) 🕹️**  
BGB is an emulator that allows you to test your Game Boy games.  

### **📥 Download and Install BGB**  
1. Go to the **BGB download page**:  
   👉 [https://bgb.bircd.org/](https://bgb.bircd.org/)  
2. Click **Download** 📥 and extract the ZIP file.  
3. Open the `bgb.exe` file to start the emulator. 🎮  

You’ll use BGB to test your Game Boy games after compiling them! 🚀  

---

## **3️⃣ Install GB Tile Designer (GBTD) 🎨**  
GBTD lets you create graphics (sprites and tiles) for your Game Boy games.  

### **📥 Download and Install GBTD**  
1. Go to the **GBTD download page**:  
   👉 [https://www.devrs.com/gb/hmgd/gbtd.html](https://www.devrs.com/gb/hmgd/gbtd.html)  
2. Download and extract the ZIP file.  
3. Open `gbtd.exe` to start designing your sprites! ✨  




---

# 🛠️ Setting Up Your Game Boy Color Development Environment 🎮  

Before we start coding, we need to **set up** our tools! Just like building a LEGO set, we need all the right pieces before we can start. 🏗️  

Let’s install everything we need to **create, test, and play our Game Boy Color games in C!** 🚀  

---

## 🎒 What Do We Need?  

To develop a **Game Boy Color game in C**, we need these important tools:  

### 1️⃣ **A Text Editor** 📝  
A text editor is where we **write our game code**. Think of it as your **notebook** where you write instructions for the Game Boy.  

#### ✅ Recommended: **Notepad++**  
🖥️ **Download Here**: [Notepad++ Official Site](https://notepad-plus-plus.org/downloads/)  

#### 📥 How to Install Notepad++  
1. Click the download link above.  
2. Choose the **latest version** and download it.  
3. Open the downloaded file and **follow the installation steps**.  
4. Once installed, open Notepad++! 🎉  

🔹 **Why Notepad++?**  
✅ It highlights code ✨ (makes it easy to read).  
✅ It's free and lightweight.  

📝 **Alternative:** You can also use **VS Code** or any other code editor!  

---

### 2️⃣ **GBDK (Game Boy Development Kit) with RGBDS** 👾  
This is our **magic tool** that turns our C code into a real Game Boy Color game! 🕹️  

#### ✅ Recommended: **GBDK + RGBDS**  
🖥️ **Download Here**: [GBDK SourceForge Page](https://sourceforge.net/projects/gbdk/)  

#### 📥 How to Install GBDK (with RGBDS)  
1. Click the link above and download the latest version of **GBDK** for your system (Windows, macOS, or Linux).  
2. Extract the downloaded file to a folder of your choice (e.g., `C:\GBDK` on Windows or `/home/yourname/GBDK` on Linux/Mac).  
3. Inside the `bin` folder, you’ll find:  
   - `lcc.exe` (the C compiler for Game Boy development)  
   - `rgbasm.exe` (the assembler from RGBDS)  
   - `rgblink.exe` (the linker)  
   - `rgbfix.exe` (the finalizer)  

🚀 **GBDK allows us to write C code for the Game Boy Color!**  

---

### 3️⃣ **BGB Emulator (To Test Our Game)** 🎮  
An **emulator** lets us **run and test our Game Boy Color game** on a computer! 🖥️  

#### ✅ Recommended: **BGB Emulator**  
🖥️ **Download Here**: [BGB Emulator Website](https://bgb.bircd.org/)  

#### 📥 How to Install BGB  
1. Click the link above and download BGB.  
2. Extract the ZIP file.  
3. Open the `bgb.exe` file to launch the emulator! 🎉  

💡 **Why BGB?**  
✅ It runs Game Boy Color games smoothly!  
✅ It has debugging tools to help us fix problems.  

---

### 4️⃣ **Command Prompt (For Running Our Code)** 🖥️  
We will use the **Command Prompt (Windows)** or **Terminal (macOS/Linux)** to compile and run our code.  

#### 📥 How to Open Command Prompt  
🖥️ **For Windows**:  
1. Press `Windows Key + R` on your keyboard.  
2. Type `cmd` and press Enter.  

🖥️ **For macOS/Linux**:  
1. Press `Ctrl + Alt + T` or search for "Terminal".  

---

### 5⃣ **Gameboy Tile Designer** 🖥️  
1. Install and download it from https://www.devrs.com/gb/hmgd/gbtd.html

---

## 🚀 Step-by-Step Setup  

### ✅ **Step 1: Organizing Our Project Folder 📁**  
Let’s create a special folder where all our files will go!  

1. Open your computer’s **File Explorer** 📂.  
2. Create a new folder called **"GBC_Project"**.  
3. Inside **GBC_Project**, create these folders:  
   - `code` 📝 (For storing our C code)  
   - `build` 🏗️ (For storing our compiled game files)  
   - `tools` 🛠️ (For storing GBDK)  

Now, we have a nice and **organized workspace** for making our Game Boy Color game! 🎉  

---

### ✅ **Step 2: Installing GBDK & Adding It to PATH 🔗**  
To make our life easier, let’s add **GBDK** to our system’s **PATH** so we can use it from anywhere!  

#### 🖥️ **For Windows Users**  
1. Click **Start Menu** and search for `Environment Variables`.  
2. Click on `Edit the system environment variables`.  
3. Under the `Advanced` tab, click `Environment Variables`.  
4. Find the `Path` variable under `System Variables` and click `Edit`.  
5. Click `New` and **add the path where you extracted GBDK** (e.g., `C:\GBDK\bin`).  
6. Click `OK`, then restart your computer.  

#### 🖥️ **For macOS/Linux Users**  
1. Open **Terminal**.  
2. Type this command:  
   ```bash
   export PATH=$PATH:/home/yourname/GBDK/bin
   ```  
3. Press `Enter`. Now you can use GBDK from anywhere! 🚀  

---

### ✅ **Step 3: Testing If Everything Works!** 🎉  

Before we move on, let’s **check if everything is installed correctly**.  

1. Open **Command Prompt (Windows)** or **Terminal (Mac/Linux)**.  
2. Type the following command and press Enter:  
   ```bash
   lcc -v
   ```  
3. If it shows a version number, **GBDK is installed correctly!** 🎉  

Next, let’s check if BGB works:  
1. Open the `bgb.exe` file.  
2. If a window appears with a Game Boy Color screen, **it works!** 🎮  

