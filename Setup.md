# 🛠️ Setting Up Your Game Boy Color Development Environment 🎮  

Before we start coding, we need to **set up** our tools! Just like building a LEGO set, we need all the right pieces before we can start. 🏗️  

Let’s install everything we need to **create, test, and play our Game Boy Color games!** 🚀  

---

## 🎒 What Do We Need?  

To develop a **Game Boy Color game**, we need these important tools:  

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

### 2️⃣ **RGBDS (Game Boy Color Development Kit)** 👾  
This is our **magic tool** that turns our code into a real Game Boy Color game! 🕹️  

#### ✅ Recommended: **RGBDS (Rednex Game Boy Development System)**  
🖥️ **Download Here**: [RGBDS GitHub Page](https://github.com/gbdev/rgbds)  

#### 📥 How to Install RGBDS  
1. Click the link above and **download the latest version** for your system (Windows, macOS, or Linux).  

    #### 1️⃣ Click this link to go to the **RGBDS GitHub Releases Page**:  ➡️ [RGBDS Releases](https://github.com/gbdev/rgbds/releases)  

    #### 2️⃣ Scroll down to the **"Assets"** section under the latest version.  

    #### 3️⃣ Download the file for your operating system:  
    🔹 **Windows:** `rgbds-<version>-windows.zip`  
    🔹 **macOS:** `rgbds-<version>-macos.tar.gz`  
    🔹 **Linux:** `rgbds-<version>-linux.tar.gz`  

    #### 4️⃣ Extract the downloaded file to your **tools** folder inside your `GBC_Project` folder.  

    #### 5️⃣ Follow the **Adding RGBDS to PATH** steps to use it from the terminal.  


2. **Extract the ZIP file** to a folder on your computer.  
3. Open the folder and find the files:  
   - `rgbasm.exe` (This assembles the code 🏗️)  
   - `rgblink.exe` (This links everything together 🔗)  
   - `rgbfix.exe` (This finalizes the game 📦)  

🚀 **RGBDS allows us to write Assembly Language for the Game Boy Color!**  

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
We will use the **Command Prompt (Windows)** or **Terminal (macOS/Linux)** to convert our code into a Game Boy Color game.  

#### 📥 How to Open Command Prompt  
🖥️ **For Windows**:  
1. Press `Windows Key + R` on your keyboard.  
2. Type `cmd` and press Enter.  

🖥️ **For macOS/Linux**:  
1. Press `Ctrl + Alt + T` or search for "Terminal".  

---

## 🚀 Step-by-Step Setup  

### ✅ **Step 1: Organizing Our Project Folder 📁**  
Let’s create a special folder where all our files will go!  

1. Open your computer’s **File Explorer** 📂.  
2. Create a new folder called **"GBC_Project"**.  
3. Inside **GBC_Project**, create these folders:  
   - `code` 📝 (For storing our assembly code)  
   - `build` 🏗️ (For storing our compiled game files)  
   - `tools` 🛠️ (For storing RGBDS and other tools)  

Now, we have a nice and **organized workspace** for making our Game Boy Color game! 🎉  

---

### ✅ **Step 2: Installing RGBDS & Adding It to PATH 🔗**  
To make our life easier, let’s add **RGBDS** to our system’s **PATH** so we can use it from anywhere!  

#### 🖥️ **For Windows Users**  
1. Click **Start Menu** and search for `Environment Variables`.  
2. Click on `Edit the system environment variables`.  
3. Under the `Advanced` tab, click `Environment Variables`.  
4. Find the `Path` variable under `System Variables` and click `Edit`.  
5. Click `New` and **add the path where you extracted RGBDS** (e.g., `C:\Users\YourName\GBC_Project\tools\RGBDS`).  
6. Click `OK`, then restart your computer.  

#### 🖥️ **For macOS/Linux Users**  
1. Open **Terminal**.  
2. Type this command:  
   ```bash
   export PATH=$PATH:/home/yourname/GBC_Project/tools/RGBDS
   ```  
3. Press `Enter`. Now you can use RGBDS from anywhere! 🚀  

---

### ✅ **Step 3: Testing If Everything Works!** 🎉  

Before we move on, let’s **check if everything is installed correctly**.  

1. Open **Command Prompt (Windows)** or **Terminal (Mac/Linux)**.  
2. Type the following command and press Enter:  
   ```bash
   rgbasm --version
   ```  
3. If it shows a version number, **RGBDS is installed correctly!** 🎉  

Next, let’s check if BGB works:  
1. Open the `bgb.exe` file.  
2. If a window appears with a Game Boy Color screen, **it works!** 🎮  

