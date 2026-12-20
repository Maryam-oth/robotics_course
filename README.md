## Section A — Basic Linux Commands

**Q1**
```bash
pwd
```

**Q2**
```bash
ls -la
```

**Q3**
```bash
mkdir -p robot_ws/src/navigation robot_ws/src/localization robot_ws/config robot_ws/logs
```

**Q4**
```bash
touch main.cpp config.yaml README.md
```

**Q5**
```bash
cp -r robot_ws backup
```

**Q6**
```bash
mv config.yaml robot_config.yaml
```

**Q7**
```bash
tail -n 20 system.log
```

**Q8**
```bash
which python3
```

**Q9**
* `cd /` — Moves to the root directory (`/`).
* `cd ~` — Moves to the current user's home directory (`/home/<username>`).
* `cd ..` — Moves up one level to the parent directory.
* `cd -` — Switches back to the previous working directory.

**Q10**
```bash
 chmod --help
```

---

## Section B — Intermediate Linux Commands

**Q11**
```bash
find ~ -type f -name "*.cpp"
```

**Q12**
```bash
grep -ri --include="*.log" "ERROR" 
```

**Q13**
```bash
grep -c "WARNING" robot.log
```

**Q14**
* `>` — Overwrites the file with the new text and delete the existing content.
* `>>` — Add the new text to the end of the file and keep the existing content.

**Q15**
```bash
python3 navigation.py > output.log 2> errors.log
```

**Q18**
```bash
df -h
du -sh robot_ws
```

**Q19**
```bash
# Compress
tar -czf robot_backup.tar.gz robot_ws

# Extract
tar -xzf robot_backup.tar.gz
```

**Q20**
**Q20**

**Q20**

* `|` — gives the output of one command as input to the next
  * Example: `cat notes.txt | grep "stories"`
* `&&` — Runs the second command only if the first worked
  * Example: `mkdir test && touch test/file.txt`
* `||` — Runs the second command only if the first fails
  * Example: `echo $USER || echo "Offline"`
* `&` — Runs a command in the background allowing you to continue using the terminal immediately without waiting for the command to finish
  * Example: `sleep 60 &`
* `*` —  matching zero or more characters
  * Example: `ls *.py`
* `$` — reads the value of a variable 
  * Example: `echo $SUM`

---

## Section C — Advanced Linux Commands

**Q21**
```bash
find /home -type f -size +500M 2>/dev/null
```

**Q22**
```bash
awk -F',' '$2 == "active" && $3 > 70 {print $1}' robots.txt
```

**Q25**
* **Working link:** Only `hardlink.txt` continues to work; `symlink.txt` becomes a broken link.
* **Reason:** Every file has **data** stored on the disk. That data has an ID number called an **inode**. The file name is just a label for it.
- `ln original.txt hardlink.txt` makes a **hard link**: a second label for the *same data*. When you delete `original.txt`, you only remove one label. The data is still there, so `hardlink.txt` works. The data is deleted only when *all* its labels are gone.
- `ln -s original.txt symlink.txt` makes a **symbolic link**: a shortcut that points to the *name* `original.txt`. When that name is deleted, the shortcut points to nothing, so it is broken.


**Q26**
```bash
# Local IP and interfaces
ip addr

# Remote host connectivity
ping -c 4 <REMOTE_IP>

# Routing table
ip route

# Listening TCP/UDP ports
ss -tulnp
```

**Q27**
```bash
# Display 
find ~/robot_ws/logs -type f -name "*.log" -mtime +7

# Delete 
find ~/robot_ws/logs -type f -name "*.log" -mtime +7 -delete
```

**Q28**
```bash
# CPU & RAM consumption per process (interactive)
top

# Available memory
free -h

# NVIDIA GPU utilization
nvidia-smi

# Disk usage
df -h

# Top 5 memory-consuming processes
ps aux --sort=-%mem | head -n 6
```

**Q29**
```bash
#!/bin/bash

if [ -d "robot_ws" ]; then
    tar -czf "robot_ws_$(date +%Y-%m-%d).tar.gz" robot_ws
else
    echo "Sorry!!robot_ws directory does not exist" >&2
    exit 1
fi
```

**Q30**
* **Explanation:
- `ps aux` lists all programs (processes) running on your computer.
- `sort -nrk 3` sorts the list:
  - `k 3` = use column 3 (the `%CPU` column)
  - `n` = sort by number
  - `r` = reverse, so the biggest number comes first
- `head -n 5` keeps only the first 5 lines.


* **Sort by memory usage instead:**
```bash
ps aux | sort -nrk 4 | head -n 5
```

---

