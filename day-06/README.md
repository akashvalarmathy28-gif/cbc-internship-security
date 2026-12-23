# Day 6: OWASP Top 10 and your lab

What I built: I wrote a short Python script (day-06/owasp_map.py) that safely visits each page of the practice app using app.test_client() and matches every route with the OWASP Top 10 (2021) risk I should test on it.

What it printed: All five pages returned a 200 status code: /login mapped to A03 Injection (SQL) and A07 Identification and authentication failures, /search?q=pen to A03 Injection (XSS: input shown as HTML), /comments to A03 Injection (stored XSS), /admin to A01 Broken access control, and / to A05 Security misconfiguration (headers, debug). At the bottom, it also pointed out that the code itself has A02 Cryptographic failures (plain passwords) and a secret key written right into app.py.

What I learned: The OWASP Top 10 covers the most common web app risks, and mapping each page to the specific risk you plan to test makes checking an app a lot more organized. It was also a good reminder to stick strictly to my own laptop and this practice app, and not scan or attack sites I don't own.

![output](output_day6.png)

> How: open Day 6 in your ByteClass classroom and do its 5 steps, all in the browser. Fill the 3 lines above. Upload your screenshot as output_day6.png (that exact name) so the picture line shows it.

---
<details><summary>Only if you use a laptop with Git (not needed in the browser)</summary>

## Learn
- The OWASP Top 10 are the most common web risks
- Map every page of an app to the risk you will test
- Only test your own laptop and this practice app. Never scan or attack a site you do not own.

## Steps
1. Open your repo folder. Laptop: open Git Bash (Windows) or Terminal (Mac / Linux) and run `cd cbc-internship-security` then `git pull`. Windows: use Ubuntu (WSL); install it once with `wsl --install` in PowerShell (Run as administrator). Colab: in a cell run `!git clone https://github.com/<your-username>/cbc-internship-security.git` (first time only), then `%cd cbc-internship-security` and `!git pull`; in Colab put `!` before every command below.
2. Make the folder: `mkdir -p day-06` (it is fine if it is already there).
3. Make the file `day-06/owasp_map.py`: in VS Code press File > New File, paste the whole Script above, press Ctrl + S (Mac: Cmd + S) and save it as `day-06/owasp_map.py`. Colab: start a new cell with the line `%%writefile day-06/owasp_map.py`, paste the script under it and run the cell.
4. Run it from the repo folder: `python day-06/owasp_map.py`. Colab: `!python day-06/owasp_map.py`.
5. Read what it prints. No red error? Good. Take a screenshot of the output (Windows: Win + Shift + S, Mac: Cmd + Shift + 4) and save it as `output_day6.png`.
6. Run the practice app (`python practice-app/app.py`) and open each page at http://127.0.0.1:5000
7. Bonus with Docker: run OWASP Juice Shop on your laptop and solve 2 challenges.
8. Finish `day-06/README.md`: 3 short lines (what you built, what it printed, one thing you learned) plus your answers to the steps above. Save the screenshot in the same folder as `output_day6.png` and add the line `![output](output_day6.png)`.
9. Save it on GitHub: `git add .` then `git commit -m "Day 6: OWASP Top 10 and your lab"` then `git push`. (No Git on this computer? On your repo page press Add file > Upload files, drop the files into the right folder and press Commit changes.)
10. Open https://github.com/<your-username>/cbc-internship-security/tree/main/day-06 and check your files are there. Copy that address, paste it in the Day 6 box below and press Send. Day 7 opens at once.
11. Stuck? `ModuleNotFoundError` = run `pip install -r requirements.txt`. `python: command not found` = use `python3`. `No such file or directory` / `FileNotFoundError` = you are not in the repo folder: run `cd cbc-internship-security` first. Still stuck: ask in the class Q&A with a screenshot.

## Task
Visit every page of the practice app and map each one to the OWASP Top 10 risk you will test.

## Run
```
python day-06/owasp_map.py
```

Put your work in this folder, push, and send the folder link in ByteClass.

</details>
