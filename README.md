# Nudge: the posture robot for your desk
Nudge is a little desk buddy that keeps an eye on your posture while you work. Your webcam watches how you sit, a dashboard in your browser shows how you’re doing, and a small ESP32 robot reacts right there on your desk.
It works on Windows, macOS and Linux with any normal webcam. The robot connects over USB or Wi-Fi. A few extras only work on macOS for now, and I’ve marked those with **(macOS)**.
## What it does
- **Posture coaching:** It notices when you slouch, lean in, tilt your shoulders or crane your head. The robot’s face turns worried, then grumpy, and its light goes amber, then red.
- **Water reminders:** Every 30 minutes, with a daily goal of 8 glasses.
- **Eye breaks (20-20-20):** Every 20 minutes, look at something about 20 feet away for 20 seconds.
- **Stretch breaks:** After 45 minutes of sitting without a break. If you leave your desk for more than a minute, that counts as a break.
- **Focus timer:** 25 minutes of work, then a 5 minute break (Pomodoro style).
- **Achievements and high fives:** When you hit a goal, the robot asks for a high five. Tap the touch sensor on its head to give it one.
- **Daily stats:** Good-posture percentage, time at your desk, best streak, a posture chart for the day and an activity log.
- **Desktop notifications** for reminders and achievements **(macOS)**.
- **Spoken messages and sounds (macOS):** Posture warnings, praise, reminders and timer events are said out loud, and the robot’s sounds play through your speakers. The dashboard’s own click sounds work in any browser.
- **Nudge, the robot’s AI assistant:** Say *“Hey Nudge”*. It’s the robot’s personality. It speaks up on its own (reminders, welcome-backs, meeting heads-ups), and it can control the robot, phone you, search the web and remember things about you. On macOS it can also run your computer (terminal, apps, your screen). It can also run on its own, without the camera. [More below](#the-nudge-assistant).
- You can change all of these in the dashboard’s **Settings**.

## Features
Here’s what Nudge does today, and what’s still on the way.

| Feature | Status |
|---|---|
| **Private posture detection.** Your laptop’s webcam is analysed on the laptop itself. No video or pictures ever leave your computer, and nothing is recorded. | Working |
| **No false alarms for normal movement.** Looking down at the keyboard, reaching for a drink or turning to a second screen doesn’t count as slouching. A problem has to last for a while before Nudge reacts. | Working |
| **A face that reacts.** A 1.8” colour screen shows happy, calm, worried, grumpy, sleepy, love, thinking and surprised faces, with smooth animation and blinking. | Working |
| **A glowing, touch-sensitive top.** An RGB LED lights up a translucent panel in the colour of Nudge’s mood. A touch sensor underneath feels taps, double-taps and holds. | Working |
| **Nudge, the voice assistant.** Say *“Hey Nudge”* to ask questions, set timers, control your laptop or check your day. It talks through your own speakers, so the robot itself needs no speaker or microphone. | Working (laptop app) |
| **Smart breaks.** Water, stretch and 20-20-20 eye break reminders, plus a heads-up before calendar events so it doesn’t interrupt a meeting. | Partly built: reminders and calendar heads-ups work, planning breaks around meetings is next |
| **“Thinking moment” check-ins.** When you lean back or stare away from the screen for a while, Nudge waits, then checks in gently instead of telling you off. | Planned |
| **Keyboard and mouse signals.** Typing and mouse activity show whether you’re focused, reading or away, so Nudge picks a good moment to speak up. It only sees activity levels, never what you type. | Planned |
| **A tough 3D-printed body.** A 5-part design: shell, bezel, glowing top panel, base and display mount. | Printed |
| **One USB-C cable.** An ESP32-C3 gets power and data over the same cable, so there’s no battery and no pairing. |Working |
## How it works
The way I think about it: your laptop is the brain and the robot is the body. The laptop does all the heavy thinking. The robot just gets short text commands over USB, things like “look worried” or “show a water reminder”, and sends back touches like “tapped” or “held”. That keeps the robot cheap and simple, and the hard work runs on a computer you already own.
### How it spots bad posture
1. A pose model runs on your laptop and finds your head, shoulders and face in every webcam frame.
2. You sit up straight once so Nudge can calibrate. It learns what your good posture looks like from where your camera sits, so it never compares you to some average body.
3. Every frame is checked against that: how far your head has dropped toward your shoulders, how far it’s pushed forward, whether you’re leaning in or tilting, and how close you are to the screen.
4. The readings are smoothed out, and a problem has to last a few seconds before anything happens. That’s why reaching for a drink or glancing at a second screen doesn’t set it off.
5. The result is one simple state: good, warning, bad or away. That state decides the robot’s face and light.

### The Nudge assistant
The wake word and speech-to-text run on your laptop, so your voice doesn’t get uploaded. Only the text of what you asked goes to a language model, along with a bit of context like the time and today’s posture summary. It can use tools like timers, reminders, your calendar and web search. Anything risky needs you to say “yes” first. It talks back through your laptop speakers.

## Hardware
### Bill of materials
These are rough single-unit prices from AliExpress or Amazon, in US dollars.

|# | Part | Qty | Price | Notes |
|---|---|---|---|---|
| 1| Carrier board with an ESP32-C3 SuperMini module (USB-C) | 1 | $3 | The brain of the robot, with native USB serial. This is my stage 1 prototype. The final product will be a custom PCB with the ESP32-C3 chip soldered straight on. |
| 2| 1.8” 128x160 ST7735 colour TFT (SPI) | 1 | $5 | The face. It sits in the TFT mount. |
| 3| TTP223 capacitive touch module | 1 | $0.50 | Goes under the top panel and can feel a touch through 1 to 2 mm of plastic. |
| 4| WS2812B 5050 RGB LED (3 pads: VCC, GND, DIN) | 1 | $0.50 | Lights up the top panel. Just one data wire. |
| 5| USB-C data cable | 1 | $3 | Gives power and serial. Careful, some cheap cables only charge. |
| 6| PLA filament (shell, bezel, base, mount) | about 90 g | $2 | Any opaque colour works. |
| 7| Translucent or white PLA or PETG (top panel) | about 12 g | $1 | 
| 8| Dupont jumper wires, female to female or solder thin silicone wire instead.| about 12 | $1 | 
| 9| M2 screws, 6 to 8 mm | 4 to 6 | $1 | For the mount and the base. |
| 10| 330 ohm resistor (LED data line), optional | 1 | $0.05 | Protects the LED’s data pin. |
| | Total | | about $17 | |
## Why I made it
Before Nudge, I worked on a lot of software and hardware projects, and that meant sitting at my laptop for very long hours. I ended up with bad posture. I got lower back pain while thinking and coding, and I also had bad posture when I was standing.
I looked for a solution. I found two kinds. Wearables were too expensive, and they were uncomfortable to wear for long hours. Apps had too many false alarms, and they were easy to ignore, because it was only a notification on the screen. They were also annoying.
The idea came when I saw people making cute desk robots and desk buddies. I thought, what if a desk buddy could watch your posture and also can be an AI assistant that does work for you? I wanted Nudge to feel like a buddy. It should be happy for you, sad for you, and angry when you do something bad.
# How I build this
I am a solo founder, and I build Nudge with help from Claude. I have co-founders, but they do not have the hardware, software and debugging skills for this, so I had to do everything myself. I work with Claude on the code, some of the CAD and the PCB layouts. I built, soldered, tested and debugged the hardware myself.
I did not make Claude do everything. I could do it without Claude, but it would take much longer, and doing everything by hand is a poor use of time when the technology exists.
I coded for hours with Claude, and I debugged a lot. The code crashed many times and I kept going. After two or three months, the first introduction code ran perfectly. Then I added features, then the look of the dashboard, then the look of the enclosure and the hardware.
The hardware was very tough, because I had no friend to help me and I did it alone. I went through many enclosure versions over many months. Some were too cute, some were too soft, and some were very hard to make. I 3D printed them, added heat inserts, wired everything, bought many ESP32 boards and tested for months.
The last big failure was that the dashboard was not working with the robot. I solved it, but it cost me many ESP32 boards. The USB chip kept burning out because of an ungrounded soldering pad, and my soldering iron was shorting the chip. After many trials, the first posture robot worked flawlessly.
## Current progress
| Area | Status |
| —- | —- |
| Posture detection | Working |
| Robot face on the screen | Working |
| LED and touch sensor | Working |
| Basic robot firmware | Working |
| Nudge voice assistant | Working in the laptop app | 
| Dashboard | Working |
| Stage 1 prototype wiring | Working |
| Enclosure | In progress, bezel not done |
| Custom PCB | In progress |
The big Python app and the dashboard are in a private repository. This repository holds the hardware side of Nudge.
## Roadmap
- Finish the enclosure, including the bezel.
- Finish the custom PCB with the ESP32-C3 chip soldered on, to replace the stage 1 carrier board.
- Use a bigger 2.0 inch screen on the final product.
- Add the “thinking moment” check-ins, where Nudge checks in gently instead of telling you off.
- Add keyboard and mouse activity signals, so Nudge can pick a good moment to speak up.
- Plan breaks around meetings.
- Make versions for kids, the gym and yoga.
## Files
| What | Where |
| —- | —- |
| Enclosure files | ‘enclosure/‘ |
| PCB files | ‘pcb/‘ |
| Basic robot firmware | ‘firmware/‘ |
| Documents | ‘docs/‘ |
| Pictures | ‘docs/images/‘ |
| Bill of materials | In this README, and ‘bom.csv’ when it is ready |
### Repository layout
‘’’text
nudge-robot-design/
 README.md
 LICENSE
 docs/
  images/
enclosure/
  step/
  stl/ 
pcb/ 
firmware/
‘’’
## License
MIT. See the LICENSE file. Copyright 2026 Vaishnav Naryal (Gyroid Robotics).
