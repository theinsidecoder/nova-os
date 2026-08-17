# NOVA OS

### A New Kind of Computing

**NOVA OS** is a browser‑native operating system environment built entirely with **HTML, CSS, and vanilla JavaScript**.  
It delivers a real desktop experience – windows, files, terminal, apps, theming, workspaces, and persistent state – all running inside a single web page.

> *“This is not a website that looks like an operating system. It is a browser‑native operating environment with the architecture and interaction principles of a real desktop platform.”*

---

## ✨ Overview

NOVA OS provides a complete desktop shell with:

- **Window manager** – move, resize, snap, tile, minimize, maximize, fullscreen
- **Virtual filesystem** – persistent storage using IndexedDB
- **Functional terminal** – over 25 commands that integrate with the file system
- **Built‑in applications** – Files, Notes, Code Editor, Terminal, Calculator, Settings, etc.
- **Theming engine** – 6 professional themes with CSS custom properties
- **Virtual workspaces** – isolate and organize your windows
- **Dock & launcher** – quick app access with search
- **Command palette** – execute actions like a pro
- **Notifications** – system and app notifications
- **Lock screen** – privacy when you step away
- **Persistence** – your files, settings, and window layout survive a reload

All of this is achieved **without any framework** – just the power of the modern web platform.

---

## 🖼️ Visuals

*Conceptual images representing the essence of NOVA OS. (All photos from Unsplash, free to use.)*

