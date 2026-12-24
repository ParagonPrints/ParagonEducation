# Flipper Battle Bot Assembly Guide

Welcome to the **Flipper Battle Bot** build! This step-by-step guide is designed for young builders to assemble, wire, and test their very own remote-controlled flipper robot powered by the **BBC micro:bit**.

> **Adult Helper Note:** Steps with a **⚠️ Safety Tip** (like trimming zip ties or melting filament hinge pins) should be done with an adult's help.

---

## What You'll Need (Bill of Materials)

![3D-Printed Parts and Boards](images/parts-3d-printed-and-boards.png)
![Electronics Layout](images/parts-electronics-layout.png)

| Qty | Part | Notes |
| :---: | :--- | :--- |
| 1 | **Chassis** | Main 3D-printed body |
| 1 | **Brain Shelf** | Raised mount for the Brain micro:bit |
| 1 | **Lid** | Top cover |
| 1 | **Flipper** | Lifting arm |
| 1 | **Servo Horn** | Attaches to Cam Follower |
| 1 | **Cam Follower** | Attaches to Servo Horn and MG90S servo |
| 1 | **MG90S Servo** | Flipper actuator |
| 1 | **DRV8833** | Dual motor driver (tiny square board) |
| 1 | **Wiring Harness** | Connects power, motors, and servo |
| 2 | **micro:bit (pre-flashed)** | 1 Brain (on the bot), 1 Controller (in your hand) |
| 2 | **2xAAA Battery Packs** | 1 for Brain, 1 for Controller |
| 1 | **3xAA Battery Pack** | Powers DRV8833 and MG90S servo |
| — | **3D Printer Filament Pivots** | Blue filament hinge pins for the Flipper |
| — | **M2 Self-Tapping Screws** | Fastens Servo Clamp, Brain Shelf, and Lid |
| — | **VHB Tape** | Foam double-sided tape for mounting the Brain |
| — | **Button-Head Screw** | Fastens Cam Follower to MG90S servo |

