RE Studio Pro

Universal Offline Reverse Engineering & Mobile Security IDE
RE Studio Pro is a browser-based, air-gapped static analysis environment powered by WebAssembly (WASM) and Web Workers. Analyze native binaries, dissect mobile application packages, and perform forensic triage on disk images completely offline with zero server uploads.

✨ Key Features

• 100% Offline & Air-Gapped: All parsing, disassembly, decompilation, and scanning execute locally in isolated Web Workers.
• Multi-Architecture Disassembler & Decompiler:
	• Architectures: x86-64, x86, ARM64, ARM LE/BE, MIPS LE/BE, Dalvik, CIL (.NET), and WASM.
	• Interactive Views: Toggle between linear disassembly, Basic-Block Control Flow Graphs (CFG), and structured Pseudo-C / Pseudo-Java decompilation.
	• Live Data-Flow Taint Highlighting: Click any register or variable to highlight definitions (Amber) and uses (Cyan).
• Broad Format Support:
	• Native & Bytecode: PE / PE32+, .NET, ELF32 / ELF64, Mach-O / Universal, WASM, Java .class.
	• Mobile Packages: APK, AAB, XAPK, IPA, DEX, AndroidManifest (AXML), ARSC, bplist, ZIP.
• Forensic Disk Image Browser & Triage:
	• Auto-detects partitions (GPT, MBR, ext4, NTFS, FAT, SquashFS, ISO) inside qcow2, vhd/vhdx, vmdk, dmg, wim, raw, and Android sparse images.
	• Built-in Persistence Triage and Anomaly Sweep passes.
• WASM Linear-Memory Scanner: High-speed global search supporting Wildcard Hex (48 8B ?? E8), ASCII, UTF-8, UTF-16LE wide strings, and Regex across the entire Virtual File System (VFS).
• Non-Destructive Patching & Persistence:
	• Modify bytes, rename symbols, apply C struct overlays, and export patched binaries.
	• Raw binary buffers are cached in the Origin Private File System (OPFS) for instant reload, while annotations and patches auto-save in IndexedDB keyed by SHA-256 or export as .reproj JSON files.
• Sandboxed Scripting & Malware Triage: Automated detection inspector, integrated CyberChef pipeline, and an isolated offline automation console.

⌨️ Keyboard Shortcuts


Shortcut	Action
Ctrl+O
	Open binary, mobile package (.apk, .aab, .ipa), or archive
Space
	Toggle Disassembly ↔ Interactive Control Flow Graph (CFG)
Tab
	Toggle Disassembly ↔ Structured Pseudo-C / Pseudo-Java Decompiler
\
	Toggle Side-by-Side Synchronized Split-Pane mode
G
	Jump to Virtual Address, file offset (+0x...), or symbol (sym+0x14)
X
	Inspect Incoming/Outgoing, VSA String-Arg & Cross-Language JNI XREFs
N / ;
	Rename symbol (N) or add/edit inline comment (;)
Y
	Open C Struct / Type Overlay Editor
D / A
	Cycle data type (byte/word/dword/qword) or define string (A)
Ctrl+F
	Focus Navigator fuzzy search
Ctrl+Shift+F
	Global Wildcard Hex & Wide-String Search
Ctrl+Shift+P
	Open Command Palette
Ctrl+Shift+E
	Open Sandboxed Scripting Console
Ctrl+Shift+M
	Open Malware Triage Inspector
Ctrl+Shift+U
	Open Patch Manager
Ctrl+E
	Open CyberChef pipeline
Ctrl+B
	Bookmark current address with notes
Ctrl+Z / Ctrl+Y
	Undo / Redo rename, comment, struct, or byte patch
Alt+← / Alt+→
	Navigate backward / forward in address history


🚀 Getting Started


Prerequisites

• A modern browser with WebAssembly, Web Workers, IndexedDB, and OPFS support (Chrome 102+, Edge 102+, Firefox 111+, Safari 15.2+).
• Node.js (v18+) if building from source.

Installation & Local Development

bash
# Clone the repository
git clone https://github.com/yourusername/re-studio-pro.git
cd re-studio-pro

# Install dependencies
npm install

# Start the local development server
npm run dev
Use code with caution.
(Note: Ensure your local web server serves files with Cross-Origin-Opener-Policy: same-origin and Cross-Origin-Embedder-Policy: require-corp headers if SharedArrayBuffer is enabled for WASM multi-threading.)

🔒 Privacy & Security Architecture

RE Studio Pro is built on a strict zero-trust, local-first architecture:
1. No Telemetry or Cloud Uploads: Files dropped into the workspace never leave your machine.
2. Isolated Execution: The Scripting Console runs inside a dedicated Web Worker with a restricted re API—blocking access to fetch, XMLHttpRequest, WebSockets, and the DOM.
📄 License

Distributed under the MIT License. See LICENSE for more information.
