> Adapted from *Version Control with Git*, Software Carpentry / The Carpentries, licensed [CC-BY 4.0](https://swcarpentry.github.io/git-novice/LICENSE.html). 

## 9:00 - 🚀 Prepare for take off - 20'
### Room setup
- Make sure to plug your computer to electricity. Otherwise the display will feed electricity to the laptop and potentially turn itself off.
- Test the microphone
- Write on the white board the edu.nl link pointing to `material_for_participants` of this branch
    - Use dark marker on the board (not red)
- Place the list of the participants on a table at the entrance so that they can check their name (roll call)
- [Optional] bring jugs with water and snacks (if you brought any)

### Laptop setup

#### start autopush
Make sure to set up the bash history forwarding before workshop day as explained in `materials_for_trainers/pre_workshop_checklist.md`

Open another Terminal window. Let's call this the `hidden terminal` i.e. NOT to be shown during the workshop.

On the `hidden terminal` forward only the last line of the history to `command.log`
```console
tail -n 0 -f ~/.bash_history | tee -a <local-repo-directory>/material_for_participants/command.log
```
Open another tab in the `hidden terminal`, `cd` to `<local-repo-directory>` and run autopush every 2-5 seconds
```console
gitautopush --sleep 5 .
```
> > ⚠️ **Watch out:** DO NOT CLOSE THE TERMINALS because that will cause the whole history to be dumped in `bashrc` history and it will contaminate the `command.log`

#### Open vevox
- Open vevox in different browser tab [TuDelft Vevox](https://tudelft.vevox.com/#/meetings)
- Open `Introduction to Version Control with Git`
- Present and keep it open for later

#### Open slides

Slides work better if you open them in your device: [slides](https://tud365.sharepoint.com/:p:/r/sites/ResearchDataServices/Gedeelde%20documenten/Training/Research_Software_Training/lesson_plans/resources/Introduction%20to%20version%20control%20with%20Git.pptx?d=w582c916207804aac981699323fe83c38&csf=1&web=1&e=c4zb1b) 

#### Voice warm up
- Example: https://www.youtube.com/watch?v=7eDcHZZn7hU

## 9:20 - Buffer - 10'

## 9:30 - Participants land - 5'
☕ Reminder them about coffee at the entrance of library

## 9:35 - Housekeeping - 10'
Use [slides](https://tud365.sharepoint.com/:p:/r/sites/ResearchDataServices/Gedeelde%20documenten/Training/Research_Software_Training/lesson_plans/resources/Introduction%20to%20version%20control%20with%20Git.pptx?d=w582c916207804aac981699323fe83c38&csf=1&web=1&e=c4zb1b) to welcome and introduce the session


## 9:45 - Icebreaker - photos timeline - 10'
- Instructions for the icebreaker on [slides](https://tud365.sharepoint.com/:p:/r/sites/ResearchDataServices/Gedeelde%20documenten/Training/Research_Software_Training/lesson_plans/resources/Introduction%20to%20version%20control%20with%20Git.pptx?d=w582c916207804aac981699323fe83c38&csf=1&web=1&e=c4zb1b)
- This icebreaker is a good bridge to talk about git as time travel tool

> **REMEMBER TO START AUTOPUSH** instructions above 

## 9:55 - Introduction to version control - 10'
- 🎦 introduce git using [slides](https://tud365.sharepoint.com/:p:/r/sites/ResearchDataServices/Gedeelde%20documenten/Training/Research_Software_Training/lesson_plans/resources/Introduction%20to%20version%20control%20with%20Git.pptx?d=w582c916207804aac981699323fe83c38&csf=1&web=1&e=c4zb1b) 
- What is version control and why should I use it?
  - Do it for your future self
  - your computer is dead. Your code lives on!
- How does git work -> `changesets` or `snapshots`
- What is a git repo: 
    - folder with files + subfolders + `.git` hidden folder

## 10:05 - Setting up git - 5'

- Open a bash terminal:
    - Windows: Open *Git Bash* from the Windows start menu
    - Mac:  
        - type `command + spacebar` search for `Terminal` and press `Return`
        - type `bash`
    - Linux: Open `Gnome Terminal` or `KDE Konsole` or `xterm`
     
- Navigate to `Desktop`:
```console
cd ~/Desktop
cd "/c/Users/[username]/OneDrive - Delft University of Technology/Desktop"
cd "/c/Users/[username]/OneDrive - Delft University of Technology/Bureaublad"
```
> ✅ 🆘 Everyone found their desktop?
```console
git version
git config --global user.name "Name Lastname"
git config --global user.email "netid@tudelft.nl"
git config --global core.editor "nano -w"
git config --global core.autocrlf  # stop and explain CRLF
```
**CRLF** carriage return line feed. This concept originated from mechanical typewriters to separate the physical actions of moving to the left margin and advancing the paper. In our case it means `how Git handles line endings`

End of a line:
- Windows: Uses CRLF (\r\n) to mark the end of a line. 
- Unix/Linux/macOS: Uses LF (\n).

```console
# For mac and linux
git config --global core.autocrlf input              
# for windows do
git config --global core.autocrlf true  # For compatibility, line endings are converted to Unix style when you commit files.
git config --global init.defaultbranch main # in recent versions of git, main branch is default. But it's better to set this
```
**branches** Git can keep track of multiple lines of development like parallel timelines. These lines are called `branches`. We will work with branches in the next session. For now, it's only necessary to know that we only use one branch and it's called `main` 

```console
git config --list --global
git config --global --edit      # edit manually in nano
```
And finally, let's check python
```console
python --version                # on Mac and Linux it may be python3 --version
```
> ✅ 🆘 Everyone found python?

## 10:10 - Initialize a local Git repository - 5'
> **NOTE** We use a tiny Python project with a single file `distance.py`. It replaces the Carpentries `recipes` / `guacamole.md` example.

Key message:
- `git init` initializes a repository
- Git stores all of its repository data in the `.git` directory

```console
cd Desktop
mkdir free_fall   # create a new directory for repository
cd free_fall/     # change to new directory to initialize git repo
ls              # show directory is empty
ls -a           # show directory has no hidden folders. remind about shortcuts . and ..
git init        # initialize git repo
ls              # appears as if nothing has changed
ls -a           # but hidden item .git was created
ls -aF          # .git is a special subfolder. DO NOT TOUCH THIS
ls .git         # some files and subfolders inside .git
```

## 10:15 - “add → commit” cycles - 10'
- Commands: `status, add, commit, log, diff`
- Important: 
    - We will work with a small Python program in this course (a free fall calculator)
    - Code is a text file that is *interpreted* by another program (python). For git it is just a text file, so everything works the same for any other code or text
    - In `nano` type **spaces, not tabs** (Python is picky about indentation). Type slowly to make the amount of spaces is consistent


```console
cd ~/Desktop/free_fall      # ensure inside free_fall dir
ls                          # dir is empty
git status                  # status of project: no commits yet!
cd ..                       # let's compare one level up
git status                  # not a git repository
cd free_fall/               # let's go back inside the free_fall folder
git status                  # yes! this is our repository
nano distance.py                # add the skeleton of the program
```
A brief comment of what we want to function to do. Then two variables: `gravity` and `time`
```python
# Distance that an object free falls during a given time
gravity = 9.81
time = 5
```
```console
python distance.py              # runs but prints nothing. Code is just text that python interprets
cat distance.py                 # see content of file 
git status                  # shows untracked file
git add distance.py             # please track this file
git status                  # new file but not committed
git commit -m "Add distance.py with variables" 
                            # -m flag + good commit messages: "this commit will..."
git status                  # up to date
git log                     # project history in reverse chronological order
                            # explain hash
nano distance.py                # implement the formula
```
This simple script will compute the distance of an object free falling on earth with the formula `distance = 0.5 * g * t^2`.
In python, `**` is power. Gravity on earth is `9.81 m/s^2`. We'll compute the distance for `time`

```python
# Distance that an object free falls during a given time
gravity = 9.81
time = 5
distance = 0.5 * gravity * time ** 2
print(distance)
```
```console
python distance.py         # now it prints something: 122.625
cat distance.py            # see content of file 
git status                  # shows the file was modified
git diff                    # review changes. Explain the output
git commit -m "Implement free fall distance formula" # no staged changes
git add distance.py        # we add the file, meaning is 'ready to commit'
git status                  # file is 'staged' -> ready to be committed
git commit -m "Implement free fall distance formula"
git log
cat distance.py        # see contents of file
```

## 10:25 - working tree and staging area - 10'
> **NOTE** there might be confusion about staging area and working tree. Let's use slides to clarify this
- 🎦 clarify staging area using [slides](https://tud365.sharepoint.com/:p:/r/sites/ResearchDataServices/Gedeelde%20documenten/Training/Research_Software_Training/lesson_plans/resources/Introduction%20to%20version%20control%20with%20Git.pptx?d=w582c916207804aac981699323fe83c38&csf=1&web=1&e=c4zb1b) 
- working tree -> staging area -> commit history (database)
- Useful ANALOGIES: 
    - Mailing a letter:
        - Staging is like putting letter in envelop
        - Committing is like putting it in the mailbox

- clarify `git diff --staged`
```console
git status
nano distance.py
```
Let's modify the `print` line to make it more readable to humans
```python
# Distance that an object free falls during a given time
gravity = 9.81
time = 5
distance = 0.5 * gravity * time ** 2
print("After", time,"s the free fall distance on Earth is", distance, "m")
```
```console
python distance.py         # the program now behaves differently, not just the text
git diff                    # replaced one line - with new line +
git add distance.py
git diff                    # no output   - diff only compares to working tree
git diff --staged           # changes in staging area
git status
git commit -m "Make output human readable" # Commit message: think why
git status
git log
```

## 10:35 - 1 💪 `bio Repository`  - 10'

See `exercises.md`. There is an optional challenge under each numbered exercise.

#### Solution
Common difficulties: 
- created the `bio` inside `free_fall`
- created `me.md` on Desktop. Move to folder `bio`
- forgot to initialize git inside `bio`

```console
cd ..                               # move out of free_fall folder
mkdir bio                           # Create a new folder called bio
cd bio                              # step into bio
git init                            # initialise git
nano me.md                         # create file and add three lines
    My name is [NAME]
    I come from [COUNTRY]
    I like to [HOBBY]
git add me.md                      # add file
git commit -m "Name, origin and hobby"  # commit changes
nano me.md                         # add a fourth line
    I have a [FIELD] background
git diff me.md                     # show differences to working tree
git add me.md                      # stage
git diff                            # no changes to working tree
git diff --staged                   # show difference to staged area
git commit -m "Add background"        # commit changes
git log                             # display git history
```
## 10:45 - Break - 15'


## 11:00 - git HEAD/TAG game - 5'
    HEAD 
    - We use a physical object to represent the HEAD (a ball, a fruit)
    - Teacher will call HEAD~1, HEAD~5
    - Marker of HEAD starts in one edge of the row
    - The teacher calls ‘git restore HEAD~[X]’. 
        - The HEAD marker is passed hand by hand until it reaches the corresponding HEAD position. 

    TAGS 
    - Marker of HEAD starts in one edge of the row
    - Some people get a paper with a short hash (e.g. f22b25e, b36abfd) on one side and a tag on the other side (e.g. formula , readable) 
    - The teacher calls ‘git  restore [hash]’. 
        - HEAD marker is passed hand by hand until it reaches the corresponding hash. 
    - Teacher comments on how hard it is for humans to remember this hash. Enter TAGs 
    - The teacher calls ‘git restore [tag]’. 
        - HEAD marker is passed hand by hand until it reaches the corresponding tag. 


## 11:05 - Git history - 10'
- Commands: `HEAD, HEAD~1, HEAD~2, log --oneline, show, restore, tag`
- HEAD is the *most recent commit*

Let's step back into our `free_fall` repository
```console
cd ..
pwd                                 # should be in Desktop
cd free_fall/                       # step into free_fall repository
git status
git log --oneline                   # summarized view
nano distance.py                  
```
Let's imagine our fingers got clumsy and we typed gravity with the decimals swapped (`9.18` instead of `9.81`)
```python
# Distance that an object free falls during a given time
gravity = 9.18
time = 5
distance = 0.5 * gravity * time ** 2
print("After", time, "s the free fall distance on Earth is", distance, "m")
```
```console
python distance.py                 # 114.75 m. Looks plausible! Would you have noticed from the output alone?
git diff HEAD distance.py          # diff of current file and most recent commit. The typo is obvious now
git diff distance.py               # HEAD is default option for git diff
git diff HEAD~1 distance.py        # diff between now and one commit before HEAD
git diff HEAD~2 distance.py        # diff between now and two commits before HEAD
git diff HEAD~3 distance.py        # fails. unknown revision
git log --oneline                  # point to HEAD, HEAD~1, HEAD~2, HEAD~3 does not exist
git diff HEAD~2 distance.py        # accumulated diff vs show
git show HEAD~2 distance.py        # shows changes made on that commit (rather than differences)
git log --oneline                   # shows short hashes
git diff [short_hash] distance.py  # use short hash to point to a specific commit
git status                          # shows modified file
cat distance.py                    # see current version
git restore distance.py            # restores to latest commit
cat distance.py                    # typo is gone
python distance.py                 # correct values are back (122.625 m)
git log --oneline
git restore -s [short_hash] distance.py # -s for source
cat distance.py                    # restored file
python distance.py                 # we can even run the old version: no text - 122.625
git status                          # restored file is not staged!
git restore distance.py            # overwrites working copy with last committed version
git status
cat distance.py
git tag -a formula [short_hash] -m "First working version" # add a tag -> easier than hash
                                    # use the hash of "Implement free fall distance formula"
git log --oneline
git restore -s formula distance.py   # -s same as with the hash -> source
python distance.py                   # restored file is in the working tree.
git status                       # BUT restored file is not staged!
```
If we wanted to make this restored version our new latest version, we would need to make a new commit with the restored changes. But for now, we just inspect it, run it and then get go back to the latest commit.
```console
git restore distance.py              # restores to latest commit
git status                       # working tree clean
```

## 11:15 - 2 💪 Workflow and `history` - 10'
See `exercises.md`.

#### Solution

```console
cd ~/Desktop/bio
nano bio            
# add line I like ketchup
git add me.md
nano me.md
# add line `Ketchup enhances pasta`
git commit -m "My opinions about red sauce"
cat me.md
git diff
git restore me.md
```

The changes to the file from the second modification of `me.md` are only applied to the working copy, not the version in the staging area. The command `git add me.md` places the current version of `me.md` into the staging area.

So, when `git commit -m "My opinions about red sauce"` is executed, the version of `me.md` committed to the repository is the one from the staging area and has only one line.

At this time, the working copy still has the second line (and `git status` will show that the file is modified). However, `git restore me.md` replaces the working copy with the most recently committed version of `me.md`. So, `cat me.md` will output:

`I like ketchup`


## 11:25 - Modifying history - 15'

There are multiple ways to modify history in git. We will learn about two options today. These modifications are only recommended when your changes are still in your local repository (as in not pushed - we will talk about pushing later today :) )

Option one: `HARD RESET`. It means deleting the last commit from history. This modifies your commit history as if the commit never happened.

This is different than `restore` in that you may have touched multiple files in one commit. With reset you ask git to forget all the changes made in the last commit (⚠️ all files and all changes in the working tree)

```console
cd ~/Desktop/free_fall              # make sure we are in free_fall
git status                          # working tree clean
git log --oneline                   # this is where we are. HEAD is the latest commit
nano distance.py                    # change time to 20
```
```python
time = 20
```
```console
python distance.py                  # new value of distance: 1962.0 m
python distance.py > test.txt      # save a record of this computation temporarily
cat test.txt                        # output saved in file instead of printed
git add .                           # using add all, accidentally commits the log file
git commit -m "Increase time"     
git show                            # change to distance.py + log file committed
git log --oneline
git reset --hard HEAD~1             # complete forget last commit
git log --oneline                   # the commit has disappeared from history
ls                                  # no test.txt file
cat distance.py                     # time = 5
python distance.py                  # back to normal
```
```text
After 5 s the free fall distance on Earth is 122.625 m
```

```console
git status                          # clean
```

Option two: `AMEND`. Amend is to fix a small mistake in the *latest* commit.

```console
nano distance.py                    # change time to 20
```
```python
time = 20
```

```console
git add distance.py
git commit -m "Decrease time"             # typo in commit message
git show                                  # see the change t =20 and message does not match
git status                                # nothing staged. Only modify commit message
git commit --amend -m "Increase time"     # replace the latest commit. 
                                          # Nothing is staged, so only the message changes
git log --oneline                         # still ONE commit, but look at the hash: it changed
```

With amend, we can also modify the changes stored in the latest commit. 
```console
nano distance.py                    # change time to 20
```

```python
time = 10
```

```console
git diff                            # changed time = 10                  
git add distance.py
git commit --amend --no-edit        # add staged changes to latest commit and keep message
git log --oneline                   # still one commit, hash changed again
git show                            # addition of time = 10 (instead of time = 20)
```

## 11:40 - 3 - 4 💪 Modifying history - 10'

### Solution 3

```console
cd ~/Desktop/bio
nano me.md        # I like pesto
cat me.md 
git add me.md 
git commit -m "My favorite sauce"
nano me.md        # I prefer tea
cat me.md 
git add me.md 
git commit -m "My warm drink preference"
git status
git log --oneline
git reset --hard HEAD~2
git log --oneline
cat me.md          
```
```text
My name is [name]
I come from [country]
I love to [hobby]
I have a [field] background
[optional] I am a first year PhD student
I like ketchup
```
```console
git status
```


### Solution 4
```console
nano me.md                                 # My favorite food is curry
git add me.md  
git commit -m "wip"                         # vague commit message
git log --oneline
git commit --amend -m "Add favorite food"   # modify only the message
git log --oneline                           # did hash change?
nano recipes.md                              # Cut lots of potatoes
git add recipes.md 
git commit --amend --no-edit                # add changes / keep same message
git log --oneline
git show --stat                             # two files added in the same commit
```

## 11:50 - Break - 15'

## 12:05 - Git ignore - 10'
Emphasize importance of `.gitignore` file to keep repository clean.

```console
pwd                                 # where am i?
~/Desktop/free_fal                  # potentially find my repo
git status                          # always check the status of git
ls                                  # what is inside this directory
touch earth.png moon.png            # dummy plots: gravity of different planets
mkdir plots                         # make new directory
touch plots/mars.jpg plots/jupiter.jpg   # dummy plots: gravity of different planets
ls                                  # lists generated plots
ls plots                            # lists generated plots inside folder
git status                          # images not recommended in git + distracting 
nano .gitignore                     # type lines below (remind . means hidden file)
        *.png
        plots/
cat .gitignore                      # confirm content of .gitignore
git status                          # no plots but yes new .gitignore file
git add .gitignore                  # let's track this file. it won't ignore itself
git commit -m "Ignore png files and plots folder"
git status                          # all clean
ls                                  # files are in folder but not tracked by git
git add earth.png                       # if accidentally added, shows warning
git status --ignored                # status of ignored files
touch plots/pluto.jpg               # new file in ignored folder
git status                          # nothing because plots folder is ignored
mkdir more_plots                    # empty folder
git status                          # nothing! git does not see empty folder
touch more_plots/pluto.jpg           # once there is a file, folder is tracked. This jpg is not inside plots folder
rm -rf more_plots                   # changed my mind. Clean up!
```

## 12:15 - 5 💪 `gitignore` - 10'

Work on `exercises.md` 5 💪 Including Specific Files in `gitignore`

#### Solution 5
```console
cd ~/Desktop/bio
touch a.pdf b.pdf final.pdf
nano .gitignore                 # add *.pdf
git add .gitignore
git commit -m "Add gitignore"
git status --ignored
nano .gitignore                # add !final.pdf
git status --ignored
```
The exclamation point operator will include a previously excluded entry.

```console
nano .gitignore                 # add !*.pdf
git add .gitignore
git status --ignored
nano .gitignore                # add !final.pdf
git status --ignored
```

The `!` modifier will negate an entry from a previously defined ignore pattern. Because the `!*.pdf` entry negates all of the previous `.pdf` files in the `.gitignore`, none of them will be ignored, and all `.pdf` files will be tracked.



## 12:25 - Check your SSH key - 5'
- Why SSH key?
    - normally we need write the password every time
    - we can bypass this by adding a key
    - tells github that is safe to communicate with your machine

```console
ssh -T git@github.com           # test the connection
```
You should see a message like
```text
Hi [yourname]! You've successfully authenticated, but GitHub does not provide shell access.
```
If not, put your red sticky up and we'll help you.
If needed point to instructions in the [carpentries website](https://swcarpentry.github.io/git-novice/07-github.html#create-an-ssh-key-pair)

## 12:30 - Lunch break - 60'

## 13:30 - Create remote repository - 10'
- 🎦 continue mailing letter analogy to introduce remote repositories with [slides](https://tud365.sharepoint.com/:p:/r/sites/ResearchDataServices/Gedeelde%20documenten/Training/Research_Software_Training/lesson_plans/resources/Introduction%20to%20version%20control%20with%20Git.pptx?d=w582c916207804aac981699323fe83c38&csf=1&web=1&e=c4zb1b) 
- Explain push vs commit: 
    - When we push changes, we’re interacting with a remote repository to update it with the changes we’ve made locally (often this corresponds to sharing the changes we’ve made with others). 
    - Commit only updates your local repository.

> **Let's go to GitHub**

Create a new repository called `free_fall`
- Public
- Empty: no README, no .gitignore, no license
- Copy SSH link

```console
pwd                         # where am i?            
cd ~/Desktop/free_fall      # navigate to free_fall
git remote add origin git@github.com:[username]/free_fall.git # use SSH link
git remote -v                                               # -v for verbose
git push origin main            # explain push vs commit
```
Git automatically names that source `origin`. So `origin` = "the remote I cloned this from," which is usually your own copy. `origin` is just a name. It is the convention everyone uses, so it is good to stick to it.

Check that the local changes are visible in GitHub.

Let's make another change locally:

```console
nano distance.py            # change gravity to 1.62 -> moon's gravity
```
Let's change gravity value to that of the Moon `gravity=1.62` 

```python
# Distance that an object free falls during a given time
gravity = 1.62
time = 10
distance = 0.5 * gravity * time ** 2
print("After", time, "s the free fall distance on the Moon is", distance, "m")
```

```console
python distance.py             # Moon gravity: 81.0m
git status
git add distance.py
git commit -m "Use Moon gravity"
git log --oneline               # the local HEAD is one commit ahead of origin/main HEAD
git push origin main            # uploads the new commit. Refresh GitHub to see it
```


## 13:40 -  6 💪 GitHub GUI: Reading a Commit + 7 💪 GitHub GUI: Browsing the Past  - 10'

## 6 💪 GitHub GUI: Reading a Commit

**Setup:** Share your screen and walk through it live on your own `free_fall`.

- **Who and when:** Author name and avatar are under the commit title, with a relative time ("3 days ago"). Hovering shows the exact timestamp.
- **Files changed:** Shown in the file list on the left and as headers in the diff. The summary at the top reads "Showing N changed files".
- **Green and red lines:** Green lines starting with `+` were added. Red lines starting with `-` were removed. A modified line appears as one red line (old) and one green line (new). This is the same logic as `git diff` in the terminal.
- **Numbers like `+3 −1`:** 3 lines added and 1 line removed in that file (or in the whole commit, for the top summary).
- **Unified vs Split:** Unified shows old and new in one column. Split shows old on the left and new on the right. There is no right answer. Split is easier for small edits, Unified is better on narrow screens.
- **Short hash:** The copy button is next to the commit title, and the short hash is 7 characters.
- **Terminal:** Run `git show <hash>`. The output matches the GitHub page: author, date, message, and the same diff with `+` and `-`. Only the presentation differs.

**Key message:** GitHub is just a graphical view of what `git log` and `git show` already tell you.


## 7 💪 GitHub GUI: Browsing the Past

- **File History:** Only commits that touched `distance.py` are listed. The commit `Ignore png files and plots folder` is missing because it only changed `.gitignore`. The terminal equivalent is `git log distance.py`.
- **Blame, information per line:** The last commit that modified each line (message, author avatar, relative time, short hash). The terminal equivalent is `git blame distance.py`. Useful for asking "when and why did this line change?"
- **Clicking a commit message in Blame:** It opens the commit page (the same view as exercise 6), showing the full diff of the commit that last changed that line.
- **Finding the first commit:** Open the commits list and scroll to the bottom, then click **Older** until the end of the list. The terminal equivalent is `git log --reverse`, or `git log --oneline | tail -1`.
- **Browse files (`<>`):** Shows the repository as it was at that commit, probably just one or two files. The URL now contains the commit hash instead of a branch name. Git stores full snapshots, so you can go back to any point in time. Return to the present by clicking **Code** or the repository name.

## 13:50 - Pulling a fresh copy of repo - 10'

Experience loosing your local repo and getting your code back from remote:

```console
git status                      # ensure no uncommitted changes
git push origin main            # push changes
git pull origin main            # explain pull from remote
ls -a                           # local files (including the ignored files)
cd ..                           
rm -rf free_fall/               # lose repository
ls                              # free_fall directory is gone
git status                      # make sure you are not inside a git repository
git clone git@github.com:[username]/free_fall.git # NEW COMMAND! clone repository (copy SSH link from github)
cd free_fall/
ls -a                           # notice the difference: no .png files as they were not tracked
python distance.py              # the program still runs
git log --oneline               # files and history preserved. Beautiful!
                                # noticed that the tags are missing! If you want to preserve your tags you need to explicitly push them
git tag -a formula [HASH] -m "First working version"
git push --tags
```
Check the tag in GitHub (drop down menu that shows also branches)


## 14:00 - TU Delft FAIR software guidelines - 10'
🎦 use [slides](https://tud365.sharepoint.com/:p:/r/sites/ResearchDataServices/Gedeelde%20documenten/Training/Research_Software_Training/lesson_plans/resources/Introduction%20to%20version%20control%20with%20Git.pptx?d=w582c916207804aac981699323fe83c38&csf=1&web=1&e=c4zb1b) 
> Remember to talk about the most common licenses: MIT, Creative Commons, Apache


## 14:10 - LAB: Getting started with Collaboration - 30'
see `PRACTICAL_collaboration.md` file 

> **The basic collaborative workflow** is: `git pull` → make changes → `git add` → `git commit` → `git push`. Why does it matter that you pull *before* you start editing, rather than only before you push?

Example of license file
```text
MIT License
Copyright (c) 2026 C. Tobon Gomez, Delft, the Netherlands
```
> *INSTRUCTOR NOTE* Make sure people run part 3 as it is needed to have the same start point for DAY 2

## 14:40 - 💪 Vevox - 10'

### Question 1: Places to Create Git Repositories
Alfredo made a local repository called recipes a few weeks ago.
Alfredo would also like to track information about desserts specifically.
Alfredo creates a desserts project inside his recipes project

with the following sequence of commands:

$ cd ~/Desktop    # return to Desktop directory
$ cd recipes      # go into recipes directory, which is already a Git repository
$ ls -a           # ensure the .git subdirectory is still present in the recipes directory
$ mkdir desserts  # make a sub-directory recipes/desserts
$ cd desserts     # go into desserts subdirectory
$ git init        # make the desserts subdirectory a Git repository
$ ls -a           # ensure the .git subdirectory is present indicating we have created a new Git repository
Is the git init command,

run inside the desserts subdirectory,

required for tracking files stored in the

desserts subdirectory?
Is the `git init` command, run inside the desserts subdirectory, required for tracking files stored in the desserts subdirectory?

### Answer 1
No. Alfredo does not need to make the desserts subdirectory a Git repository because the recipes repository will track all files, sub-directories, and subdirectory files under the recipes directory. Thus, in order to track all information about desserts, Alfredo only needed to add the desserts subdirectory to the recipes directory.

Additionally, Git repositories can interfere with each other if they are “nested”: the outer repository will try to version-control the inner repository. Therefore, it’s best to create each new Git repository in a separate directory.

### Question 2: Committing Changes to Git
Which command(s) below would save the changes of `myfile.txt` to my local Git repository?
Note: the | symbol is equivalent to pressing enter in your terminal to run a second command
### Answer 2
`git commit -m "my recent changes"` would only create a commit if files have already been staged

`git init myfile.txt | git commit -m "my recent changes"` would try to create a new repository

`git add myfile.txt | git commit -m "my recent changes"` will add `myfile.txt` to the staging area and then commit the file. **This is our answer!**

`git commit -m myfile.txt "my recent changes"` Would try to commit a file named “my recent changes” with the message `myfile.txt`

### Question 3: Recovering Older Versions of a File

Jennifer has made changes to the Python script that she has been working on for weeks, and the modifications she made this morning “broke” the script and it no longer runs. She has spent ~ 1hr trying to fix it, with no luck…

Luckily, she has been keeping track of her project’s versions using Git! Which commands below will let her recover the last committed version of her Python script called `data_cruncher.py`?

1. git restore
2. git restore data_cruncher.py
3. git restore -s HEAD~1 data_cruncher.py
4. git restore -s <unique ID of last commit> data_cruncher.py
5. Both 2 and 4

### Answer 3
The restore command restores files from the repository, overwriting the files in your working tree. Answers 2 and 4 both restore the latest version in the repository of the file `data_cruncher.py`. Answer 2 uses `HEAD` to indicate the latest, whereas answer 4 uses the unique ID of the last commit, which is what `HEAD` means.

Answer 3 gets the version of `data_cruncher.py` from the commit before `HEAD,` which is NOT what we wanted.

Answer 1 results in an error. You need to specify a file to restore. If you want to restore all files you should use git restore .


### Question 4: Ignoring all data Files in a Directory
Assuming you have an empty `.gitignore` file, and given a directory structure that looks like:
```text
pictures/data/location/gps/a.dat
pictures/data/location/gps/b.dat
pictures/data/location/gps/c.dat
pictures/data/location/gps/info.txt
pictures/plots
```
What `.gitignore` rule will ignore all `.dat` files in `pictures/data/location/gps`? Do not ignore the `info.txt`.
1. pictures/data/location/gps/?.dat
2. **/*.dat
3. pictures/data/location/gps/*.dat
4. !pictures/data/location/gps/info.txt

### Answer 4
Answer 1 will ignore only dat files named with one character.
Answer 2 looks promising BUT it will ignore ALL the .dat files in the repository. 

Answer 3 is the correct one. If you want to ignore only the .dat files inside a specific folder then you need to specify the full folder path: `pictures/data/location/gps/*.dat` will match every file in pictures/data/location/gps that ends with .dat. The file `pictures/data/location/gps/info.txt` will not be ignored.

Answer 4 is an exception. Let's say if you ignore all files inside the folder `pictures/data/location/gps/` and then add the exception `!pictures/data/location/gps/info.txt`, it would achieve the goal for the current state of the repository. But it will not guarantee new files of other formats that are not `.dat` will be tracked.

### Question 5: Matching ways to modify git history
You know multiple ways to modify git history. For each situation, decide which one you would use

### Answer 5
- Found a typo in the message of latest commit -> git commit --amend -m "corrected message"
- Completely throw away my most recent commit -> git reset --hard HEAD~1
- Forgot to include a file that belongs in the latest commit -> stage the file and run `git commit --amend --no-edit`
- Discard edits to a file -> git restore <name_of_file>

## 14:50 - Key points - 5'
- point to the cheat sheet linked in the `links` document
- revise the commands by asking to the class what the commands are 
```console
git config          # configure
git init            # initialize locally
git clone           # download from github
git status          # always check the status
git log             # history of commits
git log --oneline    # a shorter version
git add             # add changes
git commit          # commit locally
git diff            # differences between to commits
git show            # shows changes made on that commit (rather than differences)
git push            # uploads local changes to remote
git pull            # downloads changes from remote to local
```

## 14:55 - Home assignment - 5'
At home, go through the exercise in `PRACTICAL_putting_it_all_together.md` file. It should take less than 1 hour to finish it.

## 15:30 - Buffer - 30'