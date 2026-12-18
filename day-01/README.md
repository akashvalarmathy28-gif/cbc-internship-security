# Day 1: Linux, users and permissions

What I built: A `permissions.sh` script in `day-01/` that creates a `lab` directory with `secret.txt` (`600`) and `shared.txt` (`644`), then prints their symbolic permissions, numeric modes, and login label[cite: 1, 2].

What it printed: `-rw------- secret.txt`, `-rw-r--r-- shared.txt`, numeric permissions `600` and `644`, and `You are logged in as: akashvalarmathy28-gif`.

What I learned: `ls -l` and `chmod` control read, write, and execute access (`600` restricts a file to the owner, `644` lets others read it). Using `chmod 777` is dangerous because every user on the system—including untrusted accounts or compromised processes—can read, overwrite, or execute the file, breaking least privilege[cite: 1, 2].

![output](output_day1.png)

> How: open Day 1 in your ByteClass classroom and do its 5 steps, all in the browser. Fill the 3 lines above. Upload your screenshot as output_day1.png (that exact name) so the picture line shows it.

---
<details><summary>Only if you use a laptop with Git (not needed in the browser)</summary>

## Learn
- ls -l shows who can read (r), write (w) and run (x)
- 600 = only me; 644 = me write, everyone read; 777 = everyone everything (dangerous)
- chmod changes permissions, chown changes the owner

## Steps
1. Open your repo folder. Laptop: open Git Bash (Windows) or Terminal (Mac / Linux) and run `cd cbc-internship-security` then `git pull`. Windows: use Ubuntu (WSL); install it once with `wsl --install` in PowerShell (Run as administrator). Colab: in a cell run `!git clone https://github.com/<your-username>/cbc-internship-security.git` (first time only), then `%cd cbc-internship-security` and `!git pull`; in Colab put `!` before every command below.
2. Not done Day 0 yet? Do it first (open Day 0 above): your repo `cbc-internship-security` must be on GitHub before you start.
3. Make the folder: `mkdir -p day-01` (it is fine if it is already there).
4. Make the file `day-01/permissions.sh`: in VS Code press File > New File, paste the whole Script above, press Ctrl + S (Mac: Cmd + S) and save it as `day-01/permissions.sh`. Colab: start a new cell with the line `%%writefile day-01/permissions.sh`, paste the script under it and run the cell.
5. Run it from the repo folder: `bash day-01/permissions.sh`. Colab: `!bash day-01/permissions.sh`.
6. Read what it prints. No red error? Good. Take a screenshot of the output (Windows: Win + Shift + S, Mac: Cmd + Shift + 4) and save it as `output_day1.png`.
7. Make YOUR practice data: in the top folder of your repo run `python make_my_data.py` your set number (it is in your classroom) (in Colab: !`python make_my_data.py` your set number (it is in your classroom)). It fills data/ with the numbers of your set, so your answers are your own.
8. Try chmod 777 on a test file and explain in README why that is dangerous.
9. Finish `day-01/README.md`: 3 short lines (what you built, what it printed, one thing you learned) plus your answers to the steps above. Save the screenshot in the same folder as `output_day1.png` and add the line `![output](output_day1.png)`.
10. Save it on GitHub: `git add .` then `git commit -m "Day 1: Linux, users and permissions"` then `git push`. (No Git on this computer? On your repo page press Add file > Upload files, drop the files into the right folder and press Commit changes.)
11. Open https://github.com/<your-username>/cbc-internship-security/tree/main/day-01 and check your files are there. Copy that address, paste it in the Day 1 box below and press Send. Day 2 opens at once.
12. Stuck? `ModuleNotFoundError` = run `pip install -r requirements.txt`. `python: command not found` = use `python3`. `No such file or directory` / `FileNotFoundError` = you are not in the repo folder: run `cd cbc-internship-security` first. Still stuck: ask in the class Q&A with a screenshot.

## Task
Create a private secret.txt (600) and a readable shared.txt (644), show ls -l and the number form, and explain why 777 is dangerous.

## Run
```
bash day-01/permissions.sh
```

Put your work in this folder, push, and send the folder link in ByteClass.

</details>
