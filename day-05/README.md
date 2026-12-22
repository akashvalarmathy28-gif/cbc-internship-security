# Day 5: File integrity checker

What I built:A Python file integrity checker (day-05/integrity.py) with snap and compare functions that generates SHA-256 hashes for files in day-05/watch, saves a baseline snapshot to day-05/baseline.json, simulates editing (config.txt), deleting (old.txt), and adding (backdoor.sh) files, and compares the folder against the baseline to report what changed.

What it printed: It displayed Baseline saved for 3 files, then reported three changes: NEW backdoor.sh, CHANGED config.txt, and DELETED old.txt.

What I learned: Never store plain passwords or unsalted fast hashes; instead, combine a slow hashing function (like PBKDF2 or bcrypt) with a unique random salt—which is why the same password produces two different stored values—and always verify hashes using a constant-time comparison.

![output](output_day5.png)

> How: open Day 5 in your ByteClass classroom and do its 5 steps, all in the browser. Fill the 3 lines above. Upload your screenshot as output_day5.png (that exact name) so the picture line shows it.

---
<details><summary>Only if you use a laptop with Git (not needed in the browser)</summary>

## Learn
- A hash (sha256) is a fingerprint of a file
- Save a baseline, then compare later
- New, changed or deleted files are a warning sign

## Steps
1. Open your repo folder. Laptop: open Git Bash (Windows) or Terminal (Mac / Linux) and run `cd cbc-internship-security` then `git pull`. Windows: use Ubuntu (WSL); install it once with `wsl --install` in PowerShell (Run as administrator). Colab: in a cell run `!git clone https://github.com/<your-username>/cbc-internship-security.git` (first time only), then `%cd cbc-internship-security` and `!git pull`; in Colab put `!` before every command below.
2. Make the folder: `mkdir -p day-05` (it is fine if it is already there).
3. Make the file `day-05/integrity.py`: in VS Code press File > New File, paste the whole Script above, press Ctrl + S (Mac: Cmd + S) and save it as `day-05/integrity.py`. Colab: start a new cell with the line `%%writefile day-05/integrity.py`, paste the script under it and run the cell.
4. Run it from the repo folder: `python day-05/integrity.py`. Colab: `!python day-05/integrity.py`.
5. Read what it prints. No red error? Good. Take a screenshot of the output (Windows: Win + Shift + S, Mac: Cmd + Shift + 4) and save it as `output_day5.png`.
6. Edit a file in day-05/watch yourself and run the compare part again.
7. Finish `day-05/README.md`: 3 short lines (what you built, what it printed, one thing you learned) plus your answers to the steps above. Save the screenshot in the same folder as `output_day5.png` and add the line `![output](output_day5.png)`.
8. Save it on GitHub: `git add .` then `git commit -m "Day 5: File integrity checker"` then `git push`. (No Git on this computer? On your repo page press Add file > Upload files, drop the files into the right folder and press Commit changes.)
9. Open https://github.com/<your-username>/cbc-internship-security/tree/main/day-05 and check your files are there. Copy that address, paste it in the Day 5 box below and press Send. Day 6 opens at once.
10. Stuck? `ModuleNotFoundError` = run `pip install -r requirements.txt`. `python: command not found` = use `python3`. `No such file or directory` / `FileNotFoundError` = you are not in the repo folder: run `cd cbc-internship-security` first. Still stuck: ask in the class Q&A with a screenshot.

## Task
Save sha256 fingerprints of a folder, then report every new, changed and deleted file.

## Run
```
python day-05/integrity.py
```

Put your work in this folder, push, and send the folder link in ByteClass.

</details>