## Section D — Linux Permissions and Ownership

**Q31**
* **Values:** Owner (`rwx`) = `7`, Group (`r-x`) = `5`, Others (`---`) = `0`
* **a.** Owner can read, write, and execute; group can read and execute; others can do nothing
* **b.** No the group lacks write `w` permission
* **c.** No , others have `---` 
* **d.** `750`

**Q32**

| Numeric | Symbolic |
| :--- | :--- |
| `755` | `rwxr-xr-x` |
| `644` | `rw-r--r--` |
| `700` | `rwx------` |
| `640` | `rw-r-----` |
| `770` | `rwxrwx---` |
| `640` | `rw-r-----` |
| `555` | `r-xr-xr-x` |
| `600` | `rw-------` |
rwx=7, rw-=6, r-x=5, r--=4, ---=0.

**Q33**
* **a.**
```bash
chmod 754 controller.py
```
* **b.**
```bash
chmod u=rwx,g=rx,o=r controller.py
```

**Q34**
* **a.**
```bash
chmod u+x controller.py
```
* **b.**
```bash
chmod o-r controller.py
```
* **c.**
```bash
chmod g+w controller.py
```
* **d.** `760 Owner: 6+1 = 7. Group: 4+2 = 6. Others: 4-4 = 0`

**Q35**
* **a.**
```bash
sudo chown developer robot_ws
```
* **b.**
```bash
sudo chgrp robotics robot_ws
```
* **c.**
```bash
sudo chown -R developer:robotics robot_ws
```
* **d.**
```bash
sudo usermod -aG robotics developer
```
* **e.**
```bash
groups developer
```

**Q36**
- **Why `cd` fails:** To open or enter a folder with `cd`, a user needs **execute (`x`)** permission on it. The `robotics` group only has read (`r--`) permission, which lets them see the names of files inside (`ls`), but blocks them from entering the folder
- **Directory vs. File permissions:**
  - **Read (`r`):** Shows file names inside a folder / lets you read a file's text
  - **Write (`w`):** Lets you add, delete, or rename files in a folder / lets you edit a file
  - **Execute (`x`):** Lets you enter (`cd`) and pass through a folder / lets you run a file as a script or program

**Q37**
```bash
find robot_ws -type d -exec chmod 755 {} +
find robot_ws -type f -exec chmod 644 {} +
find robot_ws -type f -name "*.sh" -exec chmod 755 {} +
```
* **Why `chmod -R 755 robot_ws` is wrong:** It sets the execute on regular source and configuration files (`.cpp`, `.yaml`), They should be 644

**Q38**
* **a.** `640` (`rw-r-----`)
* **b.** `750` (`rwxr-x---`)
* **c.** Default base permissions are `666` for files (no default execute for security) and `777` for directories (execute needed to open them), minus `umask 027`.
* **d.**
```bash
umask 077 files become 600, folders 700, so only the owner has access
```

**Q39**

| Permission | Numeric | Purpose |
| :--- | :--- | :--- |
| **SUID** | `4000` | Runs with the file owner's privileges |
| **SGID** | `2000` | New files inside a directory follow the directory's group |
| **Sticky bit** | `1000` | Users can only delete their own files |

* **`-rwsr-xr-x`:** Executable file with SUID enabled.
* **`drwxrwsr-x`:** Directory with SGID enabled.
* **`drwxrwxrwt`:** Directory with the Sticky bit enabled.
* **Why `/tmp` uses the Sticky bit:** It prevents users from deleting files belonging to other users

**Q40**
```bash
sudo groupadd -f robotics
sudo usermod -aG robotics ahmed
sudo usermod -aG robotics omar
sudo usermod -aG robotics sara

sudo mkdir -p /opt/robot_project
sudo chown -R root:robotics /opt/robot_project
sudo chmod 2770 /opt/robot_project

sudo setfacl -d -m g:robotics:rwx /opt/robot_project
sudo setfacl -d -m o::--- /opt/robot_project
```

---

## Section E — Git and Real-World Troubleshooting

**Q41**
* **Working directory:** Your active project folder where you write and edit files
* **Staging area:**  put the files you want to save next (`git add`)
* **Local repository:** personal save history stored safely on your own computer. (`git commit`)
* **Remote repository:** Hosted repository on GitHub/GitLab (`git push`)

```bash
git add .
git commit -m "Describe changes"
git push origin main
```

**Q42**
* **a.**
```bash
cd ~/robot_ws
git init
```
* **b.**
```bash
git config user.name "Your Name"
git config user.email "you@example.com"
```
* **c.**
```bash
git add .
```
* **d.**
```bash
git commit -m "Initial commit"
```
* **e.**
```bash
git branch -M main
```
* **f.**
```bash
git remote add origin [https://github.com/username/robot_ws.git](https://github.com/username/robot_ws.git)
```
* **g.**
```bash
git push -u origin main
```

