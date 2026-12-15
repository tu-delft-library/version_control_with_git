# Exercises


## 1 💪 Get familiar with branches

Follow the steps listed below:

1. Create two branches with any name you like
2. Create a new branch and switch in one step
3. Rename them and switch between them
4. Check the status message and the history in each branch you are in

When you are finished:

5. If you have a branch `master`, rename it to `main`
6. Return to the branch `main`
7. Delete all the branches you created in this exercise (**keep `b1` and `b2`**, we need them later)

<details>
<summary>🔍 Click here for hints! </summary>

- To create use `git branch name_of_branch`
- To create and switch in one step, add the flag `-c` to `git switch`
- To rename use `git branch -m current_name_of_branch new_name_of_branch`
- To switch between branches use `git switch name_of_branch`
- To check the history of a branch use `git log --oneline`
- To delete branches use `git branch -d name_of_branch name_of_another_branch`
</details>

<details>
<summary>✅ Solution </summary>

```console
git branch pa
git branch pe
git switch -c pi
git branch -m pa po
git switch po
git log --oneline
git switch pe
git log --oneline
git switch main         # stand on main to delete the other branches
git branch -d pe pi po
git log --oneline
```

If your default branch is still called `master`, rename it with:

```console
git branch -m master main
```
</details>

#### 🚀 Optional challenge — safe delete vs force delete

1. Create a branch called `moon` and switch to it
2. Open `velocity.py` in nano
3. Modify line 2 to `gravity = 1.62`
4. Run the script. You should see the text `After 2.0 s ... 3.24 m/s`
5. Commit your changes with the message `Change to Moon gravity`
6. Switch back to main
7. Try to delete `moon` with `git branch -d moon`
8. Git will refuse. Read the error message carefully — why is it blocking you?
9. Follow the hint in the error message to force delete the branch

<details>
<summary>✅ Solution </summary>

```console
git switch -c moon
nano velocity.py            # line 2: gravity = 1.62
python velocity.py          # After 2.0 s ... 3.24 m/s
git add velocity.py
git commit -m "Change to Moon gravity"
git switch main
git branch -d moon          # error: the branch 'moon' is not fully merged
git branch -D moon          # force delete, as suggested by the error message
```
</details>

<details>
<summary>🔍 Explanation! </summary>

- `-d` is a safe delete — Git refuses if the branch has commits that have not been merged into the current branch. It is protecting you from losing work.
- `-D` is a force delete — Git deletes it regardless. The commits are not immediately gone but they are hard to recover.

>**As a rule of thumb:** if `-d` refuses, pause and ask yourself whether those commits are actually needed before forcing with `-D`
</details>


## 2 💪 Commit on a secondary branch

Follow the steps listed below:

1. Move to branch `b2`
2. Open `velocity.py` using nano
3. Confirm that the file `velocity.py` looks like this:
```python
# Final velocity of a free falling object after a given time
gravity = 9.81
time = 2.0
velocity = gravity * time
print("After", time, "s a free falling object reaches", velocity, "m/s")
```

4. Add this line to the file
```python
velocity_kmh = 3.6 * velocity
```
5. Inspect the differences
6. Commit your changes. Specify the branch name in the commit message!
7. Inspect the working tree


<details>
<summary>🔍 Click here for hints! </summary>

- To switch between branches use `git switch name_of_branch`
- To inspect the differences use `git diff`
- To inspect the working tree use `git status`
</details>

<details>
<summary>✅ Solution </summary>

```console
git switch b2
nano velocity.py
```

Add the conversion formula (the same formula, but with the factors in a different order):

```python
velocity_kmh = 3.6 * velocity
```

```console
git diff
git add velocity.py
git commit -m "Convert velocity to km/h on b2"
git status
git lg
```
</details>


## 3 💪 Explore differences across branches

Follow the steps listed below:

1. Move to branch `b2`
2. Inspect several previous versions in the history of `b2` using `git diff` with appropriate arguments
3. How far back in the history of branch `b2` can you go?
    - If you see `:` it means there is more content waiting to be shown.
    - Press `Enter` to continue scrolling.
    - When you reach the end, press `q` to exit
4. Inspect the differences between the latest commit of branch `b2` and branch `b1`
5. Inspect the differences between the `main` branch and the parent of the latest commit on branch `b2`

<details>
<summary>🔍 Click here for hints! </summary>

