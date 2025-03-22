## 🎶 **Building Interactive Sound on Game Boy** 🎧

### **🎮 Introduction to Game Boy Sound**

The Game Boy has four sound channels that can be used to make sounds:

1. **Square Wave Channels**: These produce a simple "square" wave sound. Great for melodies and sound effects.
2. **Wave Pattern Channel**: Allows you to play custom sound waves, like more complex sound effects.
3. **Noise Channel**: Used for "static" or noise-like sounds, such as explosions.
4. **PCM (Pulse Code Modulation)**: Used for sample-based sounds (less commonly used in Game Boy programming).

#### **Diagram: Game Boy Sound Channels**

```plaintext
+--------------------+
|    Sound System    |
+--------------------+
         |
+--------+--------+--------+--------+
| Square | Wave | Noise | PCM |
+--------+--------+--------+--------+
```

---

### **🔧 Step 1: Setting Up Sound Registers**

Before we can create any sound, we need to **enable the sound system**. The Game Boy’s sound system is controlled using special **memory registers**. These registers tell the system what to do with sound.

In the code provided, we turn on the sound system with these commands:

```c
NR52_REG = 0x80;  // Turns on the sound system
NR50_REG = 0x77;  // Sets the volume for both left and right channels (max volume)
NR51_REG = 0xFF;  // Selects all sound channels for output (stereo)
```

#### **Diagram: Sound System Setup**

```plaintext
+---------------------------+
| Turn On Sound System      |   (NR52_REG = 0x80)
+---------------------------+
            |
+---------------------------+
| Set Volume (Max)          |   (NR50_REG = 0x77)
+---------------------------+
            |
+---------------------------+
| Enable Stereo Output      |   (NR51_REG = 0xFF)
+---------------------------+
```

#### **Explanation:**

- **NR52_REG** turns on the sound system.
- **NR50_REG** controls the volume (max volume here).
- **NR51_REG** sets the output to stereo.

---

### **🎵 Step 2: Loading Background Tiles**

Before starting the sound, we also need to display the **background** using the **tile system** on the Game Boy. This step is about **loading and displaying** background tiles.

We use the following commands:

```c
set_bkg_data(0, 7, backgroundtiles);
set_bkg_tiles(0, 0, 40, 18, background);
```

#### **Diagram: Background Tile Setup**

```plaintext
+-------------------------------+
| Load Background Tiles         |   (set_bkg_data)
+-------------------------------+
           |
+-------------------------------+
| Display Background on Screen   |   (set_bkg_tiles)
+-------------------------------+
```

This sets up the **background tiles** and makes sure that they appear on the screen. This part is more for visuals and helps with the overall game layout.

---

### **🎼 Step 3: Creating Sound Effects**

Now, let's look at the code that **creates the sound**. The Game Boy uses **sound registers** to define sound properties, such as pitch, volume, and wave pattern.

Here’s the part of the code where we create the sound effect:

```c
if (joypad_state)
{
    NR10_REG = 0x16;  // Frequency sweep settings
    NR11_REG = 0x40;  // Wave pattern duty and sound length
    NR12_REG = 0x73;  // Volume envelope settings
    NR13_REG = 0x00;  // Frequency lower byte
    NR14_REG = 0xC3;  // Playback and frequency settings
}
```

#### **Diagram: Sound Effect Setup**

```plaintext
+-------------------------------+
| Frequency Sweep                |  (NR10_REG = 0x16)
+-------------------------------+
           |
+-------------------------------+
| Wave Pattern & Sound Length    |  (NR11_REG = 0x40)
+-------------------------------+
           |
+-------------------------------+
| Volume Envelope                |  (NR12_REG = 0x73)
+-------------------------------+
           |
+-------------------------------+
| Frequency & Playback Control   |  (NR13_REG & NR14_REG)
+-------------------------------+
```

#### **Explanation:**

- **NR10_REG** controls the **sweep effect**, which changes the frequency (pitch) over time.
- **NR11_REG** controls the **wave pattern** and **sound length**.
- **NR12_REG** controls the **volume** of the sound.
- **NR13_REG** and **NR14_REG** define the **frequency** and **playback settings**.

---

### **⏳ Step 4: Adding Timing and Repeating the Sound**

We add a **delay** to control how often the sound plays. The `delay()` function pauses the program for the specified time, giving us a controlled timing for the sound effect.

```c
delay(1000);  // Waits for 1000 milliseconds (1 second)
```

#### **Diagram: Delay Control**

```plaintext
+----------------------------+
| Wait for Specified Time    |  (delay(1000))
+----------------------------+
           |
+----------------------------+
| Play Next Sound or Action  |
+----------------------------+
```

This ensures that we can control how long the sound plays before the next action happens.

---

### **👾 Step 5: Handling Joypad Input to Trigger Sound**

Now, we want the sound to play when the player presses a button. We check the **joypad input** with:

```c
UBYTE joypad_state = joypad();  // Checks if a button is pressed
```

#### **Diagram: Joypad Input**

```plaintext
+-------------------------------+
| Check for Button Press         |  (joypad_state)
+-------------------------------+
            |
+-------------------------------+
| Trigger Sound Effect on Press  |
+-------------------------------+
```

When the player presses a button, the sound is triggered and plays immediately.

---

### **🔊 Step 6: Converting Binary to Hexadecimal**

