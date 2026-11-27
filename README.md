# KernOS
This is a tiny x86 hobby operating system written in C and Assembly.

## Features
* It has runs basic commands like neofetch, ver, clear, help, and an easter egg command.
* It has a mini game too (hangman).

## why i made this??!!
just for fun -_-
I wanted to learn assembly and more on how operating systems work. That's why i started this project.
And i was heavily inspired by the story of temple os.

## What features i want to add in future??
* have some basic terminal keyboard shortcuts (like ctrl+c to inturrupt, up arrow key to get previous commands, etc)
* create/delete/edit files
* run a video game (doom to be precise :D)

## How to run?

### 1. Windows

**Step 1: Install QEMU**

Open PowerShell and run:

```powershell
winget install -e --id SoftwareFreedomConservancy.QEMU
```

> **Note:** On Windows, the QEMU installer installs to `C:\Program Files\qemu` by default and **does not add it to your `PATH` automatically**.

**Step 2: Download KernOS**

Download `kernos.iso` from the [Releases](https://github.com/pahal-desai/kernel/releases) page.

**Step 3: Run KernOS**

Open PowerShell in the directory containing `kernos.iso` (for example, `cd $HOME\Downloads`) and run:

```powershell
& "C:\Program Files\qemu\qemu-system-i386.exe" -cdrom kernos.iso -device isa-debug-exit,iobase=0xf4,iosize=0x04
```

*(Optional)* If you want to run `qemu-system-i386` without the full path, add `C:\Program Files\qemu` to your `PATH` (for example, in PowerShell):

```powershell
[Environment]::SetEnvironmentVariable("Path", [Environment]::GetEnvironmentVariable("Path", "User") + ";C:\Program Files\qemu", "User")
```

Then **restart PowerShell** and run:

```powershell
qemu-system-i386 -cdrom kernos.iso -device isa-debug-exit,iobase=0xf4,iosize=0x04
```

---

### 2. Linux

**Option A: Quick-run script**
```bash
curl -fsSL https://raw.githubusercontent.com/pahal-desai/kernel/main/run-kernos.sh | bash
```
It detects your distro, installs QEMU, downloads `kernos.iso`, and runs it.

**Option B: Manual**
1. Install QEMU (`qemu-system-x86` on Ubuntu/Debian/Arch/Fedora).
2. Download `kernos.iso` from the [Releases](https://github.com/pahal-desai/kernel/releases) page.
3. Run:
   ```bash
   qemu-system-i386 -cdrom kernos.iso -device isa-debug-exit,iobase=0xf4,iosize=0x04
   ```

---

### 3. macOS

**Step 1: Install Homebrew**

If you don't have Homebrew installed, follow the instructions at [brew.sh](https://brew.sh/).

**Step 2: Install QEMU**

Open Terminal and run:

```bash
brew install qemu
```

**Step 3: Download KernOS**

Download `kernos.iso` from the [Releases](https://github.com/pahal-desai/kernel/releases) page.

**Step 4: Run KernOS**

Open a terminal in the directory containing `kernos.iso` and run:

```bash
qemu-system-i386 -cdrom kernos.iso -device isa-debug-exit,iobase=0xf4,iosize=0x04
```

---

### Building from Source (Linux)

If you want to compile KernOS yourself instead of using the prebuilt `kernos.iso`:

1. Install the build dependencies: `nasm`, `gcc` (with 32-bit support, e.g. `gcc-multilib` on Debian/Ubuntu), `binutils` (`ld`), `grub-pc-bin` / `grub` (`grub-mkrescue`), `xorriso`, `make`, and `qemu-system-x86`.
2. Clone the repository and build & run:
   ```bash
   git clone https://github.com/pahal-desai/kernel.git
   cd kernel
   make run
   ```
   Use `make` to only build `build/kernos.iso`, and `make clean` to remove build artifacts.


## Screenshots:-
* neofetch

![Neofetch](screenshots/neofetch.png)

* hangman

![Hangman](screenshots/hangman.png)

* other commands

![other commands](screenshots/main.png)

* shutdown

![shutdown](/screenshots/shutdown.png)
