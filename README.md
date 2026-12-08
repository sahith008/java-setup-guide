# java-setup-guide
Beginner-friendly Java setup guide: install JDK, set up VS Code, and run your first program via VS Code or CMD/Terminal.
## 0.Beginner knowledge

Before you start, keep these three things in mind:

1. **VS Code extensions are not Java.** 
Installing a VS Code extension doesn't mean Java is installed. The extension only helps you find errors and click on functions. It cannot run the code by itself.

2. **Java is a compiled language.** 
The code you write must be translated by a compiler before the computer can run it. You must download and install the JDK (which contains the compiler) on your laptop first.

3. **Paths are very important.** 
A "path" is simply the location of a file on your computer. When running any program, you are telling the computer exactly where to look. If your path is wrong, the program will fail. It is very common to get errors just because you are in the wrong folder—so always check your path!

---

# 🚀 Let's Start Installing Java

## 1. Install the JDK
> **New to this?** The JDK (Java Development Kit) is what actually runs Java. You must install this first before doing anything else.

**Step A: Download the Official JDK**
* Go to the official **[Oracle JDK Download Page](https://www.oracle.com/java/technologies/downloads/)**.
* Scroll down to the **Windows** section.

* 
*
* <p align="center">
  <img src="https://github.com/sahith008/java-setup-guide/blob/main/oracle-download%20(2).png?raw=true" width="48%" />
  <img src="https://raw.githubusercontent.com/sahith008/java-setup-guide/refs/heads/main/oracle-download.png" width="48%" />
</p>
<p align="center">
  <img src="https://raw.githubusercontent.com/sahith008/java-setup-guide/refs/heads/main/oracle-download%20(3).png" width="30%" />
</p>

**Step B: Get the `.exe` Installer**
* Under Windows, click to download the **`x64 Installer`** (this is the `.exe` file). 
* *(Note: If your laptop uses an ARM chip, download the ARM64 installer, but most standard laptops use the x64 one).*

**Step C: Install it**
1. Double-click the downloaded `.exe` file.
2. A window will pop up. Just keep clicking **"Next"** and leave all the default settings as they are.
3. Click **"Install"** and wait for it to finish.
4. **Important:** Before you click Finish, write down or copy the **installation path** shown on the screen (it will look something like `C:\Program Files\Java\jdk-21`). You will need this exact path in the next step.

<p align="center">
  <img src="https://raw.githubusercontent.com/sahith008/java-setup-guide/refs/heads/main/Set-up%20(2).png" width="75%" />
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/sahith008/java-setup-guide/refs/heads/main/Set-up%20(3).png" width="75%" />
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/sahith008/java-setup-guide/refs/heads/main/Set-up%20(4).png" width="75%" />
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/sahith008/java-setup-guide/refs/heads/main/Set-up%20(1).png" width="75%" />
</p>

**Step D: How to check if it worked**
1. Press the `Windows Key`, type **cmd**, and open the **Command Prompt**.
2. Type `java -version` and press Enter.
3. If you see a version number (like `java version "21.0.1"`), the installation was successful!
<p align="center">
  <img src="https://raw.githubusercontent.com/sahith008/java-setup-guide/refs/heads/main/Version-check.png" width="65%" />
</p>


## 2. Set Up VS Code Extension

> **New to this?** As we learned earlier, VS Code doesn't run Java by itself. You need to install the official Java extension so VS Code can understand your code.

1. Open **VS Code**.
2. Click on the **Extensions** icon on the left sidebar (it looks like 4 blocks), or press `Ctrl+Shift+X`.
3. In the search bar, type: **Java**
4. Look for **"Extension Pack for Java"** (published by Microsoft) and click **Install**.
5. Wait for it to finish installing. 

*(Note: If VS Code asks for a JDK path later, and you see an "Invalid jdkhome" error, just click **"No"** and manually select your Java folder. VS Code will remember it!)*
<p align="center">
  <img src="https://raw.githubusercontent.com/sahith008/java-setup-guide/refs/heads/main/VS-code.png" width="65%" />
</p>

## 3. Write and Run Your First Program (in VS Code)

> **New to this?** Let's test if everything is working. We will write a simple program and run it directly inside VS Code.

1. Open VS Code. Go to **File > Open Folder** and create/select an empty folder on your Desktop (e.g., `JavaPractice`).
2. Create a new file and name it exactly `Combinator.java`.
3. Paste this code inside:
```java
public class Combinator {
    public static void main(String[] args) {
        System.out.println("hello");
    }
}
```

## 4. Run via CMD / Terminal (Optional)

> **New to this?** If you want to run your code without VS Code, you can use the Command Prompt. But remember our 3rd rule: **Paths are very important!**

**Step A: Check your Path**
Look at the text on the left side of your Command Prompt (e.g., `C:\Users\YourName\Downloads\DAA>`). This is your current location. **Your `Combinator.java` file MUST be saved inside this exact folder.**

If you are in the wrong folder, the computer will give you an error because it cannot find your code.

**Step B: Compile and Run**
1. Open **Command Prompt** (`cmd`).
2. Use the `cd` command to navigate to the folder where your file is saved. 
   *(Example: `cd Downloads\DAA`)*
3. Type `javac Combinator.java` and press Enter to compile it.
4. Type `java Combinator` and press Enter to run it. *(Notice there is no `.java` at the end here!)*

You should see your program's output (like `hello`) printed on the screen!
<p align="center">
  <img src="https://raw.githubusercontent.com/sahith008/java-setup-guide/refs/heads/main/Program.png" width="65%" />
</p>

---

## 🎉 Congratulations!
You have successfully set up Java on your laptop. You are ready to start writing code. Happy coding!

## 🔧 Troubleshooting

* **"javac is not recognized" in CMD:** This means Windows doesn't know where Java is. You need to set your Environment Variables (ask Google: "How to set JAVA_HOME on Windows").
* **VS Code says "Invalid jdkhome":** Click "No" and manually select your Java folder, or restart VS Code.
* **"Could not find or load main class":** You are in the wrong folder in CMD, or you spelled the file name wrong (it must match the class name exactly).
