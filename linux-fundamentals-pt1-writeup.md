# Learning to Talk to Linux: My Complete Experience with TryHackMe's Linux Fundamentals (Pt1)

**Platform:** TryHackMe | **Room:** Linux Fundamentals (Pt1) | **Difficulty:** Easy | **Estimated time:** 15 minutes | **Completed:** December 7, 2026

![TryHackMe Linux Fundamentals (Pt1) room completed at 100%, with all five tasks ticked](images/room-completed.png)

*Proof of completion: the room shows "Room completed: 100%" with all five tasks marked as done.*

---

## Introduction

When most people think of a computer, they picture windows, icons, folders and a mouse pointer. It is a comfortable way to work because everything is visible, and you can click your way through almost anything. But behind much of the digital world sits an operating system that works very differently: Linux. Linux does not expect you to click. It expects you to type, and in return it answers you directly, quickly and precisely. For anyone who wants a career in cyber security, learning to work this way is not optional, because most of the servers, tools and systems a security professional touches run on Linux.

To begin learning this skill, I completed the Linux Fundamentals (Pt1) room on TryHackMe, a beginner-level room that is estimated to take about fifteen minutes. It is divided into five tasks, and each one builds on the last. The room begins by admitting that Linux can feel more intimidating than an operating system like Windows, since there is no friendly desktop to lean on. It also points out that Linux is considerably more lightweight, and that you have probably used it in some form every day without realising. It powers many of the websites we visit, the control and entertainment panels in cars, the checkout tills and registers in shops, the controllers that run traffic lights and industrial sensors, and a huge number of phones and small computing devices. Once I understood how widely Linux is used, learning it stopped feeling like an abstract exercise and started feeling like a practical necessity.

In this essay I describe all five tasks in the order I completed them. For each one, I explain what the task was about, the exact commands I typed, the procedure I followed, the questions I had to answer, and why that skill matters in cyber security.

The questions in the room came in two forms. In Tasks 2 and 5, I chose between two options, such as `whoami` or `echo`, and `>` or `>>`. These tested whether I understood what each command or operator does. In Tasks 3 and 4, there was nothing to pick from. I had to run the commands myself and type what the terminal showed me: the number of folders, the folder holding the file, the contents of that file, and the flag found with `grep`. These were the questions that proved I had actually done the work and not just read about it.

---

## Task 1: Introduction and Deploying the Machine

The first task was about preparation. Instead of asking me to install Linux or configure a virtual machine on my own computer, TryHackMe provides an Ubuntu Linux machine that runs entirely inside the browser. This removes the biggest barrier for beginners, since there is nothing to download and no VPN to set up. I only needed to press a button.

My procedure was straightforward. I scrolled to the machine section of the room and pressed the green **Start Lab Machine** button. After a short wait, a card appeared at the top of the room containing all the information about the machine I had just deployed, including its IP address and an expiry timer, along with buttons to manage it. When the machine finished loading, it opened in a split-screen view, with the room's instructions on one side and a working Linux terminal on the other. This layout turned out to be very useful, because I could read an instruction and type it into the terminal without switching windows.

The room also reminds learners to press **Terminate** once they finish, which stops the machine and frees up resources. I took this as an early lesson in good habits: when you start something, you also clean up after yourself.

**Question (confirm only):** I've deployed my machine and am ready to go.
**Answer:** No typing was needed. I confirmed that the machine was deployed and moved on.

---

## Task 2: Talking to Linux

The second task, Talking to Linux, was my first real contact with the terminal. The room explains that Linux is a popular choice for servers and for the machines you encounter in cyber security, and that working with it begins in the terminal rather than with a mouse. It stresses that being comfortable in the terminal is a critical skill, because that is where you will spend most of your time in this field, whether you are running hacking tools or hunting down attackers who have broken into a system.

The room defines a command as an instruction that you give the computer to perform a task. It also describes using Linux as a conversation: you give an instruction, and it gives you output, which is simply the text that the system prints back to you after it runs your command. I found this comparison helpful, because it made the terminal feel less like a cold, mysterious screen and more like something that responds to me.

The first command I learned was `whoami`. I clicked into the terminal, typed it and pressed Enter:

```bash
whoami
```

The machine immediately replied with the name of the user I was logged in as. At first this seemed almost too simple to be worth learning. But the room explains why it matters. In cyber security, you will often be changing between users on the same machine, and the user you are currently logged in as determines what you can and cannot do. An administrator can change almost anything on a system, while a limited user may not even be allowed to read certain files. So when you first interact with any machine, finding out who you are tells you what sort of access you have, and that shapes every decision you make afterwards.

The second command was `echo`, which outputs whatever text you give it. To print the word TryHackMe, I typed:

```bash
echo TryHackMe
```

The machine printed the word back to me. The room also showed that when you want to print several words together, you need to wrap them in quotes, for example:

```bash
echo "hello world"
```

