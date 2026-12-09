# Exercises

## 1 💪 bio Repository 

Follow the steps listed below:

1. Create a new Git repository on your `Desktop` called `bio`.
    - **Remember to step out** of your current `free_fall` repository
    - We recommend to make the new repository on your `Desktop`
2. Write a three-line biography for yourself in a file called `me.md`, commit your changes
3. Add a fourth line (e.g. your field of research or a hobby)
4. Display the differences between its *modified* state and its original state. 
5. Stage the file and display the differences between its *staged* state and its original state.
6. Commit your changes
7. Display the git history

<details>
<summary>🔍 Click here for hints! </summary>

- Use `cd ..` to navigate to the parent directory. This should bring you to your `Desktop`
- To create a folder use `mkdir folder_name`
- To initialize a repository, navigate to the folder that you want to turn into a repository and use `git init`
- To open a (new) file for editing use `nano name_of_file`
- To stage file use `git add name_of_file`
- To commit a file use `git commit -m "commit message"`
- To see git history use `git log`
</details>


#### 🚀 Optional challenge
When you make changes, they often belong together as one logical improvement. Git lets you group related edits into a single commit so your project stays consistent.

The staging area can hold changes from any number of files that you want to commit as a single snapshot. Let's practice this.

1. Navigate to your `bio` repository
2. Create a file called `timeline.md`
3. Add in `timeline.md` your PhD start date (e.g. september 2026)
4. Modify `me.md` with a line `I am a [first/second/third] year PhD student`. Replace the text between `[]` accordingly.
5. Since the new line in biography and the timeline are related, commit the changes in a single commit. Do this by adding both files to the staging area BEFORE running the commit command.


<details>
<summary>🔍 Click here for hints!  </summary>


- To staged multiple files, you execute `git add file` multiple times and the changes will be accumulated in the staging area
- Alternatively, add multiple files at the same time using `git add one_file another_file yet_another_file`
</details>

## 2 💪 Workflow and `history`

Follow the steps listed below:

1. Navigate to your `bio` repository
2. Open `me.md` in nano 
3. Add a new line `I like ketchup`
4. Execute `git add me.md`
5. Open `me.md` in nano
6. Add a new a line `Ketchup enhances pasta`
7. Execute `git commit -m "My opinions about red sauce"`
8. Look at the contents of `me.md` (e.g. run `cat me.md`)
9. Inspect the changes in the working tree with `git diff`
10. Execute `git restore me.md`
11. Look at the contents of `me.md` (e.g. run `cat me.md`)

Reflections:
- Is the second change `Ketchup enhances pasta` applied to the working copy or the version in the staging area?
- What is committed when you executed `git commit -m "My opinions about red sauce"`?
- What happened when you executed `git restore me.md`?
- What happened to the line `Ketchup enhances pasta`?


#### 🚀 Optional challenge: Getting Rid of Staged Changes
`git restore` can be used to restore a previous commit when unstaged changes have been made, but will it also work for changes that have been staged but not committed? 

Make a change to `me.md`, add that change using `git add`, then use `git restore` to see if you can remove your change.

<details>
<summary>🔍 Click here to see the solution! </summary>

After adding a change, `git restore` can not be used directly. Let’s look at the output of `git status`:

```
On branch main
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        modified:   me.md
```
Note that if you don’t have the same output you may either have forgotten to change the file, or you have added it and committed it.

Using the command git restore `me.md` now does not give an error, but it does not restore the file either. Git helpfully tells us that we need to use `git restore --staged` first to unstage the file:

```console
$ git restore --staged me.md
```
Now, git status gives us:

```console
$ git status
```
```
On branch main
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git git restore <file>..." to discard changes in working tree)
        modified:   me.md

no changes added to commit (use "git add" and/or "git commit -a")
```
This means we can now use `git restore` to restore the file to the previous commit:

```console
$ git restore me.md
$ git status
```
```
On branch main
nothing to commit, working tree clean
```
```console
$ cat me.md
```
The latest modification is gone

</details>


## 3 💪 Undoing the Latest Commit

Follow the steps listed below:

