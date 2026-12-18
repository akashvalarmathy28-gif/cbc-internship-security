# Day 9: Log analysis: spot a brute force

What I built: ...

What it printed: ...

What I learned: ...

![output](output_day9.png)

> How: open Day 9 in your ByteClass classroom and do its 5 steps, all in the browser. Fill the 3 lines above. Upload your screenshot as output_day9.png (that exact name) so the picture line shows it.

---
<details><summary>Only if you use a laptop with Git (not needed in the browser)</summary>

## Learn
- Login logs live in /var/log/auth.log on Linux
- Count failed logins per IP address
- Many failures and no success = an attacker, not a person who forgot

## Steps
1. Open your repo folder. Laptop: open Git Bash (Windows) or Terminal (Mac / Linux) and run `cd cbc-internship-security` then `git pull`. Windows: use Ubuntu (WSL); install it once with `wsl --install` in PowerShell (Run as administrator). Colab: in a cell run `!git clone https://github.com/<your-username>/cbc-internship-security.git` (first time only), then `%cd cbc-internship-security` and `!git pull`; in Colab put `!` before every command below.
2. Make the folder: `mkdir -p day-09` (it is fine if it is already there).
3. Make the file `day-09/bruteforce.py`: in VS Code press File > New File, paste the whole Script above, press Ctrl + S (Mac: Cmd + S) and save it as `day-09/bruteforce.py`. Colab: start a new cell with the line `%%writefile day-09/bruteforce.py`, paste the script under it and run the cell.
4. Open data/auth.log and read 5 lines.
5. Run it from the repo folder: `python day-09/bruteforce.py`. Colab: `!python day-09/bruteforce.py`.
6. Read what it prints. No red error? Good. Take a screenshot of the output (Windows: Win + Shift + S, Mac: Cmd + Shift + 4) and save it as `output_day9.png`.
7. Change LIMIT to 3: which IP gets flagged wrongly? Write why the 'more failures than good logins' rule helps.
8. Finish `day-09/README.md`: 3 short lines (what you built, what it printed, one thing you learned) plus your answers to the steps above. Save the screenshot in the same folder as `output_day9.png` and add the line `![output](output_day9.png)`.
9. Save it on GitHub: `git add .` then `git commit -m "Day 9: Log analysis: spot a brute force"` then `git push`. (No Git on this computer? On your repo page press Add file > Upload files, drop the files into the right folder and press Commit changes.)
10. Open https://github.com/<your-username>/cbc-internship-security/tree/main/day-09 and check your files are there. Copy that address, paste it in the Day 9 box below and press Send. Day 10 opens at once.
11. Stuck? `ModuleNotFoundError` = run `pip install -r requirements.txt`. `python: command not found` = use `python3`. `No such file or directory` / `FileNotFoundError` = you are not in the repo folder: run `cd cbc-internship-security` first. Still stuck: ask in the class Q&A with a screenshot.

## Task
Count failed and good logins per IP in data/auth.log and flag brute force (5 or more failures and more failures than good logins).

## Run
```
python day-09/bruteforce.py
```

Put your work in this folder, push, and send the folder link in ByteClass.

</details>
