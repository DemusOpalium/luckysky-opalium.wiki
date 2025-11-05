# 🌌 LuckySky-Opalium

A Paper plugin for *Opalium's LuckySky* minigame — transforming complex in-game command-block setups into a single modular plugin.

---

## ✨ Features

- 🎮 Start / Stop / Reset for LuckySky sessions  
- 🧱 Auto-rebuilding safe platform (3 + 1 Blocks)  
- ⚔️ Optional Wither Boss encounters  
- 🧽 Soft- and Hard-Wipes for entities  
- ⏱ Multiple time modes (5 min / 20 min / 60 min)  
- 🧭 Custom spawn & teleport binding  
- 💬 Taunt system & title messages  
- 🪄 Planned: GUI / Inventory control system  

---

## ⚙️ Requirements

- **Paper 1.21.1 or newer**  
- **Java 21 (JDK 21, Temurin recommended)**  
- Works on **Debian / Ubuntu / Windows servers**

---

## 🧩 Repository

🔗 [GitHub Repository](https://github.com/DemusOpalium/luckysky-opalium)

# ⚙️ Installation

1. **Download** the latest LuckySky-Opalium JAR  
   → [GitHub → Actions → Artifacts → LuckySky-Opalium]

2. **Upload** the `.jar` file into your Paper server's `plugins/` folder.  

3. **Restart** your server.  
   Check the console:  


4. **Use basic commands:**


---

### 📋 Recommended setup

| Plugin | Purpose |
|---------|----------|
| **Multiverse-Core** | World management (`/mvtp LuckySky`) |
| **LuckPerms** | Permissions (`luckysky.admin`) |
| **VoiceChat / Essentials** | Optional for immersion |


# 🎮 Commands

All commands are accessible via `/ls` or `/luckysky`.

| Command | Description |
|----------|--------------|
| `/ls start` | Starts a LuckySky session and spawns safe platform |
| `/ls stop` | Stops the running session (keeps blocks) |
| `/ls reset` | Performs a Hard-Wipe (clears entities) |
| `/ls plat` | Builds base 3 + 1 safe platform |
| `/ls plat+` | Expands to 3×3 platform |
| `/ls corridor` | Clears field corridor |
| `/ls mode5` / `/ls mode20` / `/ls mode60` | Sets timer duration |
| `/ls wither` | Spawns Abyssal Wither |
| `/ls taunt_on` / `/ls taunt_off` | Toggle Wither taunts |
| `/ls bind` | Re-binds player spawn to platform |

> 💡 All commands require permission: `luckysky.admin`



# 🛠️ Development

### Build locally

```bash
git clone https://github.com/DemusOpalium/luckysky-opalium.git
cd luckysky-opalium
./gradlew build



