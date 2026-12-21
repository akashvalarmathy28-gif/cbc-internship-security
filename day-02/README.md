# Day 2: Networks: IP, ports, services

What I built: A Python port scanner (day-02/port_scan.py) that starts a temporary local web server on port 8000, uses the socket module to scan 9 common ports on localhost (127.0.0.1), prints any open ports, and then shuts down the server.

What it printed: It reported checking 9 common ports on 127.0.0.1 and found two open ports—8000 (http-alt) (opened by the script's own web server) and 8080 (http-proxy).   

What I learned:How IP addresses and ports work together (an IP address is like a building and a port is like a door number), which common ports map to standard services (like 22 for SSH, 80 for HTTP, 443 for HTTPS, and 3306 for MySQL), how to check for open ports programmatically in Python, and the importance of only scanning systems I own or have permission to test.

![output](output_day2.png)

> How: open Day 2 in your ByteClass classroom and do its 5 steps, all in the browser. Fill the 3 lines above. Upload your screenshot as output_day2.png (that exact name) so the picture line shows it.

---
<details><summary>Only if you use a laptop with Git (not needed in the browser)</summary>

## Learn
- IP address = the building, port = the door number
- Common ports: 22 ssh, 80 http, 443 https, 3306 mysql
- Only test your own laptop and this practice app. Never scan or attack a site you do not own.

## Steps
1. Open your repo folder. Laptop: open Git Bash (Windows) or Terminal (Mac / Linux) and run `cd cbc-internship-security` then `git pull`. Windows: use Ubuntu (WSL); install it once with `wsl --install` in PowerShell (Run as administrator). Colab: in a cell run `!git clone https://github.com/<your-username>/cbc-internship-security.git` (first time only), then `%cd cbc-internship-security` and `!git pull`; in Colab put `!` before every command below.
2. Make the folder: `mkdir -p day-02` (it is fine if it is already there).
3. Make the file `day-02/port_scan.py`: in VS Code press File > New File, paste the whole Script above, press Ctrl + S (Mac: Cmd + S) and save it as `day-02/port_scan.py`. Colab: start a new cell with the line `%%writefile day-02/port_scan.py`, paste the script under it and run the cell.
4. Run it from the repo folder: `python day-02/port_scan.py`. Colab: `!python day-02/port_scan.py`.
5. Read what it prints. No red error? Good. Take a screenshot of the output (Windows: Win + Shift + S, Mac: Cmd + Shift + 4) and save it as `output_day2.png`.
6. Note which port is open and why.
7. On Linux or WSL try: `sudo apt install nmap -y`, then `nmap -sV 127.0.0.1`
8. Finish `day-02/README.md`: 3 short lines (what you built, what it printed, one thing you learned) plus your answers to the steps above. Save the screenshot in the same folder as `output_day2.png` and add the line `![output](output_day2.png)`.
9. Save it on GitHub: `git add .` then `git commit -m "Day 2: Networks: IP, ports, services"` then `git push`. (No Git on this computer? On your repo page press Add file > Upload files, drop the files into the right folder and press Commit changes.)
10. Open https://github.com/<your-username>/cbc-internship-security/tree/main/day-02 and check your files are there. Copy that address, paste it in the Day 2 box below and press Send. Day 3 opens at once.
11. Stuck? `ModuleNotFoundError` = run `pip install -r requirements.txt`. `python: command not found` = use `python3`. `No such file or directory` / `FileNotFoundError` = you are not in the repo folder: run `cd cbc-internship-security` first. Still stuck: ask in the class Q&A with a screenshot.

## Task
Scan the 9 common ports of your own machine (127.0.0.1) and explain each open port.

## Run
```
python day-02/port_scan.py
```

Put your work in this folder, push, and send the folder link in ByteClass.

</details>
