


This guide describes how to create custom keystroke injection payloads for the Digispark ATTiny85. Whether you're automating tasks, testing security, or learning about USB HID devices, this guide covers everything from basic to advanced payload development.

## Understanding the Basics

### What is a Payload?

A **payload** is the code that runs on your Digispark when it's plugged into a target computer. It simulates keyboard inputs to:
- Execute commands
- Open applications
- Type text
- Navigate menus
- Automate tasks

![rev3_board](https://raw.githubusercontent.com/3mrgnc3/attiny85_ducky/main/images/rev3.png)


### Anatomy of a Payload

Every Arduino-based payload has two main functions:

```cpp
void setup() {
    // Runs ONCE when the device is plugged in
    // Put your main payload code here
}

void loop() {
    // Runs REPEATEDLY in a loop
    // Usually left empty for one-time payloads
    // Use for continuous/repeating actions
}
```

## Basic Payload Structure

Here's the minimal payload structure:

```cpp
#include <Arduino.h>
#include <DigiKeyboardMultilang.h>

DigiKeyboardMultilang keyboard(lang_us); // Choose keyboard layout

void setup() {
    keyboard.delay(3000);  // Wait 3 seconds for OS to recognize device
    
    // --- THE HID INJECTION STARTS HERE ---
    // Your payload code here
    keyboard.println("Hello, World!");
    // --- THE HID INJECTION ENDS HERE ---
    
}

void loop() {
    // Leave empty for one-time execution
}
```

**Note about comment markers:** All example payloads use the comment lines below to clearly identify where the actual payload code begins and ends. 
 
`// --- THE HID INJECTION STARTS HERE ---` & `// --- THE HID INJECTION ENDS HERE ---` 

When customizing from the example payloads, you can modify only the code between these markers while preserving LED control and initialization code outside them to keep the same basic structure and behaviour.

### Essential Components

1. **Include Headers**
   ```cpp
   #include <Arduino.h>
   #include <DigiKeyboardMultilang.h>
   #include <extendedLanguages.h>  // Required for KEY_MOD_GUI and additional layouts
   ```
   **Note:** The `extendedLanguages.h` header provides the convenient `KEY_MOD_GUI` constant (Windows/Command key) and extended keyboard layouts (German, French, Greek).

2. **Initialize Keyboard**
   ```cpp
   DigiKeyboardMultilang keyboard(lang_us);  // US English
   DigiKeyboardMultilang keyboard(lang_de);  // German QWERTZ
   DigiKeyboardMultilang keyboard(lang_fr);  // French AZERTY
   DigiKeyboardMultilang keyboard(lang_gr);  // Greek
   ```

3. **Initial Delay**
   ```cpp
   keyboard.delay(3000);  // CRITICAL - Wait for OS to recognize device
   ```
   - Windows: 2000-5000 ms recommended
   - macOS: 3000-5000 ms recommended
   - Linux: 1000-3000 ms recommended

## DigiKeyboard Functions

### Typing Text

**`keyboard.print(text)`** - Type text without pressing Enter
```cpp
keyboard.print("Hello");
keyboard.print(" World");
// Output: Hello World
```

**`keyboard.println(text)`** - Type text and press Enter
```cpp
keyboard.println("echo Hello World");
// Output: echo Hello World<Enter>
```

### Special Keys

**`keyboard.sendKeyStroke(key)`** - Press a single key
```cpp
keyboard.sendKeyStroke(KEY_ENTER);
keyboard.sendKeyStroke(KEY_SPACE);
keyboard.sendKeyStroke(KEY_TAB);
keyboard.sendKeyStroke(KEY_BACKSPACE);
keyboard.sendKeyStroke(KEY_ESCAPE);
```

**`keyboard.sendKeyStroke(key, modifier)`** - Press key with modifier
```cpp
// Ctrl+C
keyboard.sendKeyStroke(KEY_C, KEY_MOD_LCTRL);

// Windows+R (Run dialog)
keyboard.sendKeyStroke(KEY_R, KEY_MOD_GUI);

// Alt+F4
keyboard.sendKeyStroke(KEY_F4, KEY_MOD_LALT);

// Ctrl+Alt+Delete
keyboard.sendKeyStroke(KEY_DELETE, KEY_MOD_LCTRL | KEY_MOD_LALT);
```

### Available Key Codes

**Letter Keys:** `KEY_A` through `KEY_Z`

**Number Keys:** `KEY_1` through `KEY_0`

**Function Keys:** `KEY_F1` through `KEY_F12`

**Special Keys:**
- `KEY_ENTER` / `KEY_RETURN`
- `KEY_ESCAPE` / `KEY_ESC`
- `KEY_BACKSPACE`
- `KEY_TAB`
- `KEY_SPACE`
- `KEY_CAPS_LOCK`
- `KEY_DELETE`
- `KEY_INSERT`
- `KEY_HOME`
- `KEY_END`
- `KEY_PAGE_UP`
- `KEY_PAGE_DOWN`

**Arrow Keys:**
- `KEY_UP`
- `KEY_DOWN`
- `KEY_LEFT`
- `KEY_RIGHT`

### Modifier Keys

**Single Modifiers:**
- `KEY_MOD_LCTRL` / `KEY_MOD_RCTRL` (Ctrl) - Left/Right Control
- `KEY_MOD_LSHIFT` / `KEY_MOD_RSHIFT` (Shift) - Left/Right Shift  
- `KEY_MOD_LALT` / `KEY_MOD_RALT` (Alt) - Left/Right Alt
- `KEY_MOD_LMETA` / `KEY_MOD_RMETA` (Windows/Command/Super key) - Left/Right Meta/GUI
- `KEY_MOD_GUI` - Convenient alias for Windows/Command/Super key (provided by ExtendedLanguages)

**Combined Modifiers:**
```cpp
// Ctrl+Shift+Esc (Task Manager)
keyboard.sendKeyStroke(KEY_ESC, KEY_MOD_LCTRL | KEY_MOD_LSHIFT);

// Ctrl+Alt+T (Terminal in Linux)
keyboard.sendKeyStroke(KEY_T, KEY_MOD_LCTRL | KEY_MOD_LALT);
```

### Delays

**`keyboard.delay(milliseconds)`** - Pause execution
```cpp
keyboard.delay(1000);  // Wait 1 second
keyboard.delay(500);   // Wait 0.5 seconds
keyboard.delay(100);   // Wait 0.1 seconds
```

**Critical Timing:**
- After device recognition: 2000-5000 ms
- After opening applications: 1000-3000 ms
- Between keystrokes: 10-100 ms (usually not needed)
- After sending commands: 500-1000 ms

## Example Payloads

### Example 1: Simple Message

Types a message into any text field:

```cpp
#include <Arduino.h>
#include <DigiKeyboardMultilang.h>

DigiKeyboardMultilang keyboard(lang_us);

void setup() {
    keyboard.delay(3000);
    keyboard.println("This is the Digispark ATTiny85!");
    keyboard.println("Learn more at github.com/3mrgnc3/attiny85_ducky");
}

void loop() {
}
```

### Example 2: Open Notepad (Windows)

```cpp
#include <Arduino.h>
#include <DigiKeyboardMultilang.h>
#include <extendedLanguages.h> 

DigiKeyboardMultilang keyboard(lang_us);

void setup() {
    keyboard.delay(3000);
    
    // Open Run dialog (Win+R)
    keyboard.sendKeyStroke(KEY_R, KEY_MOD_GUI);
    keyboard.delay(500);
    
    // Type "notepad" and press Enter
    keyboard.println("notepad");
    keyboard.delay(1000);
    
    // Type message
    keyboard.println("Hello from Digispark!");
    keyboard.println("This is an automated message.");
}

void loop() {
}
```

### Example 3: Open Terminal (Linux)

```cpp
#include <Arduino.h>
#include <DigiKeyboardMultilang.h>

DigiKeyboardMultilang keyboard(lang_us);

void setup() {
    keyboard.delay(3000);
    
    // Ctrl+Alt+T (Ubuntu/Debian terminal shortcut)
    keyboard.sendKeyStroke(KEY_T, KEY_MOD_LCTRL | KEY_MOD_LALT);
    keyboard.delay(1000);
    
    // Type command
    keyboard.println("echo 'Hello from Digispark!'");
    keyboard.delay(500);
    
    // Close terminal
    keyboard.println("exit");
}

void loop() {
}
```

### Example 4: Open URL in Browser

```cpp
#include <Arduino.h>
#include <DigiKeyboardMultilang.h>
#include <extendedLanguages.h> 

DigiKeyboardMultilang keyboard(lang_us);

const char* url = "https://github.com/3mrgnc3/attiny85_ducky";

void setup() {
    keyboard.delay(3000);
    
    // Open Run dialog (Windows)
    keyboard.sendKeyStroke(KEY_R, KEY_MOD_GUI);
    keyboard.delay(800);
    
    // Type URL and open
    keyboard.println(url);
    keyboard.delay(2000);
    
    // Optional: Fullscreen (F11)
    keyboard.sendKeyStroke(KEY_F11);
}

void loop() {
}
```

### Example 5: German QWERTZ Layout

```cpp
#include <Arduino.h>
#include <DigiKeyboardMultilang.h>
#include <extendedLanguages.h>  // Include Extended Languages

DigiKeyboardMultilang keyboard(lang_de);  // German layout

void setup() {
    keyboard.delay(3000);
    
    // Open Run dialog (Win+R)
    keyboard.sendKeyStroke(KEY_R, KEY_MOD_GUI);
    keyboard.delay(800);
    
    // Type with German layout (QWERTZ)
    keyboard.println("notepad");
    keyboard.delay(1000);
    
    keyboard.println("Hallo Welt!");
    keyboard.println("Das ist ein Test mit deutschem Layout.");
    
    // Note: For umlauts (ä, ö, ü), use sendKeyStroke directly
    // Example: keyboard.sendKeyStroke(0x34);  // ä key
}

void loop() {
}
```

### Example 6: LED Indicator

Control the onboard LED to show status:

```cpp
#include <Arduino.h>
#include <DigiKeyboardMultilang.h>

DigiKeyboardMultilang keyboard(lang_us);

int ledPin = 1;  // LED on pin 1

void setup() {
    pinMode(ledPin, OUTPUT);
    
    // LED on - Starting payload
    digitalWrite(ledPin, HIGH);
    
    keyboard.delay(3000);
    keyboard.sendKeyStroke(KEY_R, KEY_MOD_GUI);
    keyboard.delay(500);
    keyboard.println("notepad");
    keyboard.delay(1000);
    keyboard.println("Payload executed successfully!");
    
    // LED off - Payload complete
    digitalWrite(ledPin, LOW);
}

void loop() {
}
```

### Example 7: Multi-Step Automation

Complex payload with multiple steps:

```cpp
#include <Arduino.h>
#include <DigiKeyboardMultilang.h>

DigiKeyboardMultilang keyboard(lang_us);

void setup() {
    keyboard.delay(3000);
    
    // Step 1: Open PowerShell
    keyboard.sendKeyStroke(KEY_R, KEY_MOD_GUI);
    keyboard.delay(500);
    keyboard.println("powershell");
    keyboard.delay(2000);
    
    // Step 2: Run commands
    keyboard.println("Write-Host 'System Information:' -ForegroundColor Green");
    keyboard.delay(500);
    
    keyboard.println("Get-ComputerInfo | Select-Object CsName, OsName, OsVersion");
    keyboard.delay(500);
    
    // Step 3: Pause to view output
    keyboard.delay(5000);
    
    // Step 4: Close PowerShell
    keyboard.println("exit");
}

void loop() {
}
```

## Cross-Platform Considerations

### Windows-Specific

**Opening Applications:**
- Win+R (Run dialog): `keyboard.sendKeyStroke(KEY_R, KEY_MOD_GUI);`
- PowerShell: `keyboard.println("powershell");`
- Command Prompt: `keyboard.println("cmd");`
- Task Manager: `keyboard.sendKeyStroke(KEY_ESC, KEY_MOD_LCTRL | KEY_MOD_LSHIFT);`

**Useful Commands:**
```cpp
// Open Run dialog and execute
keyboard.sendKeyStroke(KEY_R, KEY_MOD_GUI);
keyboard.delay(500);
keyboard.println("notepad");  // or "cmd", "calc", "mspaint", etc.
```

### macOS-Specific

**Opening Applications:**
- Spotlight: `keyboard.sendKeyStroke(KEY_SPACE, KEY_MOD_GUI);`
- Terminal: Via Spotlight or Applications

```cpp
// Open Spotlight and search
keyboard.sendKeyStroke(KEY_SPACE, KEY_MOD_GUI);  // Command key on Mac
keyboard.delay(500);
keyboard.println("Terminal");
keyboard.delay(500);
keyboard.sendKeyStroke(KEY_ENTER);
```

### Linux-Specific

**Opening Terminal:**
- Ctrl+Alt+T (most Ubuntu/Debian-based)
- Varies by desktop environment

```cpp
// Ubuntu/Debian
keyboard.sendKeyStroke(KEY_T, KEY_MOD_LCTRL | KEY_MOD_LALT);
keyboard.delay(1000);
```

## Advanced Techniques

### Variables and String Manipulation

```cpp
#include <Arduino.h>
#include <DigiKeyboardMultilang.h>
#include <extendedLanguages.h> 

DigiKeyboardMultilang keyboard(lang_us);

const char* siteName = "GitHub";
const char* siteURL = "https://github.com";

void setup() {
    keyboard.delay(3000);
    
    keyboard.sendKeyStroke(KEY_R, KEY_MOD_GUI);
    keyboard.delay(500);
    
    keyboard.print("echo Opening ");
    keyboard.print(siteName);
    keyboard.print(": ");
    keyboard.println(siteURL);
}

void loop() {
}
```

### Conditional Logic

```cpp
#include <Arduino.h>
#include <DigiKeyboardMultilang.h>
#include <extendedLanguages.h> 

DigiKeyboardMultilang keyboard(lang_us);

bool useNotepad = true;  // Set to false to use WordPad

void setup() {
    keyboard.delay(3000);
    
    keyboard.sendKeyStroke(KEY_R, KEY_MOD_GUI);
    keyboard.delay(500);
    
    if (useNotepad) {
        keyboard.println("notepad");
    } else {
        keyboard.println("write");  // WordPad
    }
    
    keyboard.delay(1000);
    keyboard.println("Configuration loaded successfully.");
}

void loop() {
}
```

### Loops for Repetitive Actions

```cpp
#include <Arduino.h>
#include <DigiKeyboardMultilang.h>
#include <extendedLanguages.h> 

DigiKeyboardMultilang keyboard(lang_us);

void setup() {
    keyboard.delay(3000);
    
    keyboard.sendKeyStroke(KEY_R, KEY_MOD_GUI);
    keyboard.delay(500);
    keyboard.println("notepad");
    keyboard.delay(1000);
    
    // Type "Hello" 5 times
    for (int i = 0; i < 5; i++) {
        keyboard.print("Hello ");
        keyboard.print(i + 1);
        keyboard.println("!");
        keyboard.delay(200);
    }
}

void loop() {
}
```

### Functions for Code Organization

```cpp
#include <Arduino.h>
#include <DigiKeyboardMultilang.h>
#include <extendedLanguages.h> 

DigiKeyboardMultilang keyboard(lang_us);

void openRunDialog() {
    keyboard.sendKeyStroke(KEY_R, KEY_MOD_GUI);
    keyboard.delay(500);
}

void openNotepad() {
    openRunDialog();
    keyboard.println("notepad");
    keyboard.delay(1000);
}

void typeMessage(const char* message) {
    keyboard.println(message);
    keyboard.delay(100);
}

void setup() {
    keyboard.delay(3000);
    
    openNotepad();
    typeMessage("This is a modular payload.");
    typeMessage("Functions make code cleaner and reusable!");
}

void loop() {
}
```

## Memory Optimization

The ATTiny85 has limited memory (6KB flash, 512 bytes RAM). Follow these tips:

### Use PROGMEM for Large Strings

Store strings in flash memory instead of RAM:

```cpp
#include <Arduino.h>
#include <DigiKeyboardMultilang.h>

DigiKeyboardMultilang keyboard(lang_us);

const char message[] PROGMEM = "This is a very long message that would consume too much RAM if not stored in PROGMEM. It's now stored in flash memory instead.";

void setup() {
    keyboard.delay(3000);
    
    char buffer[100];
    strcpy_P(buffer, message);
    keyboard.println(buffer);
}

void loop() {
}
```

### Avoid Large Arrays

Instead of:
```cpp
const char* urls[10] = {"url1", "url2", ...};  // Uses RAM
```

Use:
```cpp
void openURL(int index) {
    switch(index) {
        case 0: keyboard.println("url1"); break;
        case 1: keyboard.println("url2"); break;
        // ...
    }
}
```

### Check Memory Usage

After building, check the output:
```
RAM:   [==        ]  22.7% (used 116 bytes from 512 bytes)
Flash: [=====     ]  53.1% (used 3190 bytes from 6012 bytes)
```

- **RAM > 80%:** Reduce variables, use PROGMEM
- **Flash > 90%:** Simplify code, remove unnecessary strings

## Testing Your Payloads

### Safe Testing Environment

⚠️ **Always test on a sacrificial/test machine first!**

1. **Create a Test VM**
   - Use VirtualBox or VMware
   - Snapshot before testing
   - Easy to restore if something goes wrong

2. **Use a Test Text File**
   - Open Notepad/TextEdit
   - Let payload execute there
   - Verify output before running on production systems

3. **Add Safety Delays**
   - Longer initial delays (5000 ms) give you time to unplug if needed
   - Add LED indicators to show execution state

### Debugging Techniques

**Visual Indicators:**
```cpp
int led = 1;

pinMode(led, OUTPUT);
digitalWrite(led, HIGH);  // LED on = payload running
// ... payload code ...
digitalWrite(led, LOW);   // LED off = payload complete
```

**Test in Steps:**
```cpp
// Uncomment one section at a time to isolate issues

// keyboard.println("Step 1");
// keyboard.delay(1000);

// keyboard.println("Step 2");
// keyboard.delay(1000);

keyboard.println("Step 3");  // Currently testing this
```

**Serial Output (Limited):**
Note: DigiKeyboard occupies USB, so serial is difficult. Use LED instead.

## Common Pitfalls

### 1. Forgetting Initial Delay
```cpp
// ❌ WRONG - No delay, OS hasn't recognized device
void setup() {
    keyboard.println("Hello");
}

// ✅ CORRECT - Wait for OS
void setup() {
    keyboard.delay(3000);  // Critical!
    keyboard.println("Hello");
}
```

### 2. Wrong Keyboard Layout
```cpp
// ❌ WRONG - Using US layout on German keyboard
DigiKeyboardMultilang keyboard(lang_us);
// Types wrong characters on QWERTZ keyboard!

// ✅ CORRECT - Match your target keyboard
DigiKeyboardMultilang keyboard(lang_de);
```

### 3. Insufficient Delays
```cpp
// ❌ WRONG - Application hasn't loaded yet
keyboard.println("notepad");
keyboard.println("Hello");  // Might type in Run dialog!

// ✅ CORRECT - Wait for application
keyboard.println("notepad");
keyboard.delay(1000);  // Wait for Notepad to open
keyboard.println("Hello");
```

### 4. Not Testing on Target OS
- Payloads written for Windows won't work on macOS/Linux
- Keyboard shortcuts differ (Win key vs Command key)
- Application names differ (notepad vs TextEdit)

### 5. Forgetting loop() Function
```cpp
// ❌ WRONG - Build error "undefined reference to loop"
void setup() {
    // ...
}
// Missing loop() function!

// ✅ CORRECT - Always include loop(), even if empty
void setup() {
    // ...
}

void loop() {
    // Can be empty for one-time payloads
}
```

## Other Resources

- **DigiKeyboard Documentation:** https://github.com/digistump/DigistumpArduino
- **USB HID Keycodes:** https://www.usb.org/sites/default/files/documents/hut1_12v2.pdf
- **Arduino Language Reference:** https://www.arduino.cc/reference/en/