Making a computer repeat my own words felt a little pointless at first, but the room explained that `echo` is the beginning of a very important skill: the ability to create output and send it somewhere else. I did not fully understand what that meant at this stage, but it became clear in the final task, when I used `echo` to write text into files.

The room also gave me a small tip that I used constantly for the rest of the session: pressing the up and down arrow keys scrolls through the commands you have already typed. This saves a lot of effort when you want to repeat a command or correct a small mistake without typing everything again.

**Questions (multiple choice, with `whoami` and `echo` as the two options):**

| Question | Answer |
|---|---|
| What command would we use to find out who we are on the system? | `whoami` |
| What command would we use to output some text? | `echo` |

---

## Task 3: Finding Your Way Around

The third task, Finding Your Way Around, was about moving through the file system without ever touching a mouse. In a graphical system, you open folders by double-clicking them and see their contents laid out in front of you. In the terminal, you have to ask for everything, so you need a small set of commands to work out where you are, what is around you and how to move. The room explains that four commands do almost all of the navigation.

The first is `ls`, which lists what is inside the current folder. The second is `cd`, short for change directory, which moves you into a different folder. The third is `cat`, which displays the contents of a file. The fourth is `pwd`, which stands for print working directory and answers the simple but essential question of where you currently are. The room also mentioned that files and folders appear in different colours on Linux, which makes it easier to tell them apart, and that on this particular machine the folders are blue.

My procedure was the same pattern repeated several times. I began in my home folder and ran:

```bash
ls
```

The terminal listed everything inside the folder, and I counted how many of the items were folders in order to answer the first question of the task. Then I needed to find out which of those folders contained a file. To look inside a folder, I moved into it with `cd` followed by its name:

```bash
cd <folder-name>
```

Once I was inside, I ran `ls` again to see what was in there. The folder you are currently inside is called the working directory, so each time I entered a new folder, my working directory changed. When I found the file, I read it with `cat` followed by the file's name:

```bash
cat <file-name>
```

The text it displayed was the answer to the final question of this task.

This was the part of the room where I felt most out of place. When you can't see the folder structure, it is surprisingly easy to lose track of where you are, and there were moments when I was not sure which folder I was standing in. Each time that happened, I typed:

```bash
pwd
```

and the terminal told me my exact location straight away. With that safety net, I stopped worrying about getting lost and began to move around more confidently. The process settled into a rhythm of listing, choosing, entering and reading. The room itself admits that navigating like this feels unfamiliar at first, but promises that with more practice it becomes quicker than using a mouse. I could already see that happening by the end of the task. In cyber security, being able to move around a system efficiently is an essential skill, because you are often dropped into a machine you have never seen before and need to understand its layout quickly.

**Questions (typed answers, taken from my own terminal output):**

| Question | Answer |
|---|---|
| Run `ls` in the current folder. How many folders are there? | *(the number of folders I counted)* |
| One of those folders contains a file. Which folder is it? | *(the folder name)* |
| Use `cat` to read the file within this folder. What does it say? | *(the text of the file)* |

---

## Task 4: Letting the Machine Do the Searching

The fourth task, Let the Machine Do the Searching, was the one that impressed me most. Its central idea is that you should never search for things by hand when the computer can do it for you. The room introduced two commands for this purpose. The first is `find`, which searches for files by their name. For example:

```bash
find -name passwords.txt
```

would look for any file called passwords.txt. The second is `grep`, which does something different: instead of looking for files, it searches inside them for specific text. For example:

```bash
grep "password123" passwords.txt
```

would search the file passwords.txt for the text password123 and show any line that contains it.

The challenge in this task was to find a flag hidden inside a web server log. In my home folder there was a file called `access.log`, and the room told me that it was hundreds of lines long and that somewhere inside it was a flag. If I had to find it manually, I would have scrolled through hundreds of lines and probably missed it. Instead, I followed the procedure given in the room. First, I made sure I was in the correct location by returning to my home folder:

```bash
cd /home/tryhackme
```

Then, since every flag in TryHackMe starts with the letters THM, I used `grep` to search the log for exactly that:

```bash
grep "THM" access.log
```

The result appeared immediately: a single line containing the flag in the `THM{}` format. All I had to do was copy it and paste it into the answer box.

What struck me about this task was how fast and effortless it was. A single short command did in a fraction of a second what would have taken me a long time to do by eye. The log in this room was small, but the room makes the point that real systems produce huge amounts of text, including server logs, login records and application output, often running into millions of lines. A security analyst who needs to find one suspicious request or one failed login among all that could never do it without tools like these. This task made it clear to me why people in the field are so attached to the terminal. It is not about showing off. It is about being able to ask a precise question of a huge amount of data and get an immediate answer.

**Question (typed answer):**

| Question | Answer |
|---|---|
| After using `grep THM access.log` a flag was found. What is the flag? | *(the `THM{...}` line that grep returned)* |

---

## Task 5: Shell Operators and Combining Commands

