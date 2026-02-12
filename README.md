# 战棋传说 - Tactical Legend

A web-based Tactical RPG / Strategy RPG game built with pure HTML, CSS, and JavaScript.

## 🎮 Features

### Core Mechanics
- **6x6 Grid-based Combat Map** with diverse terrain
  - Plains: Basic terrain
  - Forest: +2 Defense bonus
  - High Ground: +5 Attack bonus
  - Water: -1 Movement penalty
  - Mountain: Impassable

### Unit System
- **3 Classes** with unique stats:
  - 🗡️ **Warrior**: High HP & Defense, melee (range 1)
  - 🏹 **Archer**: Ranged attacks (range 3), high ATK
  - 🔮 **Mage**: Very high ATK, low DEF (range 2)

### Combat System
- Turn-based: Player Phase → Enemy Phase
- Attack damage = ATK - DEF + terrain bonuses
- 15% Critical hit chance (1.5x damage)
- Rock-Paper-Scissors class balance

### AI System
- Basic enemy AI that:
  - Targets closest player unit
  - Moves towards player when out of range
  - Attacks when in range

## 🚀 How to Play

1. Open `index.html` in a web browser
2. **Select a unit** by clicking on it (blue units are yours)
3. Choose an action:
   - **Move**: Click button, then click a highlighted tile
   - **Attack**: Click button, then click an enemy in range (red tiles)
   - **Wait**: End the unit's action
4. End turn by letting all units act (they auto-end when done)
5. Defeat all enemies to win!

## 🎨 Visual Features
- Beautiful fantasy UI with Cinzel font
- Smooth animations and transitions
- Health bars with low HP warning
- Damage popups with critical hit indicators
- Atmospheric color scheme
- Combat log

## 📁 Project Structure
```
tactics-slg-game/
├── index.html    # Complete game (HTML + CSS + JS)
└── README.md     # This file
```

## 🔧 Technical Details
- Pure HTML5/CSS3/JavaScript (no frameworks)
- CSS Grid for board layout
- CSS Animations for smooth effects
- Responsive design
- Self-contained single file

---

**Created with ❤️ for Tactical RPG Fans**
