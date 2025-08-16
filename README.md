# Multi-Client Chat Application in C  

This project is a simple **multi-client chat system** built using **C language** with socket programming and multithreading.  
It simulates a WhatsApp-like messaging environment where multiple clients can connect to a central server and exchange messages in real time.  

---

## 🚀 Features
- Multiple clients can connect to the server simultaneously.  
- Real-time message broadcasting to all connected clients.  
- Notifications when a client joins or leaves the chatroom.  
- Lightweight and implemented using basic **sockets and pthreads**.  

---

## 🛠️ Tech Stack
- **Language**: C  
- **Concepts Used**: Socket Programming, TCP, Multithreading (pthreads)  

---

## 📂 Files
- `server.c` → Handles multiple clients, message broadcasting, and connection management.  
- `client.c` → Allows each client to connect, send, and receive messages.  

---


## ⚙️ How to Run

### Stay on Windows with MinGW/MSYS2
Install MSYS2, open MSYS2 MinGW64 shell:
```bash
pacman -Syu
pacman -S mingw-w64-ucrt-x86_64-gcc mingw-w64-ucrt-x86_64-openssl
```
Compile from that shell (not PowerShell/CMD).
Note: If you keep POSIX sockets and pthread, compile in MinGW; if you switch to MSVC, you must rewrite to winsock2.h + Windows threads.

### 1. Compile the Server and Client
```bash
gcc server.c -o server -lpthread
gcc client.c -o client -lpthread
```
### 2. Start the Server
```bash
./server
```
### 3. Run multiple Clients
```bash
./client
```

## Note:
This project is built for educational purposes to demonstrate the fundamentals of socket programming in C.
