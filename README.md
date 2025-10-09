# Bayonetta Minecraft Bot (Python + Mineflayer)

This project is a **hybrid Minecraft Java Edition bot**, written in **Python**, using the **JavaScript library [mineflayer](https://github.com/PrismarineJS/mineflayer)** through the Python `javascript` module to create and control in-game bots.

The bot can:
- connect to a Minecraft server as a player;
- automatically execute commands (like `/op`, `/gamemode creative`, `/summon tnt`, etc.);
- spawn multiple “pawn” bots to fill the server;
- monitor server status using the `mcstatus` library.

---

## ⚙️ Requirements

Before running the bot, make sure you have the following installed:

- **Python 3.10+**
- **pip**
- **Node.js** and **npm** (required for `mineflayer`)
- A **Minecraft Java Edition** server

---

## 📦 Installing dependencies

### 🐧 Debian / Ubuntu

```bash
sudo apt update
sudo apt install python3 python3-pip nodejs npm git -y
```
### 🔷Arch Linux

```bash
sudo pacman -Syu python python-pip nodejs npm git --noconfirm
```
### 📂 Project setup

Clone your repository and enter the directory:
```bash
git clone https://github.com/USERNAME/REPOSITORY.git](https://github.com/IlyaP358/minecraft_bot_tntflood.git
cd REPOSITORY
```
(replace USERNAME/REPOSITORY with your actual GitHub repo path)

### 🧩 Python dependencies

Make sure you have a requirements.txt file containing:

```bash
javascript
mcstatus
```

Then install them:

```bash
pip install -r requirements.txt
```

⚙️ Node.js dependencies (for Mineflayer)

mineflayer is a Node.js library that this Python script uses to create Minecraft bots.

Install it using npm:

```bash
npm install mineflayer
```

(You can also use Yarn if you prefer: yarn add mineflayer)
🧠 Configuration

Open your Python script (for example, bot.py) and configure your server connection:

```bash
HOST = 'your.server.ip.or.hostname'
PORT = 25565  # default Minecraft Java Edition port
```

Run the bot

### 🙋Leader bot mode

Run:


```bash
python3 bot.py
```

When prompted:

```bash
Press Enter for the leader bot, or 'f' for mass bots:
```

press Enter to start the main Bayonetta bot.

The leader bot:

    connects to your Minecraft server,

    repeatedly executes /op @a and /gamemode creative @a,

    accepts live console input for commands.

Example:

[Command for Bayonetta]: /say Hello world!

👥 Mass bot mode (pawns)

If you type f instead of pressing Enter, the script will:

    start the main Bayonetta bot in the background,

    automatically spawn additional “pawn” bots,

    make them spam TNT when the server is full.

Example:

Press Enter for the leader bot, or 'f' for mass bots: f

🛠️ How it works
Component	Description
mineflayer	Node.js API that allows bots to join and interact with Minecraft Java servers.
javascript	Python bridge to import and use JavaScript modules.
mcstatus	Library that checks Minecraft server status and player count.
threading	Enables multithreading in Python, allowing multiple bots to act concurrently.
⚡ Console commands

Once the leader bot is online, you can send commands via the console:

/say Hello
/summon lightning_bolt
/tp @a ~ ~100 ~

The bot will repeat the last command every second until you enter a new one.
⚠️ Notes

    This script requires Node.js — without it, mineflayer will not function.

    Some servers have anti-bot protection; connections may fail.

    Use only on your own servers or with explicit permission.

🔍 Troubleshooting

If you see:

ModuleNotFoundError: No module named 'javascript'

→ Install it manually:

pip install javascript

If you see:

mineflayer not found

→ Make sure Node.js is installed and run:

npm install mineflayer

💡 Tips

    Adjust MAX_CONCURRENT_BOTS in the script to control how many pawn bots connect simultaneously.

    You can modify mineflayer.createBot({...}) to include authentication with a Mojang/Microsoft account.

    For local testing, use PaperMC

or Spigot
servers.
