# Cubric Studio

Let Claude make images, video and GIFs in [Cubric Studio](https://cubric.studio), the desktop
app on your computer. Ask for "an image of a red bicycle in a new project" and it lands in your
gallery as a real card, with its prompt and settings saved, ready to edit by hand.

## How it connects

This listing is a skill: it teaches Claude how to work with Cubric Studio's tools. The tools
themselves come from the app. Open **Cubric Studio 2.2.3 or newer**, go to
**Settings > Connect an agent**, and press **Connect** next to Claude Code or Claude Desktop.
Until you do, Claude tells you these steps when you ask for something in Cubric Studio.

By hand in Claude Code, the same thing the button does:

```
/plugin marketplace add https://github.com/MadPonyInteractive/cubric-studio-agents.git
/plugin install cubric-studio@cubric-studio
```

That installs the full Cubric Studio plugin, which includes this same skill, so you can keep or
remove this one afterwards. Install steps for Codex, Antigravity and other agents:
[cubric-studio-agents](https://github.com/MadPonyInteractive/cubric-studio-agents#install).

It works in Claude Code (the terminal, or the Code tab of the Claude desktop app) and in chat in
the Claude desktop app, on the computer where Cubric Studio runs. Claude on the web or on a
phone runs in the cloud and cannot reach an app on your computer.

## What Claude can do once connected

List models and read their prompting guides, create and open projects, generate and edit images
and video (with your own files as references), run Flows, look at the results, rename cards, and
make and edit GIFs.

- **Paid cloud models ask first.** Claude is told the price and must confirm it with you before
  anything is billed. Local models are free and never ask.
- **Downloads ask first.** Installing a model, a Flow or the ComfyUI engine tells Claude the
  download size or the folder, and Claude must confirm it with you before anything downloads.
- **Nothing you made is deleted.** No tool removes a project, a card or a file. The one delete
  tool removes a saved routine (a chain of steps), and Claude is told to use it only when you ask.

## What it runs and connects to

Nothing. This plugin is one skill, a text file of instructions, and an icon. It contains no
code, starts no server, downloads nothing and connects to nothing. Claude never installs the
tools or changes a setting on its own: it tells you the steps above and you choose.

## Privacy Policy

This plugin collects no data and sends nothing anywhere. It keeps no data of its own, so there
is nothing to retain or delete. Your agent's provider sees what your agent sees, including the
pictures it looks at, under that provider's own terms. What the Cubric Studio app itself
collects and stores, which services it shares data with, and how long anything is kept are set
out in the app's privacy policy: [cubric.studio/privacy](https://cubric.studio/privacy/).

## Contact

contact@madponyinteractive.com