**Q43**
```bash
git checkout -b feature/localization
git add .
git commit -m "Add localization feature"
git push -u origin feature/localization
git checkout main
git merge feature/localization
git branch -d feature/localization
```

**Q44**
* **a.** Two branches modified the same line in `controller.cpp` with conflicting values.
* **b.** `HEAD` represents the current branch receiving the merge.
* **c.** Remove the conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`) and replace the block with `double max_speed = 1.5;`.
* **d.**
```bash
git add controller.cpp
git commit -m "Resolve merge conflict in controller.cpp"
```
* **e.**
```bash
git merge --abort
```

**Q45**
* `git reset --soft HEAD~1`: Removes commit `D`; keeps changes staged
* `git reset --mixed HEAD~1`: Removes commit `D`; keeps changes unstaged in the working directory
* `git reset --hard HEAD~1`: Removes commit `D` and permanently discards the changes
* `git revert HEAD`: Preserves history and creates a new commit undoing commit `D`
* **Preferable for shared branches:** `git revert HEAD`, because it does not rewrite commit history already pulled by teammates

**Q46**
```bash
git stash push -u -m "WIP slam"
git checkout main
# Fix bug
git commit -am "Fix bug on main"
git checkout feature/slam
git stash pop
```
* `git stash apply`: Restores stashed changes and keeps them in the stash list.
* `git stash pop`: Restores stashed changes and removes them from the stash list.

**Q47**
* **Scenario A (`merge`):**
```text
A --- B --- C --------- M  (main)
       \               /
        D --- E -------    (feature)
```
* **Scenario B (`rebase`):**
```text
A --- B --- C --- D' --- E'  (feature)
```
* **Explanation:** **Merge vs Rebase**

**Merge**
- Joins two branches with a new commit
- History stays as it was

**Rebase**
- Takes your commits and replays them on top of the other branch
- Result is a straight line

**Which one rewrites history?**

Rebase, because D and E become new commits (D' and E') with new IDs

**Why rebasing a shared branch is a problem**

Your teammates still have the old commits, so their history no longer matches yours, and this causes:
- conflicts
- duplicate commits


**Q48**
* **a.** Missing write permissions on the repository, wrong credentials
* **b.** **Authentication** verifies identity (who you are) **authorization** verifies permissions (what actions you are allowed to perform)
* **c.** `git remote -v`
* **d.** No; GitHub requires a Personal Access Token (PAT) or SSH key for Git operations.
* **e.**
```bash
ssh-keygen -t ed25519 -C "maahoth@gmail.com"
git remote set-url origin git@github.com:company/robotics.git
```
* **f.** No; an authenticated user still needs explicit repository write access
* **g.** No; `403` is a remote GitHub permission denial, and `sudo` searches `/root` instead of your user's credentials

**Q49**
* **a.** `git reflog`
* **b.** `git reset --hard <COMMIT_HASH>`
* **c.** No, uncommitted changes discarded with `--hard` are not stored in Git's database
* **d.** `git log` displays the branch commit history and `git reflog` displays the local history of all `HEAD` pointer movements

**Q50**
```bash
# 1. Fix ownership and permissions safely
sudo chown -R $USER:$USER robot_ws
chmod 755 robot_ws
cd robot_ws

# 2. Make startup script executable
chmod +x scripts/start.sh

# 3. Synchronize with remote without losing local edits
git stash push -m "Save params.yaml"
git pull --rebase origin main


# 4. Ignore ROS 2 build directories
echo "build/" >> .gitignore
echo "install/" >> .gitignore
echo "log/" >> .gitignore

