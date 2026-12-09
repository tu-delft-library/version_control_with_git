# PRACTICAL - Putting it all together
## Setup

We will continue working in the `free_fall` repository from the in person workshop.

1. Open a terminal and navigate to your `free_fall` repository (it should be on your `Desktop`)
2. Check that everything is in order:

```
git status
git remote -v
git log --oneline
```

`git status` should say `nothing to commit, working tree clean`, and `git remote -v` should show your GitHub repository as `origin`.

If something is off (the folder is missing, or the repo is a mess), jump to **⚠️Solution to start this PRACTICAL⚠️** at the bottom of this page and come back.


<details>
<summary>🔍 Click here for hints! </summary>

- To go to your Desktop use `cd ~/Desktop` (on some Windows setups the path to your Desktop is different, use the same path as in the workshop)
- To see which folder you are in use `pwd`
</details>

## working tree → staging → history

1. Create `velocity.py` in `nano` and add:
    - a comment describing the purpose of the script
    - the gravitational acceleration in meters per second squared
    - the time in seconds
```
# Final velocity of a free falling object after a given time
gravity = 9.81
time = 2.0
```
2. Check `status`, then stage and commit it with the message `Add velocity.py with gravity and time`
3. Open `velocity.py` in `nano` and add:
    - a fourth line with the final velocity formula (v = g * t)
    - a fifth line that prints the result
```
velocity = gravity * time
print(velocity)
```
4. Run the script. The velocity should be 19.62.
5. Run `diff` to see the *unstaged* changes
6. Stage the file
7. Run `diff` again. Notice it shows nothing (all staged changes are compared differently, use `diff --staged`)
8. Commit with the message `Implement final velocity formula`
9. Open `velocity.py` in `nano` and change the fifth line to be more human readable
```
print("After", time, "s a free falling object reaches", velocity, "m/s")
```
> ⚠️ **Watch out:** Make sure there are not double quotes `"` between the variables (time, velocity) and the commas `,`
10. Run `diff` to see the *unstaged* changes
11. Stage and commit with the message `Show result in human readable format`
12. Run the script. The result should show human friendly text around the number `19.62`.

You should now have 3 new commits. Run `git log --oneline` to confirm.

<details>
<summary>🔍 Click here for hints! </summary>

- To create or edit a file use `nano name_of_file`
- To stage file use `git add name_of_file`
- To commit a file use `git commit -m "commit message"`
- To see the changes in the working tree use `git diff name_of_file`
- To see changes in the staging area use `git diff --staged name_of_file`
</details>

## Time travel: restoring old versions
1. Run `status` to make sure there are no changes in your working tree
2. Look at your history with `log --oneline`
3. Use `show HEAD` to view the previous commit
4. Deliberately break the file: open `velocity.py` in nano, delete the second line (definition of gravity)
5. Run the script and notice that Python gives an error.
6. Run `diff` to see the *unstaged* changes
7. Use `restore` to bring back the last **committed** version (discard your uncommitted edit)
8. Run the script. The script should print the whole human readable sentence `After 2.0 s a free falling ...` like it did before.
9. Now go back further: restore `velocity.py` as it existed at `HEAD~1` into your working tree
10. Run the script. The script should only show the number `19.62` no text around it.
11. Run `diff` to see the *unstaged* changes
12. Actually, we prefer the human readable version. Restore back to the latest version.
13. Run the script. The script should print the whole human readable sentence `After 2.0 s a free falling ...` like it did before.

<details>
<summary>🔍 Click here for hints! </summary>

- To restore a file to the latest commit use `git restore name_of_file`
- To restore a file to a SPECIFIC commit use `git restore -s HEAD~[#] name_of_file` or `git restore -s [hash] name_of_file`
</details>

## Keep it clean

We will soon produce files that should not be tracked

1. Run `status` to make sure there are no changes in your working tree
2. Create two new empty files named `debug.log` and `time.log`
3. Run `status` and notice that Git wants to track them
4. Open your `.gitignore` file with nano (it already exists from the in person session)
5. Add a rule at the bottom to ignore all `log` files
6. Confirm with `status` that the `log` files are ignored (only `.gitignore` should be listed as modified)
7. Stage and commit the `.gitignore` file with the message `Ignore log files`
8. Run `git log --oneline` to see the new commit