1. Navigate to your `bio` repository
2. Open `me.md`
3. Change the line `I like ketchup` with `I like [your favorite sauce]` (replace inside square brackets)
4. Look at the contents of `me.md` (e.g. run `cat me.md`)
5. Stage the file and commit with the message `My favorite sauce`
6. Open `me.md` and add a new line `I prefer [coffee/tea]` (choose coffee or tea and remove the square brackets)
7. Look at the contents of `me.md` (e.g. run `cat me.md`)
8. Stage the file and commit with the message `My warm drink preference`
9. Check the status of git (to ensure all local changes are committed)
10. Display the git history
11. Imagine you decide to delete the last two bits of personal information from git history. 
    - Completely delete the last two commits using a hard reset
12. Display the history again. What happened to the lats two commits?
13. Check that `me.md` looks similar to this (assuming you finished exercises 1 and 2):
```
My name is [name]
I come from [country]
I love to [hobby]
I have a [field] background
[optional] I am a first year PhD student
I like ketchup
```
14. Run `git status`

<details>
<summary>🔍 Click here for hints! </summary>

- To hard reset use `git reset --hard HEAD~N`, replacing `N` with the number of commits you want to remove
</details>


#### 🚀 Optional challenge: soft, mixed and hard
`git reset` comes in three flavours: `--soft`, `--mixed` (the default) and `--hard`. They differ in how much they undo. 

For each flavour, answer: is the commit removed from the history? Are the changes still in the staging area? Are the changes still in the working tree?

1. In `me.md`, change the second line
2. Stage the file and commit
3. Display the git history
4. Run `git reset --soft HEAD~1`
5. Look at `git log --oneline`, `git status` and `git diff --staged`. Where is your change now?
6. Commit the change again 
7. Run `git reset --mixed HEAD~1` and look at `git status`. Where is your change now?
8. Stage and commit the change once more 
9. Run `git reset --hard HEAD~1` and look at `git status` and `cat me.md`. Where is your change now?



<details>
<summary>🔍 Click here to see the solution! </summary>

| Flavour | Commit removed from history | Changes in staging area | Changes in working tree |
|---|---|---|---|
| `--soft` | yes | kept (staged) | kept |
| `--mixed` (default) | yes | removed (unstaged) | kept |
| `--hard` | yes | removed | removed ⚠️ |

If you want to redo the commit differently (e.g. with a better message or fewer files), `--soft` or `--mixed` are the safer options. Use `--hard` only when you really want to throw the changes away.

</details>


## 4 💪 Amending history

Follow the steps listed below:

1. Navigate to your `bio` repository
2. Add a line to `me.md`: `My favorite food is [your favourite food]`
3. Stage the file and commit it with the vague message `wip` (work in progress)
4. Display the git history. Note the hash of your last commit
5. Replace the message of the last commit with something descriptive, e.g. `Add favorite food`. Do not make a new commit
6. Display the history again. How many commits are there? Did the hash change?
7. Create a new file `recipes.md` with one line about how to prepare your favorite food
8. Stage `recipes.md` and add it to the last commit, keeping **the same message**
9. Display the history again
10. Run `git show --stat` to see the changes added to the last commit. Is `recipes.md` part of the same commit as the new line in `me.md`?


<details>
<summary>🔍 Click here for hints! </summary>

- To replace the message of the latest commit (with nothing staged) use `git commit --amend -m "new message"`
- To add changes to the latest commit, first stage them with `git add`, then run `git commit --amend`
- Add the flag `--no-edit` to keep the existing commit message. If you use neither `-m` nor `--no-edit`, Git opens nano so you can edit the message
- `git show --stat` lists the files changed in the latest commit
</details>



## 5 💪 Including Specific Files in `gitignore`

Follow the steps listed below:

1. Navigate to your `bio` repository
2. Create three empty `.pdf` files using `touch a.pdf b.pdf final.pdf` 
3. Create and edit a `.gitignore` file with nano
4. Add a line to ignore all the `pdf` files in your repository
5. Stage and commit `.gitignore`
6. Check the status of all files (including the ignored ones)
7. Open `.gitignore` in nano
8. Add a line afterwards to ask Git to track the file `final.pdf`
9. Check the status of all files (including the ignored ones) 
    - Note that the file `final.pdf` is listed under `Untracked files`
