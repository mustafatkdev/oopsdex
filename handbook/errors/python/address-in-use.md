---
title: Another program already uses this port (Python)
match:
  - '\[(Errno (98|48)|(Errno|WinError) 10048)\]'
  - 'Port \d+ is in use by another program'
example:
  - 'OSError: [Errno 98] Address already in use'
  - 'OSError: [Errno 48] Address already in use'
  - 'OSError: [WinError 10048] Only one usage of each socket address (protocol/network address/port) is normally permitted'
  - 'Port 5000 is in use by another program. Either identify and stop that program, or start the server with a different port.'
links:
  - https://docs.python.org/3/library/socket.html
  - https://flask.palletsprojects.com/en/stable/server/#address-already-in-use
---

## Cause
Only one program can listen on a port. Often it's an old run of your own program that is
still open, maybe in another terminal.

## Fix
1. Look for the other terminal, and stop the program there with Ctrl+C.
2. If you don't find it, see who uses the port:
   - Linux and macOS: `lsof -i :8000`
   - Windows: `netstat -ano | findstr :8000`
3. If it's your old program, stop it with its number, the PID: `kill <PID>`
   On Windows: `taskkill /PID <PID> /F`
4. Or take another port:
   - Django: `python manage.py runserver 8001`
   - Flask: `flask run --port 5001`
   - FastAPI: `uvicorn main:app --port 8001`
5. On a Mac, port 5000 is often used by AirPlay. Take another port, or switch off "AirPlay
   Receiver" in the system settings.
6. If you open the socket yourself, the port can stay busy for a minute after the end. Set
   this before `bind`:
   `server.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)`

Look at the name of the program before you stop it. It can be something that you need,
like a database.
