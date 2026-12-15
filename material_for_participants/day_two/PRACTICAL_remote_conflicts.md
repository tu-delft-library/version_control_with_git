# PRACTICAL | Conflicts with Remote Repositories (Pair Exercise)

You'll play the roles **Partner A** and **Partner One**. Decide now who is who — Partner A owns the repository on GitHub, Partner One is invited as a collaborator.

👀 Watch your partner work so that you can learn from each other.

## What is a remote conflict?

When you and a partner both change the same file and try to share your work through a shared remote repository, Git will stop and ask you to sort it out. This happens in two situations:

- **Push rejected** — you try to upload your work, but your partner pushed first. Git won't overwrite their changes.
- **Pull conflict** — you download your partner's changes, but they clash with edits you've already made locally.

Git will never silently overwrite work. A rejected push or a pull conflict is Git protecting your team's work — not a sign that something has broken.

---

## Setup

### Step 1 — Partner A checks the `free_fall` repository

**Partner A:**

1. Navigate to your `free_fall` local repository
2. Check the status of git. You should be on `main` with no local changes
3. Check that `origin` points to **your own** GitHub repository
4. If `main` has commits that are not on GitHub yet, push them so that GitHub is up to date

<details>
<summary>🔍 Click here for hints! </summary>

- To see the status use `git status`. It should say `Your branch is up to date with 'origin/main'`
- To see the remote repositories use `git remote -v`
- To push to remote use `git push origin main`
</details>

### Step 2 — Partner A adds Partner One as a collaborator

**Partner A:**

5. On GitHub, open your `free_fall` repository and go to **Settings → Collaborators**
6. Click **Add people**
7. Enter Partner One's GitHub username or the email tied to their GitHub account
8. Send the invite

**Partner One:**

9. Check your email or your GitHub notifications for the invite
10. Accept it

🔔 **Partner One confirms to Partner A** that the invite has been accepted

### Step 3 — Partner A adds the starting file

**Partner A**, in your `free_fall` folder:

11. Create `velocity_height.py` using nano and add the text below:
  ```python
  # Final velocity of an object dropped from a given height
  gravity = 9.81
  height = 20
  import math
  velocity = math.sqrt(2 * gravity * height)
  print("An object dropped from", height, "m hits the ground at", velocity, "m/s")
  ```
12. Run `python velocity_height.py`. You should see `An object dropped from 20 m hits the ground at 19.809088823063014 m/s`
13. Stage `velocity_height.py` and commit with the message `Add velocity_height.py`
14. Push to the remote repository


<details>
<summary>🔍 Click here for hints! </summary>

- To create a new file with nano use `nano name_of_file`
- To stage a file use `git add name_of_file`
- To commit use `git commit -m "commit message"`
- To push to remote use `git push origin main`
</details>

> **Checkpoint:** On GitHub, you should see `velocity_height.py` in the repository `free_fall`, and Partner One listed under Settings → Collaborators

🔔 **Tell Partner One the new file is pushed and they can clone**

### Step 4 — Partner One clones the same repository

You already have your own `free_fall` folder. To avoid mixing the two, you will clone Partner A's repository into a **different folder name**.

**Partner One**, open your terminal and:

15. Move into your `Desktop` directory
16. Clone the repository at `git@github.com:PARTNER-A-USERNAME/free_fall.git` into a folder named `free_fall_partner`
17. Move into the new `free_fall_partner` folder
18. List the folder's contents. You should see `velocity_height.py` together with the other `.py` files

<details>
<summary>🔍 Click here for hints! </summary>

- To clone into a specific folder use `git clone url_of_repo name_of_folder`
</details>

> **Checkpoint:** Each partner now has their own copy of the repository, on their own machine, both containing `velocity_height.py`. Partner One: **do not touch your own `free_fall` folder** during this practical — you work in `free_fall_partner`

---

## 💪 Conflict 1: Push rejected

Partner One improves the comment at the top of `velocity_height.py`. Partner A adds a conversion to km/h at the bottom. They edit **different lines**, but Partner A will still be rejected when pushing.

**Step 1 — Partner One pushes first**

**Partner One**, in your `free_fall_partner` folder:
1. Open `velocity_height.py` for editing
2. Modify the first line (the comment) so that it shows the formula. The line should now read:
```python
# Final velocity of an object dropped from a given height: v = sqrt(2 * g * h)
```
3. Check the differences in `velocity_height.py`
4. Stage `velocity_height.py` and commit with the message `One: add formula to comment`
5. Push changes to remote

<details>
<summary>🔍 Click here for hints! </summary>