The fifth and final task, Shell Operators, took the commands I already knew and showed how to combine them and send their results somewhere useful. The room explains that Linux has a set of special characters called operators, which tell the system how to process one or more commands. They allow you to link commands together, and they also allow what is called redirection, which means taking the output of a command and sending it somewhere other than the screen.

There were four operators in this task. The first was the `&` operator, which runs a command in the background. Normally, when you run a command, you have to wait for it to finish before you can type anything else, but with `&` the command runs behind the scenes and you can carry on working. This is especially helpful for commands that take a long time to complete or that you want to keep running. The second was `&&`, which runs two commands one after the other but waits for the first one to finish before starting the second. The room compared it to a row of dominoes, where each one has to fall before the next can. The third was the `>` redirector, which takes the output of a command and saves it into a file, overwriting anything that was already in that file. The fourth was `>>`, which does the same thing but instead of overwriting, it adds the new output to the bottom of the file and leaves the existing content untouched.

The room gave a simple example to show the idea. Running `echo hey > welcome` creates a file called `welcome` that contains the word hey, and then `cat welcome` can be used to check that it worked.

For the practical part of the task, I followed the room's instructions step by step. First, I used `echo` together with the `>` redirector to output the text TryHackMe and store it in a file called `thm`, all on a single line:

```bash
echo "TryHackMe" > thm
```

Instead of appearing on the screen, the text was written into the file. Next, I ran a very similar command, but this time with the `>>` redirector and the text "thm":

```bash
echo "thm" >> thm
```

Finally, I checked the result by reading the file:

```bash
cat thm
```

Both lines were there: the original TryHackMe, and the new thm underneath it. This confirmed that `>>` had added to the file instead of replacing what was already inside. If I had used a single `>` the second time, the first line would have been wiped out. That is a good lesson, because the difference between the two redirectors is only one character, yet it decides whether a file keeps its contents or loses them completely. I will certainly be careful with them on real systems.

This task also tied the whole room together. In the beginning I was only reading what the machine told me. By the end, I was creating output, saving it into files and checking that it had worked. The room itself describes this as the moment when you are producing and saving output rather than just reading it, and I agree. It is the point where the terminal started to feel like a real tool instead of a puzzle.

**Questions (multiple choice):**

| Question | Options | Answer |
|---|---|---|
| What operator waits for the first command to finish before running the next command? | `&` or `&&` | `&&` |
| What redirector allows us to save the output of a command without overwriting the contents of a file? | `>` or `>>` | `>>` |

---

## Command Summary

| Command | What it does | Task |
|---|---|---|
| `whoami` | Shows which user I am on the system | 2 |
| `echo "text"` | Prints the text I give it | 2 |
| `ls` | Lists what is in the current folder | 3 |
| `cd <folder>` | Moves into a folder | 3 |
| `pwd` | Shows my current location | 3 |
| `cat <file>` | Displays the contents of a file | 3 |
| `find -name <file>` | Searches for a file by name | 4 |
| `grep "text" <file>` | Searches inside a file for text | 4 |
| `&` | Runs a command in the background | 5 |
| `&&` | Runs the second command after the first finishes | 5 |
| `>` | Saves output to a file, overwriting it | 5 |
| `>>` | Saves output to a file, adding to the end | 5 |

---

## Reflection and Key Lessons

Looking back at the whole room, I think its greatest strength is that it teaches a way of thinking, not just a list of commands. Each task asks you to do something small, but each one connects to a larger idea that matters in cyber security.

The first lesson is to know who you are before you do anything else. The `whoami` command is quick to type, but it tells you what level of access you have, and that determines what you can do on the machine. The second lesson is to navigate deliberately. Using `ls`, `cd` and `cat` to explore, and `pwd` to check my position, gave me a reliable way to understand a system I had never seen before. The third lesson is to let the machine do the searching. Both `find` and `grep` showed me that the right command can replace hours of manual work with a single line. The fourth lesson is to be careful when saving output. The `>` and `>>` redirectors are powerful, but a small difference between them can mean the difference between keeping data and destroying it.

I also noticed how I changed during the room. In the first few minutes, I kept looking for something to click, and I felt slow and unsure of myself. By the end, I was moving between folders, searching logs and writing to files without hesitation. None of the commands in this room is advanced, and an experienced user would find all of them basic. But they are the foundation for everything that comes next, and I would much rather build that foundation carefully now than try to repair weak spots later when the material becomes harder.

---

## Conclusion

Linux Fundamentals (Pt1) is a short, gentle and well-structured introduction to working in the Linux terminal. In five tasks, it took me from starting a machine in my browser, to checking who I was on the system, to finding my way through its folders, to searching a log file for a hidden flag, and finally to combining commands and saving my own output into a file. I completed every task and finished the room at one hundred percent, as the screenshot at the top shows. More importantly, I now have a clearer picture of why the terminal matters in cyber security and a set of basic habits to build on. My next step is Linux Fundamentals Part 2, and I plan to keep practising these commands until typing them feels completely natural.