<details>
<summary>🔍 Click here for hints! </summary>


- To create empty files use `touch name_of_file name_of_another_file`
- Use the wildcard `*.extension` to indicate all files with a specific extension (e.g. csv, log, png, pdf)
- To check the status of the local git repo use `git status`
</details>

## Modify history

We forgot to add some files to gitignore. Let's correct that and amend the history

1. Make a new directory named `data`
2. Inside the directory `data` add two files: `raw.csv` and `output.csv`
3. Open your `.gitignore` file in nano 
4. Add a rule at the bottom to ignore everything inside `data/`
5. Confirm with `status` that the `data` files are ignored (only `.gitignore` should be listed as modified)
6. Stage `.gitignore` file 
7. **Amend** the previous commit:
    - Execute the commit command with the `--amend` flag and a new message  `Ignore log and data files`
8. Run `git log --oneline` to see that the last commit was amended:
    - hash is changed
    - use `git show` to see what changes are included in the latest commit

<details>
<summary>🔍 Click here for hints! </summary>

- To create a new folder use `mkdir name_of_folder`
- To create empty files inside a folder use `touch name_of_folder/name_of_file`
- Use wildcard `name_of_directory/` to indicate all files inside a directory
- To amend a previous commit use `git commit --amend -m "New message"`

</details>


## Push to the remote

Your GitHub repository already exists, so we only need to send the new commits.

1. Push your commits to `origin`
2. Check your GitHub page and confirm that `velocity.py` and all 4 new commits made it across
3. Run `git status` and confirm that your branch is up to date with `origin/main`

You are done! Your history should now look like this:

```
xxxxxxx (HEAD -> main, origin/main) Ignore log and data files
xxxxxxx Show result in human readable format
xxxxxxx Implement final velocity formula
xxxxxxx Add velocity.py with gravity and time
...
```
<details>
<summary>🔍 Click here for hints! </summary>

- To push to a remote repository use `git push origin main`
- To see the status relative to the remote use `git status`
</details>


---

## ⚠️Solution to start this PRACTICAL⚠️

If for some reason the repository got messy and confusing, you can rebuild the starting point for this PRACTICAL from scratch.

Navigate to your `Desktop`. If a `free_fall` folder already exists, rename it first with `mv free_fall free_fall_old`.

Copy and paste the commands below in your terminal according to your operating system:

<details>
<summary>🔍 MacOS/Linux </summary>

```
mkdir free_fall
cd free_fall/
git init
echo "# Distance that an object free falls during a given time" > distance.py
echo "gravity = 9.81" >> distance.py
echo "time = 5" >> distance.py
git add distance.py
git commit -m "Add distance.py with variables"
echo "distance = 0.5 * gravity * time ** 2" >> distance.py
echo "print(distance)" >> distance.py
git add distance.py
git commit -m "Implement free fall distance formula"
git tag -a formula HEAD -m "First working version"
sed -i '' 's/print(distance)/print(\"After\", time,\"s the free fall distance on Earth is\", distance, \"m\")/g' distance.py
git add distance.py
git commit -m "Make output human readable"
echo "*.png" > .gitignore
echo "plots/" >> .gitignore
git add .gitignore
git commit -m "Ignore png files and plots folder"
sed -i '' 's/9.81/1.62/g' distance.py
sed -i '' 's/Earth/Moon/g' distance.py
git add distance.py
git commit -m "Use Moon gravity"
echo "# Time for an object to free fall from a given height" > time.py
echo "gravity = 9.81" >> time.py
echo "height = 10" >> time.py
git add time.py
git commit -m "Add constants for free fall time"
echo "import math" >> time.py
echo "time = math.sqrt(2 * height / gravity)" >> time.py
echo 'print("An object dropped from", height, "m reaches the ground after", time, "s")' >> time.py
git add time.py
git commit -m "Add free fall time calculation"
sed -i '' 's/time,/time_round,/g' time.py
sed -i '' '/^print/i\
time_round = round(time, 2)
' time.py
git add time.py
git commit -m "More readable rounded time value"
touch README.md LICENSE
git add README.md LICENSE
git commit -m "Add README and LICENSE"
```
</details>