- To switch between branches use `git switch name_of_branch`
- To inspect different versions in the history of the current branch use `git diff HEAD~1`
- To inspect differences between branches use `git diff name_of_branch name_of_another_branch`
- Add `~1` or `~2` to the name of the branch to refer to earlier commits (e.g. parents)
</details>

<details>
<summary>✅ Solution </summary>

```console
git switch b2
git diff HEAD
git diff HEAD~1
git diff HEAD~2
git diff HEAD~3
git diff HEAD~50        # fails -> unknown revision, our history is not that long
git diff b2 b1
git diff main b2~1
```
</details>

#### 🚀 Optional challenge — detect a specific change

1. Use `git log --oneline --all` or the shortcut `git lg` to list the commits across all branches
2. Use `git diff <hash1> <hash2>` with pairs of commit hashes to narrow down which commit first introduced `print("or", velocity_kmh, "m/s")`
3. Confirm your answer with `git show <hash>` — this shows the full content of a single commit

<details>
<summary>✅ Solution </summary>

The approach is the same whatever change you are looking for:

```console
git lg                      # list the commits and copy the hashes
git diff <hash1> <hash2>    # compare two commits: does the change show up between them?
```

Pick a commit in the middle of the history. If the change is already there, it was introduced at or before that commit, so look at older commits. If it is not there yet, it was introduced later. Repeat until two neighbouring commits are left: the newer of the two introduced the change.

```console
git show <hash>             # confirm: shows the message and the diff of that single commit
```
</details>


## 4 💪 A first type of merge

Follow the steps listed below:

1. Inspect the differences of `velocity.py` between branches. What lines are there in `velocity.py` in `main` but not in `b2`?
2. Merge `b2` into `main`
3. Solve any conflicts. The equation is equivalent, but it's easier to keep the whole change from `main`
4. Commit the merge
5. Verify the outcome with a graphed `git log`
6. Run the script. You should see the text `After 2.0 s ... 19.62 m/s or 70.632 km/h`
7. With the merge complete and the script running, you can delete the branch `b2`

<details>
<summary>🔍 Click here for hints! </summary>

- To inspect differences between branches `git diff name_of_branch name_of_another_branch`
- To merge branches, first stand on the branch that will *receive* the changes with `git switch target_branch` and then do the merge with `git merge incoming_branch`
- Use `nano file_in_conflict` to edit the file manually
- To delete a branch use `git branch -d name_of_branch`
</details>

<details>
<summary>✅ Solution </summary>

```console
git diff main b2                # show the differences in all files
```

The equation is written differently, and the print line is in `main` but not in `b2`:

```diff
-velocity_kmh = velocity * 3.6
-print("or", velocity_kmh, "km/h")
+velocity_kmh = 3.6 * velocity
```

```console
git switch main                 # stand on main
git merge b2                    # merge b2 into main
nano velocity.py                # fix the conflict
```

```text
<<<<<<< HEAD
velocity_kmh = velocity * 3.6
print("or", velocity_kmh, "km/h")
=======
velocity_kmh = 3.6 * velocity
>>>>>>> b2
```

The equation is equivalent, but it's easier to keep the whole change from `main`. Delete the marker lines and the `b2` version.

```console
git diff
git add velocity.py
git commit -m "Merge b2 into main"
git lg                          # verify
python velocity.py              # it still runs!
git branch -d b2                # the history stays, only the 'label' of the branch is deleted
```
</details>

#### 🚀 Optional challenge — read the graph

After the merge is done, look at the graph with `git log --oneline --all --graph`.  
Now try to answer these questions just by reading the graph — without using `cat` or `diff`:

- Which commit introduced the conflict?
- Which branch was ahead before the merge?

Then verify your answers by inspecting the commits directly with
`git diff <hash1> <hash2>`.

<details>
<summary>✅ Solution </summary>

Your hashes will differ, but the top of your history should look similar to this:

```text
*   41bccfb Merge b2 into main
|\
| * f6a3c41 Convert velocity to km/h on b2
* |   834ba50 Merge changes from b1 into main
|\ \
| * | 34c33d1 (b1) Print velocity on b1
| * | 9de488c Convert velocity to km/h on b1
* | | 1d1f992 Print velocity on main (wrong unit)
* | | 8dd6d57 Convert velocity to km/h
|/ /
* 9c793c1 (origin/main) Ignore log and data files
```

- **The commit that introduced the conflict** is the one on `b2` (`Convert velocity to km/h on b2`). It changed the same line as `main` did (the `velocity_kmh` formula) but in a different way.
- **The branch that was ahead** was `main`: it had several commits that `b2` did not have. `b2` also had one commit of its own that `main` lacked, which is why the two branches had diverged and a real merge commit was needed.

