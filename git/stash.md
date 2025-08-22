Got it 👍 Let’s go step by step about **`git stash`**.

---

## 🔹 What is `git stash`?

`git stash` is a command in Git that temporarily saves (or "stashes") your uncommitted changes (both staged and unstaged) so that you can work on something else, and later reapply them when you need.

It’s like putting your unfinished work in a **locker** and coming back to it later.

---

## 🔹 Why use `git stash`?

* You’re working on a feature but need to **quickly switch branches** (maybe to fix a bug).
* You have **uncommitted changes** but don’t want to commit them yet.
* You want to **test or pull new changes** without losing your local work.

---

## 🔹 Common `git stash` Commands

### 1. Save your changes

```bash
git stash
```

This saves your **modified tracked files** and reverts your working directory to the last commit.

👉 By default, untracked files are not stashed.

To stash everything (including untracked files):

```bash
git stash -u
```

---

### 2. List stashes

```bash
git stash list
```

Shows a list of all your stashes, like:

```
stash@{0}: WIP on main: 123abc Fix login bug
stash@{1}: WIP on feature-branch: 456def Add navbar
```

---

### 3. Apply a stash

```bash
git stash apply
```

Re-applies the latest stash to your working directory (but keeps it in stash list).

To apply a specific stash:

```bash
git stash apply stash@{2}
```

---

### 4. Pop a stash

```bash
git stash pop
```

Applies the latest stash **and removes it** from the stash list.

---

### 5. Drop a stash

```bash
git stash drop stash@{0}
```

Deletes a specific stash.

To clear all stashes:

```bash
git stash clear
```

---

### 6. Stash with a message

```bash
git stash push -m "WIP: Added validation logic"
```

Helps you remember what you stashed.

---

### 7. Stash only staged changes

```bash
git stash --staged
```

---

## 🔹 Example Workflow

1. You’re working on `feature-A` but suddenly need to fix a bug on `main`.

   ```bash
   git stash push -m "WIP: feature-A"
   git checkout main
   ```
2. Fix the bug, commit the fix.
3. Go back to `feature-A` and restore your work:

   ```bash
   git checkout feature-A
   git stash pop
   ```

---

✅ In short:

* `git stash` = temporarily save uncommitted changes.
* `git stash apply` = bring them back (keeps stash).
* `git stash pop` = bring them back + remove stash.
* `git stash list` = see stashes.

---

Do you want me to also show you a **visual workflow diagram** for `git stash` so it’s easier to remember?
# Telugu
సరే 👍 Git గురించి తెలుగులో కూడా సింపుల్‌గా చెబుతాను.

---

## 🔹 Git అంటే ఏమిటి?

**Git** అనేది ఒక **Distributed Version Control System (VCS)**. ఇది కోడ్‌లో మార్పులను ట్రాక్‌ చేయడానికి, ఇతరులతో కలిసి పనిచేయడానికి, ప్రాజెక్ట్‌ హిస్టరీని నిర్వహించడానికి ఉపయోగపడుతుంది.

👉 దీన్ని **కోడ్ టైమ్ మెషిన్** లాంటిది అనుకోవచ్చు — వెనక్కి వెళ్లవచ్చు, కొత్త బ్రాంచ్‌లు సృష్టించవచ్చు, మళ్లీ మిక్స్‌ చేయవచ్చు, మరియు సేఫ్‌గా కలబోరేట్‌ చేయవచ్చు.

---

## 🔹 Git ఉపయోగం ఏమిటి?

* కోడ్‌లో అన్ని మార్పులను రికార్డ్‌గా ఉంచుతుంది.
* ఒకే ప్రాజెక్ట్‌పై చాలా మంది ఒకేసారి పని చేయగలరు.
* **Branches** ద్వారా ఎక్సపెరిమెంట్‌ చేయవచ్చు.
* టీమ్ కలబోరేషన్ కోసం GitHub, GitLab, Bitbucket వంటివాటితో కనెక్ట్‌ అవుతుంది.

---

## 🔹 Git ప్రధాన Commands

### 1. యూజర్ సెటప్

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

---

### 2. Repo సృష్టించడం / క్లోన్ చేయడం

క్రొత్త Git repo క్రియేట్ చేయాలంటే:

```bash
git init
```

ఎదైన ఉన్న Repo క్లోన్ చేయాలంటే:

```bash
git clone <repo-url>
```

---

### 3. స్టేటస్ చెక్ చేయడం

```bash
git status
```

ఏ ఫైల్స్ మార్పు అయ్యాయో చూపిస్తుంది.

---

### 4. ఫైల్‌లు Add చేయడం

ఒక ఫైల్ add చేయాలంటే:

```bash
git add file.txt
```

అన్ని ఫైల్స్ add చేయాలంటే:

```bash
git add .
```

---

### 5. Commit చేయడం

```bash
git commit -m "మీ Commit Message"
```

---

### 6. Remote కి Push చేయడం

```bash
git push origin main
```

---

### 7. కొత్త మార్పులు Pull చేయడం

```bash
git pull origin main
```

---

### 8. Branchలు

కొత్త బ్రాంచ్ క్రియేట్ చేయడం:

```bash
git branch feature-xyz
```

బ్రాంచ్ మార్చడం:

```bash
git checkout feature-xyz
```

క్రియేట్ చేసి వెంటనే స్విచ్ అవ్వడం:

```bash
git checkout -b feature-xyz
```

---

### 9. Merge చేయడం

ముఖ్యమైన బ్రాంచ్ (main) లోకి merge చేయాలంటే:

```bash
git checkout main
git merge feature-xyz
```

---

### 10. హిస్టరీ చూడడం

```bash
git log
```

సంపూర్ణ commit హిస్టరీ చూపిస్తుంది.

చిన్న summary మాత్రమే చూడాలంటే:

```bash
git log --oneline
```

---

## 🔹 Example Workflow

1. Repo క్రియేట్‌ చేయండి లేదా Clone చేయండి.
2. కొత్త బ్రాంచ్ క్రియేట్‌ చేసి పని ప్రారంభించండి.
3. మార్పులు చేసి → `git add` → `git commit`.
4. Push చేసి రిమోట్‌కి పంపండి.
5. Pull request ఓపెన్‌ చేసి merge చేయండి.

---

✅ చిన్నగా అంటే:

* `git init` = Repo స్టార్ట్‌ చేయడం.
* `git add` = మార్పులు stage చేయడం.
* `git commit` = Snapshot save చేయడం.
* `git push` = Remote కి పంపడం.
* `git pull` = కొత్త మార్పులు తెచ్చుకోవడం.
* `git branch` / `git checkout` = బ్రాంచ్‌లలో పని చేయడం.

---

నీకు Git మొత్తం **workflow diagram** (తెలుగులో step-by-step flow chart) కూడా కావాలా?