### 🎥 Meet Your Robot's Brain (Before You Start)
Want to see how the **micro:bit** works before you build? Check out these short videos:
* **[Get to know the BBC micro:bit's features](https://www.youtube.com/watch?v=7WMCgUIcKnk)** (*Micro:bit Educational Foundation*) — A quick tour of Buttons A & B, the gold touch logo, radio antenna, and battery plug.
* **[MICRO:BIT BASICS Tutorial for kids](https://www.youtube.com/watch?v=5TirUJTJmOY)** (*Youngbot Academy*) — Explains how the micro:bit acts as a robot's brain and what the pins (**0, 1, 2, 3V, GND**) do.

---

## Assembly Steps

### Step 1: Attach the Cam Follower
1. Line up the **Cam Follower** (and **Servo Horn**) on the **MG90S Servo**.
2. Fasten it using the **Button-Head Screw**.
3. **Careful not to overtighten**—it just needs to be **snug** so it can still turn smoothly.

> **🎥 How Does a Servo Work?**
> * **[Servo Motors Explained for Kids | Easy Robotics Lesson](https://www.youtube.com/watch?v=mAdAvs9IoO4)** (*BrightCHAMPS*) — Shows how a servo aims to exact positions, just like a robot wrist.
> * **[Cam and follower working principle](https://www.youtube.com/watch?v=F_eeNyzwfUU)** (*Engine On*) — A quick 3D animation showing how a spinning cam pushes a follower up and down.

---

### Step 2: Attach the Flipper

![Flipper and Hinge Pin](images/step-02a-flipper-and-hinge-pin.png)
![Aligning Hinge Pin](images/step-02b-aligning-hinge-pin.png)
![Flipper Attached](images/step-02c-flipper-attached.png)

1. Line up the **Flipper** with the flipper mounts on the front of the **Chassis**.
2. Slide the **blue 3D printer filament** through the holes to act as the hinge pin.
3. **⚠️ Safety Tip (Adult Help):** If the filament pin feels a little loose, have an adult carefully trim the extra length with flush cutters and gently melt/flare the ends so the pin doesn't back out.

![Tools for Trimming and Flaring Hinge Pin](images/step-02d-trim-and-melt-tools.png)

> **🎥 How Does the Flipper Lift?**
> * **[Basic cams technology for schools](https://www.youtube.com/watch?v=5tc-g4DX2xw)** (*Laszlo Lipot*) — Explains how cam shapes and levers turn spinning motion into a strong lifting motion.

---

### Step 3: Install the Battery Packs

![Battery Packs in Chassis](images/step-03-battery-in-chassis.png)

1. Slide the **2xAAA Battery Pack** into the **Chassis** next to the larger **3xAA Battery Pack**.
2. Make sure the **wires face the back of the bot** so they can reach the Brain easily.

---

### Step 4: Secure the Servo Clamp & Brain Shelf

![Servo and Battery in Chassis](images/step-04a-servo-and-battery.png)
![Servo Clamp Installed](images/step-04b-servo-clamp-installed.png)
![Brain Shelf Installed](images/step-04c-brain-shelf-installed.png)

1. Place the **Servo Clamp** (the small rectangular piece) over the **MG90S Servo** and fasten it with **2 M2 screws**.
2. Set the **Brain Shelf** over the battery packs and fasten it down with **2 M2 screws**.

---

### Step 5: Wire Everything Up

![DRV8833 Wiring](images/step-05a-drv8833-wiring.png)
![DRV8833 Pinout](images/step-05b-drv8833-pinout.png)
![Motors and Wiring Installed](images/step-05c-motors-and-wiring.png)
![Brain Pinout Wiring](images/step-05d-brain-pinout-wiring.png)

Connect each wire to the **Brain** (micro:bit breakout board) one by one:

| Component | Wire Color | Connect To (Brain Pin) |
| :--- | :--- | :---: |
| **Battery Pack** | Blue wire | **0V** |
| **Motor Driver (DRV8833)** | Remaining power wire | **3V** |
| **Left Motor** | White wire | **P8** |
| **Left Motor** | Black wire | **P13** |
| **Right Motor** | Red wire | **P12** |
| **Right Motor** | Brown wire | **P16** |
| **MG90S Servo** | Orange wire | **P1** |

> **🎥 How Do Motors, Drivers & Servos Work Together?**
> * **[Motor & Motion Explained | DC Motor, L293D Motor Driver & Robotics](https://www.youtube.com/watch?v=6LvSJ1UHk4A)** (*Roboarmy*) — Explains why a robot needs a motor driver board between the micro:bit brain and the motors.
> * **[micro:bit Servo Motor for Kids | Angles, MakeCode and 3D Printed Ideas](https://www.youtube.com/watch?v=O70sd-j0LWg)** (*STEAM Thinking*) — Shows how a servo connects to **Pin 1 (P1)** and moves between 0° and 180°.

---

### Step 6: Mount the Brain

![Brain with VHB Foam Tape](images/step-06a-brain-foam-tape.png)
![Brain Mounted on Shelf](images/step-06b-brain-mounted.png)

1. Peel the backing off the **VHB foam tape** on the back of the **Brain**.
2. Line it up on the **Brain Shelf** so the **top of the board (with the battery plug) points toward the back of the bot**.
3. Press down and **hold it in place for 15–30 seconds** so it sticks well.

---

### Step 7: Time to Test!

1. Plug the **2xAAA battery pack** into the **Brain** and the second **2xAAA battery pack** into the **Controller** (make sure the power switches are **ON**).
2. Test each control:
   * **Button A** → Left motor spins **forward**
   * **Button B** → Right motor spins **forward**
   * **Hold A + B together** → Both motors spin **forward**
   * **Gold touch logo** (at the top of the Controller) → Activates the **Flipper**

#### 🔧 Troubleshooting: Motor Spinning the Wrong Way?
If a motor spins **backward** instead of forward, simply **swap the two pins its wires are plugged into** on the Brain:
* **Left motor spinning backward?** Swap the **White (P8)** and **Black (P13)** wires.
* **Right motor spinning backward?** Swap the **Red (P12)** and **Brown (P16)** wires.

> **🎥 Why Does Swapping Wires Fix It?**
> * **[How does an Electric Motor work? (DC Motor)](https://www.youtube.com/watch?v=CWulQ1ZSE3c)** (*Jared Owen*) — A 3D animation showing how electricity and magnets spin a DC motor—and why flipping the wires reverses the spin!

---

### Step 8: Tidy & Secure the Wires

![Zip Ties](images/step-08-zip-ties.png)

1. Use the provided **zip ties** to bundle and secure any loose wires inside the **Chassis** so they stay safely away from the **Flipper** and **motors**.
2. **⚠️ Safety Tip (Adult Help):** Trim the extra zip tie tails with flush cutters.

---

### Step 9: Attach the Lid
1. Place the **Lid** onto the top of the **Chassis**.
2. Fasten it down using **M2 screws** (just snug—don't overtighten!).

---

### Step 10: Attach the Wheels

![Two Yellow Wheels](images/step-10-two-wheels.png)

1. Line up the flat slot on each **yellow wheel** with the white motor shafts sticking out of the sides of the **Chassis**.
2. Press both wheels firmly into place until they sit snugly.

🎉 **Your Flipper Battle Bot is ready for battle!**

---

## What's Next? MakeCode Projects!

Now that your Flipper Battle Bot is built, you can explore coding and invent even more cool projects with your **BBC micro:bit**!

Head over to **[Microsoft MakeCode for micro:bit](https://makecode.microbit.org/#)** to try:
* **Block-based coding** (just like Scratch!) to customize your battle bot's controls, LED face animations, or victory sounds.
* **Fun mini-projects** like step counters, dice rollers, rock-paper-scissors, and wireless radio games using your two micro:bits.