Verify by comparing the commit on `b2` with the one before the merge on `main`, using `git diff <hash1> <hash2>`.
</details>


## 5 💪 Undo a bad merge

Merges don't always go as planned. In this exercise you will practice how to cancel a merge while it is in progress.

1. Make sure you are on the `main` branch
2. Create a new branch called `bad-merge` and step into it
3. Open `velocity.py` with nano
4. Add the line (yes we are using the wrong units on purpose)
```python
print("under a gravity of", gravity, "km/s2")
```
> ⚠️ **Watch out:** Make sure there are no double quotes `"` between the variable (gravity) and the commas `,`
5. Run the script. You should see the new line `under a gravity of 9.81 km/s2`
6. Commit your changes with the message `Print gravity wrong units`
7. Switch back to `main`
8. Open `velocity.py` with nano
9. Add the line
```python
print("under a gravity of", gravity, "m/s2")
```
10. Run the script. You should see the new line `under a gravity of 9.81 m/s2`
11. Commit your changes with the message `Print gravity correct units`
12. Merge `bad-merge` branch into `main`
13. Use `cat` to see the content of `velocity.py`
14. Check the status of git. You should see something like:
```
You have unmerged paths.
  (fix conflicts and run "git commit")
  (use "git merge --abort" to abort the merge)

Unmerged paths:
  (use "git add <file>..." to mark resolution)
	both modified:   velocity.py
```
15. You notice the changes from `bad-merge` do not make sense. So you decide to take a step back.
16. Use the command `git merge --abort` to cancel the merge process
17. Check the status of git
18. Use `cat` to see the content of `velocity.py`
19. Check the history of git and confirm there was no merge commit created
20. Force delete the `bad-merge` branch using `git branch -D bad-merge`

<details>
<summary>🔍 Click here for hints! </summary>

- To create use `git branch name_of_branch`
- To switch between branches use `git switch name_of_branch`
- To merge branches, first stand on the branch that will *receive* the changes with `git switch target_branch` and then do the merge with `git merge incoming_branch`
- To check the status of git use `git status`
- To check the history of a branch use `git log --oneline --all --graph` or the alias `git lg`
</details>

<details>
<summary>✅ Solution </summary>

```console
git switch main
git branch bad-merge
git switch bad-merge
```

In `velocity.py` add (yes - wrong units):

```python
print("under a gravity of", gravity, "km/s2")
```

```console
git add velocity.py
git commit -m "Print gravity - wrong units"
git switch main
```

In `velocity.py` add:

```python
print("under a gravity of", gravity, "m/s2")
```

```console
git add velocity.py
git commit -m "Print gravity - correct units"
git merge bad-merge         # conflict!
cat velocity.py             # conflict markers are visible
git status                  # velocity.py listed as "both modified"
git merge --abort
git status                  # clean - back to where you were before the merge
cat velocity.py             # conflict markers are gone, the file is as it was on main
git lg                      # no merge commit was created
git branch -D bad-merge     # force-delete (it was never cleanly merged)
git lg                      # back to a clean main
```

`git merge --abort` is only available **while a merge is in progress**.

The top of your history should look like this (hashes will differ, and remote decorations depend on what you have pushed):

```text
* d6565ee (HEAD -> main) Print gravity - correct units
*   41bccfb Merge b2 into main
|\
| * f6a3c41 Convert velocity to km/h on b2
* |   834ba50 Merge changes from b1 into main
|\ \
| * | 34c33d1 (b1) Print velocity on b1
| * | 9de488c Convert velocity to km/h on b1
* | | 1d1f992 Print velocity on main (wrong unit)
* | | 8dd6d57 Convert velocity to km/h
|/ /
* 9c793c1 (origin/main) Ignore log and data files
* 9bfc0aa Show result in human readable format
```
</details>

## 6 🚀 Optional: Solve a merge conflict in VS Code

If you haven't already, download and install [Visual Studio Code](https://code.visualstudio.com/download) on your computer 

You just saw the demo. Now you repeat the workflow on your own, in your own `free_fall` repository, using a **different file and different planets**. The code in `distance.py` is calculated with the gravity of the Moon (`1.62`). You will create two branches that each pick a different planet, merge both, and solve the conflict with the VS Code interface.