| # | Preview | Description |
|---|---------|-------------|
| 1 | ![Futuristic computer interface](https://images.unsplash.com/photo-1550751827-4bd374c3f58b?w=600&auto=format&fit=crop) | **A sleek desktop environment** – the vision of NOVA OS |
| 2 | ![Code on screen](https://images.unsplash.com/photo-1461749280684-dccba630e2f6?w=600&auto=format&fit=crop) | **Built‑in Code Editor** – syntax highlighting and file tabs |
| 3 | ![Terminal window](https://images.unsplash.com/photo-1629654297299-c8506221ca97?w=600&auto=format&fit=crop) | **NOVA Terminal** – a real command interpreter |
| 4 | ![Abstract data visualization](https://images.unsplash.com/photo-1551288049-bebda4e38f71?w=600&auto=format&fit=crop) | **System Inspector & Performance Center** |
| 5 | ![Workspace organization](https://images.unsplash.com/photo-1499951360447-b19be8fe80f5?w=600&auto=format&fit=crop) | **Virtual Workspaces** – keep your work organised |
| 6 | ![Settings panel](https://images.unsplash.com/photo-1581291518857-4e27b48ff24e?w=600&auto=format&fit=crop) | **Settings App** – full control over appearance and behaviour |
| 7 | ![Security lock](https://images.unsplash.com/photo-1563013544-824ae1b704d3?w=600&auto=format&fit=crop) | **Lock Screen & Permissions** – privacy first |
| 8 | ![Music and media](https://images.unsplash.com/photo-1511671782779-c97d3d27a1d4?w=600&auto=format&fit=crop) | **Media Player & Creative Tools** – paint, audio, images |
| 9 | ![Cloud storage concept](https://images.unsplash.com/photo-1544396821-4dd40b938ad3?w=600&auto=format&fit=crop) | **Persistent Filesystem** – IndexedDB powered storage |
| 10 | ![Dark theme aesthetic](https://images.unsplash.com/photo-1555066931-4365d14bab8c?w=600&auto=format&fit=crop) | **Theming Engine** – 6 premium themes included |

> All images are for illustration only and are **not actual screenshots** of NOVA OS.  
> They are sourced from [Unsplash](https://unsplash.com) and are free to use under the [Unsplash License](https://unsplash.com/license).

---

## 🏗️ Architecture

NOVA OS is built around a **modular core** that communicates through a central event bus.
Core
├── State Manager (centralised settings)
├── Storage Layer (IndexedDB + localStorage)
├── Theme Engine
├── Window Manager
├── Desktop / Dock / Launcher
├── Application Registry
├── Virtual File System
├── Terminal (interpreter)
└── System Events (event bus)

text

- **No global variables** – all subsystems communicate via controlled APIs and events.
- **App sandbox** – applications access system features only through the `NOVA` API object.
- **Persistence** – file system and large data use IndexedDB; preferences use localStorage.
- **Error isolation** – an app crash does not bring down the desktop.

---

## 🧩 Features

### Desktop Shell
- Beautiful wallpaper system with dynamic gradients
- Desktop icons for quick access
- Customizable dock (position, pinned apps)
- System tray with clock, notifications, workspace indicator
- Virtual workspaces (create, rename, switch, delete)

### Window Manager
- Full window lifecycle: open, close, minimize, maximize, restore
- Drag to move, edge snapping (left/right half, corners, top, maximize)
- Resize from all edges and corners
- Focus tracking and z‑index management
- Multi‑window support (singleton and multi‑instance apps)
- State persistence (position, size, workspace)

### Virtual File System
- Real hierarchical structure: Home, Desktop, Documents, Downloads, Pictures, Music, Videos, Projects, Applications, Trash
- Full CRUD operations: create, rename, copy, move, delete (to Trash), restore, permanent delete
- File content stored as text (for code, notes, etc.)
- Search by name, type, content
- Drag‑and‑drop support (coming soon)

### Terminal
- Over 25 commands: `help`, `clear`, `pwd`, `ls`, `cd`, `mkdir`, `touch`, `cat`, `echo`, `cp`, `mv`, `rm`, `tree`, `find`, `grep`, `whoami`, `date`, `history`, `apps`, `open`, `close`, `ps`, `kill`, `theme`, `settings`
- Full integration with the virtual filesystem
- Command history with arrow navigation
- Autocomplete (coming soon)
- Copy/paste support

### Built‑in Applications
| Category | Apps |
|----------|------|
| Productivity | Files, Notes, Calendar, Tasks |
| Creative | Paint, Media Player, Image Viewer |
| Developer | Code Editor, Terminal, JSON Viewer, System Inspector |
| System | Settings, Task Manager, About NOVA |

### Theming
- 6 professionally designed themes: **Dark**, **Light**, **Midnight**, **Glass**, **Solar**, **Mono**
- Central design tokens using CSS custom properties
- Accent color picker
- Wallpaper picker with gradients and custom URLs
- Reduced motion support for accessibility

---

## 🔧 Installation & Usage

**Option 1: Directly in the browser**  
Simply download the `nova-os.html` file and open it in any modern browser.  
No build step, no dependencies – everything is self‑contained.

**Option 2: Clone the repository**  
```bash
git clone https://github.com/theinsidecoder/nova-os.git
cd nova-os
# Serve with any static server, e.g.:
python -m http.server 8080
Then open http://localhost:8080 in your browser.

💡 Recommended: For the best experience, install the app as a PWA (when supported) or open in full‑screen mode.

🌐 Browser Support
NOVA OS works in all modern browsers that support IndexedDB, CSS Custom Properties, and backdrop‑filter:

Chrome / Edge 90+

Firefox 88+

Safari 15+

Opera 75+

Note: Some features (like backdrop‑filter blur) may be disabled automatically for performance on low‑end devices.

🔒 Security Model
NOVA OS runs entirely inside the browser’s security sandbox.
It does not have direct access to your real hardware or operating system.

Permissions – Apps request permissions (filesystem, clipboard, notifications, etc.) via the NOVA API. You can review and revoke them at any time.

Storage – Data is stored locally in IndexedDB and localStorage. Nothing is sent to any server.

Lock screen – Provides a UI‑level session lock (not a cryptographic security boundary).

App isolation – Each app runs in its own logical container; a crash in one app does not affect others.

📦 Built‑in Application List
App ID	Name	Icon	Category	Permissions
nova.files	Files	📁	Productivity	filesystem
nova.notes	Notes	📝	Productivity	filesystem
nova.code	Code	💻	Developer	filesystem
nova.terminal	Terminal	🖥️	Developer	filesystem, apps
nova.calculator	Calculator	🧮	Utilities	–
nova.settings	Settings	⚙️	System	settings
nova.about	About	ℹ️	System	–
nova.inspector	Inspector	🔍	Developer	–
nova.tasksmanager	Task Manager	📊	System	apps
nova.calendar	Calendar	📅	Productivity	–
nova.tasks	Tasks	✅	Productivity	–
nova.clock	Clock	🕐	Utilities	–
nova.paint	Paint	🎨	Creative	–
nova.media	Media	🎵	Creative	filesystem
nova.imageviewer	Image Viewer	🖼️	Creative	filesystem
⌨️ Terminal Commands Reference
Command	Description
help	Show all available commands
clear	Clear the terminal screen
pwd	Print current directory
ls	List files and folders
cd <dir>	Change directory (use .. to go up)
mkdir <name>	Create a new folder
touch <name>	Create a new empty file
cat <file>	Display file contents
echo <text> > <file>	Write text to a file
cp <src> <dest>	Copy a file or folder
mv <src> <dest>	Move or rename a file
rm <file>	Move a file to Trash
tree	Display folder structure as a tree
find <name>	Search for files by name
grep <pattern> <file>	Search inside a file
whoami	Show current user
date	Show current date and time
history	Show command history
apps	List all installed applications
open <app>	Launch an application
close <app>	Close an application window
ps	List running applications (processes)
kill <pid>	Close a process by PID
theme <name>	Switch theme (dark, light, midnight, glass, solar, mono)
settings <key> <value>	Update a setting (JSON values)
🧪 Developer Extension Points
NOVA OS is designed to be extensible.
You can add your own applications by using the NOVA API.

Example: Registering a custom app
javascript
NOVA.apps.register({
    id: 'myapp',
    name: 'My App',
    icon: 'lucide-star',
    version: '1.0.0',
    category: 'Utilities',
    permissions: ['filesystem'],
    launch(container, window) {
        container.innerHTML = '<h1>Hello from My App!</h1>';
    }
});
Then launch it via the terminal:

bash
open myapp
Or through the command palette.

Available APIs
NOVA.fs – filesystem operations

NOVA.apps – application registry and launching

NOVA.windows – window manager

NOVA.notifications – system notifications

NOVA.settings – settings management

NOVA.clipboard – internal clipboard

NOVA.theme – theme engine

NOVA.workspace – virtual workspaces

NOVA.system – system information

🚧 Limitations
NOVA OS is a browser‑based simulation and not a real operating system.
It cannot:

Control actual hardware

Access arbitrary local files without user permission

Bypass browser security restrictions

Run native binaries

Provide real OS‑level process isolation

All functionality is implemented within the boundaries of the web platform.

🔮 Future Roadmap
AI assistant foundation (command interface ready)

External app marketplace

Cloud sync (export/import backups already present)

Drag‑and‑drop between apps

More built‑in applications (spreadsheet, presentation)

PWA installation with offline caching

Touch and mobile optimisations

📚 Third‑Party Libraries & Acknowledgements
Fonts: Manrope, Space Grotesk, IBM Plex Mono – Google Fonts, OFL.

Icons: Lucide – ISC License.

Conceptual images: Unsplash – Unsplash License.

📄 License
NOVA OS is open‑source software licensed under the MIT License.
You are free to use, modify, and distribute it, provided you include the original copyright notice.

Crafted with ❤️ for the web platform.
Simple on the surface. Powerful underneath. Beautiful everywhere. Honest about limitations.