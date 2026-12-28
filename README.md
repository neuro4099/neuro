# Neuron 2.8 Aatvan

**NeuroOS, your second brain as a living map.**

Make dots and domains, connect them, plan your tasks, and ask an AI that knows what is in there.

Windows · macOS · Linux · runs on your own computer · works without an account

## Overview

NeuroOS keeps your notes, ideas, files, people and tasks on one map instead of in many folders.

- **You** are in the middle.
- **Domains** are the big topics around you, such as Health, Work or Study.
- **Dots** are the things inside a domain: a note, an idea, a file, a person, a task.
- **Links** are the lines that show what belongs together.

Beside the map is an AI chat. It can answer questions about what is on your map, and it can add to the map for you. The app runs on your own computer and opens in its own window.

**New in 2.8**

| New | What it does |
| --- | --- |
| **Task Manager** | A separate place for tasks, as a chart or in 3D folders |
| **`/make` that understands** | Describe what you want, and the AI plans the domains and dots |
| **Light and dark** | Two modes for the whole app |
| **Stalk mode** | Dots hide until your mouse is over their domain |
| **125 icons** | Each domain and dot gets an icon that fits its name |
| **More AI providers** | 21 to choose from, and many show their models before you add a key |
| **Files stay where they are** | Files you add are not copied |
| **3D introduction** | Shows every feature, one by one, when the app opens |

## Benefits

- **See how things connect.** A link between two ideas is a line you can see, not something you have to remember.
- **Start without an account.** Free AI answers with no key. It is slow, one answer every 45 seconds, and you can connect a faster one.
- **Plan quickly.** `/make a plan to open a bakery` gives you a first plan on the map in one step.
- **Ask about your own things.** Answers link to the dots they used, so you can check them.
- **Choose your AI.** Use Claude, GPT, Gemini, many open models, or one that runs on your own computer.
- **Keep your data with you.** Your map is saved on your computer. What goes out is listed below.
- **Make mistakes safely.** Undo takes back changes to the map, even a whole plan.
- **Use fewer apps.** Notes, tasks, files, charts, music, pictures and a terminal are in one window.

## Start

**On Windows:** click `Install NeuroOS.bat` in the list of files above, press the download button, and double-click the file you get. It gets the whole project, builds `NeuroOS.exe` on that computer, and puts the app on the desktop and in the Start menu. Nothing has to be installed first. If Windows says it protected your PC, choose *More info*, then *Run anyway*. Close the NeuroOS window to stop it. To remove it, use *Installed apps* in Windows Settings. Your brain stays.

**From the source, on any computer:**

You need Node.js 18 or newer. Python 3.9 or newer is needed for reading files, search, music, pictures and the full terminal. There is nothing to install from npm or pip.

1. Press the green **Code** button at the top of this page, then **Download ZIP**.
2. Unzip it and open a terminal in that folder.
3. Run:

```bash
node start.mjs
```

NeuroOS opens in its own window at `http://127.0.0.1:5757`. Keep the terminal open while you use it.

### The full Mac app

```bash
xcode-select --install   # once, if you don't have Apple's free command line tools
mac/build.sh
```

This puts **NeuroOS** in your Applications folder. It adds search by meaning and reading the words in pictures and scanned PDFs. Run it again if you move this folder.

### Make the downloads for other computers

`./pack.sh` makes both in `dist/`. They never contain your brain, your files or your keys.

- **NeuroOS-Windows.zip:** `NeuroOS.exe` and a short guide. `node windows/build.mjs` makes only the `.exe`, on any computer. It keeps your brain in `%LOCALAPPDATA%\NeuroOS`, or beside itself when there is a folder named `database` next to it.
- **NeuroOS-Mac-Linux.zip:** open `Start NeuroOS.command` on a Mac, or run `bash start-neuroos.sh` on Linux.

The `.exe` was built and checked on a Mac. Neither it nor the installer has been run on a real Windows computer yet.

## Screen guide