10. Add a new line `!*.pdf`
11. Check that the contents of `.gitignore` look like this
```console
*.pdf
!final.pdf
!*.pdf
```
12. Check the status of all files (including the ignored ones)
    - Note that all `pdf` files are now listed under `Untracked files`
13. Reflect: what is the effect of the last line `!*.pdf` on the ignore operation?

<details>
<summary>🔍 Click here for hints! </summary>

- Use the wildcard `*.extension` to ignore all the files of type `extension`
- Find out what `!` (the exclamation point operator) does in a `.gitignore` file
- To see the status of all files (including ignored ones) use `git status --ignored`

</details>


#### 🚀 Optional challenge `gitignore`:  Ignoring all data Files in the repository
Let us assume you have many `.csv` files in different subdirectories of your repository. For example, you might have:

```console
results/a.csv
data/experiment_1/b.csv
data/experiment_2/c.csv
data/experiment_2/variation_1/d.csv
```
How do you ignore all the `.csv` files, without explicitly listing the names of the corresponding folders?

<details>
<summary>🔍 Click here to see the solution! </summary>

In the `.gitignore` file, write:

```
**/*.csv
```
This will ignore all the `.csv` files, regardless of their position in the directory tree. You can still include some specific exception with the exclamation point operator.

</details>


## 6 💪 GitHub GUI: Reading a Commit

Follow the steps listed below:

1. Browse to your `free_fall` repository on GitHub
2. Click on the text `"XX commits"` to open the history
3. Pick any commit and click on its message to open it
4. Answer the following from the page:
    - Who made the commit, and when?
    - Which files were changed?
    - What do the green and red lines mean? What do the numbers at the top (e.g. +3 −1) mean?
5. Press on the gear icon on top of the `diff` view
    - Switch between `Unified` and `Split` view. Which one do you prefer?
6. Copy the short hash of that commit (next to the commit title)
7. In your terminal, inside `free_fall`, display the same commit
8. Compare what you see in the terminal with what you see on GitHub

<details>
<summary>🔍 Click here for hints! </summary>

- To display a single commit in the shell use `git show <hash>`
</details>

## 7 💪 GitHub GUI: Browsing the Past

Follow the steps listed below:

1. Click on the tab **Code** to go to the main page of your `free_fall` repository
2. Click on a `distance.py` to open it
3. Click on **History** (top right of the file view next to a little *circular arrow - clock* icon). 
4. This view shows only the commits that touched this file. Notice the commit that `Ignore png files and plots folder` is not there
5. Go back to the main page of your `free_fall` repository
6. Click on a `distance.py` to open it 
7. On the window where the code is displayed, there is a tab named **Blame**. Click on it.
    - What information is shown next to each line?
8. Click on the commit message next to one line. Where does it take you?
9. Find the very first commit of the repository (the oldest one in the history)
10. Click the `<>` (Browse files) button next to it. What did your repository look like at that moment?

<details>
<summary>🔍 Click here for hints! </summary>

- To go to the main page of the repository, click on the tab **Code** or click on the name of the repository on the upper left

</details>

#### 🚀 Optional challenge `Github`: Comparing files on GitHub

GitHub has a dedicated page for comparing any two points in your history. There is no button for it in the repository view, so you open it by typing a URL.

1. Look at the URL of your repository. It looks like: `https://github.com/<username>/free_fall`
2. Click in the address bar and add `/compare/` at the end
3. After `/compare/`, type the `HEAD~2`, then three dots, then `HEAD`
```
https://github.com/<username>/free_fall/compare/HEAD~2...HEAD
```
4. Press Enter
    - How many commits are between the two timepoints?
    - How many files changed? Click on one of them to see the `diff`

<details>
<summary>🔍 Click here for hints! </summary>

- Make sure there are three dots (instead of two dots) in the URL
- Check that there are no typos in the username or repository name

</details>
