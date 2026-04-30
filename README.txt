ESCAPE PROTOCOL - 2D Unity/Python Game
This project was created by Aaron Chu, Isong Mbah, Orien Sun, and John Tran.

==========================================================================================================

CONTENTS

This project is a Unity-based game featuring multiple mini-games (algorithmically generated maze, Guess Who connected to Claude Haiku, randomly generated Pot Smashing Game) that connects to a Python server. The Python server connects to a Python-based backend that handles processing data.

==========================================================================================================

SUBMISSION CONTENT

There are two separate .zip files inside our submission:
- executable.zip: This contains executable files. These files are used to run the game.
- sourcefiles.zip: This contains our source code files. It contains our C# scripts, Unity files, and Python files. C# scripts can be found under UnityProject/Assets/Scripts. Python files can be found under the PythonProject folder.

==========================================================================================================

HOW TO RUN

1. Ensure Google Chrome is on your system (last confirmed to work on version 147.0.7727.116, released April 22, 2026).
2. Extract the contents of executable.zip. 
3. Inside the location you extracted executable.zip into, run main.exe to start the Python server. It will take a few seconds to webscrape. You will know when the server is ready when the server console outputs the following: INFO - Server open, listening on 127.0.0.1:5050
4. Run CS3300-002 Team Project.exe to open the game.

Note:
main.exe creates A LOT of logs. This can quickly eat up storage space if that is a concern.

==========================================================================================================

KNOWN ISSUES (PLEASE READ)

At the moment, weatherCheck.py is an unimplemented feature. It is currently unused by our Unity side.
For some reason, after compiling the Unity executable, the maze game has a bug. Please enter the Guess Who room (left side room) first before entering the Maze room (bottom side room).
We don't know why maze game breaks the entire program if you enter it first, this problem doesn't occur in our development environments.

==========================================================================================================

SETUP NOTES

The Python server runs on localhost:5050. Unity randomly picks a port for the client.
We hardcoded our Anthropic API key into guess_who.py. Please do not share this key or upload it anywhere.
Selenium may fail if: No internet connection on first run, restricted environment (school PCs sometimes), missing permissions to download drivers. Because selenium is used in the startup of the Python backend, this can crash the whole server.
Python Libraries: We mostly use standard Python 3.14 libraries. We also use Anthropic 0.96.0 and Selenium 4.43.0. Everything is packaged into main.exe.
Unity (C#) Libraries: Everything is packaged into CS3300-002 Team Project.exe's directory.