| Where | What it is for |
| --- | --- |
| **Top bar** | Search everything, speak with the microphone, see the AI you are using |
| **Left sidebar** | Go to the map, your workspace, the Task Manager, AI models, plugins and settings |
| **Buttons under the top bar** | Show or hide a domain, or add a new one |
| **The map** | Your dots and domains. This is the main part |
| **Small buttons on the map** | Zoom, stalk mode, tidy up, connect two dots, full view |
| **Right panel** | The AI chat, and tabs for files, notes, music, pictures, charts, code and the terminal |
| **Timeline at the bottom** | Go back in time and see how your brain grew |

### How to do the common things

| To do this | Do this |
| --- | --- |
| Move around the map | Drag the background. Scroll to zoom |
| Open a dot or domain | Click it |
| Move a dot | Drag it |
| Connect two dots | Hold one dot over another, or type `/connect A to B` |
| Put a dot in a domain | Drop it on the domain |
| Add a file | Drop it on the map. It is read and turned into dots |
| Bring back the order | Press the **Tidy** button or type `/tidy` |
| Undo | Press ⌘Z on a Mac or Ctrl+Z on Windows |
| Change between light and dark | **Settings**, then **Mode** |

### Task Manager

Open **Task Manager** in the sidebar, and press **Workspace** to come back. Type a task such as `open shop at 3:00 pm`. While the app is open, it reminds you at that time.

It shows one thing at a time:

- **Chart:** every task is a dot.
- **Folders:** three 3D folders, *To do*, *Do later* and *Done*. Click a task for its menu, or drag it to another folder.

### Keys

| Key | What it does |
| --- | --- |
| ⌘K or Ctrl+K | Search |
| A | Go to the chat |
| M · D · C | New dot · new domain · connect |
| F | Fit everything on the screen |
| + and − | Zoom in and out |
| ← and → | Move through time |
| Delete | Delete what is selected. Undo brings it back |
| ⌘\\ or Ctrl+\\ | Show or hide the right panel |
| Shift-click | Select several dots |
| @ | Mention a dot in the chat |

### The terminal

It is your computer's own command line, with `npm`, `git`, colours and tabs. Only your keyboard can type into it. The AI and connected assistants cannot. On Windows, full-screen programs such as `vim` do not work in it.

## Commands

Several can go in one line, and each line is one undo step.

| Type this | What happens |
| --- | --- |
| `/make a plan to open a bakery` | The AI first works out what you need, then makes the domains, dots and links |
| `/make Morning run in Health` | Makes exactly that dot. Use commas for several |
| `/domain Space` | Makes a domain |
| `/connect Morning run to Health` | Connects two dots or domains. A dot without a domain moves into it |
| `/rename Space to Astronomy` | Gives it a new name |
| `/delete Morning run` | Deletes it. Undo brings it back |
| `/find sleep` | Shows it on the map |
| `/tidy` | Puts everything back in order |
| `/image …` `/play …` `/remember …` | Makes a picture, plays a song, keeps a fact about you |

```text
/domain Space /make Saturn, Jupiter /connect Saturn to Jupiter
```

Plain words work too: *make a dot called Guitar in Health*. The AI can also make these changes when you ask it to.

## AI models

NeuroOS answers right away through **Free AI**, with no key. To add another, open **AI Models** and paste a key. It is tried first, and saved only if it works.

| Provider | What you need |
| --- | --- |
| **Free AI** | Nothing. One answer every 45 seconds |
| **Groq** | Free account. About 1,000 GPT-OSS answers a day |
| **Ollama Cloud** | Free account, light use |
| **Gemini** | Google key, with a free tier |
| **Mistral** | Free plan for trying things out, asks for a phone number |
| **NVIDIA** | Nemotron, Kimi, GLM and more, free for trying things out |
| **Cohere** | Free trial key, not for business use |
| **Hugging Face** | About 100 open models, with a very small free amount |
| **Cerebras, SambaNova** | Fast open models. May ask for a card |
| **Claude, OpenAI, DeepSeek** | A paid key |
| **OpenRouter, Qwen, GLM and others** | Their own key |
| **Ollama, LM Studio** | Nothing. They run on your computer |

Any OpenAI-compatible address works too. Free limits change, so check with the provider. Keys stay in the `.env` file on your computer.

