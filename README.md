# Zoo Pixel

An interactive 2D pixel-art virtual zoo celebrating Venezuelan wildlife, built in Rust with [Macroquad](https://macroquad.rs/) and an embedded in-memory SQLite catalog.

Explore 31 interconnected scenes spanning Venezuela's diverse biomes, discover 126 species entries across 8 categories, complete your field notebook, and play themed minigames along the way.

## Features

- **31 Interconnected Scenes (5×7 Map Grid):**
  - **Main Entrance** (`Entrada Principal`) and **5 Corridors** (`Pasillo 1` – `Pasillo 5 - Acuario`)
  - **25 Venezuelan Biome & Thematic Zones**, including Llanos Centrales, Cordillera de los Andes, Selva Amazónica, Sierra de Perijá, Península de Paria, Isla de Margarita, Costa Caribe Oriental, Delta del Orinoco, Parque Nacional Canaima, Serranía de la Neblina, Cordillera de la Costa, Lago de Maracaibo, Sierra de San Luis, Los Roques, Río Orinoco, Selva de Imataca, Páramos de Mérida, Llanos Occidentales, Península de la Guajira, Cerro Yapacana, Paleontology Museum, Sport Fishing Fish, Reptiles & Amphibians, Insects, and Showy Birds of Venezuela.
- **Embedded Wildlife Catalog (SQLite):** In-memory `rusqlite` database storing **126 species** across **8 categories** (`aves`, `mamiferos`, `peces`, `reptiles`, `insectos`, `primates`, `anfibios`, and `fosiles`) with common names, scientific names, descriptions, guided NPC dialogues, and museum quiz questions.
- **Pixel-Art Visuals & Retro Presentation:**
  - 31-frame scene background spritesheet, 92 pixel-art animal sprites, category icons and backgrounds, and pixel-art guide portraits (`PressStart2P` font).
  - Real-time Venezuela (UTC-4) **day/night cycle** tinting, with options on the title menu for automatic system clock, permanent day, or permanent night.
  - Optional toggleable **CRT scanline filter**.
- **Interactive Minigames & Special Zones:**
  - **Aquarium Fishing (`Pasillo 5 - Acuario`):** Timed bite-reaction fishing minigame drawing fish species and randomized weights from the database.
  - **Paleontology Museum (`Zona 21`):** Fossil exhibit browser, a **3×3 rock excavation minigame**, and a **10-question paleontology quiz**.
  - **Aviary Photo Mode (`Zona 25`):** Bird-spotting and photo capture mode dedicated to Venezuelan birds.
- **NPC Guided Dialogues:** Typewriter-animated dialogues featuring zoo guides **Eli** and **Ani**.
- **Field Notebook & Full Map:**
  - Paginated, alphabetically sorted **Field Notebook (`Libreta`)** recording every discovered species, scientific name, description, and category breakdown.
  - Interactive **Full Map (`Mapa`)** highlighting visited zones and current position.
- **Audio Engine:** Looping scene ambience with fade-out/fade-in transitions, UI effects, and 8 category-specific animal calls, with configurable music and SFX volume controls.
- **Cross-Platform Input & Persistent Saves:**
  - Dynamic switching between PC keyboard controls and Android landscape touch controls (on-screen D-pad and action buttons).
  - Automatic JSON save persistence (`zoo_save.json` on desktop, `quad-storage` on Android) storing your current scene, visited zones, discovered animals, and audio/CRT settings.

## Controls

### Desktop (Keyboard)

| Key | Action |
| --- | --- |
| `Arrow Keys` | Move between connected scenes / navigate menus, map, notebook, and excavation grid |
| `Z` or `Enter` | Button A — Interact, confirm, advance dialogue, pull fishing rod, strike rock, or take photo |
| `X` or `Esc` | Button B — Back, cancel, or return to the title menu |
| `M` | Open the interactive 5×7 Zoo Map |
| `L` | Open the Field Notebook (`Libreta`) |

### Mobile (Android Landscape Touch)

Touch input is detected automatically: an on-screen D-pad sits in the bottom-left corner, **A / B** action buttons in the bottom-right, and **Map / Notebook** shortcuts in the top-right.

## Tech Stack

- **Language:** Rust (Edition 2021)
- **Game Framework & Audio:** [`macroquad`](https://crates.io/crates/macroquad) 0.4 (`audio` feature)
- **Database:** [`rusqlite`](https://crates.io/crates/rusqlite) 0.31 (`bundled` SQLite)
- **Serialization & Storage:** [`serde`](https://crates.io/crates/serde) 1, [`serde_json`](https://crates.io/crates/serde_json) 1, [`quad-storage`](https://crates.io/crates/quad-storage) 0.1

## Getting Started

### Prerequisites

- [Rust toolchain](https://rustup.rs/) (`rustc` and `cargo`)
- On **Ubuntu / Debian Linux**, install the system libraries required by Macroquad and its audio backend:

```bash
sudo apt-get update
sudo apt-get install -y pkg-config libasound2-dev libx11-dev libxi-dev libgl1-mesa-dev libudev-dev
```

### Build & Run

```bash
git clone https://github.com/JulianoJul/zoo-pixel.git
cd zoo-pixel
cargo run
```

For an optimized release build:

```bash
cargo run --release
```

Save progress is automatically written to `zoo_save.json` in the working directory.

## Project Structure

```text
zoo-pixel/
├── assets/
│   ├── animales_pixel/     # Pixel-art species sprites (Z1–Z5)
│   ├── audio/              # Ambient soundscapes, UI SFX, and category calls
│   ├── categorias/         # Category icons
│   ├── fondos/             # 31-frame scene spritesheet and category backgrounds
│   ├── fonts/              # Pixel fonts (PressStart2P, etc.)
│   └── guias/              # Pixel-art guide portraits (Eli & Ani)
└── src/
    ├── main.rs             # Entry point, embedded asset loading, and game loop
    ├── db.rs               # Embedded SQLite schema, 126 species, dialogues, and quiz data
    ├── escena.rs           # 31 scenes, 5x7 map coordinates, and navigation graph
    ├── estado.rs           # Game state machine and screen/mode transitions
    ├── ui.rs               # Macroquad UI renderer, map, notebook, dialogs, and CRT filter
    ├── minijuego.rs        # Fishing, museum fossil excavation, and quiz minigames
    ├── libreta.rs          # Field notebook pagination and category stats
    ├── guia.rs             # Typewriter dialogue system
    ├── audio.rs            # Ambient fade transitions and sound effects manager
    ├── fondo.rs            # Vertical spritesheet background renderer
    ├── ciclo_dia.rs        # Venezuela UTC-4 day/night cycle tinting
    ├── input.rs            # Keyboard and Android touch input mapping
    ├── plataforma.rs       # Dynamic PC vs. mobile input detector
    ├── save.rs             # JSON save/load persistence (desktop & Android)
    ├── animacion.rs        # Vertical spritesheet animation helper
    └── config.rs           # Color palette and responsive layout constants
```

## License

MIT