Sometimes, you may need to convert **binary values** into **hexadecimal** values, especially when working with Game Boy's memory registers. For example, you may have values like `00010110` (binary) that need to be converted to `0x16` (hexadecimal).

You can use the online tool **[Binary to Hex Converter](https://www.binaryhexconverter.com/binary-to-hex-converter)** to easily convert binary numbers to hexadecimal. Here's how:

1. Go to **[Binary to Hex Converter](https://www.binaryhexconverter.com/binary-to-hex-converter)**.
2. Enter your **binary value** in the input field.
3. Click **Convert** to see the corresponding **hexadecimal** value.
4. Use this value in your sound registers.

#### **Diagram: Binary to Hex Conversion**

```plaintext
+------------------------------+
| Input Binary (e.g., 00010110) |
+------------------------------+
           |
+------------------------------+
| Convert to Hexadecimal       |  (0x16)
+------------------------------+
           |
+------------------------------+
| Use in Sound Registers       |
+------------------------------+
```

This will help you when you're setting values in the sound registers.

---

### **⏩ Step 7: Putting It All Together**

Now let’s review how everything works in one flow:

1. We **turn on the sound system** using the registers.
2. We **load the background** using tile data.
3. When a button is pressed, the **sound registers** are set to create the sound effect.
4. We add a **delay** to control the timing of the sound.
5. The sound plays when the button is pressed, and you hear the effect!

---

## Game Boy Sound Programming Tutorial

In this tutorial, we will explore how to program sound on the Game Boy using C. The Game Boy's sound is controlled through several registers, and you will need to manipulate these registers to produce different sounds, melodies, or effects.

### Step 1: Initial Setup
Before starting the sound, we need to enable the sound system. There are a few registers involved in setting up the sound channels, and we must ensure that they are correctly configured.

- `NR52_REG` enables the sound system.
- `NR50_REG` sets the volume for the left and right channels.
- `NR51_REG` selects which sound channels to use.

Here is the code for this setup:

```c
NR52_REG = 0x80;  // Turn on sound
NR50_REG = 0x77;  // Max volume for both channels
NR51_REG = 0xFF;  // Enable all four sound channels
```

### Step 2: Background and Sound Setup
In this step, we will set the background data and tiles to display a simple background. We will also prepare the sound settings for one of the channels.

Here’s the code for setting the background and initializing the sound for one channel:

```c
set_bkg_data(0, 7, backgroundtiles);
set_bkg_tiles(0, 0, 40, 18, background);
SHOW_BKG;
DISPLAY_ON;
```

### Step 3: Play a Sound
Now that the basic setup is complete, we will write code to play a sound when a button is pressed on the Game Boy.

Here’s the key part of the code for handling button presses and playing the sound:

```c
while (1)
{
    UBYTE joypad_state = joypad();
    scroll_bkg(1, 0);

    if (joypad_state)
    {
        // Channel 1 - Frequency sweep settings
        NR10_REG = 0x16;  // Sweep time, direction, and shift amount

        // Channel 1 - Wave pattern duty and sound length
        NR11_REG = 0x40;  // Duty cycle 1 (25%), long sound length

        // Channel 1 - Volume envelope
        NR12_REG = 0x73;  // Initial volume, sweep down, and step length

        // Channel 1 - Frequency LSbs
        NR13_REG = 0x00;

        // Channel 1 - Playback and frequency MSbs
        NR14_REG = 0xC3;  // Initialize, no consecutive, frequency 0x300

        delay(1000);
    }

    delay(100);
}
```

### Step 4: Convert Binary to Hex
To convert the binary values in your program (such as `0x80`, `0x77`, etc.) into their hexadecimal equivalents, you can use the **[Binary to Hex Converter](https://www.binaryhexconverter.com/binary-to-hex-converter)**. This online tool makes it easy to convert binary strings to hex values without manually calculating them.

### Full Example Code:
Here is the full example code to run the Game Boy sound program:

```c
#include <gb/gb.h>
#include <stdio.h>
#include "smileface.c"
#include "simplebackground.c"
#include "simplebackgroundmap.c"

void main()
{
    // Enable sound
    NR52_REG = 0x80;  // Turn on sound
    NR50_REG = 0x77;  // Max volume for both channels
    NR51_REG = 0xFF;  // Enable all sound channels

    // Set background data and tiles
    set_bkg_data(0, 7, backgroundtiles);
    set_bkg_tiles(0, 0, 40, 18, background);
    SHOW_BKG;
    DISPLAY_ON;

    while (1)
    {
        UBYTE joypad_state = joypad();
        scroll_bkg(1, 0);

        if (joypad_state)
        {
            // Channel 1 - Frequency sweep settings
            NR10_REG = 0x16;  // Sweep time, direction, and shift amount

            // Channel 1 - Wave pattern duty and sound length
            NR11_REG = 0x40;  // Duty cycle 1 (25%), long sound length

            // Channel 1 - Volume envelope
            NR12_REG = 0x73;  // Initial volume, sweep down, and step length

            // Channel 1 - Frequency LSbs
            NR13_REG = 0x00;

            // Channel 1 - Playback and frequency MSbs
            NR14_REG = 0xC3;  // Initialize, no consecutive, frequency 0x300

            delay(1000);
        }

        delay(100);
    }
}
```