## ChatGPT, Claude and Codex (MCP)

Say *"add this to Health in my brain"* in another assistant, and the dot appears on your map.

**Claude Code**

```bash
claude mcp add --transport http neuroos http://127.0.0.1:5757/mcp
```

**Codex**

```bash
codex mcp add neuroos --url http://127.0.0.1:5757/mcp
```

**ChatGPT** cannot reach your computer directly, so it needs OpenAI's Secure MCP Tunnel. The steps are in the app under **Plugins**.

Assistants can make domains, dots and projects, connect them, rename them, add to notes, and read names and notes. They **cannot** delete anything or read inside your files.

The skill in `skills/neuroos` teaches an assistant when to use which tool.

## Your privacy

Your brain is saved in `database/`. Files you add are not copied: NeuroOS opens them from where they are and keeps only their text for search, in `uploads/`. Pasted pictures and files you edit in the app are kept there too. Back up both folders, and don't delete the originals. NeuroOS only listens on your own computer. These things do go out:

| What | Where it goes |
| --- | --- |
| Your question, matching dots and the text of files you ask about | The AI provider you chose. Free AI is a public service run by Pollinations, so keep private documents away from it |
| Picture descriptions | Hugging Face, then Pollinations |
| Song searches | Audius, Apple and Wikidata |
| What you say to the microphone | Google, when you use Chrome. The Mac app uses Apple's speech recognition |

## Languages it is written in

| Language | Share | What it does here |
| --- | --- | --- |
| **JavaScript** | 70% | The map, the chat, the 3D introduction and the local server |
| **CSS** | 18% | How everything looks, in light and dark |
| **Python** | 9% | Reads files, searches, and handles music and pictures |
| **Swift** | 2% | The Mac app |
| **HTML** | 1% | The page itself |
| **Batch, PowerShell and Shell** | 1% | Installing and starting the app |

The shares are by file size and rounded.

- The map is drawn with **Canvas**, and the 3D introduction with **WebGL**. There is no React or other framework, and no build step.
- The server runs on **Node.js** and uses only what comes with it. The Python part also needs no extra packages.
- Your map is saved as **JSON**. The search index uses **SQLite**.
- Formulas and diagrams in answers use **KaTeX** and **Mermaid**, loaded from the internet only when an answer needs them.
- The icons come from **Lucide**.

You can write in any language in your notes and in the chat. The buttons and menus are in English.

## How it fits together

| Folder or file | What is in it |
| --- | --- |
| `ui/` | The window: plain HTML, CSS and JavaScript, no build step |
| `server.mjs` | AI providers, uploads and saving |
| `mcp.mjs` | The tools other assistants can use |
| `terminal.mjs`, `py/term.py` | The terminal |
| `py/` | Reading files, search, memory, music, pictures |
| `mac/` | The Swift app and its helper |
| `windows/` | What makes `NeuroOS.exe` |
| `portable/`, `pack.sh` | Start files and downloads for other computers |
| `media/` | Pictures and short videos of the app |
| `scripts/` | Small tools, such as the one that makes the icons and the light mode |
| `docs/` | Early design notes |

## Help

| Problem | Try this |
| --- | --- |
| It does not open | Go to `http://127.0.0.1:5757` in your browser |
| The port is taken | Change `PORT` in the `.env` file |
| The answer takes long | Free AI answers once every 45 seconds. A free Groq key is much faster |
| `/make` made only one dot | Describe what you want in a few more words, or choose another AI model |
| Files are not read | From the source, check that `python3 --version` shows 3.9 or newer |
| A file says it was moved | Put the original back. NeuroOS opens it from where it was |
| Dots are far from their domain | Press **Tidy** |
| The map feels slow | In **Settings**, turn off the stars and the moving lights |
| Windows says it protected your PC | Choose *More info*, then *Run anyway*. The app is not signed |
| You do not want the introduction | Turn it off in **Settings**, under **Intro** |

Still stuck? Open the **Issues** tab at the top of this page and say what you did, what happened, and which computer you use. Leave out keys and private notes.