<details>
<summary>🔍 Windows Git bash </summary>

```
mkdir free_fall
cd free_fall/
git init
echo "# Distance that an object free falls during a given time" > distance.py
echo "gravity = 9.81" >> distance.py
echo "time = 5" >> distance.py
git add distance.py
git commit -m "Add distance.py with variables"
echo "distance = 0.5 * gravity * time ** 2" >> distance.py
echo "print(distance)" >> distance.py
git add distance.py
git commit -m "Implement free fall distance formula"
git tag -a formula HEAD -m "First working version"
sed -i 's/print(distance)/print("After", time, "s the free fall distance on Earth is", distance, "m")/g' distance.py
git add distance.py
git commit -m "Make output human readable"
echo "*.png" > .gitignore
echo "plots/" >> .gitignore
git add .gitignore
git commit -m "Ignore png files and plots folder"
sed -i 's/9.81/1.62/g' distance.py
sed -i 's/Earth/Moon/g' distance.py
git add distance.py
git commit -m "Use Moon gravity"
echo "# Time for an object to free fall from a given height" > time.py
echo "gravity = 9.81" >> time.py
echo "height = 10" >> time.py
git add time.py
git commit -m "Add constants for free fall time"
echo "import math" >> time.py
echo "time = math.sqrt(2 * height / gravity)" >> time.py
echo 'print("An object dropped from", height, "m reaches the ground after", time, "s")' >> time.py
git add time.py
git commit -m "Add free fall time calculation"
sed -i 's/time,/time_round,/g' time.py
sed -i '/^print/i time_round = round(time, 2)' time.py
git add time.py
git commit -m "More readable rounded time value"
touch README.md LICENSE
git add README.md LICENSE
git commit -m "Add README and LICENSE"
```
</details>


The above script should generate a local repository with a commit history. But you still need to add the remote repository:

1. Create a new empty repository on GitHub called `free_fall` (no README/license, you already have those). If you already have one with that name, delete it on GitHub first (Settings, at the bottom of the page) or pick another name.
2. Connect your local repo to it and push all your commits.

```
git remote add origin git@github.com:<your-user-name>/free_fall.git
```

Replace `<your-user-name>` with your GitHub user name

```
git remote -v
git push origin main
```

3. Refresh the GitHub page and confirm every file and all commits made it across.


## ⚠️Solution to solve this PRACTICAL ⚠️


<details>
<summary>🔍 MacOS/Linux </summary>

```
cd ~/Desktop/free_fall
echo "# Final velocity of a free falling object after a given time" > velocity.py
echo "gravity = 9.81" >> velocity.py
echo "time = 2.0" >> velocity.py
git add velocity.py
git commit -m "Add velocity.py with gravity and time"
echo "velocity = gravity * time" >> velocity.py
echo "print(velocity)" >> velocity.py
git add velocity.py
git commit -m "Implement final velocity formula"
sed -i '' 's|print(velocity)|print("After", time, "s a free falling object reaches", velocity, "m/s")|g' velocity.py
git add velocity.py
git commit -m "Show result in human readable format"
echo "*.log" >> .gitignore
echo "data/" >> .gitignore
git add .gitignore
git commit -m "Ignore log and data files"
```
</details>

<details>
<summary>🔍 Windows Git bash </summary>

```
cd ~/Desktop/free_fall
echo "# Final velocity of a free falling object after a given time" > velocity.py
echo "gravity = 9.81" >> velocity.py
echo "time = 2.0" >> velocity.py
git add velocity.py
git commit -m "Add velocity.py with gravity and time"
echo "velocity = gravity * time" >> velocity.py
echo "print(velocity)" >> velocity.py
git add velocity.py
git commit -m "Implement final velocity formula"
sed -i 's|print(velocity)|print("After", time, "s a free falling object reaches", velocity, "m/s")|g' velocity.py
git add velocity.py
git commit -m "Show result in human readable format"
echo "*.log" >> .gitignore
echo "data/" >> .gitignore
git add .gitignore
git commit -m "Ignore log and data files"
```
</details>

1. Push your local changes to remote
```
git push origin main
```
2. Refresh the GitHub page and confirm every file and all commits made it across.