- To see the changes in a file use `git diff name_of_file`
- To stage a file use `git add name_of_file`
- To commit use `git commit -m "commit message"`
- To push to remote use `git push origin main`
</details>

🔔 **Tell Partner A you've pushed.**

**Step 2 — Partner A makes a different change and tries to push**

**Partner A**, in your `free_fall` folder (do this only after Partner One tells you they've pushed):

6. Open `velocity_height.py` for editing
7. Add two new lines at the bottom and save:
```python
velocity_kmh = velocity * 3.6
print("or", velocity_kmh, "km/h")
```
8. Check the differences in `velocity_height.py`
9. Stage `velocity_height.py` and commit with the message `A: add velocity in km/h`
10. Push changes to remote

You will see a rejection message like:

```
! [rejected]        main -> main (fetch first)
error: failed to push some refs to 'github.com:PARTNER-A-USERNAME/free_fall.git'
...
```
<details>
<summary>🔍 Click here for hints! </summary>

- To see the changes in a file use `git diff name_of_file`
- To stage a file use `git add name_of_file`
- To commit use `git commit -m "commit message"`
- To push to remote use `git push origin main`
</details>

> **Reading the message:** Git is saying: "Someone pushed since you last checked. Pull their changes first, then try again."

**Step 3 — Partner A pulls, resolves, then pushes**

**Partner A:**

11. Pull the latest changes from `origin/main`

Depending on Partner A's git settings, there might be a message like:
```
From github.com:PARTNER-A-USERNAME/free_fall
 * branch            main       -> FETCH_HEAD
   7f80970..c4aa29f  main       -> origin/main
hint: You have divergent branches and need to specify how to reconcile them.
...
```

Ask Git to reconcile the branches using `merge` by default:

12. Set your pull strategy to merge (`pull.rebase` set to `false`)
13. Try to pull again

Since the changes are on **different lines**, Git will merge automatically and generate a new commit. You need to approve the commit message though! Save the changes and exit nano (`^o + ENTER + ^x`).

Check that both changes are in `velocity_height.py` and push:

14. View the contents of `velocity_height.py`
15. Run `python velocity_height.py`. You should see two lines: `An object dropped from 20 m hits the ground at 19.809088823063014 m/s` and `or 71.31271976302685 km/h`
16. View the commit graph. It should look like this:

```bash
*   xxxxxxx (HEAD -> main) Merge branch 'main' of github.com:...
|\  
| * xxxxxxx (origin/main) One: add formula to comment
* | xxxxxxx A: add velocity in km/h
|/  
* xxxxxxx Add velocity_height.py
```
17. Push changes to remote

<details>
<summary>🔍 Click here for hints! </summary>

- To pull from remote use `git pull origin main`
- To set your pull strategy to merge use `git config pull.rebase false`
- To see the commit graph use `git log --oneline --graph` or the alias `git lg`
- To push to remote use `git push origin main`
</details>


🔔 **Tell Partner One you've pushed the merge.**

**Partner One**, sync up so you're both on the same page:

18. Pull the latest changes from `origin/main`
19. View the contents of `velocity_height.py`
20. View the commit graph

> **Success:** For both partners, `velocity_height.py` includes both changes (the new comment and the km/h lines) and the commit graph shows a merge commit.

---

## 💪 Conflict 2: Pull conflict

Both partners improve the wording of the **same** `print` line in `velocity_height.py`. Their edits are different, but both are good, so we will combine them.

**Step 1 — Partner A edits and pushes**

**Partner A:**

1. Pull the latest changes from `origin/main`
2. Open `velocity_height.py` for editing
3. Modify the `print` line that starts with `print("An object dropped from"` so that `An object dropped from` becomes `A stone dropped from`. The line should now read:
```python
print("A stone dropped from", height, "m hits the ground at", velocity, "m/s")
```
4. Check the differences in `velocity_height.py`
5. Stage `velocity_height.py` and commit with the message `A: say stone instead of object`
6. Push changes to remote

🔔 **Partner One - DO NOT PULL YET** — we are simulating a case where Partner One edits the same line without "knowing" there are changes on the remote.

**Step 2 — Partner One edits the same line without pulling first**

**Partner One:**

7. Open `velocity_height.py` for editing
8. Modify the **same** `print` line so that `hits the ground at` becomes `hits the Earth's surface at`. The line should now read:
```python
print("An object dropped from", height, "m hits the Earth's surface at", velocity, "m/s")
```
9. Check the differences in `velocity_height.py`
10. Stage `velocity_height.py` and commit with the message `One: say Earth surface`


**Step 3 — Partner One pulls and sees the conflict**

**Partner One:**

11. Pull the latest changes from `origin/main`

Depending on Partner One's git settings, there might be a message like:
```
From github.com:PARTNER-A-USERNAME/free_fall
 * branch            main       -> FETCH_HEAD
   7f80970..c4aa29f  main       -> origin/main
hint: You have divergent branches and need to specify how to reconcile them.
...
```
Ask Git to reconcile the branches using `merge` by default:

12. Set your pull strategy to merge (`pull.rebase` set to `false`)
13. Try to pull again

Git stops as it finds a conflict. Since the changes are on **the same line**, Git asks you to manually solve the conflict. 
```
CONFLICT (content): Merge conflict in velocity_height.py
...
```

14. Check the status of git. `velocity_height.py` should be listed as `both modified`
15. Open `velocity_height.py` with `nano` — you'll see:

```
<<<<<<< HEAD
print("An object dropped from", height, "m hits the Earth's surface at", velocity, "m/s")
=======
print("A stone dropped from", height, "m hits the ground at", velocity, "m/s")
>>>>>>> <HASH>
```

> **Reading the markers:**
> - `<<<<<<< HEAD` → your local version
> - `=======` → dividing line
> - `>>>>>>> <HASH>` → the version from the remote

**Step 4 — Resolve and push**

Both of your changes are valid. **Discuss with your partner** and write one line that combines them:
```python
print("A stone dropped from", height, "m hits the Earth's surface at", velocity, "m/s")
```
> **Nano tip:** Use `^K` to delete a whole line.

**Partner One** deletes all three marker lines (and the versions of the `print` line you don't need), saves, then:

16. Use `cat` to confirm the contents of `velocity_height.py`
17. Run `python velocity_height.py`. You should see `A stone dropped from 20 m hits the Earth's surface at 19.809088823063014 m/s` followed by the km/h line
18. Check the differences in `velocity_height.py`
19. Stage `velocity_height.py` and commit with the message `Resolve: combine stone and Earth surface`
20. Push changes to remote

<details>
<summary>🔍 Click here for hints! </summary>

- To pull from remote use `git pull origin main`
- To set your pull strategy to merge use `git config pull.rebase false`
- To see the status use `git status`
- To push to remote use `git push origin main`
</details>

🔔 **Tell Partner A to pull.**

**Partner A:**

21. Pull the latest changes from `origin/main`
22. View the contents of `velocity_height.py`
23. View the commit graph

> **Success:** `velocity_height.py` has no conflict markers on either machine. `git push` was accepted. The commit graph shows a new merge commit on `main`.

---

## 💪 Conflict 3: Fix a divergence with reset

A merge keeps both histories and adds a merge commit. Sometimes that is not what you want: your local commit was a mistake, or it is so small that a merge commit is just noise. In that case you can **throw the local commit away, align `main` with the remote, and redo the change on top**.

You have already used `git reset --hard HEAD~1` to move a branch back in time. Here you will use `git reset` to move `main` to a *different place*: the remote version, `origin/main`.

Both of you will round a different value in `velocity_height.py` and both of you will commit to `main`.

> The expected outputs below assume Earth gravity (`gravity = 9.81`). Do this challenge **before** optional challenge 2, which changes the gravity to Mars.

**Step 1 — Start from a clean, synchronised `main`**

**Partner A and Partner One** (Partner A in `free_fall`, Partner One in `free_fall_partner`):

1. Switch to `main`
2. Pull the latest changes from `origin/main`
3. Check the status of git. You should see `Your branch is up to date with 'origin/main'` and no local changes

**Step 2 — Partner One rounds `velocity` and pushes**

**Partner One:**

4. Open `velocity_height.py` for editing
5. Modify the line that calculates `velocity` so that it reads:
```python
velocity = round(math.sqrt(2 * gravity * height), 2)
```
6. Run `python velocity_height.py`. The first line should now show `19.81 m/s`
7. Check the differences in `velocity_height.py`
8. Stage `velocity_height.py` and commit with the message `One: round velocity to 2 decimals`
9. Push changes to remote

🔔 **Tell Partner A you've pushed. Partner A — DO NOT PULL.**

**Step 3 — Partner A commits locally and discovers the divergence**

**Partner A:**

10. Open `velocity_height.py` for editing
11. Modify the line that calculates `velocity_kmh` so that it reads:
```python
velocity_kmh = round(velocity * 3.6, 2)
```
12. Run `python velocity_height.py`. The second line should show `or 71.31 km/h`
13. Stage `velocity_height.py` and commit with the message `A: round velocity_kmh to 2 decimals`
14. Download the remote history **without merging** it: `git fetch origin`
15. Check the status of git. Git tells you the branches have diverged:
```text
Your branch and 'origin/main' have diverged,
and have 1 and 1 different commits each, respectively.
```
16. View the commit graph. It should look like this:
```bash
* xxxxxxx (HEAD -> main) A: round velocity_kmh to 2 decimals
| * xxxxxxx (origin/main) One: round velocity to 2 decimals
|/
* xxxxxxx Resolve: combine stone and Earth surface
```
- Which commit exists only on your machine? Which one only on the remote?
- Where does the history split?

<details>
<summary>🔍 Click here for hints! </summary>

- To download the remote history without merging use `git fetch origin`
- To see the commit graph use `git log --oneline --graph --all` or the alias `git lg`
</details>

**Step 4 — Partner A aligns `main` with the remote using reset**

> ✋ **Decision time:** you don't want a merge commit for such a tiny change. You will move `main` to `origin/main` and redo your change on top. Before throwing anything away, create a safety net.

**Partner A:**

17. Create a branch called `backup` at your current commit. It keeps your local commit alive
18. Move `main` to the remote version with `git reset --hard origin/main`
19. Check the status of git and the commit graph
    - Is `main` in sync with `origin/main` now?
    - Where is `backup`?
20. Run `python velocity_height.py`. Partner One's change is there, but your rounding of `velocity_kmh` is gone. You should see `19.81 m/s` followed by `or 71.316 km/h`
21. Redo your change: modify the line that calculates `velocity_kmh` so that it reads `velocity_kmh = round(velocity * 3.6, 2)`
22. Run `python velocity_height.py`. You should see `19.81 m/s` followed by `or 71.32 km/h`
23. Stage `velocity_height.py` and commit with the message `A: round velocity_kmh to 2 decimals`
24. Push changes to remote. It should work without any force
25. Delete the `backup` branch. Git will refuse with `-d` because it was never merged: use `-D`
26. View the commit graph. Compare it with the merge from Conflict 1: is there a merge commit?

```bash
* xxxxxxx (HEAD -> main, origin/main) A: round velocity_kmh to 2 decimals
* xxxxxxx One: round velocity to 2 decimals
* xxxxxxx Resolve: combine stone and Earth surface
```

<details>
<summary>🔍 Click here for hints! </summary>

- To create a branch without switching to it use `git branch name_of_branch`
- To move the current branch (and your files) to the remote version use `git reset --hard origin/main`
- To force-delete a branch use `git branch -D name_of_branch`
- To push to remote use `git push origin main`
</details>

> ⚠️ `git reset --hard` discards the commits **and any uncommitted changes** from your branch. That is why you created `backup` first. Only reset commits that you have **not pushed**. Resetting commits that other people already have means rewriting shared history.

**Step 5 — Partner One syncs**

🔔 **Tell Partner One you've pushed.**

**Partner One:**

27. Pull the latest changes from `origin/main`
28. View the contents of `velocity_height.py` and the commit graph

> **Success:** Both partners have both roundings in `velocity_height.py` and the same straight-line history on `main`, with no merge commit. The local commit was never lost while you worked: it was safe in `backup` until you were done.

---

## 🚀 Optional challenge: Diverged history (branches + Pull Request on GitHub)

This time you'll each work on your **own branch** and merge using a **Pull Request (PR)** in GitHub. A PR is a tool to merge the changes from a `branch` into `main`. Each of you will choose a different planet for the gravity, so Git won't be able to decide for you.

**Step 1 — Partner One branches, changes the gravity, opens a PR**

**Partner One:**

1. Pull the latest changes from `origin/main`
2. Create and switch to a new branch called `mars`
3. Open `velocity_height.py` for editing
4. Modify the gravity from `9.81` to `3.73` (Mars). The line should now read:
```python
gravity = 3.73
```
5. Check the differences in `velocity_height.py`
6. Stage `velocity_height.py` and commit with the message `One: use Mars gravity`
7. Push the branch to remote

<details>
<summary>🔍 Click here for hints! </summary>

- Create and switch to a branch: `git switch -c branch-name`
- Push a new branch: `git push origin branch-name`
</details>

8. Go to GitHub
9. Since a new branch was pushed, GitHub automatically offers to `Compare & pull request` 
10. Click on the `Compare & pull request` icon
11. A `Comparing changes` window will show. Browse down to see the changes at the bottom. Only the gravity line should appear
12. Add a mini description like `Use Mars gravity` and click on `Create pull request`
13. **Do not merge it yet.**

🔔 **Tell Partner A you've opened a PR — don't merge yet.**

**Step 2 — Partner A branches, changes the gravity to a different planet, opens a PR**

**Partner A:**

14. Pull the latest changes from `origin/main`
15. Create and switch to a new branch called `moon`
16. Open `velocity_height.py` for editing
17. Modify the gravity from `9.81` to `1.62` (Moon). The line should now read:
```python
gravity = 1.62
```
18. Check the differences in `velocity_height.py`
19. Stage `velocity_height.py` and commit with the message `A: use Moon gravity`
20. Push the branch to remote

<details>
<summary>🔍 Click here for hints! </summary>

- Create and switch to a branch: `git switch -c branch-name`
- Push a new branch: `git push origin branch-name`
</details>


21. Go to GitHub
22. Since a new branch was pushed, GitHub automatically offers to `Compare & pull request` 
23. Click on the `Compare & pull request` icon
24. A `Comparing changes` window will show. Browse down to see the changes at the bottom
25. Add a mini description like `Use Moon gravity` and click on `Create pull request`
26. **Do not merge it yet.**

> Both PRs target `main`. Neither branch has been merged yet, so GitHub will happily let you open both.

**Step 3 — Merge the first PR (clean)**

**Whoever opened first (Partner One)** merges their PR on GitHub. Since `main` hasn't changed, this merges cleanly.

🔔 **Tell your partner the first PR is merged.**

**Step 4 — See the conflict on the second PR**

**Partner A**, go back to your open PR on GitHub. It now shows:
```
This branch has conflicts that must be resolved
```
because `main` moved on (Partner One's merge) since you branched.

27. Click **Resolve conflicts** in the GitHub interface
28. You'll see the same markers as in your terminal, but editable in the browser:

```
<<<<<<< moon
gravity = 1.62
=======
gravity = 3.73
>>>>>>> main
```

**Step 5 — Resolve in the GitHub editor and merge**

Both of you changed the **same** line, and only one planet can win. Partner One's PR was merged first, so we keep Mars.

29. Keep `gravity = 3.73`, and delete the other gravity line and all conflict markers
30. The `print` line still says `Earth's surface`, and Git did not warn you about it. Whatever planet you choose, **the text should name the same planet**. Edit that line so it reads:
```python
print("A stone dropped from", height, "m hits the Mars surface at", velocity, "m/s")
```
31. Click **Mark as resolved**, then **Commit merge**
32. Merge the Pull Request. GitHub might need a moment to enable the merge. Patience 🧘

The file should now read:
```python
# Final velocity of an object dropped from a given height: v = sqrt(2 * g * h)
gravity = 3.73
height = 20
import math
velocity = round(math.sqrt(2 * gravity * height), 2)
print("A stone dropped from", height, "m hits the Mars surface at", velocity, "m/s")
velocity_kmh = round(velocity * 3.6, 2)
print("or", velocity_kmh, "km/h")
```

🔔 **Tell Partner One the PR is merged — time to pull.**

**Step 6 — Both partners sync locally and clean up**

**Partner A and Partner One:**
33. Switch back to your local `main` branch
34. Pull the latest changes from `origin/main`
35. View the contents of `velocity_height.py`
36. Run `python velocity_height.py`. You should see `A stone dropped from 20 m hits the Mars surface at 12.21 m/s` followed by `or 43.96 km/h`
37. Now that your branch is merged, delete your local branch (`mars` for Partner One, `moon` for Partner A)
38. View the commit graph for all branches

<details>
<summary>🔍 Click here for hints! </summary>

- To switch between branches use `git switch name_of_branch`
- To pull from remote use `git pull origin main`
- To delete a branch use `git branch -d name_of_branch`
</details>

> **Success:** Both of you now have `gravity = 3.73` and a `print` line that mentions Mars in `velocity_height.py`, no conflict markers, and both PRs appear as **Merged** on GitHub. The commit graph shows new merge commits on top of `main`.

---

## Reflection questions

- In Conflict 1, Partner A edited a different line than Partner One. Why was the push still rejected?
- What is the difference between a **push rejected** and a **pull conflict**? At which moment does Git detect each of them?
- Why does Git ask you to pull before you push, rather than just overwriting the remote?
- In conflict 3, what is the difference between fixing a divergence with a merge and fixing it with a reset? When is a reset a safe choice, and when is it dangerous?
- In optional challenge, why is it useful to work on separate branches and merge with a PR instead of everyone pushing straight to `main`?
- What habits would help you and your collaborators run into fewer conflicts in a real project?
