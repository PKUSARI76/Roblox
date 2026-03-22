# World Market Tycoon — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a multiplayer grocery store tycoon on Roblox where players stock cultural food products from around the world, serve customer NPCs, defend against thieves, form alliances, and compete for territory — all procedurally generated from code via Rojo.

**Architecture:** Server-authoritative game state with procedurally generated shops (no hand-placed Studio objects). All game logic lives in Luau modules synced via Rojo. Client handles UI and input only. DataStoreService for persistence. Modular design — each phase adds systems without rewriting existing ones.

**Tech Stack:** Roblox Studio, Luau, Rojo 7.x, Wally (package manager), Aftman (tool manager), TestEZ (testing), Git

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Game Design Summary](#game-design-summary)
3. [Architecture Overview](#architecture-overview)
4. [File Structure](#file-structure)
5. [Phase 1: Playable Shop MVP](#phase-1-playable-shop-mvp) (16 tasks, full code)
6. [Phase 2: Thieves & Security](#phase-2-thieves--security) (design + outline)
7. [Phase 3: PvP Raids & Social](#phase-3-pvp-raids--social) (design + outline)
8. [Phase 4: Cultural Expansion](#phase-4-cultural-expansion) (design + outline)
9. [Phase 5: Monetization & Launch](#phase-5-monetization--launch) (design + outline)
10. [Appendix A: Rojo Workflow](#appendix-a-rojo-workflow)
11. [Appendix B: Testing Strategy](#appendix-b-testing-strategy)
12. [Appendix C: Economy Balance Sheet](#appendix-c-economy-balance-sheet)

---

## Prerequisites

Before any coding, complete these one-time setup steps:

### Roblox Account & Studio
1. Create a Roblox account at roblox.com (if you don't have one)
2. Buy any amount of Robux (even $1) — this makes you eligible to publish games
3. Confirm Roblox Studio is installed on Windows desktop (you said you have it)
4. Open Studio → verify it launches and you can create a new Baseplate experience

### Development Tools (run in WSL terminal)
```bash
# 1. Install Aftman (Roblox tool manager)
curl -fsSL https://github.com/LPGhatguy/aftman/releases/latest/download/aftman-linux-x86_64.zip -o /tmp/aftman.zip
unzip /tmp/aftman.zip -d /tmp/aftman
mv /tmp/aftman/aftman ~/.local/bin/aftman
chmod +x ~/.local/bin/aftman
aftman self-install

# 2. Verify aftman
aftman --version
```

### Rojo Studio Plugin
1. Open Roblox Studio
2. Go to Plugins → Manage Plugins
3. Search for "Rojo" by Lucien Greathouse
4. Install it
5. You should see a Rojo panel in Studio's toolbar

### WSL/Windows Interop Note
- The project lives at `/home/petrit/world-market-tycoon` (WSL filesystem)
- Rojo runs in WSL: `rojo serve` starts an HTTP server on `localhost:34872`
- Studio (Windows) connects to `localhost:34872` via the Rojo plugin
- WSL2 shares localhost with Windows, so this works out of the box
- If file watching is slow, we can move the project to Windows filesystem as fallback

---

## Game Design Summary

### Core Loop (Phase 1)
```
Stock shelves → Customers arrive → They buy → You earn coins
     ↑                                              ↓
  Restock                              Upgrade shop → More shelves
                                                    → Bigger shop
                                                    → New cultures
```

### Thief & Security System (Phase 2)
- Thief NPCs spawn randomly and attempt to steal products
- 5 thief levels: Petty thief → Shoplifter → Disguised → Gang → Hacker
- Security upgrades: Camera → Alarm → Guard NPC → Sensors → Vault
- Catching a thief rewards bonus coins

### PvP Raids & Alliances (Phase 3)
- Players can hire thieves and send them to raid other players' shops
- Caught thief → sender loses investment + gets wanted poster + victim gets counter-raid
- Alliance system: Partner (2) → Guild (5) → Cartel (10) → Empire (20)
- Alliance benefits: alerts, shared guards, supply discounts, revenue share, mutual defense
- Territory control: map districts claimable by alliances

### Monetization (Phase 5)
- Game Passes: VIP (2x earnings), Security Pro, Culture Collector
- Developer Products: Coin packs, rare items, speed boosts
- Premium Payouts: automatic income from Roblox Premium members
- Seasonal free events tied to cultural holidays (50+/year)

---

## Architecture Overview

### Server-Client Model
```
SERVER (ServerScriptService)          CLIENT (StarterPlayerScripts)
├── All game state                    ├── UI rendering
├── NPC spawning & AI                 ├── Input handling
├── Economy (coins, prices)           ├── Visual effects
├── DataStore persistence             └── RemoteEvent requests
├── Shop building                          ↑
└── Validation of all actions              │
         ↑                                 │
         └──── RemoteEvents/Functions ─────┘
```

**Rule: The client NEVER modifies game state directly. All state changes go through server-validated RemoteEvents.**

### Module Dependency Graph (Phase 1)
```
Server Bootstrap
├── DataManager (loads saved data)
├── PlotManager (assigns shop plots)
├── ShopBuilder (builds shop geometry) ← uses Config, CultureData
├── ProductManager (stock/sell logic) ← uses CurrencyManager
├── CurrencyManager (coin ledger)
├── CustomerManager (NPC spawning & AI) ← uses ProductManager
└── UpgradeManager (shop improvements) ← uses CurrencyManager, ShopBuilder

Client Bootstrap
├── ShopController (interaction handling)
└── HUDController (UI updates)

Shared (ReplicatedStorage)
├── Config (constants)
├── Types (type definitions)
├── CultureData (products & culture info)
└── Remotes (RemoteEvent setup)
```

### Data Flow: Customer Buys a Product
```
1. CustomerManager (server): NPC walks to shelf, picks product
2. ProductManager (server): removes product from shelf, calculates price
3. CurrencyManager (server): adds coins to player
4. RemoteEvent → Client: "CoinUpdate" with new balance
5. HUDController (client): updates coin display
6. Visual: coin particle effect at purchase location
```

---

## File Structure

```
world-market-tycoon/
├── default.project.json              # Rojo → Roblox instance mapping
├── aftman.toml                       # Tool versions (Rojo, Wally, etc.)
├── wally.toml                        # Wally package config
├── wally.lock                        # Wally lockfile (auto-generated)
├── .gitignore
├── src/
│   ├── server/                       # → ServerScriptService
│   │   ├── init.server.luau          # Server bootstrap — starts all systems
│   │   ├── PlotManager.luau          # Plot assignment & lifecycle
│   │   ├── ShopBuilder.luau          # Procedural shop geometry
│   │   ├── ProductManager.luau       # Stock, sell, restock logic
│   │   ├── CurrencyManager.luau      # Coin ledger (add/spend/get)
│   │   ├── CustomerManager.luau      # Customer NPC spawning & AI
│   │   ├── UpgradeManager.luau       # Shop upgrades
│   │   └── DataManager.luau          # DataStore persistence
│   ├── client/                       # → StarterPlayerScripts
│   │   ├── init.client.luau          # Client bootstrap
│   │   ├── ShopController.luau       # Player interaction with shop
│   │   └── HUDController.luau        # HUD updates & animations
│   ├── shared/                       # → ReplicatedStorage.Shared
│   │   ├── Config.luau               # All game constants
│   │   ├── Types.luau                # Type definitions
│   │   ├── CultureData.luau          # Culture products & metadata
│   │   └── Remotes.luau              # RemoteEvent/Function creation
│   └── gui/                          # → StarterGui
│       ├── HUD.luau                  # HUD ScreenGui (coins, alerts)
│       └── ShopUI.luau               # Shop interaction ScreenGui
├── Packages/                         # Wally packages (auto-managed)
├── tests/                            # TestEZ tests
│   ├── shared/
│   │   ├── Config.spec.luau
│   │   └── CultureData.spec.luau
│   └── server/
│       └── CurrencyManager.spec.luau
├── docs/
│   └── superpowers/
│       └── plans/
│           └── 2026-03-22-world-market-tycoon.md  # This file
└── README.md
```

---

## Phase 1: Playable Shop MVP

**Goal:** A player joins → gets a shop → stocks shelves with cultural products → customers buy → player earns coins → upgrades shop → progress saves.

**Estimated effort:** ~2 weeks at 1-2 hours/day

---

### Task 1: Project Scaffold & Tooling

**Files:**
- Create: `aftman.toml`
- Create: `default.project.json`
- Create: `wally.toml`
- Create: `.gitignore`

- [ ] **Step 1: Initialize git repo**

```bash
cd /home/petrit/world-market-tycoon
git init
```

- [ ] **Step 2: Create aftman.toml**

```toml
# aftman.toml
[tools]
rojo = "rojo-rbx/rojo@7.4.4"
wally = "UpliftGames/wally@0.3.2"
selene = "Kampfkarren/selene@0.27.1"
stylua = "JohnnyMorganz/StyLua@0.20.0"
```

- [ ] **Step 3: Install tools via aftman**

```bash
cd /home/petrit/world-market-tycoon
aftman install
```

Verify each:
```bash
rojo --version    # Expected: Rojo 7.4.4
wally --version   # Expected: wally 0.3.2
```

- [ ] **Step 4: Create Rojo project file**

```json
{
  "name": "WorldMarketTycoon",
  "tree": {
    "$className": "DataModel",
    "ServerScriptService": {
      "$className": "ServerScriptService",
      "Server": {
        "$path": "src/server"
      }
    },
    "StarterPlayer": {
      "$className": "StarterPlayer",
      "StarterPlayerScripts": {
        "$className": "StarterPlayerScripts",
        "Client": {
          "$path": "src/client"
        }
      }
    },
    "ReplicatedStorage": {
      "$className": "ReplicatedStorage",
      "Shared": {
        "$path": "src/shared"
      },
      "Packages": {
        "$path": "Packages"
      }
    },
    "StarterGui": {
      "$className": "StarterGui",
      "GameUI": {
        "$path": "src/gui"
      }
    },
    "Workspace": {
      "$className": "Workspace",
      "$properties": {
        "Gravity": 196.2
      },
      "Baseplate": {
        "$className": "Part",
        "$properties": {
          "Size": [512, 1, 512],
          "Position": [0, -0.5, 0],
          "Anchored": true,
          "Color": [0.388, 0.604, 0.286],
          "Material": "Grass",
          "Name": "Baseplate"
        }
      },
      "SpawnLocation": {
        "$className": "SpawnLocation",
        "$properties": {
          "Size": [8, 1, 8],
          "Position": [0, 0.5, 80],
          "Anchored": true,
          "CanCollide": true,
          "Transparency": 1,
          "Duration": 0,
          "Name": "SpawnLocation"
        }
      },
      "Shops": {
        "$className": "Folder"
      },
      "Plots": {
        "$className": "Folder"
      },
      "Customers": {
        "$className": "Folder"
      }
    },
    "Lighting": {
      "$className": "Lighting",
      "$properties": {
        "Ambient": [0.3, 0.3, 0.3],
        "Brightness": 2,
        "ClockTime": 14,
        "OutdoorAmbient": [0.4, 0.4, 0.4]
      }
    }
  }
}
```

- [ ] **Step 5: Create wally.toml**

```toml
[package]
name = "petritkusari/world-market-tycoon"
version = "0.1.0"
registry = "https://github.com/UpliftGames/wally-index"
realm = "shared"

[dev-dependencies]
TestEZ = "roblox/testez@0.4.1"
```

- [ ] **Step 6: Install wally packages**

```bash
cd /home/petrit/world-market-tycoon
wally install
```

- [ ] **Step 7: Create .gitignore**

```
Packages/
wally.lock
*.rbxl
*.rbxlx
*.rbxm
*.rbxmx
```

- [ ] **Step 8: Create source directories**

```bash
mkdir -p src/{server,client,shared,gui}
mkdir -p tests/{server,shared}
```

- [ ] **Step 9: Verify Rojo serves**

```bash
cd /home/petrit/world-market-tycoon
rojo serve
```

Expected: `Rojo server listening on port 34872`

Then in Roblox Studio:
1. Open a new Baseplate
2. Click the Rojo plugin in toolbar
3. Click "Connect" → should connect to localhost:34872
4. Verify "Connected" status

Press Ctrl+C to stop Rojo after verifying.

- [ ] **Step 10: Initial commit**

```bash
git add aftman.toml default.project.json wally.toml .gitignore
git commit -m "chore: scaffold Rojo project with tooling"
```

---

### Task 2: Shared Configuration & Types

**Files:**
- Create: `src/shared/Config.luau`
- Create: `src/shared/Types.luau`

- [ ] **Step 1: Write Config module**

```luau
-- src/shared/Config.luau
local Config = {}

-- Plot layout
Config.PLOT_SIZE = Vector3.new(60, 1, 60)
Config.PLOT_SPACING = 10
Config.PLOTS_PER_ROW = 4
Config.MAX_PLOTS = 16
Config.PLOT_START_POSITION = Vector3.new(-150, 0, -150)

-- Shop dimensions
Config.SHOP_FLOOR_Y = 0.5
Config.SHOP_WALL_HEIGHT = 14
Config.SHOP_WALL_THICKNESS = 1
Config.SHOP_ENTRANCE_WIDTH = 10

-- Shelves
Config.STARTING_SHELVES = 2
Config.MAX_SHELVES = 12
Config.SHELF_WIDTH = 8
Config.SHELF_DEPTH = 3
Config.SHELF_HEIGHT = 6
Config.SHELF_CAPACITY = 6
Config.SHELF_SPACING = 4

-- Economy
Config.STARTING_COINS = 100
Config.RESTOCK_COST_MULTIPLIER = 0.5

-- Customers
Config.CUSTOMER_SPAWN_INTERVAL = 5
Config.MAX_CUSTOMERS_PER_SHOP = 6
Config.CUSTOMER_WALK_SPEED = 10
Config.CUSTOMER_BROWSE_TIME_MIN = 2
Config.CUSTOMER_BROWSE_TIME_MAX = 5
Config.CUSTOMER_BUY_CHANCE = 0.75
Config.CUSTOMER_MAX_ITEMS = 3

-- Upgrades
Config.UPGRADES = {
	SHELF = {
		name = "Extra Shelf",
		description = "Add another shelf to your shop",
		baseCost = 75,
		costMultiplier = 1.5,
		maxLevel = 10,
	},
	SHOP_SIZE = {
		name = "Bigger Shop",
		description = "Expand your shop floor",
		baseCost = 300,
		costMultiplier = 2.0,
		maxLevel = 3,
	},
	AUTO_RESTOCK = {
		name = "Auto Restock",
		description = "Shelves restock automatically",
		baseCost = 500,
		costMultiplier = 1,
		maxLevel = 1,
	},
	CUSTOMER_MAGNET = {
		name = "Customer Magnet",
		description = "Attract more customers",
		baseCost = 200,
		costMultiplier = 1.8,
		maxLevel = 5,
	},
}

-- Culture unlock cost
Config.CULTURE_UNLOCK_COST = 150
Config.STARTING_CULTURE = "albanian"

-- DataStore
Config.DATASTORE_NAME = "WorldMarketTycoon_v1"
Config.AUTOSAVE_INTERVAL = 60

-- Visual
Config.SHOP_FLOOR_COLOR = Color3.fromRGB(200, 180, 150)
Config.SHOP_WALL_COLOR = Color3.fromRGB(240, 235, 220)
Config.SHELF_COLOR = Color3.fromRGB(139, 90, 43)
Config.REGISTER_COLOR = Color3.fromRGB(80, 80, 80)

return Config
```

- [ ] **Step 2: Write Types module**

```luau
-- src/shared/Types.luau
local Types = {}

export type Product = {
	id: string,
	name: string,
	displayName: string,
	wholesalePrice: number,
	retailPrice: number,
	culture: string,
	color: Color3,
}

export type ShelfData = {
	index: number,
	part: BasePart?,
	products: { Product },
	capacity: number,
}

export type ShopState = {
	ownerId: number,
	coins: number,
	shelves: number,
	upgrades: { [string]: number },
	unlockedCultures: { string },
	stockedProducts: { [string]: number },
}

export type CustomerState = {
	npc: Model?,
	state: string,
	targetShelf: BasePart?,
	targetProduct: Product?,
	shopOwnerId: number,
	itemsBought: number,
	maxItems: number,
}

export type PlotInfo = {
	index: number,
	position: Vector3,
	ownerId: number?,
	shopModel: Model?,
	shelves: { ShelfData },
}

export type SaveData = {
	coins: number,
	shelves: number,
	upgrades: { [string]: number },
	unlockedCultures: { string },
	stockedProducts: { [string]: number },
	version: number,
}

return Types
```

- [ ] **Step 3: Verify modules load in Rojo**

Start `rojo serve`, connect Studio, check ReplicatedStorage.Shared contains Config and Types.

- [ ] **Step 4: Commit**

```bash
git add src/shared/Config.luau src/shared/Types.luau
git commit -m "feat: add shared Config and Types modules"
```

---

### Task 3: Culture Data

**Files:**
- Create: `src/shared/CultureData.luau`

- [ ] **Step 1: Write CultureData module with 5 starter cultures**

```luau
-- src/shared/CultureData.luau
local CultureData = {}

CultureData.cultures = {
	albanian = {
		id = "albanian",
		name = "Albanian Corner",
		flagEmoji = "AL",
		themeColor = Color3.fromRGB(229, 20, 0),
		products = {
			{
				id = "alb_burek",
				name = "Burek",
				displayName = "Burek",
				wholesalePrice = 5,
				retailPrice = 12,
				culture = "albanian",
				color = Color3.fromRGB(210, 160, 60),
			},
			{
				id = "alb_trilece",
				name = "Trilece",
				displayName = "Trilece",
				wholesalePrice = 8,
				retailPrice = 18,
				culture = "albanian",
				color = Color3.fromRGB(255, 230, 180),
			},
			{
				id = "alb_kos",
				name = "Kos",
				displayName = "Kos (Yogurt)",
				wholesalePrice = 3,
				retailPrice = 8,
				culture = "albanian",
				color = Color3.fromRGB(255, 255, 240),
			},
			{
				id = "alb_fli",
				name = "Fli",
				displayName = "Fli",
				wholesalePrice = 10,
				retailPrice = 22,
				culture = "albanian",
				color = Color3.fromRGB(200, 150, 50),
			},
			{
				id = "alb_baklava",
				name = "Baklava",
				displayName = "Baklava",
				wholesalePrice = 7,
				retailPrice = 16,
				culture = "albanian",
				color = Color3.fromRGB(180, 120, 40),
			},
			{
				id = "alb_byrek_spinaq",
				name = "ByrekSpinaq",
				displayName = "Byrek me Spinaq",
				wholesalePrice = 6,
				retailPrice = 14,
				culture = "albanian",
				color = Color3.fromRGB(60, 140, 60),
			},
		},
	},
	japanese = {
		id = "japanese",
		name = "Japanese Corner",
		flagEmoji = "JP",
		themeColor = Color3.fromRGB(188, 0, 45),
		products = {
			{
				id = "jpn_pocky",
				name = "Pocky",
				displayName = "Pocky",
				wholesalePrice = 4,
				retailPrice = 10,
				culture = "japanese",
				color = Color3.fromRGB(200, 50, 50),
			},
			{
				id = "jpn_ramen",
				name = "Ramen",
				displayName = "Ramen",
				wholesalePrice = 6,
				retailPrice = 14,
				culture = "japanese",
				color = Color3.fromRGB(255, 200, 100),
			},
			{
				id = "jpn_matcha",
				name = "Matcha",
				displayName = "Matcha Tea",
				wholesalePrice = 8,
				retailPrice = 20,
				culture = "japanese",
				color = Color3.fromRGB(100, 180, 80),
			},
			{
				id = "jpn_mochi",
				name = "Mochi",
				displayName = "Mochi",
				wholesalePrice = 5,
				retailPrice = 12,
				culture = "japanese",
				color = Color3.fromRGB(255, 200, 220),
			},
			{
				id = "jpn_onigiri",
				name = "Onigiri",
				displayName = "Onigiri",
				wholesalePrice = 3,
				retailPrice = 8,
				culture = "japanese",
				color = Color3.fromRGB(240, 240, 240),
			},
			{
				id = "jpn_takoyaki",
				name = "Takoyaki",
				displayName = "Takoyaki",
				wholesalePrice = 6,
				retailPrice = 15,
				culture = "japanese",
				color = Color3.fromRGB(180, 130, 60),
			},
		},
	},
	american = {
		id = "american",
		name = "American Corner",
		flagEmoji = "US",
		themeColor = Color3.fromRGB(0, 40, 104),
		products = {
			{
				id = "usa_hotdog",
				name = "HotDog",
				displayName = "Hot Dog",
				wholesalePrice = 3,
				retailPrice = 8,
				culture = "american",
				color = Color3.fromRGB(200, 100, 50),
			},
			{
				id = "usa_burger",
				name = "Burger",
				displayName = "Burger",
				wholesalePrice = 5,
				retailPrice = 12,
				culture = "american",
				color = Color3.fromRGB(160, 80, 30),
			},
			{
				id = "usa_oreos",
				name = "Oreos",
				displayName = "Oreos",
				wholesalePrice = 4,
				retailPrice = 10,
				culture = "american",
				color = Color3.fromRGB(30, 30, 30),
			},
			{
				id = "usa_doritos",
				name = "Doritos",
				displayName = "Doritos",
				wholesalePrice = 3,
				retailPrice = 8,
				culture = "american",
				color = Color3.fromRGB(255, 100, 0),
			},
			{
				id = "usa_cola",
				name = "Cola",
				displayName = "Cola",
				wholesalePrice = 2,
				retailPrice = 6,
				culture = "american",
				color = Color3.fromRGB(100, 20, 20),
			},
			{
				id = "usa_mac_cheese",
				name = "MacCheese",
				displayName = "Mac & Cheese",
				wholesalePrice = 4,
				retailPrice = 10,
				culture = "american",
				color = Color3.fromRGB(255, 200, 50),
			},
		},
	},
	mexican = {
		id = "mexican",
		name = "Mexican Corner",
		flagEmoji = "MX",
		themeColor = Color3.fromRGB(0, 104, 71),
		products = {
			{
				id = "mex_taco",
				name = "Taco",
				displayName = "Taco",
				wholesalePrice = 4,
				retailPrice = 10,
				culture = "mexican",
				color = Color3.fromRGB(220, 180, 80),
			},
			{
				id = "mex_churros",
				name = "Churros",
				displayName = "Churros",
				wholesalePrice = 3,
				retailPrice = 8,
				culture = "mexican",
				color = Color3.fromRGB(180, 130, 50),
			},
			{
				id = "mex_horchata",
				name = "Horchata",
				displayName = "Horchata",
				wholesalePrice = 5,
				retailPrice = 12,
				culture = "mexican",
				color = Color3.fromRGB(240, 230, 210),
			},
			{
				id = "mex_elote",
				name = "Elote",
				displayName = "Elote",
				wholesalePrice = 3,
				retailPrice = 8,
				culture = "mexican",
				color = Color3.fromRGB(255, 230, 100),
			},
			{
				id = "mex_tamale",
				name = "Tamale",
				displayName = "Tamale",
				wholesalePrice = 6,
				retailPrice = 14,
				culture = "mexican",
				color = Color3.fromRGB(200, 160, 80),
			},
			{
				id = "mex_guac",
				name = "Guacamole",
				displayName = "Guacamole",
				wholesalePrice = 5,
				retailPrice = 12,
				culture = "mexican",
				color = Color3.fromRGB(80, 160, 60),
			},
		},
	},
	italian = {
		id = "italian",
		name = "Italian Corner",
		flagEmoji = "IT",
		themeColor = Color3.fromRGB(0, 146, 70),
		products = {
			{
				id = "ita_pizza",
				name = "Pizza",
				displayName = "Pizza",
				wholesalePrice = 6,
				retailPrice = 15,
				culture = "italian",
				color = Color3.fromRGB(220, 60, 30),
			},
			{
				id = "ita_gelato",
				name = "Gelato",
				displayName = "Gelato",
				wholesalePrice = 5,
				retailPrice = 12,
				culture = "italian",
				color = Color3.fromRGB(255, 200, 220),
			},
			{
				id = "ita_espresso",
				name = "Espresso",
				displayName = "Espresso",
				wholesalePrice = 4,
				retailPrice = 10,
				culture = "italian",
				color = Color3.fromRGB(60, 30, 10),
			},
			{
				id = "ita_pasta",
				name = "Pasta",
				displayName = "Pasta",
				wholesalePrice = 4,
				retailPrice = 10,
				culture = "italian",
				color = Color3.fromRGB(240, 220, 150),
			},
			{
				id = "ita_tiramisu",
				name = "Tiramisu",
				displayName = "Tiramisu",
				wholesalePrice = 8,
				retailPrice = 18,
				culture = "italian",
				color = Color3.fromRGB(160, 120, 80),
			},
			{
				id = "ita_bruschetta",
				name = "Bruschetta",
				displayName = "Bruschetta",
				wholesalePrice = 5,
				retailPrice = 12,
				culture = "italian",
				color = Color3.fromRGB(200, 80, 40),
			},
		},
	},
}

-- Build flat product lookup
CultureData.productsById = {}
for _, culture in CultureData.cultures do
	for _, product in culture.products do
		CultureData.productsById[product.id] = product
	end
end

function CultureData.getCulture(cultureId: string)
	return CultureData.cultures[cultureId]
end

function CultureData.getProducts(cultureId: string): { any }
	local culture = CultureData.cultures[cultureId]
	if culture then
		return culture.products
	end
	return {}
end

function CultureData.getCultureList(): { { id: string, name: string } }
	local list = {}
	for id, culture in CultureData.cultures do
		table.insert(list, { id = id, name = culture.name })
	end
	return list
end

return CultureData
```

- [ ] **Step 2: Commit**

```bash
git add src/shared/CultureData.luau
git commit -m "feat: add CultureData with 5 starter cultures (30 products)"
```

---

### Task 4: Remote Events Setup

**Files:**
- Create: `src/shared/Remotes.luau`

- [ ] **Step 1: Write Remotes module**

This module creates all RemoteEvents and RemoteFunctions when first required. Both server and client require it to get references.

```luau
-- src/shared/Remotes.luau
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local RunService = game:GetService("RunService")

local Remotes = {}

-- Remote event definitions: name → type
local EVENTS = {
	-- Server → Client
	"CoinUpdate",        -- coins: number
	"ShopUpdate",        -- shopData table
	"CustomerSpawned",   -- npcModel, shopOwnerId
	"CustomerLeft",      -- npcModel
	"ProductSold",       -- productId, shelfIndex, coinsEarned
	"AlertMessage",      -- message: string, alertType: string

	-- Client → Server
	"RequestRestock",    -- shelfIndex: number, productId: string
	"RequestUpgrade",    -- upgradeId: string
	"RequestCultureUnlock", -- cultureId: string
}

local FUNCTIONS = {
	"GetShopData",       -- () → SaveData
}

local remotesFolder = ReplicatedStorage:FindFirstChild("Remotes")

if RunService:IsServer() then
	-- Server creates the remotes
	if not remotesFolder then
		remotesFolder = Instance.new("Folder")
		remotesFolder.Name = "Remotes"
		remotesFolder.Parent = ReplicatedStorage
	end

	for _, name in EVENTS do
		if not remotesFolder:FindFirstChild(name) then
			local remote = Instance.new("RemoteEvent")
			remote.Name = name
			remote.Parent = remotesFolder
		end
	end

	for _, name in FUNCTIONS do
		if not remotesFolder:FindFirstChild(name) then
			local remote = Instance.new("RemoteFunction")
			remote.Name = name
			remote.Parent = remotesFolder
		end
	end
else
	-- Client waits for the folder
	remotesFolder = ReplicatedStorage:WaitForChild("Remotes", 10)
end

function Remotes.getEvent(name: string): RemoteEvent
	return remotesFolder:WaitForChild(name, 5)
end

function Remotes.getFunction(name: string): RemoteFunction
	return remotesFolder:WaitForChild(name, 5)
end

return Remotes
```

- [ ] **Step 2: Commit**

```bash
git add src/shared/Remotes.luau
git commit -m "feat: add Remotes module for client-server communication"
```

---

### Task 5: Plot System

**Files:**
- Create: `src/server/PlotManager.luau`

The plot system creates a grid of shop plots in the world and assigns them to players.

- [ ] **Step 1: Write PlotManager**

```luau
-- src/server/PlotManager.luau
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Config = require(ReplicatedStorage:WaitForChild("Shared"):WaitForChild("Config"))

local PlotManager = {}

local plots = {}       -- index → PlotInfo
local playerPlots = {} -- playerId → plot index

function PlotManager.initialize()
	local plotsFolder = workspace:WaitForChild("Plots")

	for row = 0, math.ceil(Config.MAX_PLOTS / Config.PLOTS_PER_ROW) - 1 do
		for col = 0, Config.PLOTS_PER_ROW - 1 do
			local index = row * Config.PLOTS_PER_ROW + col + 1
			if index > Config.MAX_PLOTS then
				break
			end

			local x = Config.PLOT_START_POSITION.X + col * (Config.PLOT_SIZE.X + Config.PLOT_SPACING)
			local z = Config.PLOT_START_POSITION.Z + row * (Config.PLOT_SIZE.Z + Config.PLOT_SPACING)
			local position = Vector3.new(x, Config.SHOP_FLOOR_Y, z)

			-- Create visible plot marker
			local marker = Instance.new("Part")
			marker.Name = "Plot_" .. index
			marker.Size = Vector3.new(Config.PLOT_SIZE.X, 0.2, Config.PLOT_SIZE.Z)
			marker.Position = position
			marker.Anchored = true
			marker.Color = Color3.fromRGB(100, 160, 100)
			marker.Material = Enum.Material.Grass
			marker.Transparency = 0.5
			marker.CanCollide = false
			marker.Parent = plotsFolder

			-- Billboard showing plot number
			local billboard = Instance.new("BillboardGui")
			billboard.Size = UDim2.new(0, 100, 0, 40)
			billboard.StudsOffset = Vector3.new(0, 10, 0)
			billboard.AlwaysOnTop = true
			billboard.Parent = marker

			local label = Instance.new("TextLabel")
			label.Size = UDim2.new(1, 0, 1, 0)
			label.BackgroundTransparency = 1
			label.Text = "Shop #" .. index .. "\n(Available)"
			label.TextColor3 = Color3.new(1, 1, 1)
			label.TextScaled = true
			label.Font = Enum.Font.GothamBold
			label.Parent = billboard

			plots[index] = {
				index = index,
				position = position,
				ownerId = nil,
				shopModel = nil,
				shelves = {},
				marker = marker,
				label = label,
			}
		end
	end

	local plotCount = 0
	for _ in plots do
		plotCount = plotCount + 1
	end
	print("[PlotManager] Initialized " .. plotCount .. " plots")
end

function PlotManager.assignPlot(player: Player)
	-- Check if player already has a plot
	if playerPlots[player.UserId] then
		return plots[playerPlots[player.UserId]]
	end

	-- Find first available plot
	for index, plot in plots do
		if plot.ownerId == nil then
			plot.ownerId = player.UserId
			playerPlots[player.UserId] = index

			-- Update marker
			plot.marker.Color = Color3.fromRGB(100, 100, 200)
			plot.marker.Transparency = 0.8
			plot.label.Text = player.DisplayName .. "'s Shop"

			print("[PlotManager] Assigned plot " .. index .. " to " .. player.Name)
			return plot
		end
	end

	warn("[PlotManager] No plots available for " .. player.Name)
	return nil
end

function PlotManager.releasePlot(player: Player)
	local plotIndex = playerPlots[player.UserId]
	if not plotIndex then
		return
	end

	local plot = plots[plotIndex]

	-- Clean up shop model
	if plot.shopModel then
		plot.shopModel:Destroy()
		plot.shopModel = nil
	end

	plot.ownerId = nil
	plot.shelves = {}
	plot.marker.Color = Color3.fromRGB(100, 160, 100)
	plot.marker.Transparency = 0.5
	plot.label.Text = "Shop #" .. plotIndex .. "\n(Available)"

	playerPlots[player.UserId] = nil
	print("[PlotManager] Released plot " .. plotIndex)
end

function PlotManager.getPlot(player: Player)
	local index = playerPlots[player.UserId]
	if index then
		return plots[index]
	end
	return nil
end

function PlotManager.getPlotByIndex(index: number)
	return plots[index]
end

return PlotManager
```

- [ ] **Step 2: Commit**

```bash
git add src/server/PlotManager.luau
git commit -m "feat: add PlotManager with grid layout and plot assignment"
```

---

### Task 6: Shop Builder (Procedural Geometry)

**Files:**
- Create: `src/server/ShopBuilder.luau`

This is the core visual module — it procedurally creates the entire shop from code (walls, floor, shelves, register, signs) so nothing needs to be hand-placed in Studio.

- [ ] **Step 1: Write ShopBuilder**

```luau
-- src/server/ShopBuilder.luau
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Shared = ReplicatedStorage:WaitForChild("Shared")
local Config = require(Shared:WaitForChild("Config"))

local ShopBuilder = {}

-- Helper: create a part with common properties
local function makePart(name, size, position, color, material, parent)
	local part = Instance.new("Part")
	part.Name = name
	part.Size = size
	part.Position = position
	part.Anchored = true
	part.Color = color
	part.Material = material or Enum.Material.SmoothPlastic
	part.Parent = parent
	return part
end

-- Helper: add a text label above a part
local function addLabel(part, text, offset)
	local billboard = Instance.new("BillboardGui")
	billboard.Size = UDim2.new(0, 150, 0, 50)
	billboard.StudsOffset = offset or Vector3.new(0, 3, 0)
	billboard.AlwaysOnTop = false
	billboard.Parent = part

	local label = Instance.new("TextLabel")
	label.Size = UDim2.new(1, 0, 1, 0)
	label.BackgroundTransparency = 1
	label.Text = text
	label.TextColor3 = Color3.new(1, 1, 1)
	label.TextStrokeTransparency = 0.5
	label.TextScaled = true
	label.Font = Enum.Font.GothamBold
	label.Parent = billboard

	return label
end

function ShopBuilder.buildShop(plot, data)
	local model = Instance.new("Model")
	model.Name = "Shop_" .. plot.ownerId

	local pos = plot.position
	local sizeX = Config.PLOT_SIZE.X
	local sizeZ = Config.PLOT_SIZE.Z
	local wallH = Config.SHOP_WALL_HEIGHT
	local wallT = Config.SHOP_WALL_THICKNESS
	local entrW = Config.SHOP_ENTRANCE_WIDTH

	-- Floor
	makePart(
		"Floor",
		Vector3.new(sizeX, 1, sizeZ),
		pos,
		Config.SHOP_FLOOR_COLOR,
		Enum.Material.WoodPlanks,
		model
	)

	-- Back wall (full width)
	makePart(
		"WallBack",
		Vector3.new(sizeX, wallH, wallT),
		Vector3.new(pos.X, pos.Y + wallH / 2, pos.Z - sizeZ / 2 + wallT / 2),
		Config.SHOP_WALL_COLOR,
		Enum.Material.Concrete,
		model
	)

	-- Left wall (full depth)
	makePart(
		"WallLeft",
		Vector3.new(wallT, wallH, sizeZ),
		Vector3.new(pos.X - sizeX / 2 + wallT / 2, pos.Y + wallH / 2, pos.Z),
		Config.SHOP_WALL_COLOR,
		Enum.Material.Concrete,
		model
	)

	-- Right wall (full depth)
	makePart(
		"WallRight",
		Vector3.new(wallT, wallH, sizeZ),
		Vector3.new(pos.X + sizeX / 2 - wallT / 2, pos.Y + wallH / 2, pos.Z),
		Config.SHOP_WALL_COLOR,
		Enum.Material.Concrete,
		model
	)

	-- Front wall — two sections with entrance gap in the middle
	local frontWallWidth = (sizeX - entrW) / 2
	-- Left section
	makePart(
		"WallFrontLeft",
		Vector3.new(frontWallWidth, wallH, wallT),
		Vector3.new(
			pos.X - sizeX / 2 + frontWallWidth / 2,
			pos.Y + wallH / 2,
			pos.Z + sizeZ / 2 - wallT / 2
		),
		Config.SHOP_WALL_COLOR,
		Enum.Material.Concrete,
		model
	)
	-- Right section
	makePart(
		"WallFrontRight",
		Vector3.new(frontWallWidth, wallH, wallT),
		Vector3.new(
			pos.X + sizeX / 2 - frontWallWidth / 2,
			pos.Y + wallH / 2,
			pos.Z + sizeZ / 2 - wallT / 2
		),
		Config.SHOP_WALL_COLOR,
		Enum.Material.Concrete,
		model
	)

	-- Register (near entrance)
	local register = makePart(
		"Register",
		Vector3.new(4, 3, 3),
		Vector3.new(pos.X + sizeX / 4, pos.Y + 2, pos.Z + sizeZ / 2 - 6),
		Config.REGISTER_COLOR,
		Enum.Material.Metal,
		model
	)
	addLabel(register, "Register", Vector3.new(0, 3, 0))

	-- Shop sign above entrance
	local sign = makePart(
		"ShopSign",
		Vector3.new(entrW + 4, 3, 0.5),
		Vector3.new(pos.X, pos.Y + wallH + 2, pos.Z + sizeZ / 2),
		Color3.fromRGB(40, 40, 120),
		Enum.Material.Neon,
		model
	)
	addLabel(sign, "WORLD MARKET", Vector3.new(0, 0, 0))

	-- Entrance spawn point (where customers appear)
	local entrance = Instance.new("Part")
	entrance.Name = "Entrance"
	entrance.Size = Vector3.new(2, 0.1, 2)
	entrance.Position = Vector3.new(pos.X, pos.Y + 1, pos.Z + sizeZ / 2 + 3)
	entrance.Anchored = true
	entrance.Transparency = 1
	entrance.CanCollide = false
	entrance.Parent = model

	-- Exit point (same as entrance for now)
	local exitPoint = Instance.new("Part")
	exitPoint.Name = "Exit"
	exitPoint.Size = Vector3.new(2, 0.1, 2)
	exitPoint.Position = Vector3.new(pos.X, pos.Y + 1, pos.Z + sizeZ / 2 + 5)
	exitPoint.Anchored = true
	exitPoint.Transparency = 1
	exitPoint.CanCollide = false
	exitPoint.Parent = model

	model.Parent = workspace:WaitForChild("Shops")
	plot.shopModel = model

	-- Build shelves
	local shelfCount = data and data.shelves or Config.STARTING_SHELVES
	ShopBuilder.buildShelves(plot, shelfCount)

	return model
end

function ShopBuilder.buildShelves(plot, count)
	local model = plot.shopModel
	if not model then
		return
	end

	-- Remove existing shelves
	for _, child in model:GetChildren() do
		if child.Name:match("^Shelf_") then
			child:Destroy()
		end
	end
	plot.shelves = {}

	local pos = plot.position
	local shelfW = Config.SHELF_WIDTH
	local shelfD = Config.SHELF_DEPTH
	local shelfH = Config.SHELF_HEIGHT
	local spacing = Config.SHELF_SPACING

	-- Calculate shelf layout (rows, 2 per row)
	local shelvesPerRow = 2
	local startX = pos.X - (shelvesPerRow * shelfW + (shelvesPerRow - 1) * spacing) / 2 + shelfW / 2
	local startZ = pos.Z - Config.PLOT_SIZE.Z / 2 + 8

	for i = 1, count do
		local row = math.ceil(i / shelvesPerRow) - 1
		local col = (i - 1) % shelvesPerRow

		local shelfX = startX + col * (shelfW + spacing)
		local shelfZ = startZ + row * (shelfD + spacing + 4)
		local shelfPos = Vector3.new(shelfX, pos.Y + shelfH / 2 + 0.5, shelfZ)

		local shelf = makePart(
			"Shelf_" .. i,
			Vector3.new(shelfW, shelfH, shelfD),
			shelfPos,
			Config.SHELF_COLOR,
			Enum.Material.Wood,
			model
		)

		-- Add shelf number label
		addLabel(shelf, "Shelf " .. i, Vector3.new(0, shelfH / 2 + 1, 0))

		-- Add ProximityPrompt for restocking
		local prompt = Instance.new("ProximityPrompt")
		prompt.ObjectText = "Shelf " .. i
		prompt.ActionText = "Restock"
		prompt.HoldDuration = 0.3
		prompt.MaxActivationDistance = 10
		prompt.Parent = shelf

		-- Product display slots (invisible until stocked)
		local slotFolder = Instance.new("Folder")
		slotFolder.Name = "ProductSlots"
		slotFolder.Parent = shelf

		for slot = 1, Config.SHELF_CAPACITY do
			local slotCol = (slot - 1) % 3
			local slotRow = math.floor((slot - 1) / 3)
			local slotPart = Instance.new("Part")
			slotPart.Name = "Slot_" .. slot
			slotPart.Size = Vector3.new(2, 2, 2)
			slotPart.Position = Vector3.new(
				shelfPos.X - shelfW / 2 + 2 + slotCol * 2.5,
				shelfPos.Y - shelfH / 2 + 1.5 + slotRow * 2.5,
				shelfPos.Z
			)
			slotPart.Anchored = true
			slotPart.Transparency = 1
			slotPart.CanCollide = false
			slotPart.Parent = slotFolder
		end

		table.insert(plot.shelves, {
			index = i,
			part = shelf,
			products = {},
			capacity = Config.SHELF_CAPACITY,
		})
	end

	print("[ShopBuilder] Built " .. count .. " shelves for plot " .. plot.index)
end

function ShopBuilder.addProductVisual(shelf, slotIndex, product)
	local slotFolder = shelf.part:FindFirstChild("ProductSlots")
	if not slotFolder then
		return
	end

	local slot = slotFolder:FindFirstChild("Slot_" .. slotIndex)
	if not slot then
		return
	end

	-- Remove existing visual
	local existing = slot:FindFirstChild("ProductVisual")
	if existing then
		existing:Destroy()
	end

	-- Create product visual
	local visual = Instance.new("Part")
	visual.Name = "ProductVisual"
	visual.Size = Vector3.new(1.5, 1.5, 1.5)
	visual.Position = slot.Position
	visual.Anchored = true
	visual.Color = product.color
	visual.Material = Enum.Material.SmoothPlastic
	visual.CanCollide = false
	visual.Parent = slot

	-- Product name label
	local billboard = Instance.new("BillboardGui")
	billboard.Size = UDim2.new(0, 100, 0, 30)
	billboard.StudsOffset = Vector3.new(0, 1.5, 0)
	billboard.AlwaysOnTop = false
	billboard.Parent = visual

	local label = Instance.new("TextLabel")
	label.Size = UDim2.new(1, 0, 1, 0)
	label.BackgroundTransparency = 1
	label.Text = product.displayName .. "\n$" .. product.retailPrice
	label.TextColor3 = Color3.new(1, 1, 1)
	label.TextStrokeTransparency = 0.3
	label.TextScaled = true
	label.Font = Enum.Font.Gotham
	label.Parent = billboard
end

function ShopBuilder.removeProductVisual(shelf, slotIndex)
	local slotFolder = shelf.part:FindFirstChild("ProductSlots")
	if not slotFolder then
		return
	end

	local slot = slotFolder:FindFirstChild("Slot_" .. slotIndex)
	if not slot then
		return
	end

	local existing = slot:FindFirstChild("ProductVisual")
	if existing then
		existing:Destroy()
	end
end

return ShopBuilder
```

- [ ] **Step 2: Test in Studio**

Start `rojo serve`, connect Studio, add a temporary test in the server script to call `ShopBuilder.buildShop` with a fake plot. Verify walls, floor, shelves, and sign appear correctly. Delete the test after.

- [ ] **Step 3: Commit**

```bash
git add src/server/ShopBuilder.luau
git commit -m "feat: add ShopBuilder with procedural walls, shelves, and product slots"
```

---

### Task 7: Currency Manager

**Files:**
- Create: `src/server/CurrencyManager.luau`

- [ ] **Step 1: Write CurrencyManager**

```luau
-- src/server/CurrencyManager.luau
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Shared = ReplicatedStorage:WaitForChild("Shared")
local Config = require(Shared:WaitForChild("Config"))
local Remotes = require(Shared:WaitForChild("Remotes"))

local CurrencyManager = {}

local playerCoins = {} -- userId → coins

function CurrencyManager.initialize(player: Player, startingCoins: number?)
	playerCoins[player.UserId] = startingCoins or Config.STARTING_COINS
	CurrencyManager._sendUpdate(player)
end

function CurrencyManager.getCoins(player: Player): number
	return playerCoins[player.UserId] or 0
end

function CurrencyManager.addCoins(player: Player, amount: number)
	if amount <= 0 then
		return
	end
	local userId = player.UserId
	playerCoins[userId] = (playerCoins[userId] or 0) + amount
	CurrencyManager._sendUpdate(player)
end

function CurrencyManager.spendCoins(player: Player, amount: number): boolean
	if amount <= 0 then
		return false
	end
	local userId = player.UserId
	local current = playerCoins[userId] or 0
	if current < amount then
		return false
	end
	playerCoins[userId] = current - amount
	CurrencyManager._sendUpdate(player)
	return true
end

function CurrencyManager.setCoins(player: Player, amount: number)
	playerCoins[player.UserId] = math.max(0, amount)
	CurrencyManager._sendUpdate(player)
end

function CurrencyManager.cleanup(player: Player)
	playerCoins[player.UserId] = nil
end

function CurrencyManager._sendUpdate(player: Player)
	local coinEvent = Remotes.getEvent("CoinUpdate")
	if coinEvent then
		coinEvent:FireClient(player, playerCoins[player.UserId] or 0)
	end
end

return CurrencyManager
```

- [ ] **Step 2: Commit**

```bash
git add src/server/CurrencyManager.luau
git commit -m "feat: add CurrencyManager with coin ledger and client sync"
```

---

### Task 8: Product Manager

**Files:**
- Create: `src/server/ProductManager.luau`

Handles stocking products onto shelves and selling them when customers buy.

- [ ] **Step 1: Write ProductManager**

```luau
-- src/server/ProductManager.luau
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Shared = ReplicatedStorage:WaitForChild("Shared")
local Config = require(Shared:WaitForChild("Config"))
local CultureData = require(Shared:WaitForChild("CultureData"))
local Remotes = require(Shared:WaitForChild("Remotes"))

local ShopBuilder -- forward declaration, set in initialize()
local CurrencyManager -- forward declaration

local ProductManager = {}

function ProductManager.initialize(shopBuilderRef, currencyManagerRef)
	ShopBuilder = shopBuilderRef
	CurrencyManager = currencyManagerRef
end

-- Stock a product onto a shelf slot
function ProductManager.stockProduct(plot, shelfIndex: number, productId: string): boolean
	local shelf = plot.shelves[shelfIndex]
	if not shelf then
		return false
	end

	local product = CultureData.productsById[productId]
	if not product then
		return false
	end

	-- Find first empty slot
	local slotIndex = nil
	for i = 1, shelf.capacity do
		if not shelf.products[i] then
			slotIndex = i
			break
		end
	end

	if not slotIndex then
		return false -- shelf full
	end

	shelf.products[slotIndex] = product

	-- Show visual
	ShopBuilder.addProductVisual(shelf, slotIndex, product)

	return true
end

-- Restock a full shelf with a specific product (player action)
function ProductManager.restockShelf(player: Player, plot, shelfIndex: number, productId: string): boolean
	local shelf = plot.shelves[shelfIndex]
	if not shelf then
		return false
	end

	local product = CultureData.productsById[productId]
	if not product then
		return false
	end

	-- Check player has unlocked this culture
	-- (validation done at caller level)

	-- Count empty slots
	local emptySlots = 0
	for i = 1, shelf.capacity do
		if not shelf.products[i] then
			emptySlots = emptySlots + 1
		end
	end

	if emptySlots == 0 then
		return false
	end

	-- Calculate cost
	local costPerItem = math.floor(product.wholesalePrice * Config.RESTOCK_COST_MULTIPLIER)
	local totalCost = costPerItem * emptySlots

	-- Try to spend coins
	if not CurrencyManager.spendCoins(player, totalCost) then
		-- Send alert about insufficient funds
		local alertEvent = Remotes.getEvent("AlertMessage")
		if alertEvent then
			alertEvent:FireClient(player, "Not enough coins! Need $" .. totalCost, "warning")
		end
		return false
	end

	-- Stock all empty slots
	for i = 1, shelf.capacity do
		if not shelf.products[i] then
			shelf.products[i] = product
			ShopBuilder.addProductVisual(shelf, i, product)
		end
	end

	return true
end

-- Customer buys a product from a shelf (called by CustomerManager)
function ProductManager.sellProduct(plot, shelfIndex: number, slotIndex: number): { product: any, price: number }?
	local shelf = plot.shelves[shelfIndex]
	if not shelf then
		return nil
	end

	local product = shelf.products[slotIndex]
	if not product then
		return nil
	end

	-- Remove from shelf
	shelf.products[slotIndex] = nil
	ShopBuilder.removeProductVisual(shelf, slotIndex)

	return {
		product = product,
		price = product.retailPrice,
	}
end

-- Get a random stocked product location for customer AI
function ProductManager.findRandomProduct(plot): { shelfIndex: number, slotIndex: number, product: any }?
	-- Collect all stocked slots
	local stocked = {}
	for si, shelf in plot.shelves do
		for pi, product in shelf.products do
			if product then
				table.insert(stocked, {
					shelfIndex = si,
					slotIndex = pi,
					product = product,
				})
			end
		end
	end

	if #stocked == 0 then
		return nil
	end

	return stocked[math.random(#stocked)]
end

-- Count total stocked products in a shop
function ProductManager.getStockCount(plot): number
	local count = 0
	for _, shelf in plot.shelves do
		for _, product in shelf.products do
			if product then
				count = count + 1
			end
		end
	end
	return count
end

-- Serialize stock for saving
function ProductManager.serializeStock(plot): { [string]: number }
	local stock = {}
	for _, shelf in plot.shelves do
		for _, product in shelf.products do
			if product then
				stock[product.id] = (stock[product.id] or 0) + 1
			end
		end
	end
	return stock
end

-- Restore stock from save data
function ProductManager.restoreStock(plot, stockData: { [string]: number })
	if not stockData then
		return
	end

	-- Distribute products across shelves
	local shelfIdx = 1
	for productId, quantity in stockData do
		local product = CultureData.productsById[productId]
		if product then
			for _ = 1, quantity do
				local stocked = false
				-- Try current shelf first, then move to next
				while shelfIdx <= #plot.shelves and not stocked do
					stocked = ProductManager.stockProduct(plot, shelfIdx, productId)
					if not stocked then
						shelfIdx = shelfIdx + 1
					end
				end
				if not stocked then
					break -- all shelves full
				end
			end
		end
	end
end

return ProductManager
```

- [ ] **Step 2: Commit**

```bash
git add src/server/ProductManager.luau
git commit -m "feat: add ProductManager with stock, sell, and restore logic"
```

---

### Task 9: Customer NPC Manager

**Files:**
- Create: `src/server/CustomerManager.luau`

This is the core gameplay driver — NPCs that walk into shops, browse shelves, buy products, and leave.

- [ ] **Step 1: Write CustomerManager**

```luau
-- src/server/CustomerManager.luau
--
-- Uses anchored parts + TweenService instead of Humanoid:MoveTo
-- for reliable NPC movement without needing a proper character rig.
--
local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Shared = ReplicatedStorage:WaitForChild("Shared")
local Config = require(Shared:WaitForChild("Config"))
local Remotes = require(Shared:WaitForChild("Remotes"))

local ProductManager -- set in initialize()
local CurrencyManager -- set in initialize()
local PlotManager -- set in initialize()
local UpgradeManager -- set in initialize()

local CustomerManager = {}

local activeCustomers = {} -- npc model → CustomerState
local shopSpawnLoops = {} -- playerId → true (to cancel on leave)

-- NPC appearance options
local SKIN_COLORS = {
	Color3.fromRGB(255, 205, 148),
	Color3.fromRGB(224, 172, 105),
	Color3.fromRGB(160, 95, 53),
	Color3.fromRGB(116, 66, 34),
	Color3.fromRGB(255, 220, 180),
}

local SHIRT_COLORS = {
	Color3.fromRGB(255, 50, 50),
	Color3.fromRGB(50, 50, 255),
	Color3.fromRGB(50, 200, 50),
	Color3.fromRGB(255, 200, 0),
	Color3.fromRGB(200, 50, 200),
	Color3.fromRGB(255, 150, 0),
	Color3.fromRGB(100, 200, 255),
}

function CustomerManager.initialize(productManagerRef, currencyManagerRef, plotManagerRef, upgradeManagerRef)
	ProductManager = productManagerRef
	CurrencyManager = currencyManagerRef
	PlotManager = plotManagerRef
	UpgradeManager = upgradeManagerRef
end

-- Tween an anchored model to a target position
local function tweenTo(rootPart: BasePart, targetPos: Vector3): boolean
	local distance = (rootPart.Position - targetPos).Magnitude
	local speed = Config.CUSTOMER_WALK_SPEED
	local duration = math.max(0.3, distance / speed)

	local tween = TweenService:Create(rootPart, TweenInfo.new(duration, Enum.EasingStyle.Linear), {
		CFrame = CFrame.new(targetPos),
	})
	tween:Play()
	tween.Completed:Wait()
	return true
end

function CustomerManager.startSpawning(player: Player, plot)
	shopSpawnLoops[player.UserId] = true

	task.spawn(function()
		while shopSpawnLoops[player.UserId] do
			task.wait(Config.CUSTOMER_SPAWN_INTERVAL)

			-- Don't spawn if player left
			if not shopSpawnLoops[player.UserId] then
				break
			end

			-- Count current customers in this shop
			local currentCount = 0
			for _, state in activeCustomers do
				if state.shopOwnerId == player.UserId then
					currentCount = currentCount + 1
				end
			end

			-- Use UpgradeManager for dynamic max (CUSTOMER_MAGNET effect)
			local maxCustomers = Config.MAX_CUSTOMERS_PER_SHOP
			if UpgradeManager then
				maxCustomers = UpgradeManager.getMaxCustomers(player)
			end

			-- Don't exceed max
			if currentCount >= maxCustomers then
				continue
			end

			-- Only spawn if there are products to buy
			if ProductManager.getStockCount(plot) == 0 then
				continue
			end

			-- Spawn customer
			CustomerManager._spawnCustomer(player, plot)
		end
	end)
end

function CustomerManager.stopSpawning(player: Player)
	shopSpawnLoops[player.UserId] = nil

	-- Remove all customers in this player's shop
	for npc, state in activeCustomers do
		if state.shopOwnerId == player.UserId then
			CustomerManager._removeCustomer(npc)
		end
	end
end

function CustomerManager._spawnCustomer(player: Player, plot)
	local shopModel = plot.shopModel
	if not shopModel then
		return
	end

	local entrance = shopModel:FindFirstChild("Entrance")
	if not entrance then
		return
	end

	-- Create NPC model using anchored parts + TweenService (no Humanoid needed)
	local npc = Instance.new("Model")
	npc.Name = "Customer_" .. math.random(10000, 99999)

	-- Body (main part — all others weld to this)
	local body = Instance.new("Part")
	body.Name = "Body"
	body.Size = Vector3.new(2, 4, 1.5)
	body.Color = SHIRT_COLORS[math.random(#SHIRT_COLORS)]
	body.Material = Enum.Material.SmoothPlastic
	body.Anchored = true
	body.CanCollide = false
	body.Parent = npc

	-- Head
	local head = Instance.new("Part")
	head.Name = "Head"
	head.Shape = Enum.PartType.Ball
	head.Size = Vector3.new(1.5, 1.5, 1.5)
	head.Color = SKIN_COLORS[math.random(#SKIN_COLORS)]
	head.Material = Enum.Material.SmoothPlastic
	head.Anchored = true
	head.CanCollide = false
	head.Parent = npc

	-- Legs
	local legs = Instance.new("Part")
	legs.Name = "Legs"
	legs.Size = Vector3.new(2, 2, 1.5)
	legs.Color = Color3.fromRGB(50, 50, 120)
	legs.Material = Enum.Material.SmoothPlastic
	legs.Anchored = true
	legs.CanCollide = false
	legs.Parent = npc

	-- Position at entrance
	npc.PrimaryPart = body
	local spawnPos = entrance.Position + Vector3.new(math.random(-3, 3), 3, 0)
	body.CFrame = CFrame.new(spawnPos)
	head.CFrame = CFrame.new(spawnPos + Vector3.new(0, 2.75, 0))
	legs.CFrame = CFrame.new(spawnPos + Vector3.new(0, -3, 0))

	-- Weld head and legs to body so tweening body moves all parts
	local headWeld = Instance.new("WeldConstraint")
	headWeld.Part0 = body
	headWeld.Part1 = head
	headWeld.Parent = body
	head.Anchored = false

	local legWeld = Instance.new("WeldConstraint")
	legWeld.Part0 = body
	legWeld.Part1 = legs
	legWeld.Parent = body
	legs.Anchored = false

	-- Customer name label
	local billboard = Instance.new("BillboardGui")
	billboard.Size = UDim2.new(0, 80, 0, 25)
	billboard.StudsOffset = Vector3.new(0, 2, 0)
	billboard.AlwaysOnTop = false
	billboard.Parent = head

	local label = Instance.new("TextLabel")
	label.Size = UDim2.new(1, 0, 1, 0)
	label.BackgroundTransparency = 1
	label.Text = "Customer"
	label.TextColor3 = Color3.fromRGB(255, 255, 100)
	label.TextStrokeTransparency = 0.5
	label.TextScaled = true
	label.Font = Enum.Font.GothamBold
	label.Parent = billboard

	npc.Parent = workspace:WaitForChild("Customers")

	-- Register state
	local state = {
		npc = npc,
		body = body,
		state = "entering",
		targetShelf = nil,
		targetProduct = nil,
		shopOwnerId = player.UserId,
		itemsBought = 0,
		maxItems = math.random(1, Config.CUSTOMER_MAX_ITEMS),
		plot = plot,
	}
	activeCustomers[npc] = state

	-- Start AI behavior
	task.spawn(function()
		CustomerManager._runCustomerAI(state)
	end)
end

function CustomerManager._runCustomerAI(state)
	local npc = state.npc
	local body = state.body
	if not body then
		return
	end

	local plot = state.plot
	local shopModel = plot.shopModel
	if not shopModel then
		return
	end

	-- Phase 1: Walk into shop (toward center)
	state.state = "entering"
	local shopCenter = plot.position + Vector3.new(0, 3, -5)
	tweenTo(body, shopCenter)
	task.wait(0.5)

	-- Phase 2: Shopping loop
	while activeCustomers[npc] and state.itemsBought < state.maxItems do
		state.state = "browsing"

		-- Find a random product
		local target = ProductManager.findRandomProduct(plot)
		if not target then
			break -- no products left
		end

		-- Walk to the shelf (re-read shelf from plot in case of rebuild)
		local shelf = plot.shelves[target.shelfIndex]
		if not shelf or not shelf.part or not shelf.part.Parent then
			break
		end

		state.targetShelf = shelf.part
		state.targetProduct = target.product

		tweenTo(body, shelf.part.Position + Vector3.new(0, -1, 4))

		-- Browse for a bit
		local browseTime = math.random(
			Config.CUSTOMER_BROWSE_TIME_MIN * 10,
			Config.CUSTOMER_BROWSE_TIME_MAX * 10
		) / 10
		task.wait(browseTime)

		-- Verify product still exists (shelf may have been rebuilt during browse)
		local currentShelf = plot.shelves[target.shelfIndex]
		if not currentShelf or not currentShelf.products[target.slotIndex] then
			continue
		end

		-- Decide to buy
		if math.random() < Config.CUSTOMER_BUY_CHANCE then
			state.state = "buying"

			-- Execute sale
			local sale = ProductManager.sellProduct(plot, target.shelfIndex, target.slotIndex)
			if sale then
				state.itemsBought = state.itemsBought + 1

				-- Add coins to shop owner
				local owner = Players:GetPlayerByUserId(state.shopOwnerId)
				if owner then
					CurrencyManager.addCoins(owner, sale.price)

					-- Notify client
					local soldEvent = Remotes.getEvent("ProductSold")
					if soldEvent then
						soldEvent:FireClient(
							owner,
							sale.product.id,
							target.shelfIndex,
							sale.price
						)
					end
				end
			end
		end

		task.wait(0.5)
	end

	-- Phase 3: Leave shop
	state.state = "leaving"
	local exitPoint = shopModel:FindFirstChild("Exit")
	if exitPoint then
		tweenTo(body, exitPoint.Position + Vector3.new(0, 3, 0))
	end
	task.wait(0.3)

	-- Cleanup
	CustomerManager._removeCustomer(npc)
end

function CustomerManager._removeCustomer(npc)
	activeCustomers[npc] = nil
	if npc and npc.Parent then
		npc:Destroy()
	end
end

return CustomerManager
```

- [ ] **Step 2: Commit**

```bash
git add src/server/CustomerManager.luau
git commit -m "feat: add CustomerManager with NPC spawning and shopping AI"
```

---

### Task 10: Upgrade Manager

**Files:**
- Create: `src/server/UpgradeManager.luau`

- [ ] **Step 1: Write UpgradeManager**

```luau
-- src/server/UpgradeManager.luau
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Shared = ReplicatedStorage:WaitForChild("Shared")
local Config = require(Shared:WaitForChild("Config"))
local Remotes = require(Shared:WaitForChild("Remotes"))

local CurrencyManager -- set in initialize()
local ShopBuilder -- set in initialize()
local PlotManager -- set in initialize()

local UpgradeManager = {}

local playerUpgrades = {} -- userId → { [upgradeId]: level }

function UpgradeManager.initialize(currencyManagerRef, shopBuilderRef, plotManagerRef)
	CurrencyManager = currencyManagerRef
	ShopBuilder = shopBuilderRef
	PlotManager = plotManagerRef
end

function UpgradeManager.loadUpgrades(player: Player, upgradeData: { [string]: number }?)
	playerUpgrades[player.UserId] = upgradeData or {}
end

function UpgradeManager.getLevel(player: Player, upgradeId: string): number
	local upgrades = playerUpgrades[player.UserId]
	if upgrades then
		return upgrades[upgradeId] or 0
	end
	return 0
end

function UpgradeManager.getUpgradeCost(upgradeId: string, currentLevel: number): number
	local config = Config.UPGRADES[upgradeId]
	if not config then
		return math.huge
	end
	return math.floor(config.baseCost * (config.costMultiplier ^ currentLevel))
end

function UpgradeManager.purchaseUpgrade(player: Player, upgradeId: string): boolean
	local config = Config.UPGRADES[upgradeId]
	if not config then
		return false
	end

	local currentLevel = UpgradeManager.getLevel(player, upgradeId)
	if currentLevel >= config.maxLevel then
		local alertEvent = Remotes.getEvent("AlertMessage")
		if alertEvent then
			alertEvent:FireClient(player, config.name .. " is already at max level!", "warning")
		end
		return false
	end

	local cost = UpgradeManager.getUpgradeCost(upgradeId, currentLevel)
	if not CurrencyManager.spendCoins(player, cost) then
		local alertEvent = Remotes.getEvent("AlertMessage")
		if alertEvent then
			alertEvent:FireClient(player, "Not enough coins! Need $" .. cost, "warning")
		end
		return false
	end

	-- Apply upgrade
	if not playerUpgrades[player.UserId] then
		playerUpgrades[player.UserId] = {}
	end
	playerUpgrades[player.UserId][upgradeId] = currentLevel + 1

	-- Execute upgrade effect
	UpgradeManager._applyEffect(player, upgradeId, currentLevel + 1)

	-- Notify client
	local alertEvent = Remotes.getEvent("AlertMessage")
	if alertEvent then
		alertEvent:FireClient(player, config.name .. " upgraded to level " .. (currentLevel + 1) .. "!", "success")
	end

	return true
end

function UpgradeManager._applyEffect(player: Player, upgradeId: string, newLevel: number)
	local plot = PlotManager.getPlot(player)
	if not plot then
		return
	end

	if upgradeId == "SHELF" then
		-- Add a shelf
		local newShelfCount = Config.STARTING_SHELVES + newLevel
		ShopBuilder.buildShelves(plot, newShelfCount)
	elseif upgradeId == "SHOP_SIZE" then
		-- Expand the shop floor (increase plot effective size)
		-- Rebuild walls with larger dimensions
		local scaleFactor = 1 + (newLevel * 0.25) -- 25% bigger per level
		local shopModel = plot.shopModel
		if shopModel then
			-- Remove old walls and floor, rebuild with larger size
			for _, child in shopModel:GetChildren() do
				if child.Name:match("^Wall") or child.Name == "Floor" then
					child:Destroy()
				end
			end
			-- Rebuild with ShopBuilder (pass scaled config)
			plot.sizeMultiplier = scaleFactor
			ShopBuilder.buildShop(plot, { shelves = #plot.shelves })
		end
	elseif upgradeId == "CUSTOMER_MAGNET" then
		-- Effect is checked at spawn time via UpgradeManager.getMaxCustomers()
		-- No immediate visual change needed
	elseif upgradeId == "AUTO_RESTOCK" then
		-- Start auto-restock loop for this player's shop
		plot.autoRestock = true
		task.spawn(function()
			while plot.autoRestock and plot.ownerId == player.UserId do
				task.wait(15) -- Restock check every 15 seconds
				for _, shelf in plot.shelves do
					-- Find first product type already on shelf to restock with
					local restockProduct = nil
					for _, product in shelf.products do
						if product then
							restockProduct = product
							break
						end
					end
					if restockProduct then
						-- Auto-fill empty slots (no coin cost — that's the upgrade value)
						for i = 1, shelf.capacity do
							if not shelf.products[i] then
								shelf.products[i] = restockProduct
								ShopBuilder.addProductVisual(shelf, i, restockProduct)
							end
						end
					end
				end
			end
		end)
	end
end

function UpgradeManager.getMaxCustomers(player: Player): number
	local magnetLevel = UpgradeManager.getLevel(player, "CUSTOMER_MAGNET")
	return Config.MAX_CUSTOMERS_PER_SHOP + magnetLevel * 2
end

function UpgradeManager.getUpgrades(player: Player): { [string]: number }
	return playerUpgrades[player.UserId] or {}
end

function UpgradeManager.cleanup(player: Player)
	playerUpgrades[player.UserId] = nil
end

return UpgradeManager
```

- [ ] **Step 2: Commit**

```bash
git add src/server/UpgradeManager.luau
git commit -m "feat: add UpgradeManager with shelf, magnet, and auto-restock upgrades"
```

---

### Task 11: DataStore Persistence

**Files:**
- Create: `src/server/DataManager.luau`

- [ ] **Step 1: Write DataManager**

```luau
-- src/server/DataManager.luau
local DataStoreService = game:GetService("DataStoreService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Shared = ReplicatedStorage:WaitForChild("Shared")
local Config = require(Shared:WaitForChild("Config"))

local DataManager = {}

local dataStore = DataStoreService:GetDataStore(Config.DATASTORE_NAME)
local sessionData = {} -- userId → SaveData (in-memory cache)

local DEFAULT_DATA = {
	coins = Config.STARTING_COINS,
	shelves = Config.STARTING_SHELVES,
	upgrades = {},
	unlockedCultures = { Config.STARTING_CULTURE },
	stockedProducts = {},
	version = 1,
}

function DataManager.load(player: Player)
	local key = "player_" .. player.UserId
	local success, data = pcall(function()
		return dataStore:GetAsync(key)
	end)

	if success and data then
		-- Merge with defaults in case new fields were added
		for k, v in DEFAULT_DATA do
			if data[k] == nil then
				data[k] = v
			end
		end
		sessionData[player.UserId] = data
		print("[DataManager] Loaded data for " .. player.Name)
	else
		-- New player or load failed — use defaults
		-- Deep-copy nested tables to prevent shared references between players
		sessionData[player.UserId] = table.clone(DEFAULT_DATA)
		sessionData[player.UserId].upgrades = {}
		sessionData[player.UserId].unlockedCultures = { Config.STARTING_CULTURE }
		sessionData[player.UserId].stockedProducts = {}
		if not success then
			warn("[DataManager] Failed to load data for " .. player.Name .. ": " .. tostring(data))
		else
			print("[DataManager] New player: " .. player.Name)
		end
	end

	return sessionData[player.UserId]
end

function DataManager.save(player: Player)
	local data = sessionData[player.UserId]
	if not data then
		return
	end

	local key = "player_" .. player.UserId
	local success, err = pcall(function()
		dataStore:UpdateAsync(key, function(_oldData)
			return data
		end)
	end)

	if not success then
		warn("[DataManager] Failed to save data for " .. player.Name .. ": " .. tostring(err))
	end
end

function DataManager.getData(player: Player)
	return sessionData[player.UserId]
end

function DataManager.updateField(player: Player, field: string, value: any)
	local data = sessionData[player.UserId]
	if data then
		data[field] = value
	end
end

function DataManager.cleanup(player: Player)
	-- Final save before removing from session cache
	DataManager.save(player)
	sessionData[player.UserId] = nil
end

return DataManager
```

- [ ] **Step 2: Commit**

```bash
git add src/server/DataManager.luau
git commit -m "feat: add DataManager with DataStore persistence and session cache"
```

---

### Task 12: Server Bootstrap

**Files:**
- Create: `src/server/init.server.luau`

This is the main server script that wires everything together.

- [ ] **Step 1: Write server bootstrap**

```luau
-- src/server/init.server.luau
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Shared = ReplicatedStorage:WaitForChild("Shared")

-- Initialize Remotes FIRST (creates RemoteEvents)
local Remotes = require(Shared:WaitForChild("Remotes"))
local Config = require(Shared:WaitForChild("Config"))
local CultureData = require(Shared:WaitForChild("CultureData"))

-- Server modules
local PlotManager = require(script.PlotManager)
local ShopBuilder = require(script.ShopBuilder)
local CurrencyManager = require(script.CurrencyManager)
local ProductManager = require(script.ProductManager)
local CustomerManager = require(script.CustomerManager)
local UpgradeManager = require(script.UpgradeManager)
local DataManager = require(script.DataManager)

-- Wire up cross-module references
ProductManager.initialize(ShopBuilder, CurrencyManager)
CustomerManager.initialize(ProductManager, CurrencyManager, PlotManager, UpgradeManager)
UpgradeManager.initialize(CurrencyManager, ShopBuilder, PlotManager)

-- Initialize plot grid
PlotManager.initialize()

-- Player joins
Players.PlayerAdded:Connect(function(player)
	-- Load saved data
	local data = DataManager.load(player)

	-- Assign a plot
	local plot = PlotManager.assignPlot(player)
	if not plot then
		warn("[Server] No plot available for " .. player.Name)
		return
	end

	-- Build their shop
	ShopBuilder.buildShop(plot, data)

	-- Initialize systems
	CurrencyManager.initialize(player, data.coins)
	UpgradeManager.loadUpgrades(player, data.upgrades)

	-- Restore stocked products
	ProductManager.restoreStock(plot, data.stockedProducts)

	-- Start customer spawning
	CustomerManager.startSpawning(player, plot)

	-- Teleport player to their shop entrance
	local function teleportToShop(character)
		local entrance = plot.shopModel and plot.shopModel:FindFirstChild("Entrance")
		if character and entrance then
			task.wait(0.5) -- wait for character to settle
			local rootPart = character:FindFirstChild("HumanoidRootPart")
			if rootPart then
				rootPart.CFrame = CFrame.new(entrance.Position + Vector3.new(0, 3, 3))
			end
		end
	end

	-- Teleport on first join
	local character = player.Character or player.CharacterAdded:Wait()
	teleportToShop(character)

	-- Teleport on respawn (death/reset)
	player.CharacterAdded:Connect(function(newCharacter)
		teleportToShop(newCharacter)
	end)

	print("[Server] " .. player.Name .. " joined and got shop at plot " .. plot.index)
end)

-- Player leaves
Players.PlayerRemoving:Connect(function(player)
	-- Save current state before cleanup
	local plot = PlotManager.getPlot(player)
	if plot then
		local data = DataManager.getData(player)
		if data then
			data.coins = CurrencyManager.getCoins(player)
			data.upgrades = UpgradeManager.getUpgrades(player)
			data.shelves = #plot.shelves
			data.stockedProducts = ProductManager.serializeStock(plot)
		end
	end

	-- Cleanup
	CustomerManager.stopSpawning(player)
	DataManager.cleanup(player)
	CurrencyManager.cleanup(player)
	UpgradeManager.cleanup(player)
	PlotManager.releasePlot(player)
end)

-- Handle client requests
local restockEvent = Remotes.getEvent("RequestRestock")
restockEvent.OnServerEvent:Connect(function(player, shelfIndex, productId)
	local plot = PlotManager.getPlot(player)
	if not plot then
		return
	end

	-- Validate culture is unlocked
	local data = DataManager.getData(player)
	local product = CultureData.productsById[productId]
	if not product then
		return
	end

	local cultureUnlocked = false
	if data and data.unlockedCultures then
		for _, culture in data.unlockedCultures do
			if culture == product.culture then
				cultureUnlocked = true
				break
			end
		end
	end

	if not cultureUnlocked then
		local alertEvent = Remotes.getEvent("AlertMessage")
		alertEvent:FireClient(player, "Unlock the " .. product.culture .. " corner first!", "warning")
		return
	end

	ProductManager.restockShelf(player, plot, shelfIndex, productId)
end)

local upgradeEvent = Remotes.getEvent("RequestUpgrade")
upgradeEvent.OnServerEvent:Connect(function(player, upgradeId)
	UpgradeManager.purchaseUpgrade(player, upgradeId)

	-- Update save data
	local data = DataManager.getData(player)
	if data then
		data.upgrades = UpgradeManager.getUpgrades(player)
		local plot = PlotManager.getPlot(player)
		if plot then
			data.shelves = #plot.shelves
		end
	end
end)

local cultureUnlockEvent = Remotes.getEvent("RequestCultureUnlock")
cultureUnlockEvent.OnServerEvent:Connect(function(player, cultureId)
	local data = DataManager.getData(player)
	if not data then
		return
	end

	-- Check not already unlocked
	for _, c in data.unlockedCultures do
		if c == cultureId then
			local alertEvent = Remotes.getEvent("AlertMessage")
			alertEvent:FireClient(player, "You already unlocked this culture!", "warning")
			return
		end
	end

	-- Check culture exists
	if not CultureData.getCulture(cultureId) then
		return
	end

	-- Charge
	if not CurrencyManager.spendCoins(player, Config.CULTURE_UNLOCK_COST) then
		local alertEvent = Remotes.getEvent("AlertMessage")
		alertEvent:FireClient(player, "Not enough coins! Need $" .. Config.CULTURE_UNLOCK_COST, "warning")
		return
	end

	table.insert(data.unlockedCultures, cultureId)
	data.coins = CurrencyManager.getCoins(player)

	local alertEvent = Remotes.getEvent("AlertMessage")
	local culture = CultureData.getCulture(cultureId)
	alertEvent:FireClient(player, culture.name .. " unlocked!", "success")
end)

-- GetShopData remote function
local getShopData = Remotes.getFunction("GetShopData")
getShopData.OnServerInvoke = function(player)
	local data = DataManager.getData(player)
	if not data then
		return nil
	end

	-- Return fresh data
	local plot = PlotManager.getPlot(player)
	return {
		coins = CurrencyManager.getCoins(player),
		shelves = plot and #plot.shelves or Config.STARTING_SHELVES,
		upgrades = UpgradeManager.getUpgrades(player),
		unlockedCultures = data.unlockedCultures,
		stockedProducts = plot and ProductManager.serializeStock(plot) or {},
	}
end

-- Auto-save loop
task.spawn(function()
	while true do
		task.wait(Config.AUTOSAVE_INTERVAL)
		for _, player in Players:GetPlayers() do
			local plot = PlotManager.getPlot(player)
			if plot then
				local data = DataManager.getData(player)
				if data then
					data.coins = CurrencyManager.getCoins(player)
					data.upgrades = UpgradeManager.getUpgrades(player)
					data.shelves = #plot.shelves
					data.stockedProducts = ProductManager.serializeStock(plot)
				end
			end
			DataManager.save(player)
		end
	end
end)

print("[WorldMarketTycoon] Server initialized!")
```

- [ ] **Step 2: Commit**

```bash
git add src/server/init.server.luau
git commit -m "feat: add server bootstrap wiring all systems together"
```

---

### Task 13: Client HUD

**Files:**
- Create: `src/gui/HUD.luau`
- Create: `src/client/HUDController.luau`

- [ ] **Step 1: Write HUD ScreenGui (defined in code)**

```luau
-- src/gui/HUD.luau
-- Creates the HUD ScreenGui programmatically
local HUD = {}

function HUD.create()
	local screenGui = Instance.new("ScreenGui")
	screenGui.Name = "HUD"
	screenGui.ResetOnSpawn = false
	screenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling

	-- Top bar frame
	local topBar = Instance.new("Frame")
	topBar.Name = "TopBar"
	topBar.Size = UDim2.new(1, 0, 0, 50)
	topBar.Position = UDim2.new(0, 0, 0, 0)
	topBar.BackgroundColor3 = Color3.fromRGB(30, 30, 50)
	topBar.BackgroundTransparency = 0.3
	topBar.BorderSizePixel = 0
	topBar.Parent = screenGui

	local topCorner = Instance.new("UICorner")
	topCorner.CornerRadius = UDim.new(0, 0)
	topCorner.Parent = topBar

	-- Coin display
	local coinFrame = Instance.new("Frame")
	coinFrame.Name = "CoinFrame"
	coinFrame.Size = UDim2.new(0, 200, 0, 40)
	coinFrame.Position = UDim2.new(0, 10, 0, 5)
	coinFrame.BackgroundColor3 = Color3.fromRGB(50, 50, 80)
	coinFrame.BackgroundTransparency = 0.5
	coinFrame.BorderSizePixel = 0
	coinFrame.Parent = topBar

	local coinCorner = Instance.new("UICorner")
	coinCorner.CornerRadius = UDim.new(0, 8)
	coinCorner.Parent = coinFrame

	local coinIcon = Instance.new("TextLabel")
	coinIcon.Name = "CoinIcon"
	coinIcon.Size = UDim2.new(0, 35, 0, 35)
	coinIcon.Position = UDim2.new(0, 5, 0.5, -17)
	coinIcon.BackgroundTransparency = 1
	coinIcon.Text = "$"
	coinIcon.TextColor3 = Color3.fromRGB(255, 215, 0)
	coinIcon.TextScaled = true
	coinIcon.Font = Enum.Font.GothamBold
	coinIcon.Parent = coinFrame

	local coinText = Instance.new("TextLabel")
	coinText.Name = "CoinText"
	coinText.Size = UDim2.new(1, -45, 1, 0)
	coinText.Position = UDim2.new(0, 45, 0, 0)
	coinText.BackgroundTransparency = 1
	coinText.Text = "0"
	coinText.TextColor3 = Color3.new(1, 1, 1)
	coinText.TextScaled = true
	coinText.TextXAlignment = Enum.TextXAlignment.Left
	coinText.Font = Enum.Font.GothamBold
	coinText.Parent = coinFrame

	-- Alert message area (bottom center)
	local alertFrame = Instance.new("Frame")
	alertFrame.Name = "AlertFrame"
	alertFrame.Size = UDim2.new(0, 400, 0, 50)
	alertFrame.Position = UDim2.new(0.5, -200, 1, -100)
	alertFrame.BackgroundColor3 = Color3.fromRGB(40, 40, 60)
	alertFrame.BackgroundTransparency = 0.3
	alertFrame.BorderSizePixel = 0
	alertFrame.Visible = false
	alertFrame.Parent = screenGui

	local alertCorner = Instance.new("UICorner")
	alertCorner.CornerRadius = UDim.new(0, 10)
	alertCorner.Parent = alertFrame

	local alertText = Instance.new("TextLabel")
	alertText.Name = "AlertText"
	alertText.Size = UDim2.new(1, -20, 1, 0)
	alertText.Position = UDim2.new(0, 10, 0, 0)
	alertText.BackgroundTransparency = 1
	alertText.Text = ""
	alertText.TextColor3 = Color3.new(1, 1, 1)
	alertText.TextScaled = true
	alertText.Font = Enum.Font.Gotham
	alertText.Parent = alertFrame

	-- Sale notification (coin pop-up)
	local salePopup = Instance.new("TextLabel")
	salePopup.Name = "SalePopup"
	salePopup.Size = UDim2.new(0, 150, 0, 40)
	salePopup.Position = UDim2.new(0.5, -75, 0.4, 0)
	salePopup.BackgroundTransparency = 1
	salePopup.Text = ""
	salePopup.TextColor3 = Color3.fromRGB(255, 215, 0)
	salePopup.TextStrokeTransparency = 0.5
	salePopup.TextScaled = true
	salePopup.Font = Enum.Font.GothamBold
	salePopup.Visible = false
	salePopup.Parent = screenGui

	return screenGui
end

return HUD
```

- [ ] **Step 2: Write HUDController**

```luau
-- src/client/HUDController.luau
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local TweenService = game:GetService("TweenService")
local Shared = ReplicatedStorage:WaitForChild("Shared")
local Remotes = require(Shared:WaitForChild("Remotes"))

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

local HUDController = {}

local screenGui
local coinText
local alertFrame
local alertText
local salePopup

function HUDController.initialize()
	-- The HUD ScreenGui is created by init.client.luau and parented to playerGui directly
	screenGui = playerGui:WaitForChild("HUD", 15)
	if not screenGui then
		warn("[HUDController] HUD ScreenGui not found")
		return
	end

	local topBar = screenGui:WaitForChild("TopBar")
	local coinFrame = topBar:WaitForChild("CoinFrame")
	coinText = coinFrame:WaitForChild("CoinText")
	alertFrame = screenGui:WaitForChild("AlertFrame")
	alertText = alertFrame:WaitForChild("AlertText")
	salePopup = screenGui:WaitForChild("SalePopup")

	-- Listen for coin updates
	local coinEvent = Remotes.getEvent("CoinUpdate")
	coinEvent.OnClientEvent:Connect(function(coins)
		HUDController._updateCoins(coins)
	end)

	-- Listen for alerts
	local alertEvent = Remotes.getEvent("AlertMessage")
	alertEvent.OnClientEvent:Connect(function(message, alertType)
		HUDController._showAlert(message, alertType)
	end)

	-- Listen for product sold
	local soldEvent = Remotes.getEvent("ProductSold")
	soldEvent.OnClientEvent:Connect(function(_productId, _shelfIndex, coinsEarned)
		HUDController._showSalePopup(coinsEarned)
	end)

	-- Request initial data
	local getShopData = Remotes.getFunction("GetShopData")
	local data = getShopData:InvokeServer()
	if data then
		HUDController._updateCoins(data.coins)
	end

	print("[HUDController] Initialized")
end

function HUDController._updateCoins(coins: number)
	if coinText then
		coinText.Text = tostring(coins)
	end
end

function HUDController._showAlert(message: string, alertType: string)
	if not alertFrame or not alertText then
		return
	end

	alertText.Text = message

	if alertType == "success" then
		alertFrame.BackgroundColor3 = Color3.fromRGB(30, 100, 30)
	elseif alertType == "warning" then
		alertFrame.BackgroundColor3 = Color3.fromRGB(150, 100, 0)
	else
		alertFrame.BackgroundColor3 = Color3.fromRGB(40, 40, 60)
	end

	alertFrame.Visible = true

	task.delay(3, function()
		alertFrame.Visible = false
	end)
end

function HUDController._showSalePopup(coins: number)
	if not salePopup then
		return
	end

	salePopup.Text = "+$" .. coins
	salePopup.Visible = true
	salePopup.Position = UDim2.new(0.5, -75, 0.4, 0)
	salePopup.TextTransparency = 0

	-- Animate upward and fade
	local tweenInfo = TweenInfo.new(1.5, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)
	local tween = TweenService:Create(salePopup, tweenInfo, {
		Position = UDim2.new(0.5, -75, 0.3, 0),
		TextTransparency = 1,
	})
	tween:Play()
	tween.Completed:Connect(function()
		salePopup.Visible = false
	end)
end

return HUDController
```

- [ ] **Step 3: Commit**

```bash
git add src/gui/HUD.luau src/client/HUDController.luau
git commit -m "feat: add HUD with coin display, alerts, and sale popups"
```

---

### Task 14: Shop Interaction UI

**Files:**
- Create: `src/gui/ShopUI.luau`
- Create: `src/client/ShopController.luau`

This handles the player clicking shelves to restock, choosing products, and buying upgrades.

- [ ] **Step 1: Write ShopUI**

```luau
-- src/gui/ShopUI.luau
local ShopUI = {}

function ShopUI.create()
	local screenGui = Instance.new("ScreenGui")
	screenGui.Name = "ShopUI"
	screenGui.ResetOnSpawn = false

	-- Restock panel (shown when clicking a shelf)
	local restockPanel = Instance.new("Frame")
	restockPanel.Name = "RestockPanel"
	restockPanel.Size = UDim2.new(0, 350, 0, 400)
	restockPanel.Position = UDim2.new(0.5, -175, 0.5, -200)
	restockPanel.BackgroundColor3 = Color3.fromRGB(35, 35, 55)
	restockPanel.BackgroundTransparency = 0.1
	restockPanel.BorderSizePixel = 0
	restockPanel.Visible = false
	restockPanel.Parent = screenGui

	local restockCorner = Instance.new("UICorner")
	restockCorner.CornerRadius = UDim.new(0, 12)
	restockCorner.Parent = restockPanel

	-- Title
	local restockTitle = Instance.new("TextLabel")
	restockTitle.Name = "Title"
	restockTitle.Size = UDim2.new(1, 0, 0, 40)
	restockTitle.BackgroundTransparency = 1
	restockTitle.Text = "Restock Shelf"
	restockTitle.TextColor3 = Color3.new(1, 1, 1)
	restockTitle.TextScaled = true
	restockTitle.Font = Enum.Font.GothamBold
	restockTitle.Parent = restockPanel

	-- Close button
	local closeBtn = Instance.new("TextButton")
	closeBtn.Name = "CloseButton"
	closeBtn.Size = UDim2.new(0, 30, 0, 30)
	closeBtn.Position = UDim2.new(1, -35, 0, 5)
	closeBtn.BackgroundColor3 = Color3.fromRGB(180, 50, 50)
	closeBtn.Text = "X"
	closeBtn.TextColor3 = Color3.new(1, 1, 1)
	closeBtn.TextScaled = true
	closeBtn.Font = Enum.Font.GothamBold
	closeBtn.Parent = restockPanel

	local closeBtnCorner = Instance.new("UICorner")
	closeBtnCorner.CornerRadius = UDim.new(0, 6)
	closeBtnCorner.Parent = closeBtn

	-- Product list (ScrollingFrame)
	local productList = Instance.new("ScrollingFrame")
	productList.Name = "ProductList"
	productList.Size = UDim2.new(1, -20, 1, -50)
	productList.Position = UDim2.new(0, 10, 0, 45)
	productList.BackgroundTransparency = 1
	productList.BorderSizePixel = 0
	productList.ScrollBarThickness = 6
	productList.CanvasSize = UDim2.new(0, 0, 0, 0)
	productList.AutomaticCanvasSize = Enum.AutomaticSize.Y
	productList.Parent = restockPanel

	local listLayout = Instance.new("UIListLayout")
	listLayout.Padding = UDim.new(0, 5)
	listLayout.SortOrder = Enum.SortOrder.LayoutOrder
	listLayout.Parent = productList

	-- Upgrade panel
	local upgradePanel = Instance.new("Frame")
	upgradePanel.Name = "UpgradePanel"
	upgradePanel.Size = UDim2.new(0, 300, 0, 350)
	upgradePanel.Position = UDim2.new(1, -310, 0.5, -175)
	upgradePanel.BackgroundColor3 = Color3.fromRGB(35, 35, 55)
	upgradePanel.BackgroundTransparency = 0.1
	upgradePanel.BorderSizePixel = 0
	upgradePanel.Visible = false
	upgradePanel.Parent = screenGui

	local upgradeCorner = Instance.new("UICorner")
	upgradeCorner.CornerRadius = UDim.new(0, 12)
	upgradeCorner.Parent = upgradePanel

	local upgradeTitle = Instance.new("TextLabel")
	upgradeTitle.Name = "Title"
	upgradeTitle.Size = UDim2.new(1, 0, 0, 40)
	upgradeTitle.BackgroundTransparency = 1
	upgradeTitle.Text = "Shop Upgrades"
	upgradeTitle.TextColor3 = Color3.new(1, 1, 1)
	upgradeTitle.TextScaled = true
	upgradeTitle.Font = Enum.Font.GothamBold
	upgradeTitle.Parent = upgradePanel

	local upgradeList = Instance.new("ScrollingFrame")
	upgradeList.Name = "UpgradeList"
	upgradeList.Size = UDim2.new(1, -20, 1, -50)
	upgradeList.Position = UDim2.new(0, 10, 0, 45)
	upgradeList.BackgroundTransparency = 1
	upgradeList.BorderSizePixel = 0
	upgradeList.ScrollBarThickness = 6
	upgradeList.CanvasSize = UDim2.new(0, 0, 0, 0)
	upgradeList.AutomaticCanvasSize = Enum.AutomaticSize.Y
	upgradeList.Parent = upgradePanel

	local upgradeLayout = Instance.new("UIListLayout")
	upgradeLayout.Padding = UDim.new(0, 5)
	upgradeLayout.SortOrder = Enum.SortOrder.LayoutOrder
	upgradeLayout.Parent = upgradeList

	-- Toggle upgrade panel button (bottom right)
	local upgradeToggle = Instance.new("TextButton")
	upgradeToggle.Name = "UpgradeToggle"
	upgradeToggle.Size = UDim2.new(0, 120, 0, 40)
	upgradeToggle.Position = UDim2.new(1, -130, 1, -50)
	upgradeToggle.BackgroundColor3 = Color3.fromRGB(60, 120, 200)
	upgradeToggle.Text = "Upgrades"
	upgradeToggle.TextColor3 = Color3.new(1, 1, 1)
	upgradeToggle.TextScaled = true
	upgradeToggle.Font = Enum.Font.GothamBold
	upgradeToggle.Parent = screenGui

	local toggleCorner = Instance.new("UICorner")
	toggleCorner.CornerRadius = UDim.new(0, 8)
	toggleCorner.Parent = upgradeToggle

	return screenGui
end

return ShopUI
```

- [ ] **Step 2: Write ShopController**

```luau
-- src/client/ShopController.luau
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local ProximityPromptService = game:GetService("ProximityPromptService")
local Shared = ReplicatedStorage:WaitForChild("Shared")
local Config = require(Shared:WaitForChild("Config"))
local CultureData = require(Shared:WaitForChild("CultureData"))
local Remotes = require(Shared:WaitForChild("Remotes"))

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

local ShopController = {}

local shopUI -- ScreenGui reference
local restockPanel
local productList
local upgradePanel
local upgradeList
local currentShelfIndex = nil
local shopData = nil

function ShopController.initialize()
	-- ShopUI ScreenGui is created by init.client.luau and parented to playerGui directly
	shopUI = playerGui:WaitForChild("ShopUI", 15)
	if not shopUI then
		warn("[ShopController] ShopUI not found")
		return
	end

	restockPanel = shopUI:WaitForChild("RestockPanel")
	productList = restockPanel:WaitForChild("ProductList")
	upgradePanel = shopUI:WaitForChild("UpgradePanel")
	upgradeList = upgradePanel:WaitForChild("UpgradeList")

	-- Close button
	local closeBtn = restockPanel:WaitForChild("CloseButton")
	closeBtn.MouseButton1Click:Connect(function()
		restockPanel.Visible = false
	end)

	-- Upgrade toggle
	local upgradeToggle = shopUI:WaitForChild("UpgradeToggle")
	upgradeToggle.MouseButton1Click:Connect(function()
		upgradePanel.Visible = not upgradePanel.Visible
		if upgradePanel.Visible then
			ShopController._refreshUpgrades()
		end
	end)

	-- ProximityPrompt handler (shelf restock)
	ProximityPromptService.PromptTriggered:Connect(function(prompt, triggeringPlayer)
		if triggeringPlayer ~= player then
			return
		end

		local shelf = prompt.Parent
		if shelf and shelf.Name:match("^Shelf_") then
			local shelfIndex = tonumber(shelf.Name:match("Shelf_(%d+)"))
			if shelfIndex then
				ShopController._openRestockPanel(shelfIndex)
			end
		end
	end)

	-- Fetch initial shop data
	local getShopData = Remotes.getFunction("GetShopData")
	shopData = getShopData:InvokeServer()

	print("[ShopController] Initialized")
end

function ShopController._openRestockPanel(shelfIndex: number)
	currentShelfIndex = shelfIndex
	restockPanel:WaitForChild("Title").Text = "Restock Shelf " .. shelfIndex

	-- Clear existing product buttons and headers (avoid UI leak on repeated opens)
	for _, child in productList:GetChildren() do
		if child:IsA("TextButton") or child:IsA("TextLabel") then
			child:Destroy()
		end
	end

	-- Get unlocked cultures
	if not shopData then
		local getShopData = Remotes.getFunction("GetShopData")
		shopData = getShopData:InvokeServer()
	end

	local unlockedCultures = shopData and shopData.unlockedCultures or { Config.STARTING_CULTURE }

	-- Show products from unlocked cultures
	local order = 0
	for _, cultureId in unlockedCultures do
		local culture = CultureData.getCulture(cultureId)
		if culture then
			-- Culture header
			local header = Instance.new("TextLabel")
			header.Name = "Header_" .. cultureId
			header.Size = UDim2.new(1, 0, 0, 25)
			header.BackgroundColor3 = culture.themeColor
			header.BackgroundTransparency = 0.5
			header.Text = "  " .. culture.name
			header.TextColor3 = Color3.new(1, 1, 1)
			header.TextScaled = true
			header.TextXAlignment = Enum.TextXAlignment.Left
			header.Font = Enum.Font.GothamBold
			header.LayoutOrder = order
			header.Parent = productList
			order = order + 1

			local headerCorner = Instance.new("UICorner")
			headerCorner.CornerRadius = UDim.new(0, 4)
			headerCorner.Parent = header

			-- Product buttons
			for _, product in culture.products do
				local btn = Instance.new("TextButton")
				btn.Name = "Product_" .. product.id
				btn.Size = UDim2.new(1, 0, 0, 35)
				btn.BackgroundColor3 = Color3.fromRGB(50, 50, 75)
				btn.Text = "  " .. product.displayName .. "  |  Cost: $" .. math.floor(product.wholesalePrice * Config.RESTOCK_COST_MULTIPLIER) .. "/ea  |  Sells: $" .. product.retailPrice
				btn.TextColor3 = Color3.new(1, 1, 1)
				btn.TextScaled = true
				btn.TextXAlignment = Enum.TextXAlignment.Left
				btn.Font = Enum.Font.Gotham
				btn.LayoutOrder = order
				btn.Parent = productList
				order = order + 1

				local btnCorner = Instance.new("UICorner")
				btnCorner.CornerRadius = UDim.new(0, 4)
				btnCorner.Parent = btn

				-- Click handler
				btn.MouseButton1Click:Connect(function()
					local restockEvent = Remotes.getEvent("RequestRestock")
					restockEvent:FireServer(currentShelfIndex, product.id)
					restockPanel.Visible = false
				end)
			end
		end
	end

	-- Show unlockable cultures
	for cultureId, culture in CultureData.cultures do
		local isUnlocked = false
		for _, uId in unlockedCultures do
			if uId == cultureId then
				isUnlocked = true
				break
			end
		end

		if not isUnlocked then
			local lockBtn = Instance.new("TextButton")
			lockBtn.Name = "Unlock_" .. cultureId
			lockBtn.Size = UDim2.new(1, 0, 0, 35)
			lockBtn.BackgroundColor3 = Color3.fromRGB(80, 60, 30)
			lockBtn.Text = "  UNLOCK " .. culture.name .. " — $" .. Config.CULTURE_UNLOCK_COST
			lockBtn.TextColor3 = Color3.fromRGB(255, 215, 0)
			lockBtn.TextScaled = true
			lockBtn.TextXAlignment = Enum.TextXAlignment.Left
			lockBtn.Font = Enum.Font.GothamBold
			lockBtn.LayoutOrder = order
			lockBtn.Parent = productList
			order = order + 1

			local lockCorner = Instance.new("UICorner")
			lockCorner.CornerRadius = UDim.new(0, 4)
			lockCorner.Parent = lockBtn

			lockBtn.MouseButton1Click:Connect(function()
				local unlockEvent = Remotes.getEvent("RequestCultureUnlock")
				unlockEvent:FireServer(cultureId)
				-- Refresh data after unlock
				task.wait(0.5)
				local getShopData = Remotes.getFunction("GetShopData")
				shopData = getShopData:InvokeServer()
				-- Reopen panel to refresh
				ShopController._openRestockPanel(currentShelfIndex)
			end)
		end
	end

	restockPanel.Visible = true
end

function ShopController._refreshUpgrades()
	-- Clear existing
	for _, child in upgradeList:GetChildren() do
		if child:IsA("TextButton") then
			child:Destroy()
		end
	end

	-- Refresh data
	local getShopData = Remotes.getFunction("GetShopData")
	shopData = getShopData:InvokeServer()

	local upgrades = shopData and shopData.upgrades or {}
	local order = 0

	for upgradeId, config in Config.UPGRADES do
		local currentLevel = upgrades[upgradeId] or 0
		local cost = math.floor(config.baseCost * (config.costMultiplier ^ currentLevel))
		local maxed = currentLevel >= config.maxLevel

		local btn = Instance.new("TextButton")
		btn.Name = "Upgrade_" .. upgradeId
		btn.Size = UDim2.new(1, 0, 0, 50)
		btn.BackgroundColor3 = maxed and Color3.fromRGB(40, 80, 40) or Color3.fromRGB(50, 50, 75)
		btn.Text = config.name .. "\n" .. config.description .. "\nLevel " .. currentLevel .. "/" .. config.maxLevel .. (maxed and " (MAX)" or " — $" .. cost)
		btn.TextColor3 = Color3.new(1, 1, 1)
		btn.TextScaled = true
		btn.Font = Enum.Font.Gotham
		btn.LayoutOrder = order
		btn.Parent = upgradeList
		order = order + 1

		local btnCorner = Instance.new("UICorner")
		btnCorner.CornerRadius = UDim.new(0, 6)
		btnCorner.Parent = btn

		if not maxed then
			btn.MouseButton1Click:Connect(function()
				local upgradeEvent = Remotes.getEvent("RequestUpgrade")
				upgradeEvent:FireServer(upgradeId)
				task.wait(0.3)
				ShopController._refreshUpgrades()
			end)
		end
	end
end

return ShopController
```

- [ ] **Step 3: Commit**

```bash
git add src/gui/ShopUI.luau src/client/ShopController.luau
git commit -m "feat: add ShopController with restock panel, culture unlock, and upgrade UI"
```

---

### Task 15: Client Bootstrap

**Files:**
- Create: `src/client/init.client.luau`

- [ ] **Step 1: Write client bootstrap**

```luau
-- src/client/init.client.luau
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

-- Wait for shared modules to be available
local Shared = ReplicatedStorage:WaitForChild("Shared", 15)
local Remotes = require(Shared:WaitForChild("Remotes"))

-- Wait for UI to be created by Rojo (gui/ folder)
local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

-- The gui/ folder modules create ScreenGuis — we need to require them
-- so they execute and produce the UI instances
local GameUI = playerGui:WaitForChild("GameUI", 15)
if GameUI then
	-- Require GUI modules to create their ScreenGuis
	local hudModule = GameUI:FindFirstChild("HUD")
	if hudModule and hudModule:IsA("ModuleScript") then
		local HUD = require(hudModule)
		local hudGui = HUD.create()
		hudGui.Parent = playerGui
		-- Replace the module with the actual GUI
		-- (HUDController looks for it under playerGui)
	end

	local shopUIModule = GameUI:FindFirstChild("ShopUI")
	if shopUIModule and shopUIModule:IsA("ModuleScript") then
		local ShopUICreator = require(shopUIModule)
		local shopGui = ShopUICreator.create()
		shopGui.Parent = playerGui
	end
end

-- Give UI a moment to settle
task.wait(0.5)

-- Initialize client controllers
local HUDController = require(script.HUDController)
local ShopController = require(script.ShopController)

HUDController.initialize()
ShopController.initialize()

print("[WorldMarketTycoon] Client initialized!")
```

- [ ] **Step 2: Commit**

```bash
git add src/client/init.client.luau
git commit -m "feat: add client bootstrap wiring HUD and ShopController"
```

---

### Task 16: Integration Test & First Playtest

This task validates everything works together end-to-end.

- [ ] **Step 1: Start Rojo and connect Studio**

```bash
cd /home/petrit/world-market-tycoon
rojo serve
```

In Studio: Connect via Rojo plugin → verify all instances appear in Explorer.

- [ ] **Step 2: Enable Studio API access for DataStore**

In Roblox Studio:
1. Go to Home → Game Settings → Security
2. Enable "Allow HTTP Requests" (for future Open Cloud)
3. Enable "Enable Studio Access to API Services" (for DataStore testing)

- [ ] **Step 3: Playtest checklist**

Hit "Play" in Studio and verify each behavior:

- [ ] Plot grid appears with "Shop #1 (Available)" labels
- [ ] Player spawns and gets assigned to Plot #1
- [ ] Shop builds procedurally: floor, 4 walls, entrance gap, sign, register
- [ ] 2 shelves appear inside the shop with "Shelf 1" and "Shelf 2" labels
- [ ] HUD shows at top with coin display showing "100"
- [ ] Walking near a shelf shows "Restock" ProximityPrompt
- [ ] Clicking "Restock" opens the restock panel
- [ ] Albanian corner products are listed (Burek, Trilece, etc.)
- [ ] Other cultures show as "UNLOCK — $150"
- [ ] Clicking a product restocks the shelf (colored blocks appear)
- [ ] Coins decrease after restocking
- [ ] Customer NPCs spawn every 5 seconds (after shelves have products)
- [ ] Customers walk into shop, browse shelves, buy products
- [ ] Products disappear from shelves when bought
- [ ] Coins increase with "+$X" popup animation
- [ ] "Upgrades" button shows upgrade panel
- [ ] Buying "Extra Shelf" upgrade adds a shelf
- [ ] Unlocking a new culture makes its products available for restocking
- [ ] Stopping and restarting playtest loads saved data (coins, shelves, stock)

- [ ] **Step 4: Fix any issues found**

Common issues to watch for:
- Parts overlapping → adjust positions in Config
- Customers walking through walls → adjust entrance/pathfinding
- Products not showing on shelves → check slot positioning
- Coin updates delayed → check RemoteEvent connections

- [ ] **Step 5: Commit final state**

```bash
git add -A
git commit -m "feat: Phase 1 complete — playable shop MVP with customers, restocking, upgrades, and persistence"
```

- [ ] **Step 6: Create GitHub repo and push**

```bash
cd /home/petrit/world-market-tycoon
gh repo create petritkusari/world-market-tycoon --private --source=. --push
```

---

## Phase 2: Thieves & Security

**Goal:** Random thief NPCs attempt to steal products. Players build security systems to defend. Catching thieves earns rewards.

**Estimated effort:** ~2 weeks

### Architecture

```
Server:
├── ThiefManager.luau        # Thief spawning, AI, and steal logic
├── SecurityManager.luau     # Security systems, detection, alerts
└── (modify) init.server.luau  # Wire new managers

Client:
├── SecurityController.luau  # Security UI, placement, alerts
└── (modify) HUDController.luau # Thief alerts in HUD

Shared:
├── (modify) Config.luau     # Thief and security constants
├── (modify) Remotes.luau    # New events: ThiefSpawned, ThiefCaught, etc.
└── ThiefData.luau           # Thief type definitions and stats
```

### Thief Types

| Level | Name | Speed | Steal Amount | Stealth | Counter |
|-------|------|-------|-------------|---------|---------|
| 1 | Petty Thief | Slow | 1 item | None | Any security |
| 2 | Shoplifter | Fast | 2 items | Low | Camera+ |
| 3 | Disguised | Normal | 3 items | Medium | Detector+ |
| 4 | Gang (3 NPCs) | Fast | 5 items | High | Guard+ |
| 5 | Hacker | N/A | Drains register | Very High | Firewall |

### Security Upgrade Tree

| Level | System | Cost | Detects |
|-------|--------|------|---------|
| 1 | Security Camera | 100 | Level 1-2 thieves, visual indicator |
| 2 | Alarm System | 250 | Alerts player + slows thief |
| 3 | Guard NPC | 500 | Auto-catches Level 1-3 thieves |
| 4 | Motion Sensors | 800 | Detects disguised thieves |
| 5 | Vault | 1200 | Protects register from hackers |
| VIP | AI Surveillance | Game Pass | Auto-catches all, + bonus rewards |

### Thief AI State Machine

```
SPAWN at random edge of shop
    ↓
SNEAK toward target shelf/register
    ↓
DETECTED by security? ──yes──→ ALERT (player notified)
    ↓ no                              ↓
STEAL products                   FLEE (thief runs)
    ↓                              ↓
ESCAPE attempt              CAUGHT by guard/player?
    ↓                         ↓ yes        ↓ no
PRODUCTS LOST            REWARD + shame    escaped
```

### Catching Mechanic

Player catches thieves by clicking them (ProximityPrompt with short activation distance). If the player has a Guard NPC upgrade, the guard auto-catches thieves below its level.

### Task Outline

1. **ThiefData module** — thief type definitions, stats per level
2. **ThiefManager** — spawn logic (random timer, increasing difficulty), thief NPC creation
3. **Thief AI** — stealth approach, steal action, escape pathing
4. **SecurityManager** — detection zones, alert triggers, guard NPC patrol
5. **Security upgrades** — extend UpgradeManager with security tree
6. **Catching mechanic** — ProximityPrompt on thieves, guard auto-catch
7. **Reward system** — bonus coins for catching, penalty for stolen goods
8. **Thief alert UI** — screen flash, "THIEF!" notification, minimap indicator
9. **Security placement UI** — show security coverage zones
10. **Balance & playtest** — tune spawn rates, difficulty curve

---

## Phase 3: PvP Raids & Social

**Goal:** Players can send thieves to raid other shops. Caught thief = consequences for sender. Alliance system for cooperative play.

**Estimated effort:** ~3 weeks

### Architecture

```
Server:
├── RaidManager.luau          # PvP raid coordination
├── AllianceManager.luau      # Alliance CRUD, benefits, territory
├── WantedBoard.luau          # Public shame system
├── (modify) ThiefManager.luau  # Support player-sent thieves
└── (modify) init.server.luau

Client:
├── RaidController.luau       # Raid UI, thief hiring
├── AllianceController.luau   # Alliance management UI
└── WantedBoardUI.luau        # Wanted poster display

Shared:
├── (modify) Config.luau
├── (modify) Remotes.luau
└── RaidData.luau             # Raid costs, consequences
```

### PvP Raid Flow

```
Player A opens Raid panel
    ↓
Selects target player (visible shops on the map)
    ↓
Chooses thief level to hire (costs coins)
    ↓
THIEF DEPLOYED to target's shop
    ↓
Target's security vs thief stealth
    ↓
CAUGHT?
  ├── YES → Sender loses investment + Wanted poster + Counter-raid token for victim
  └── NO  → Sender gets stolen goods value, target loses products
```

### Alliance System

**Alliance Tiers:**

| Tier | Name | Max Members | Unlock Cost | Benefits |
|------|------|-------------|-------------|----------|
| 1 | Partner | 2 | Free | Thief alerts |
| 2 | Guild | 5 | 500 | + Shared guards, supply discount |
| 3 | Cartel | 10 | 2000 | + Revenue share (2%), mutual defense |
| 4 | Empire | 20 | 5000 | + Territory control, exclusive products |

**Alliance Benefits:**

- **Thief alerts**: Notified when ally's shop is being raided
- **Shared guards**: Borrow a guard NPC from ally for 5 minutes
- **Supply discount**: 10% off restocking when buying from allied cultures
- **Revenue share**: 2% of ally earnings passively
- **Mutual defense**: Raiding one ally triggers counter-raids from ALL allies
- **Territory control**: Alliance claims a map district, taxing non-allied shops

### Wanted Board

Physical board in each shop entrance showing avatars of players who sent thieves and got caught. Visible to all visitors. Auto-clears after 30 minutes.

### Task Outline

1. **RaidManager** — raid initiation, thief deployment, outcome resolution
2. **Raid UI** — target selection, thief hiring menu, cost display
3. **Caught consequences** — investment loss, wanted poster, counter-raid token
4. **Counter-raid mechanic** — free raid on the player who raided you
5. **AllianceManager** — create, invite, accept, leave, disband
6. **Alliance benefits** — alert system, guard sharing, supply discounts
7. **Revenue share** — passive income calculation and distribution
8. **Mutual defense** — auto-counter-raid trigger
9. **Alliance UI** — management panel, member list, invite system
10. **Wanted board** — physical board in shops, avatar display
11. **Territory system** — map districts, claiming, tax income
12. **Territory UI** — map overview, district ownership display
13. **Balance & playtest**

---

## Phase 4: Cultural Expansion

**Goal:** Expand from 5 to 30+ cultures with unique products, decorations, and seasonal events.

**Estimated effort:** ~1.5 weeks

### New Cultures to Add

| Region | Cultures |
|--------|----------|
| Asia | Korean, Chinese, Indian, Thai, Vietnamese, Turkish |
| Europe | French, German, Spanish, Greek, British, Polish |
| Americas | Brazilian, Colombian, Peruvian, Canadian, Caribbean |
| Africa | Nigerian, Ethiopian, Moroccan, South African |
| Middle East | Lebanese, Iranian, Egyptian |

### Cultural Decorations

Each culture corner gets themed decorations that spawn automatically:
- **Cultural banner/flag** above the aisle
- **Themed shelf color** matching culture
- **Ambient decoration** (lanterns, carpets, flowers)
- **Cultural NPC vendor** (optional, cosmetic)

### Seasonal Events System

```
Server:
├── EventManager.luau         # Active event tracking, rewards
└── (modify) CultureData.luau # Seasonal product variants

Shared:
├── SeasonalData.luau         # Event calendar, special products
```

Events trigger based on real-world dates:
- Free cultural corner unlock during that culture's holiday
- Special limited-time products
- Double earnings from that culture's products
- Themed decorations across all shops

### Task Outline

1. **Add 25+ culture data packs** (products, colors, theme)
2. **Cultural decoration system** — auto-generated banners, themed shelves
3. **EventManager** — date-based event activation
4. **Seasonal product variants** — limited-time items with bonus value
5. **Event UI** — active event banner, countdown timer
6. **Culture request board** — players vote on next culture to add

---

## Phase 5: Monetization & Launch

**Goal:** Add Robux monetization, prepare for public launch, set up analytics.

**Estimated effort:** ~1.5 weeks

### Game Passes

| Pass | Price (Robux) | Benefit |
|------|---------------|---------|
| VIP | 199 | 2x earnings, gold shop border, VIP badge |
| Security Pro | 99 | AI Surveillance (auto-catch all thieves) |
| Culture Collector | 149 | All cultures unlocked + future cultures free |
| Auto Restock Plus | 49 | Instant auto-restock (no upgrade needed) |

### Developer Products (repeatable purchases)

| Product | Price (Robux) | Gives |
|---------|---------------|-------|
| 1000 Coins | 49 | 1000 in-game coins |
| 5000 Coins | 199 | 5000 in-game coins |
| Rare Product Pack | 99 | 5 exclusive cultural items |
| Speed Boost (30min) | 29 | 2x customer speed for 30 min |

### Architecture

```
Server:
├── MonetizationManager.luau    # MarketplaceService integration
├── AnalyticsManager.luau       # Player stats tracking
└── (modify) init.server.luau

Shared:
├── MonetizationData.luau       # Pass/product IDs and benefits
```

### Launch Checklist

1. **Content Maturity Questionnaire** — complete on Roblox Creator Dashboard
2. **Game icon & thumbnails** — create in Studio
3. **Game description** — write compelling description with keywords
4. **Tags** — add: tycoon, simulator, shopping, cultural, multiplayer
5. **Social links** — TikTok, Discord (optional)
6. **Initial ad budget** — plan Robux spend for Sponsored Experiences
7. **Seed audience** — coordinate launch day with friends/family (goal: 20+ concurrent)

### Task Outline

1. **MonetizationManager** — MarketplaceService setup, purchase processing
2. **Game passes** — create in Roblox, wire benefits to game systems
3. **Developer products** — create, wire purchase flow
4. **Premium payouts** — enable in game settings
5. **Purchase UI** — shop with pass/product displays
6. **Analytics hooks** — track key metrics (joins, purchases, session time)
7. **Launch assets** — icon, thumbnails, description
8. **Content questionnaire** — complete maturity rating
9. **Publish** — make game public
10. **Ad campaign** — set up Sponsored Experiences
11. **Monitor & iterate** — watch analytics, tune economy

---

## Appendix A: Rojo Workflow

### Daily Development Loop

```bash
# 1. Start Rojo (in WSL terminal, leave running)
cd /home/petrit/world-market-tycoon
rojo serve

# 2. Open Roblox Studio
# 3. Click Rojo plugin → Connect

# 4. Edit files with Claude Code
# Files auto-sync to Studio in real-time

# 5. Hit Play in Studio to test

# 6. Ctrl+C to stop Rojo when done
```

### Rojo File Naming Conventions

| File Name | Roblox Instance Type |
|-----------|---------------------|
| `foo.luau` | ModuleScript |
| `foo.server.luau` | Script (runs on server) |
| `foo.client.luau` | LocalScript (runs on client) |
| `init.luau` | ModuleScript (parent folder becomes the module) |
| `init.server.luau` | Script (parent folder name) |
| `init.client.luau` | LocalScript (parent folder name) |

### Publishing via Rojo

```bash
# Build a .rbxl file from the project
rojo build -o WorldMarketTycoon.rbxl

# Then open in Studio and publish via File → Publish to Roblox
```

---

## Appendix B: Testing Strategy

### Unit Tests (TestEZ)

For pure logic modules that don't depend on Roblox services:

```luau
-- tests/shared/CultureData.spec.luau
return function()
	local CultureData = require(game.ReplicatedStorage.Shared.CultureData)

	describe("CultureData", function()
		it("should have 5 starter cultures", function()
			local count = 0
			for _ in CultureData.cultures do
				count = count + 1
			end
			expect(count).to.equal(5)
		end)

		it("should find products by ID", function()
			local burek = CultureData.productsById["alb_burek"]
			expect(burek).to.be.ok()
			expect(burek.name).to.equal("Burek")
			expect(burek.retailPrice).to.be.a("number")
		end)

		it("should return empty table for unknown culture", function()
			local products = CultureData.getProducts("martian")
			expect(#products).to.equal(0)
		end)
	end)
end
```

### Manual Playtest Checklist

Run before each commit that changes gameplay:

- [ ] New player flow works (clean DataStore)
- [ ] Returning player data loads correctly
- [ ] Coins display accurately after buy/sell
- [ ] Customers spawn and complete shopping cycle
- [ ] Shelves restock correctly with chosen products
- [ ] Upgrades apply their effects
- [ ] No errors in Studio Output window

### Performance Checks

- [ ] 16 players can have shops simultaneously without lag
- [ ] Customer NPCs don't pile up (max count enforced)
- [ ] DataStore calls stay within rate limits (60/min write, 60/min read)

---

## Appendix C: Economy Balance Sheet

### Income Sources (per minute, per shop)

| Source | Rate | Coins/min |
|--------|------|-----------|
| Customer buys (avg 8-15 retail) | ~6 sales/min | ~66 |
| Thief catch bonus (Phase 2) | ~1/min | ~20 |
| Alliance revenue share (Phase 3) | passive | ~5 |
| **Total** | | **~91** |

### Expenses

| Expense | Cost | Frequency |
|---------|------|-----------|
| Restock (6 items × ~3 avg) | ~18 | Per shelf fill |
| Shelf upgrade | 75-750 | One-time |
| Culture unlock | 150 | One-time |
| Security upgrades (Phase 2) | 100-1200 | One-time |
| Raid hiring (Phase 3) | 50-500 | Per raid |

### Progression Timeline (target)

| Time Playing | Player Should Have |
|--------------|-------------------|
| 5 minutes | 1st shelf restocked, earning coins |
| 15 minutes | 2nd culture unlocked, 3+ shelves |
| 30 minutes | Basic security, first thief encounter |
| 1 hour | Alliance formed, multiple cultures |
| 3 hours | Territory play, most upgrades |
| 10+ hours | Endgame: Empire alliance, all cultures |

### Key Balance Principle

**A player should never feel stuck.** Even with 0 coins, the starting culture products are cheap enough to restock and earn back quickly. The economy should always feel like it's moving forward.