1. Open VS Code and the folder `free_fall`. Check in the lower left corner that you are on `main` and that there are no pending changes
2. Create a new branch called `venus` (and switch to it) using the VS Code interface
3. Open `distance.py` and change **two** lines: `gravity = 8.87` and `Moon` -> `Venus` in the `print` line
4. Stage the file and commit with the message `Use Venus gravity in distance.py`
5. Go back to `main`. Confirm `distance.py` has the Moon values again
6. Create a new branch called `neptune` **from `main`** and switch to it
7. Open `distance.py` and change the same **two** lines: `gravity = 11.15` and `Moon` -> `Neptune`
8. Stage the file and commit with the message `Use Neptune gravity in distance.py`
9. Go back to `main` and merge `venus` into it. This merge is clean
10. Merge `neptune` into `main`. VS Code reports a conflict
11. Open `distance.py`. Notice there are **two** conflicting blocks. Solve both by keeping the **same planet** in both: the value of `gravity` and the name in the `print` line must agree
12. Stage the file and commit the merge
13. Verify the result: run `python distance.py`, check the status of git and check the commit graph
14. Delete the branches `venus` and `neptune`

Discuss with your neighbour: which parts did VS Code do for you? Which part could it **not** check for you?

<details>
<summary>🔍 Click here for hints! </summary>

- To create or switch branch, click on the branch name in the lower left corner
- To stage a file, click on the `+` next to it in the Source Control tab (left menu)
- To merge, open the `...` menu of the Source Control tab -> `Branch` -> `Merge Branch...`. You can also right click on the branch in `Git graph` and choose `merge into current branch`
- The file in conflict is listed under `Merge Changes` in the Source Control tab
- Depending on your VS Code version you will see buttons above each conflict (`Accept Current Change`, `Accept Incoming Change`, `Accept Both Changes`) or a button `Resolve in Merge Editor`. Both ways work. **Current** is the branch you stand on (`main`), **incoming** is the branch you are merging (`neptune`)
- To delete a branch, use `Git: Delete Branch...` in the command palette (`Ctrl+Shift+P` / `Cmd+Shift+P`) or `git branch -d venus neptune` in the terminal
</details>

<details>
<summary>✅ Solution </summary>

In VS Code: click on the branch name `main` (lower left) -> `Create new branch...` -> `venus`. In `distance.py`:

```python
gravity = 8.87
...
print("After", time,"s the free fall distance on Venus is", distance, "m")
```

Stage with `+`, write `Use Venus gravity in distance.py` and click `Commit`. Click on the branch name -> `main` (the file goes back to the Moon values). Click on the branch name -> `Create new branch from...` -> `neptune` from `main`. In `distance.py`:

```python
gravity = 11.15
...
print("After", time,"s the free fall distance on Neptune is", distance, "m")
```

Stage and commit with `Use Neptune gravity in distance.py`. Go back to `main` and merge: `...` -> `Branch` -> `Merge Branch...` -> `venus` (clean, `main` just moves forward). Repeat with `neptune`: conflict! `distance.py` appears under `Merge Changes`. Open it. There are two blocks:

```text
<<<<<<< HEAD
gravity = 8.87
=======
gravity = 11.15
>>>>>>> neptune
```

```text
<<<<<<< HEAD
print("After", time,"s the free fall distance on Venus is", distance, "m")
=======
print("After", time,"s the free fall distance on Neptune is", distance, "m")
>>>>>>> neptune
```

Both blocks must go to the same side. For example, click `Accept Incoming Change` on both blocks to keep Neptune. Then stage the file with `+`, keep (or edit) the pre-filled message `Merge branch 'neptune'` and commit.

```console
python distance.py      # After 5 s the free fall distance on Neptune is 139.375 m
git status              # nothing to commit, working tree clean
git lg                  # the merge commit on top
git branch -d venus neptune
```

The graph should look similar to this:

```bash
*   xxxxxxx (HEAD -> main) Merge branch 'neptune'
|\  
| * xxxxxxx (neptune) Use Neptune gravity in distance.py
* | xxxxxxx (venus) Use Venus gravity in distance.py
|/  
* xxxxxxx previous commit
```

> **Take home message:** the graphical interface makes the mechanics easier (colours, buttons, no markers to delete by hand), but it does not make the decision for you. If you accept `Current` for one block and `Incoming` for the other, Git is perfectly happy and you end up with Venus gravity and a text saying Neptune. Always run the code after resolving.
</details>


## 7 🚀 Optional: Interactive Git 

- Go to this link https://learngitbranching.js.org/
- Play with your favorite episode
