# Foundations
Alex Cardazzi

All materials can be found at
<a href="https://alexcardazzi.github.io/econ311.html"
target="_blank">alexcardazzi.github.io</a>.

## What Is Claude Code?

You’ve probably used a chat-window AI tool before — you type a question,
it types back an answer. Claude Code is different: it works directly
inside your files and folders. Instead of copy-pasting code between a
chat window and RStudio, you point it at your project, and it can read
your scripts, write new code, run code, and edit files directly.

This matters for this course specifically: your process reflections
(part of every homework) ask you to describe how you used Claude Code on
that assignment. And to be clear, **you are required to use Claude
Code** in this course. AI is now a standard part of the workplace,
especially for new grads, so learning to use it well is essential for
staying competitive. However, it’s far from perfect, which is why you,
as the human, are 100% responsible for its output.

## Where to Run Claude Code

Claude Code runs in a **terminal**, which is a text-based way of giving
your computer instructions instead of clicking buttons. You type a
command, press Enter, and read what comes back.

In this course, we will use the **Terminal tab in RStudio**, which is
next to the Console in the bottom-left panel. This keeps your code,
plots, and Claude all in one window. Your computer also has its own
terminal (Terminal on Mac, PowerShell on Windows). Claude Code works the
same way there, so you can use that, too, if you’re already comfortable
with it. However, these instructions use RStudio, and the Onboarding
Homework asks for a screenshot of Claude Code running in RStudio’s
Terminal tab.

<div class="aside">

The **Console** and the **Terminal** are neighbors, but they are not the
same thing. The Console understands R code. The Terminal understands
commands for your computer. If you type `claude` in the Console, R will
tell you `object 'claude' not found`.

</div>

## Before You Install