# 5. Stage, commit, and push intended changes
git add .gitignore config/params.yaml scripts/start.sh
git commit -m "Update params, make start.sh executable, and ignore build directories"
git push origin main
```
* **Why `sudo` everywhere and force-pushing to `main` are bad practice:** Running commands with `sudo` creates `root`-owned files that break normal user permissions and risks system damage, `git push --force` overwrites remote history and can permanently erase teammates' commits


# Autonomous Racing Robot Challenge

## AI Assistance

I used AI tools to help me understand the challenge, research possible solutions, and organize my ideas.

I also used AI to learn about different algorithms and approaches that can be used for autonomous racing robots.

The final design choices and explanations are based on my understanding of the project and the research I did with AI assistance.

## 1. Project Introduction

The goal of this project is to develop an autonomous racing robot that can drive around a racing track without human control.

The robot must use a 2D LiDAR sensor to detect the track walls and decide how to drive.

The track can have:
- Straight sections.
- Sharp and smooth turns.
- Different track widths.
- Left and right walls.

The target speed is 5 m/s.

The robot will use ROS 2 for communication and Gazebo for simulation.

## 2. Why Did I Choose This Approach?

I chose the Follow-the-Gap algorithm because it is a simple approach for beginners to understand.

The main idea is to use LiDAR readings to find open spaces between the walls and choose a safe direction to drive.

The robot does not need a predefined map or GPS. It makes decisions using real-time sensor readings.

However, the algorithm needs safety checks to consider the robot's width and avoid getting too close to the walls.

## 3. Robot Architecture

The robot works using three main steps:

### A. Sense
- The LiDAR sensor measures distances around the robot.
- It detects nearby walls and open spaces.

### B. Think
- The robot processes the LiDAR readings.
- It finds available free space.
- It chooses a safe driving direction.
- It calculates a suitable speed.

### C. Act
- The robot controls the steering and motor.
- It moves in the selected direction.
- It repeats the process using new LiDAR readings.

## 4. Research Questions

### Question 1: How can the robot distinguish between occupied and free space using LiDAR?

** answer:**

LiDAR measures distances in different directions.

- Short distances usually mean that a wall or object is nearby.
- Longer distances can mean that there is open space.

The robot uses these measurements to identify where it can drive.

### Question 2: How can the robot determine the safest direction?

**answer:**

The Follow-the-Gap algorithm searches for open spaces between nearby walls.

The robot chooses a suitable gap that is wide enough for it to pass safely.

### Question 3: Is the farthest detected point always safe?

** answer:**

No. The farthest point is not always the safest direction.

For example, a far point could be inside a narrow space that the robot cannot pass through.

The robot should consider the available space and its physical size before choosing a direction.

### Question 4: How can the robot consider its physical width?

** answer:**

The robot must leave enough space between itself and the walls.

A safety margin should be added to avoid collisions.

The selected gap must be wide enough for the robot to pass through.

### Question 5: How can the robot adjust its speed near sharp turns?

** answer:**

The robot should reduce its speed when it detects a sharp turn or a narrow area.

It can drive closer to the target speed of 5 m/s on safe straight sections.

The speed should be adjusted according to the track conditions.

### Question 6: How can the robot navigate an unknown track without a map?

** answer:**

The robot can use real-time LiDAR readings to understand the space around it.

It does not need a predefined map or waypoints because it makes driving decisions based on the space it detects.

### Question 7: How can the robot continuously update its decisions?

** answer:**

The robot repeats the same process while driving:

1. Read new LiDAR data.
2. Detect free space.
3. Choose a safe direction.
4. Calculate a suitable speed.
5. Control the steering and motor.
6. Move the car and repeat.

This allows the robot to react to changes in the track.

## 5. Vehicle Model

I chose the Ackermann steering system because it is commonly used in racing cars.

The front wheels control the steering direction, while the rear wheels provide the driving force.

I also considered the Kinematic Bicycle Model as a simple mathematical model to understand the movement of the car.

## 6. Control System

The robot needs to control both steering and speed.

### Steering Control

A Proportional (P) controller can be used to adjust the steering according to the difference between the current direction and the selected driving direction.

### Speed Control

A PID controller can be used to control the motor speed and help the robot follow the desired speed.

The desired speed should be reduced near sharp turns and narrow areas.

## 7. Selected Algorithms and Components

| Component | Selected Approach |
|---|---|
| Sensor | 2D LiDAR |
| Navigation Algorithm | Follow-the-Gap |
| Vehicle Model | Kinematic Bicycle Model |
| Steering | P Controller |
| Speed Control | PID Controller |
| Framework | ROS 2 |
| Simulation | Gazebo |
| Target Speed | 5 m/s |

## 8. Robot Decision Flowchart

The following flowchart explains how the robot makes driving decisions and continuously updates them using new LiDAR measurements.

![Robot Decision Flowchart](sys.jpeg)


1- Perception — What can the robot see?
- Input: 2D LiDAR measurements.
- The robot reads distances to the track walls.
- It identifies open and blocked directions.
- Output: information about the nearby drivable space.


2- Planning — What should the robot do?
- Input: information from Perception.
- Select a safe driving direction.
- Decide the desired speed based on the available space and turn.
- Output: target direction and target speed.
A possible algorithm is Follow-the-Gap.


3- Control — How does the robot move?
- Input: target direction and speed.
- Calculate steering and motor commands.
- Send commands to the car.
- Output: steering and speed commands.

