# LD_PRELOAD SOCKS4 Proxy Redirector (Tor client forwarder)

Toralizer is a **user-space network redirection tool** that transparently routes outgoing TCP connections through a **SOCKS4 proxy** using dynamic linking interception.

It works by **overriding the `connect()` system call** via `LD_PRELOAD`, forcing applications to communicate through a proxy without modifying their source code.

---

## ✨ Features

- Intercepts the `connect()` system call using `LD_PRELOAD`
- Redirects TCP connections through a **SOCKS4 proxy**
- Implements SOCKS4 request/response handshake
- Transparent to existing applications
- Works with standard Linux networking APIs
- No application recompilation required

---

## 🧠 How It Works

1. The shared library overrides the libc `connect()` function.
2. When an application calls `connect()`:
   - A new socket is created
   - A connection is made to a configured SOCKS4 proxy
3. A SOCKS4 request is constructed using the original destination IP and port.
4. The proxy establishes the remote connection.
5. On success:
   - `dup2()` replaces the original socket descriptor
   - The application continues execution unaware of redirection

All logic runs entirely in **user space**.

---

## 🔧 Technical Details

- Language: **C**
- Platform: **Linux**
- Techniques used:
  - `LD_PRELOAD`
  - `dlsym(RTLD_NEXT)`
  - Socket programming
  - SOCKS4 protocol implementation
  - File descriptor duplication (`dup2`)
- Proxy protocol: **SOCKS4**