- You’ll need an **Anthropic account** to log in.
- Claude Code is **not free**, and the free Claude plan does not include
  it. It requires either a paid subscription or per-token billing. See
  the [Artificial
  Intelligence](https://alexcardazzi.github.io/econ311/syllabus.html#artificial-intelligence)
  section of the syllabus for current pricing and the recommended
  starting tier. Budget for this the same way you’d budget for a
  textbook.
- Install it once, on your own machine. You’ll use the same install for
  the rest of the course.
- Create your course folder now, if you haven’t already (e.g., a folder
  called `econ311` inside your Documents folder). Everything for this
  course will live there.

## Setting Up Claude Code

### Step 1: Open the Terminal in RStudio

Open RStudio and click the **Terminal** tab in the bottom-left panel. If
you don’t see it, go to “Tools \> Terminal \> New Terminal”.

**On Windows**, RStudio can use a few different types of terminal, and
we want PowerShell. Go to “Tools \> Global Options… \> Terminal”, change
“New terminals open with” to PowerShell, and click OK. Then, open a new
terminal with “Tools \> Terminal \> New Terminal”. You should see a line
that starts with `PS`, like `PS C:\Users\yourname>`.

**On Mac**, there is nothing to change.

<div class="aside">

**Having trouble installing R or RStudio?** Claude can help with that,
too. Open your computer’s own terminal instead (on Windows, search for
PowerShell in the Start menu; on Mac, search for Terminal), and follow
Step 2 there. When it finishes, close that window, open a new one, type
`claude`, and log in. Then, tell Claude that you need help installing R
and RStudio. Once RStudio is working, come back to Step 1. You will not
need to install Claude Code again.

</div>

### Step 2: Install Claude Code

Paste the command for your computer into the Terminal and press Enter.
These commands come from the [official setup
page](https://code.claude.com/docs/en/setup). If they ever stop working,
check that page for the current version.

**Windows**:

``` powershell
irm https://claude.ai/install.ps1 | iex
```

**Mac**:

``` bash
curl -fsSL https://claude.ai/install.sh | bash
```

Wait for it to finish, and **read the message at the end**. If it says
that the install location “is not in your PATH,” see [If Something Goes
Wrong](#if-something-goes-wrong) below. This is common, and it is
fixable.

<div class="aside">

Both commands do the same thing: download Anthropic’s install script and
run it. In general, be careful about pasting commands from the internet
into a terminal. Only do so when you trust the source.

</div>

### Step 3: Check That It Installed

**Close RStudio completely and reopen it**, since it only notices newly
installed programs when it starts. Then, go back to the Terminal tab and
type:

``` bash
claude --version
```

If you see a version number, the install worked.

### Step 4: Go to Your Course Folder

Claude Code works inside whichever folder you launch it from.
Personally, I do not give Claude access to all of my files/folders.
Instead, I first navigate to the folder I want it to work within before
launching it.

A terminal is always “in” some folder, and you need three commands to
get around. These work in both PowerShell and the Mac terminal:

| Command                 | What it does                           |
|:------------------------|:---------------------------------------|
| `pwd`                   | Prints the folder you are currently in |
| `ls`                    | Lists the files in that folder         |
| `cd "folder/subfolder"` | Moves you into a different folder      |

For example (your specific filepath will be different):

``` bash
cd "Documents/school/Spring 20XX/econ311"
```

Keep the quotation marks. Without them, a space in a folder name (like
the one in `Spring 20XX`) will cause an error. Then, type `pwd` to check
that you ended up in the right place.

If you can’t figure out your filepath, let your computer tell you:

- **Windows**: find the folder in File Explorer, right-click it, and
  select “Copy as path”. Type `cd`, then a space, and then paste.
- **Mac**: type `cd`, then a space, and then drag the folder from Finder
  into the terminal window.

In Module 1.6, you will create an R Project in this folder. After that,
this step gets easier: when you open your `.Rproj` file, RStudio’s
Terminal should already start in your course folder. Type `pwd` to
confirm.

### Step 5: Launch Claude Code

Once you are in your course folder, type:

``` bash
claude
```

The first time you do this, a few things will happen:

1.  **You’ll be asked to log in.** Your web browser will open. Sign in
    with your Anthropic account, and then return to the terminal.
2.  **You may be asked if you trust the folder.** The message looks
    something like: “*Is this a project you created or one you trust?
    (Like your own code, a well-known open source project, or work from
    your team). If not, take a moment to review what’s in this folder
    first.*” Check that the folder listed is your course folder. If it
    is, say yes. If it isn’t, exit and go back to Step 4.
3.  **You’ll see a place to type.** You are now talking to Claude
    instead of your terminal, so you can write in plain English.

Try this as your first message:

> In one sentence: what folder are you working in, and what files do you
> see?

If Claude names your course folder, everything is set up correctly.

## Working with Claude Code

Claude will ask for your permission before it does certain things, like
editing a file or running a command. **Read what it is asking before you
say yes.** This is one of the main ways you stay in charge of the work.
If you don’t understand a request, say no and ask Claude to explain it.

Here are the basics for everyday use:

| To do this… | Do this… |
|:---|:---|
| Stop Claude while it’s working | Press `Esc` |
| Change how often Claude asks permission | Press `Shift + Tab` to cycle through modes (the current mode is displayed on screen) |
| Leave Claude Code | Type `/exit` |
| Pick up your most recent conversation | From your course folder, type `claude -c` |
| Choose from older conversations | From your course folder, type `claude -r` |
| Log in again or switch accounts | Type `/login` inside of Claude Code |

While you are learning, I recommend leaving the permission mode on
manual, so that you see every change before it happens.

### Workflow

A typical work session looks like this:

1.  **Open your `.Rproj` file**, click the **Terminal** tab, and type
    `claude`.
2.  **Work one step at a time.** Have Claude read the data and give you
    a summary. Then, *you* decide what to do next, and have Claude help
    you do it.
3.  **Watch and approve.** You should be able to see Claude writing code
    in the Terminal. Once you approve it, that code will be saved in
    your file.
4.  **Read and run the code yourself.** Open the file in RStudio (in the
    **Source** panel, right above the Terminal), read through the code,
    and run it line by line.
5.  **Ask questions.** If something breaks, read the error message
    first. If it still doesn’t make sense, go back to the Terminal and
    ask Claude about it.

Then, repeat steps 2 through 5 until you are finished.

## If Something Goes Wrong

| What you see | What it means | What to do |
|:---|:---|:---|
| `object 'claude' not found` | You typed in the R Console | Click the **Terminal** tab |
| `'irm' is not recognized...` or `irm: command not found` | Your terminal is not PowerShell | Go back to Step 1 and switch to PowerShell |
| `A parameter cannot be found that matches parameter name 'fsSL'` | You used the Mac command on Windows | Use the Windows command |
| `claude` is “not recognized” or “command not found” | Your terminal can’t find Claude Code | Close and reopen RStudio. If that doesn’t work, see below |
| Claude can’t see your files | You launched it from the wrong folder | Type `/exit`, then go back to Step 4 |

If reopening RStudio did not fix the “not recognized” or “command not
found” error, then Claude Code is probably installed, but its folder is
missing from your computer’s **PATH**. This is the list of places your
computer looks for programs. To add it:

**Windows** (paste both lines into the Terminal):

``` powershell
$currentPath = [Environment]::GetEnvironmentVariable('PATH', 'User')
[Environment]::SetEnvironmentVariable('PATH', ("$currentPath;$env:USERPROFILE\.local\bin" -replace ';+', ';').TrimStart(';'), 'User')
```

**Mac**:

``` bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
```

Then, close and reopen RStudio, and try `claude --version` again.

If you are still stuck, check the [official troubleshooting
page](https://code.claude.com/docs/en/troubleshoot-install), or bring a
screenshot of the error to office hours. You can also paste the error
into the regular Claude chat at [claude.ai](https://claude.ai).

## Your Course CLAUDE.md

You’ll find the starter `CLAUDE.md` file on the course website at
<https://alexcardazzi.github.io/econ311/CLAUDE.md>. This is a plain-text
file that tells Claude Code the ground rules for how it should help you
in this specific class — think of it as instructions you give the tool,
not instructions it gives you. You will need to download this file and
place it in the folder you are starting Claude from (ideally your course
folder located at something like:
`Documents/school/Spring 20XX/econ311`). Alternatively, you can open
your notepad app or program, paste the contents of the link into it, and
save as “CLAUDE.md” (be sure to *not* have .txt as the file extension).
If Claude is already open, type `/exit` and launch it again so that it
reads the file.

## Saving the Course Notes

Every lecture page on the course website has a plain-text version you
can download (a markdown, or `.md`, file). Download the ones you want
Claude Code to know about and save them in a folder called `notes/`
inside your course folder, next to `ai_logs/` (see below). With the
notes saved, Claude can answer questions using the same explanations and
code you see in the lectures rather than generic ones from the internet.

Your course `CLAUDE.md` already has this behavior built in: it tells
Claude to look in `notes/` first, and to suggest that you create the
folder if it is missing. Even so, you should know what it is doing on
your behalf.

## Session Logs

Your course `CLAUDE.md` also tells Claude to keep a running log of your
work together. It creates an `ai_logs/` folder inside your course folder
and keeps one file per assignment (for example, `ai_logs/hw1.md`). At
the end of a session, or after an important decision, Claude adds a
short dated entry: what you worked on, what you decided and why, the
errors you hit, and what is left to do. At the start of your next
session, it reads the most recent log so you can pick up where you left
off. The log is also candid about who did what, meaning which choices
were yours and which began as Claude’s suggestions.

These logs are useful to you, since they are good raw material for the
process reflection in each homework (which you must still write
yourself). They are also read by the separate Claude session that asks
you two questions at the end of your recorded presentation, so they help
it ask fair questions.

This behavior is built into your `CLAUDE.md` anyway, but you should know
what it is doing on your behalf. Feel free to open the files in
`ai_logs/` and read them.
