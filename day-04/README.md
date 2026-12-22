# Day 4: Passwords and hashing

What I built: A Python script (day-04/passwords.py) with hash_password and check_password functions that securely hash passwords using PBKDF2-HMAC-SHA256 (200,000 iterations) with a unique 16-byte random salt and verify them using constant-time comparison (hmac.compare_digest).

What it printed: It showed a stored value length of 97 characters, confirmed that hashing the same password twice produces different stored values (True), verified the right password (True) while rejecting the wrong one (False), and displayed an example plain SHA-256 hash of 'password' (5e884898da280471...) to show how not to store passwords.

What I learned:Never store plain passwords or unsalted fast hashes; instead, combine a slow hashing function (like PBKDF2 or bcrypt) with a unique random salt—which is why the same password produces two different stored values—and always verify hashes using a constant-time comparison.

![output](output_day4.png)

> How: open Day 4 in your ByteClass classroom and do its 5 steps, all in the browser. Fill the 3 lines above. Upload your screenshot as output_day4.png (that exact name) so the picture line shows it.

---
<details><summary>Only if you use a laptop with Git (not needed in the browser)</summary>

## Learn
- Never store plain passwords
- Hash + random salt + a slow function (PBKDF2, bcrypt)
- Compare with a constant-time compare

## Steps
1. Open your repo folder. Laptop: open Git Bash (Windows) or Terminal (Mac / Linux) and run `cd cbc-internship-security` then `git pull`. Windows: use Ubuntu (WSL); install it once with `wsl --install` in PowerShell (Run as administrator). Colab: in a cell run `!git clone https://github.com/<your-username>/cbc-internship-security.git` (first time only), then `%cd cbc-internship-security` and `!git pull`; in Colab put `!` before every command below.
2. Make the folder: `mkdir -p day-04` (it is fine if it is already there).
3. Make the file `day-04/passwords.py`: in VS Code press File > New File, paste the whole Script above, press Ctrl + S (Mac: Cmd + S) and save it as `day-04/passwords.py`. Colab: start a new cell with the line `%%writefile day-04/passwords.py`, paste the script under it and run the cell.
4. Run it from the repo folder: `python day-04/passwords.py`. Colab: `!python day-04/passwords.py`.
5. Read what it prints. No red error? Good. Take a screenshot of the output (Windows: Win + Shift + S, Mac: Cmd + Shift + 4) and save it as `output_day4.png`.
6. See how the same password gives two different stored values. Why? Write it in README.
7. Finish `day-04/README.md`: 3 short lines (what you built, what it printed, one thing you learned) plus your answers to the steps above. Save the screenshot in the same folder as `output_day4.png` and add the line `![output](output_day4.png)`.
8. Save it on GitHub: `git add .` then `git commit -m "Day 4: Passwords and hashing"` then `git push`. (No Git on this computer? On your repo page press Add file > Upload files, drop the files into the right folder and press Commit changes.)
9. Open https://github.com/<your-username>/cbc-internship-security/tree/main/day-04 and check your files are there. Copy that address, paste it in the Day 4 box below and press Send. Day 5 opens at once.
10. Stuck? `ModuleNotFoundError` = run `pip install -r requirements.txt`. `python: command not found` = use `python3`. `No such file or directory` / `FileNotFoundError` = you are not in the repo folder: run `cd cbc-internship-security` first. Still stuck: ask in the class Q&A with a screenshot.

## Task
Write hash_password and check_password with PBKDF2 and a random salt, and prove the right password passes and a wrong one fails.

## Run
```
python day-04/passwords.py
```

Put your work in this folder, push, and send the folder link in ByteClass.

</details>
