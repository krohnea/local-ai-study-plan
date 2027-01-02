# Local AI study plan

Every lesson and gym (unit test) in full, for reading on GitHub. The same content is in `lessons.json`, which the page uses.

## Unit 1: The model

### 1.1 What a model is

**Goal:** Explain what the model file is, what it does with your text, and why it can't run or remember on its own.

**Time:** 1 session

**Before you start**

Ideas only. Nothing to install.

**What's covered**

- A model is one big file of numbers (weights), not a program
- Tokens: the pieces of text it reads and writes
- Scoring every possible next token, picking one, repeating
- Training: how the numbers were set, and why they stay fixed when you chat
- Open weight versus open source: you can download the numbers, but often can't see the training data

**Session outline**

1. The music file and player comparison: the file does nothing until something plays it
2. Guess the next word of a sentence together, with made-up scores
3. Say where the numbers come from, and what doesn't change when you chat
4. Answer the name question, then check it for real in lessons 2.2 and 3.1

**New terms**

- model
- weights
- token
- training
- open weight

**Hands-on test:** In your own words: you tell a model your name, close everything and open the same file tomorrow. Does it know your name, and why?

**Counts as learned on:** Windows or Linux

### 1.2 Choosing a model that fits

**Goal:** Read a model's download page and pick a file that fits an 8 GB graphics card, for reasons you can explain.

**Time:** 1 session

**Before you start**

Look only: read the pages, download nothing yet.

**What's covered**

- Model size: 9B means about 9 billion weights
- Quantizing: storing each weight less precisely to shrink the file
- Reading file names such as Q4_K_M, and why Q2 costs quality
- GGUF: the file format llama.cpp uses
- What else needs graphics memory: the conversation, and Windows itself
- The model card: maker, licence, what it was built for
- Who made the file: the original maker versus someone who repackaged it

**Session outline**

1. Open the Qwen3.5-9B model card; find the licence and the context length
2. Open the GGUF page; compare the file sizes
3. Work out what is left of 8 GB after a 6.17 GB file
4. Find a smaller fallback (Q4_K_S 5.86 GB, IQ4_XS 5.50 GB) in case it's tight
5. Check for a newer model that fits before settling: this changes every few months
6. Hands-on test

**New terms**

- parameters (9B)
- quantizing
- GGUF
- model card
- licence
- VRAM

**Safety**

- Prefer well-known sources and GGUF files. Never run a program that a model page tells you to download

**Hands-on test:** Given a download page you haven't seen, choose a file for 8 GB, say what else needs room, and find the licence.

**Counts as learned on:** Windows or Linux

### 1.3 What models get wrong

**Goal:** Know when to trust an answer, and what the main limits are.

**Time:** 1 session

**Before you start**

Ideas first. Try the examples for real after lesson 2.2.

**What's covered**

- Confident wrong answers, and why next-token guessing causes them
- Knowledge stops at the training date
- Context: everything the model can see at once, measured in tokens
- Randomness: why the same question can get different answers
- Thinking mode: the model writes working notes before answering, which costs time
- Why a small home model is weaker than a large hosted one

**Session outline**

1. Predict which of five questions a small model will get wrong
2. Explain context with a desk that only holds so many pages
3. Write down five test questions of your own. You'll reuse them in 2.2, 4.3 and 4.4
4. Hands-on test

**New terms**

- hallucination
- context
- sampling
- temperature
- thinking mode

**Safety**

- Don't rely on a small local model for medical, legal, electrical or money decisions

**Hands-on test:** Sort five example questions into “fine to ask”, “check the answer” and “don't rely on it”, with a reason for each.

**Counts as learned on:** Windows or Linux

### 1.4 Tokens up close

**Goal:** See exactly how your text is cut into tokens, and use that to explain several odd things models do.

**Time:** 1 to 2 sessions

**Before you start**

Needs 1.1. Nothing to install: it runs in a web browser, so any computer will do. The tokenizer page downloads a small file into the browser tab.

**What's covered**

- Where the pieces come from: joining the letter pairs that turn up together most often, over and over, until there is a fixed list (byte-pair encoding)
- The list has a fixed size, and each piece has a number. The model only ever receives the numbers
- Spaces and capitals count: “hello”, “Hello” and “ hello” are three different tokens
- Common words stay whole, and rare words break up. In Qwen 2.5's list, “Pikachu” is P + ik + achu
- The same word can be cut in two ways: “strawberry” is str + aw + berry at the start of a text, but one piece after a space
- Numbers: Qwen 2.5 cuts 1234567 into seven separate digits. Other models group digits
- Why letter counting, spelling backwards and rhyming are hard: the letters inside a piece aren't shown to the model
- Why tokens matter to you: speed, context length and memory are all counted in tokens, not words
- Each model family has its own list, so token counts don't carry over

**Session outline**

1. Build a tiny list by hand: write “low lower lowest new newer newest”, join the most common neighbouring pair, and repeat five times
2. Cut a word that wasn't in the text, such as “slowest”, using only your own pieces
3. Open a tokenizer page and choose a Qwen tokenizer. Write down a guess before each try
4. Try the same word at the start, after a space, in capitals and with a typo
5. Try a long number, a line of code, an emoji and a sentence in another language. Count the tokens for each
6. Copy in a page of ordinary English and work out its words per token. Use that to estimate how much text fits in 8,192 tokens
7. Write one question your model should get wrong because of tokens, and keep it for lesson 2.2
8. Hands-on test

**New terms**

- tokenizer
- vocabulary
- byte-pair encoding
- token ID
- context length

**Safety**

- Don't paste private text into a web page, even one that says it runs in your browser

**Hands-on test:** Predict how five new pieces of text will be cut, including a number and a made-up word, then check them in the tokenizer. Explain any you got wrong, and say why a model can miscount the letters in a word it knows well.

**Counts as learned on:** Windows or Linux

### 1.5 Inside the model: attention

**Goal:** Explain how a model works out which earlier words matter when it picks the next one, and why a long conversation costs more.

**Time:** 2 sessions

**Before you start**

Needs 1.4. Nothing to install: the picture of a real small model (GPT-2) runs in a web browser. It may take a minute to load.

**What's covered**

- Each token becomes a long list of numbers that stands for its meaning so far (an embedding). Similar words get similar lists
- The problem: “bank” means different things beside “river” and “loan”, so words must share information
- Attention: each token scores every token before it, turns the scores into shares that add up to 100%, and mixes in information by those shares
- Query, key and value in plain words: what I'm looking for, what I offer, and what I pass on
- Many heads at once: each can follow a different kind of link, such as grammar or names
- Many layers: attention, then a processing step, repeated dozens of times, each refining the numbers
- Only backwards: a token can't see the ones after it, because those haven't been written yet
- The last step: the final token's numbers become a score for every token in the list, which is the scoring from 1.1
- What it costs: every new token looks back at all the earlier ones. The engine keeps notes on them in graphics memory (the KV cache), which is what the -c setting in 2.3 limits
- An attention picture is a clue to what the model used, not proof of why it answered

**Session outline**

1. Read “The trophy didn't fit in the suitcase because it was too big”. Share out 100 points among the earlier words to show what “it” refers to
2. Change “big” to “small” and share them out again. Say what had to change, and notice which word told you
3. Do one step with real arithmetic: three words, two numbers each. Multiply to get scores, turn them into shares, and mix
4. Open Transformer Explainer, type the trophy sentence, and find the row for “it”. Compare it with your points
5. Switch between heads and find two that look at different things
6. Move the temperature slider and watch the next-token chances change while the scores stay the same
7. Count the look-backs for 10, 20 and 40 tokens, and describe the pattern
8. Draw the whole path from text to next token on one page, from memory
9. Hands-on test

**New terms**

- attention
- embedding
- head
- layer
- transformer
- KV cache
- temperature

**Hands-on test:** For a new sentence with an unclear “it”, mark which earlier words should get the most attention and say what changes when you swap one word. Then explain in your own words why the model can't look ahead, and why doubling the conversation adds work and memory.

**Counts as learned on:** Windows or Linux

### Tokenfield Gym

**Goal:** Use everything in Unit 1 at once to explain what a model is doing, and why it goes wrong.

**Time:** 1 to 2 sessions

**Before you start**

Opens when 1.1 to 1.5 are learned. Nothing to install. Have paper and a calculator ready. Do it without notes: this one is about ideas, not commands.

**What it draws on**

- Model files and sizes (1.1, 1.2)
- Limits and how far to trust an answer (1.3)
- Tokens (1.4)
- Attention (1.5)

**The challenges**

1. Will it fit? You get a graphics card, a model page you haven't seen, and a long document. Choose a file, estimate the document's tokens, and say whether both fit, with your arithmetic
2. Strange answers: you get four odd replies from a model. Name the likeliest cause of each. One has two possible causes, so describe a test that would tell them apart
3. Follow the sentence: take a new sentence from typed text to the next word. Include one attention step worked out with numbers
4. Find the mistakes: a confident paragraph about how AI works has three errors. Find them and correct them, without marking anything true as false
5. Teach it back: a friend thinks the model looks up answers in a database and learns from every chat. Put them right in under 200 words, explaining any special term you use

**Scoring and retakes**

- Each challenge is worth 2 points: 2 for a right answer with the reason and no hints, 1 if it took a hint or the reason is incomplete, 0 if it's wrong
- Win the badge with 8 of 10 points and no zeros
- Lost? Go over the lessons behind the low scores, then retake those challenges with new material. Your 2-point scores carry over, and there's no limit on tries

**To win:** Score 8 of 10 on five challenges with no zeros. They use material you haven't seen, and most need two or more lessons together.

**Can be won on:** Windows or Linux

## Unit 2: The engine

### 2.1 Installing the engine

**Goal:** Install llama.cpp, prove it can see your graphics card, and know how to remove it.

**Time:** 1 session

**Before you start**

Agree to the install first. Check llama.cpp's install page the same day, because commands change.

**What's covered**

- What an engine does: loads the file and does the arithmetic
- Why the graphics card is faster than the processor
- The terminal (command line): typing commands instead of clicking
- CUDA and Vulkan: two ways for the engine to use an NVIDIA card
- Winget: Windows' built-in software installer

**Session outline**

1. Open Terminal: press the Windows key, type terminal, press Enter
2. Look before installing: winget show llama.cpp lists the publisher and version
3. Install it, then close Terminal and open it again
4. llama --version prints a version number
5. llama cli --list-devices should name the graphics card
6. If the card is missing, stop and work out why before going on
7. Say how to undo it: winget uninstall llama.cpp
8. Hands-on test

**Key commands**

```text
winget show llama.cpp
winget install llama.cpp
llama --version
llama cli --list-devices
winget uninstall llama.cpp
```

**New terms**

- engine
- llama.cpp
- terminal
- command
- CUDA
- Vulkan

**Safety**

- Install only from winget or llama.cpp's own pages
- If a command isn't recognized, don't download a fix from a random site

**Hands-on test:** Show the version, show the graphics card in the device list, and say which command would uninstall it.

**Counts as learned on:** Windows or Linux

**Windows:** If llama isn't recognized after reopening Terminal, try llama-cli --version: older packages use separate program names.

**Linux:** Winget is Windows only. Use Homebrew, a container or another way from llama.cpp's install page.

### 2.2 First chat on your own computer

**Goal:** Download the model and have a conversation that runs entirely on your PC.

**Time:** 1 session

**Before you start**

Needs about 7 GB of free disk space. Agree to the download first.

**What's covered**

- Downloading a model by name
- Loading: why the first answer takes longer
- Chatting in the plain llama cli window
- Where the file lives, and how to delete it
- Watching graphics memory in Task Manager

**Session outline**

1. Note graphics memory in use before starting: Task Manager > Performance > GPU
2. Run the chat command. The first run downloads about 6.2 GB
3. Say hello, then note graphics memory again
4. Ask your five test questions and save the answers
5. Tell it your name and exit with Ctrl+C. Start again and ask for your name: this checks lesson 1.1
6. List the downloaded model with --cache-list and find it in File Explorer
7. Hands-on test

**Key commands**

```text
llama cli -hf bartowski/Qwen_Qwen3.5-9B-GGUF:Q4_K_M -c 8192
llama cli --cache-list
```

**New terms**

- loading
- prompt
- cache folder

**Safety**

- Downloaded models stay until you delete them. Use the Recycle Bin, and say how much space it frees
- If memory runs out, close games and browsers first, then try a smaller file

**Hands-on test:** Start a chat from a closed terminal, ask two of your five test questions, exit, and show where the model file is and how big it is.

**Counts as learned on:** Windows or Linux

**Windows:** Always include -c 8192 here. Without it the engine starts from the model's full context, which is far too big for an 8 GB card.

### 2.3 The settings that matter

**Goal:** Change context, temperature and thinking, and predict what each does before you try it.

**Time:** 1–2 sessions

**Before you start**

Change one setting at a time and write down the result.

**What's covered**

- Context size (-c): longer memory for more graphics memory
- Temperature (--temp): predictable versus varied
- Seed (-s): repeating the same random choices
- Thinking (-rea on or off): better reasoning versus a faster answer
- System prompt (-sys): standing instructions
- Layers on the graphics card (-ngl): what happens when the model doesn't fit

**Session outline**

1. Recall quiz
2. Ask the same question three times at --temp 0, then at --temp 1.2
3. Repeat a run with the same seed
4. Compare -rea off with -rea on for one puzzle, and time both
5. Measure graphics memory at -c 4096, 8192 and 16384 and fill in a small table
6. Give it a personality with -sys
7. Hands-on test

**Key commands**

```text
llama cli -hf bartowski/Qwen_Qwen3.5-9B-GGUF:Q4_K_M -c 8192 --temp 0 -s 1
llama cli -hf bartowski/Qwen_Qwen3.5-9B-GGUF:Q4_K_M -c 8192 -rea off
llama cli -hf bartowski/Qwen_Qwen3.5-9B-GGUF:Q4_K_M -c 8192 -sys "Answer in one short sentence."
```

**New terms**

- context size
- temperature
- seed
- system prompt
- layers

**Safety**

- None of these change the model file, so closing the chat undoes them

**Hands-on test:** Given three complaints (too random, forgets the start, too slow to begin answering), name the setting to change and show it.

**Counts as learned on:** Windows or Linux

### 2.4 Measuring speed

**Goal:** Measure how fast your computer reads and writes tokens, so later changes are judged by numbers.

**Time:** 1 session

**Before you start**

Close games and video first, so runs are comparable.

**What's covered**

- Tokens per second: reading your prompt versus writing the answer
- llama bench: a repeatable test
- Graphics card versus processor only
- Why one run isn't enough

**Session outline**

1. Read the timing line under a normal chat answer
2. Run llama bench with the card. It repeats the test 5 times by default
3. Run it again with -ngl 0 (processor only)
4. Put both in a table: reading speed, writing speed, graphics memory
5. Save the table. Lesson 4.3 compares Linux against it
6. Hands-on test

**Key commands**

```text
llama bench -hf bartowski/Qwen_Qwen3.5-9B-GGUF:Q4_K_M
llama bench -hf bartowski/Qwen_Qwen3.5-9B-GGUF:Q4_K_M -ngl 0
```

**New terms**

- tokens per second
- prompt processing
- generation
- benchmark

**Safety**

- The graphics card gets warm and its fans speed up. That's normal; stop with Ctrl+C if anything seems wrong

**Hands-on test:** Produce a before-and-after table for one change, and explain both speeds in it.

**Counts as learned on:** Windows or Linux

### 2.5 The engine as a server

**Goal:** Run the engine in the background and talk to it from a browser and from a typed request.

**Time:** 1–2 sessions

**Before you start**

This is the hinge of the plan: every interface later talks to this server.

**What's covered**

- Server and client: one program waits, others ask
- The address 127.0.0.1:9931: 127.0.0.1 means this computer only
- llama.cpp's built-in browser chat page
- An API: a fixed way for programs to ask for things
- Seeing real tokens, and the model's real next-token scores
- Stopping it: Ctrl+C unloads the model, but the background service keeps running until you stop it

**Session outline**

1. Start the server in one Terminal window and leave it open
2. In a second window, check /health
3. Open http://127.0.0.1:9931 in a browser and chat
4. Send a typed request and find the answer in the reply
5. Split a sentence into tokens with /tokenize
6. Ask /completion for the top 5 next-token scores (n_probs) and compare them with the guesses from lesson 1.1
7. Stop it with llama service stop and check /health again: it should fail now
8. Hands-on test

**Key commands**

```text
llama serve -hf bartowski/Qwen_Qwen3.5-9B-GGUF:Q4_K_M -c 8192 --alias local
curl.exe http://127.0.0.1:9931/health
Invoke-RestMethod http://127.0.0.1:9931/tokenize -Method Post -ContentType application/json -Body '{"model":"local","content":"The cat sat on the","with_pieces":true}' | ConvertTo-Json -Depth 5
Invoke-RestMethod http://127.0.0.1:9931/v1/chat/completions -Method Post -ContentType application/json -Body '{"model":"local","messages":[{"role":"user","content":"Say hello."}]}' | ConvertTo-Json -Depth 8
llama service status
llama service stop
```

**New terms**

- server
- client
- API
- port
- localhost
- JSON

**Safety**

- Keep the address at 127.0.0.1. Never use --host 0.0.0.0 here: that opens the engine to your whole network
- Leave the --tools option off: it lets the model run commands on your PC
- Say what is left running at the end

**Hands-on test:** Start the server, prove it's ready, get an answer two different ways, then stop it and prove it's stopped.

**Counts as learned on:** Windows or Linux

**Linux:** Use curl instead of curl.exe and Invoke-RestMethod.

### Gearford Gym

**Goal:** Run, tune and troubleshoot the engine without being told which command or setting to use.

**Time:** 1 to 2 sessions

**Before you start**

Opens when 2.1 to 2.5 are learned. Uses the model you already have, so there's no new download. The engine's built-in help is allowed, and so are your own notes.

**What it draws on**

- Installing and starting the engine (2.1, 2.2)
- Settings (2.3)
- Measuring (2.4)
- The server (2.5)
- Model size and context from Unit 1

**The challenges**

1. Build to order: the teacher describes how the server should behave, in plain words. Write the start command yourself and prove it does all of it
2. The bad command: a start command runs but behaves badly. Find the cause from what you observe, and fix it
3. Predict, then measure: for one change, predict what happens to reading speed, writing speed and graphics memory. Measure, then explain every difference from your prediction
4. Find the edge: predict the longest conversation setting that still fits on your card, from the file size and what you know about the conversation's notes. Then find it by testing
5. Leave no trace: show what is running, what is on your disk and how big it is. Stop everything, prove it, and say how you would remove it all

**Safety**

- Keep the server on 127.0.0.1 throughout
- Settings are changed only in the start command, so nothing needs restoring
- Close other heavy programs before looking for the memory limit. If the PC slows down badly, stop the engine with Ctrl+C

**Scoring and retakes**

- Each challenge is worth 2 points: 2 for a right answer with the reason and no hints, 1 if it took a hint or the reason is incomplete, 0 if it's wrong
- Win the badge with 8 of 10 points and no zeros
- Lost? Go over the lessons behind the low scores, then retake those challenges with new material. Your 2-point scores carry over, and there's no limit on tries

**To win:** Score 8 of 10 on five challenges with no zeros, at your own computer.

**Can be won on:** Windows or Linux

## Unit 3: The interface

### 3.1 What an interface really does

**Goal:** Show that the interface, not the model, keeps the conversation, and choose between an app and a CLI for a given job.

**Time:** 1 session

**Before you start**

Needs the server from 2.5.

**What's covered**

- The model starts fresh on every request
- The interface resends the whole conversation each time
- System prompt, your messages, the model's messages
- Why long chats slow down and eventually lose the start
- App versus CLI: seeing and clicking versus automating and combining

**Session outline**

1. Send “My name is Sam” as one request, then “What is my name?” as a second. It won't know
2. Send all the messages together in one request. Now it does
3. Explain where chat memory really lives
4. List three jobs, and pick an app or a CLI for each
5. Hands-on test

**Key commands**

```text
Invoke-RestMethod http://127.0.0.1:9931/v1/chat/completions -Method Post -ContentType application/json -Body '{"model":"local","messages":[{"role":"user","content":"My name is Sam."},{"role":"assistant","content":"Hi Sam."},{"role":"user","content":"What is my name?"}]}' | ConvertTo-Json -Depth 8
```

**New terms**

- interface
- message history
- role
- CLI

**Safety**

- Use a made-up name in practice requests

**Hands-on test:** By hand, make the model “remember” your name, then make it “forget”, and explain what you changed.

**Counts as learned on:** Windows or Linux

### 3.2 A tiny CLI you can read

**Goal:** Read, run and change a chat program short enough to understand completely.

**Time:** 2 sessions

**Before you start**

Needs Node.js 22.19 or newer, which Pi needs too. Ask before installing. The teacher writes the program (about 40 lines) and explains every line.

**What's covered**

- Node.js: the program that runs JavaScript files
- The loop at the heart of every chat program: read, send, print, repeat
- Where history is stored, and what clearing it does
- Editing a text file safely: copy it first
- Comments: notes in the code for people

**Session outline**

1. Check whether Node.js is there: node --version
2. Make a practice folder
3. Read the program top to bottom before running it
4. Run it against the server
5. Change the system prompt, and run it again
6. Add a /clear command together, and prove the model forgets
7. Break it on purpose, read the error, and restore the copy
8. Hands-on test

**Key commands**

```text
node --version
winget install OpenJS.NodeJS.LTS
mkdir ai-practice
cd ai-practice
copy chat.mjs chat-backup.mjs
node chat.mjs
```

**New terms**

- Node.js
- script
- loop
- variable
- error message

**Safety**

- Keep all practice files in the one folder, outside OneDrive

**Hands-on test:** Point to the lines that keep the history, call the engine and print the answer. Then change its name and personality without help.

**Counts as learned on:** Windows or Linux

### 3.3 Examining a CLI before you trust it

**Goal:** Judge an open-source CLI by its licence, its permissions and its code before installing it.

**Time:** 1–2 sessions

**Before you start**

Reading only. Nothing gets installed in this lesson.

**What's covered**

- Yes, there are open CLIs: code you can read is called open source; open weight is the word for models
- Pi first, with OpenCode and Goose as comparisons
- Licence: Pi's is MIT, which allows personal changes
- Permissions: Pi can read, change and run things as you, and doesn't ask before each action
- Prompt injection: text in a file that tricks the model into doing something
- What it contacts on the internet, and how to turn that off

**Session outline**

1. Read Pi's README and its “Run Pi safely” page
2. Find the default tools: read, bash, edit, write. Say what the worst case is for each
3. Find where settings and saved chats are kept
4. Look at one small example extension, hello.ts, and compare it with your tiny CLI
5. Fill in the same checklist for OpenCode or Goose
6. Write the verdict; decide which CLI to use
7. Hands-on test

**New terms**

- open source
- MIT licence
- permissions
- prompt injection
- repository

**Safety**

- Read an install script before running it
- Popular isn't the same as safe: look for what it can do if the model makes a mistake

**Hands-on test:** Write a half-page verdict on Pi: licence, what it can touch, what it sends out, how to remove it, and install or not.

**Counts as learned on:** Windows or Linux

### 3.4 Installing it with the brakes on

**Goal:** Run your chosen CLI against your own engine, able to look but not change anything.

**Time:** 1–2 sessions

**Before you start**

Written for Pi. If 3.3 chose something else, the teacher rewrites this lesson first. Agree to the install.

**What's covered**

- Installing from npm, the library of Node.js programs
- Pointing the CLI at 127.0.0.1:9931 instead of a paid service
- Allowing only the look-only tools
- Working in one practice folder, and why that alone isn't a wall
- A container or virtual machine as the stronger wall
- Offline mode

**Session outline**

1. Install, then pi --version
2. Start the engine with a bigger context than plain chat needs, if 2.3 showed there's room
3. Start Pi in the practice folder with look-only tools and offline mode
4. In Pi: /login llama.cpp, accept http://127.0.0.1:9931, then pick the model with /model
5. Ask for a summary of a practice file, and check it against the file
6. Ask it to change the file, and check the file is unchanged
7. Find the saved session, and say what's in it
8. Hands-on test

**Key commands**

```text
npm install -g --ignore-scripts @earendil-works/pi-coding-agent
pi --version
cd ai-practice
pi --offline --tools read,grep,find,ls
npm uninstall -g @earendil-works/pi-coding-agent
```

**New terms**

- npm
- provider
- tool
- allowlist
- session

**Safety**

- Look-only tools can still read private files your account can open, so don't point it at them
- Leave bash, edit and write off until you decide otherwise, on copies
- Uninstalling leaves settings and saved chats in the .pi folder in your user folder; delete that separately if you want it gone

**Hands-on test:** Have it summarize a practice file, then ask it to edit that file and show that it can't.

**Counts as learned on:** Windows or Linux

**Windows:** Pi's docs recommend Windows Terminal, and Git for Windows if you later allow the bash tool.

### 3.5 Making it yours

**Goal:** Give the CLI your own instructions, look and shortcuts, and know which file does what.

**Time:** 1–2 sessions

**Before you start**

Copy each settings file before changing it, and note where the copy is.

**What's covered**

- AGENTS.md: standing instructions for a folder
- APPEND_SYSTEM.md: adding to the system prompt, versus SYSTEM.md, which replaces it
- Prompt templates: your own / shortcuts
- Themes
- Extensions: small programs that add abilities
- Every instruction uses up some context

**Session outline**

1. Write three lines in AGENTS.md about how you like answers
2. Ask one question before and after, and compare
3. Add one prompt template for something you ask often
4. Try a theme
5. Measure how many tokens your instructions use
6. Restore the backup, then reapply what you liked
7. Hands-on test

**Key commands**

```text
notepad AGENTS.md
pi --offline --tools read,grep,find,ls
```

**New terms**

- configuration file
- prompt template
- theme
- extension

**Safety**

- Extensions run with your full permissions. Install only ones you've read

**Hands-on test:** Change its tone, add one shortcut of your own, then put everything back from your backup.

**Counts as learned on:** Windows or Linux

### Prompt Bay Gym

**Goal:** Show that you understand an interface well enough to repair one, extend one and judge one.

**Time:** 2 sessions

**Before you start**

Opens when 3.1 to 3.5 are learned. Back up your tiny CLI and your settings first. Your notes are allowed.

**What it draws on**

- Messages and history (3.1)
- The tiny CLI (3.2)
- Examining a program (3.3)
- Permissions (3.4)
- Your own changes and backups (3.5)

**The challenges**

1. Repair the conversation: you get a raw message history that led to a wrong answer. Find the line to blame, fix it by hand, and show the answer change
2. Extend the tiny CLI: add a small ability the teacher names, such as forgetting all but the last few messages. Say first which lines will change and what the side effect will be
3. Judge a stranger: read a small program you haven't seen. Say what it can touch, what it sends out and whether you'd run it, pointing to the lines that show it
4. Test the brakes: predict which of six requests your CLI can carry out with its present permissions, then try them in the practice folder. Explain any you got wrong
5. Put it all back: restore everything from your backup and prove it matches the original

**Safety**

- Judge a stranger is reading only. Don't install or run that program
- Use made-up files, never your own documents

**Scoring and retakes**

- Each challenge is worth 2 points: 2 for a right answer with the reason and no hints, 1 if it took a hint or the reason is incomplete, 0 if it's wrong
- Win the badge with 8 of 10 points and no zeros
- Lost? Go over the lessons behind the low scores, then retake those challenges with new material. Your 2-point scores carry over, and there's no limit on tries

**To win:** Score 8 of 10 on five challenges with no zeros, in your practice folder.

**Can be won on:** Windows or Linux

## Unit 4: All three together

### 4.1 Follow one message through

**Goal:** Trace a message from your keyboard to the model and back, and use that to find faults.

**Time:** 1 session

**Before you start**

Needs Units 1 to 3.

**What's covered**

- The whole path: you, interface, engine, model, and back
- What each part knows, and what it doesn't
- Checking from the bottom up: file, engine, server, interface
- Typical faults: engine not running, wrong address, out of memory, context full

**Session outline**

1. Draw the path from memory, then compare it with the picture on this page
2. Send one message and find it in the engine's window
3. Stop the engine; read the error the CLI shows
4. Use a wrong port; compare that error
5. Write a five-line checklist for “it doesn't answer”
6. Hands-on test

**Key commands**

```text
llama service status
curl.exe http://127.0.0.1:9931/health
curl.exe http://127.0.0.1:9931/v1/models
```

**New terms**

- troubleshooting
- log
- error message

**Hands-on test:** The teacher breaks one part without saying which. Find it, starting from the right end, and fix it.

**Counts as learned on:** Windows or Linux

### 4.2 Proving it's private

**Goal:** Prove your AI works with no internet, and know what each part would send if it could.

**Time:** 1 session

**Before you start**

Look up how to turn Wi-Fi or the network cable off and on again first.

**What's covered**

- What needs the internet: downloads and updates
- What doesn't: the model, the engine, the chat
- Offline switches: --offline and PI_OFFLINE
- What stays on disk: models, settings, saved chats
- Private isn't the same as correct

**Session outline**

1. Disconnect from the internet
2. Start the engine and CLI, and chat
3. Try something that needs the internet; read the failure
4. Reconnect
5. Find the saved chats, and decide whether to keep them
6. Hands-on test

**Key commands**

```text
llama serve --offline -hf bartowski/Qwen_Qwen3.5-9B-GGUF:Q4_K_M -c 8192 --alias local
pi --offline --tools read,grep,find,ls
```

**New terms**

- offline
- local
- update check

**Safety**

- Saved chats are plain files that anyone using your account can read

**Hands-on test:** Disconnect, hold a conversation through the CLI, reconnect, and list what is stored on your disk.

**Counts as learned on:** Windows or Linux

### 4.3 The same setup on Linux

**Goal:** Run the same model on Linux and compare it with Windows using numbers.

**Time:** 2 sessions

**Before you start**

Do this once the Windows setup works. Save the 2.4 table somewhere both systems can open.

**What's covered**

- Same model file, same engine, different system
- Package managers such as Homebrew, containers, and why some Linux systems keep their base read-only
- Checking that the graphics card is really being used
- A fair comparison: same file, same context, same test

**Session outline**

1. Start Linux and check free disk space
2. Check whether brew is there; look at brew info llama.cpp before installing
3. Check the device list. If the graphics card is missing, try an NVIDIA-enabled container instead
4. Download the same file, or copy it across
5. Run llama bench exactly as in 2.4, and fill in the table
6. Decide which system to use for Units 5 and 6
7. Hands-on test

**Key commands**

```text
brew --version
brew info llama.cpp
brew install llama.cpp
llama cli --list-devices
llama bench -hf bartowski/Qwen_Qwen3.5-9B-GGUF:Q4_K_M
brew uninstall llama.cpp
```

**New terms**

- Homebrew
- container
- immutable system

**Safety**

- If your Linux protects its base system (Bazzite and SteamOS do), leave that on
- Never format or repair the Windows drive from Linux

**Hands-on test:** Fill in one table with both systems' reading speed, writing speed and graphics memory, and say which you'd use and why.

**Counts as learned on:** Linux

**Linux:** Not checked yet: whether the Homebrew build uses an NVIDIA card. The device list answers that in one step.

### 4.4 Comparing two models fairly

**Goal:** Choose between models with your own test instead of someone's ranking.

**Time:** 1–2 sessions

**Before you start**

Ask before downloading a second model. Check what's new that month.

**What's covered**

- Why public scores may not match your use
- Same questions, same settings, scored without knowing which is which
- Speed and memory as part of the score
- Checking tool use now, because Unit 5 needs it to choose buttons

**Session outline**

1. Turn your five questions into ten, including two that ask for an exact format
2. Pick a second model that fits, such as Gemma 4 E4B, and check its licence
3. Run both; the teacher shuffles the answers so you score them blind
4. Add speed and memory to the table
5. Choose, and delete the loser if you want the space back
6. Hands-on test

**Key commands**

```text
llama cli --cache-list
```

**New terms**

- evaluation
- blind test
- benchmark score

**Safety**

- Deleting a model means downloading it again later. Preview what goes before you confirm

**Hands-on test:** Show a scored table for two models on your questions, and defend your pick.

**Counts as learned on:** Windows or Linux

### Threeways Gym

**Goal:** Treat the model, engine and interface as one system: find faults in it, test claims about it and choose the right setup for a job.

**Time:** 2 sessions

**Before you start**

Opens when 4.1 to 4.4 are learned. Your measurements from Unit 4 are allowed, and you'll need them.

**What it draws on**

- Following a message (4.1)
- Privacy (4.2)
- Two systems (4.3)
- Fair comparisons (4.4)
- Settings and permissions from Units 2 and 3

**The challenges**

1. Double trouble: the teacher sets up two faults in different parts. Find both, and say which test ruled out each healthy part
2. Is it private? Someone says your setup sends chats online. Design a test, run it, and say what it proves and what it can't
3. The unfair contest: you get a comparison of two models with hidden flaws. Find what makes it unfair, then rerun it properly on three questions
4. The right setup: for a job you haven't done before, choose the model, settings, permissions and system. Defend each choice with one of your own measurements
5. Turn ten: from memory, draw what happens when you send the tenth message of a conversation. Show what each part holds, what is sent again, and what is still there after you close everything

**Safety**

- Faults go only into copies or start commands, and the teacher says how to undo each one
- Agree before disconnecting the network, and reconnect afterwards

**Scoring and retakes**

- Each challenge is worth 2 points: 2 for a right answer with the reason and no hints, 1 if it took a hint or the reason is incomplete, 0 if it's wrong
- Win the badge with 8 of 10 points and no zeros
- Lost? Go over the lessons behind the low scores, then retake those challenges with new material. Your 2-point scores carry over, and there's no limit on tries

**To win:** Score 8 of 10 on five challenges with no zeros, including two faults at the same time.

**Can be won on:** Windows or Linux

## Unit 5: Your AI plays Pokémon

### 5.1 How a model asks to press a button

**Goal:** Explain what a harness is, how text turns into an action, and where the rules are enforced.

**Time:** 1 session

**Before you start**

Nothing to install. Needs the server from 2.5.

**What's covered**

- The model only writes text. It can't press anything
- Harness: the code that shows the model the situation, offers a list of actions, carries out its choice and repeats. A CLI like Pi is one too
- A tool: a named action the harness offers, with a description
- The round trip: situation, request, check, action, result
- The check in the middle is ordinary code, so it always follows the rules, unlike the model

**Session outline**

1. Describe a pretend press_button tool in a typed request, with the eight Game Boy buttons
2. Describe a simple room in words, and ask for one move
3. Read the reply: a request, not an action
4. Type the result back by hand, and play five turns
5. Reply that the way is blocked, and see whether it tries something else
6. Hands-on test

**New terms**

- harness
- tool call
- argument
- agent

**Hands-on test:** Play the harness: show the model a made-up game screen in words, read its request, decide, reply with a result, and say what you'd do with a button that doesn't exist.

**Counts as learned on:** Windows or Linux

### 5.2 A Game Boy you can control with code

**Goal:** Run a Game Boy game in PyBoy, press its buttons from a program, and read facts from its memory.

**Time:** 2 sessions

**Before you start**

Needs your own copy of Pokémon Red or Blue as a file. You supply it, for example copied from a cartridge you own. No copy yet? Learn the steps on a free homebrew game first. Python and PyBoy are small installs to agree to.

**What's covered**

- Emulator: a program that acts like another machine
- Python, and a private folder (virtual environment) that keeps its add-ons together
- PyBoy: opens the game in a window you can watch
- The game waits until the program tells it to move on, so a slow model is no problem
- Memory addresses: where the game keeps your position, map and Pokémon
- Save states: jumping back to an exact moment
- Which version: PyBoy's Pokémon helper works with Red and Blue only

**Session outline**

1. Check for Python, and install it if it's missing
2. Make the pokemon-lab folder, and a virtual environment inside it
3. Install PyBoy, and check which version you got
4. Copy your game file into pokemon-lab and name the copy red.gb. If it is in a zip file, extract it first: PyBoy can't open zips
5. Check it is what its name says: print the title stored inside the file
6. Open the game and play it yourself for a few minutes
7. The teacher writes a short program: load, wait, press, read. Go through it line by line
8. Print the map number and your position, take a step, and print them again
9. Print your party with PyBoy's built-in Pokémon helper
10. Play to the professor's lab, just before choosing a starter Pokémon, and save a state there
11. Hands-on test

**Key commands**

```text
py --version
winget install Python.Python.3.13
mkdir pokemon-lab
cd pokemon-lab
py -m venv venv
venv\Scripts\python -m pip install pyboy pillow
venv\Scripts\python -m pip show pyboy
venv\Scripts\python -c "from pyboy import PyBoy; print(PyBoy('red.gb', window='null').cartridge_title)"
venv\Scripts\python -m pyboy red.gb
```

**New terms**

- emulator
- ROM
- Python
- virtual environment
- memory address
- save state

**Safety**

- Use only a copy of the game you have the right to use. Teachers don't look for downloads
- Work on a copy of the game file and of any save you care about, and keep the original elsewhere. PyBoy writes its save files (.ram and .state) beside the game file
- Keep the game file out of anything you share online

**Hands-on test:** Load your game, save a starting point, press three buttons from code, read your position before and after, and go back to the starting point.

**Counts as learned on:** Windows or Linux

**Linux:** Use python3 instead of py, and venv/bin/python instead of venv\Scripts\python.

### 5.3 Building a tiny harness

**Goal:** Build the smallest harness that works, so you understand every part of one, and watch your chat model play a turn at a time.

**Time:** 2–3 sessions

**Before you start**

Needs 5.1 and 5.2. The teacher writes a small program with you, and you read every part before it runs. It only has to be clear, not good: a fuller harness takes over in 5.4.

**What's covered**

- Turning memory into words: where you are, what's around you, what's on screen
- Offering a short list of buttons, and refusing everything else
- The loop: describe, ask, check, press, wait, repeat
- A turn limit, and a stop key
- A log of every turn: what it saw, what it asked, what happened
- Sharing 8 GB: PyBoy runs on the processor, so the graphics card is free for the model

**Session outline**

1. Draw the loop, then find each part of it in the program
2. Run it with no model first: you type the choices
3. Connect the model, with thinking off, for 10 turns
4. Time one turn, then try thinking on, and compare
5. Give it a nonsense answer on purpose, and check the harness refuses it
6. Run 30 turns and read the log together
7. Hands-on test

**Key commands**

```text
llama serve -hf bartowski/Qwen_Qwen3.5-9B-GGUF:Q4_K_M -c 8192 --alias local
venv\Scripts\python harness.py
llama service stop
```

**New terms**

- game loop
- state
- validation
- log

**Safety**

- The harness may press buttons in the emulator and nothing else: no files, no commands, no internet
- Always set a turn limit

**Hands-on test:** Run 30 turns with the reasoning shown beside the game. Then find one bad move in the log and say whether the model or the harness caused it.

**Counts as learned on:** Windows or Linux

### 5.4 Moving to a fuller harness

**Goal:** Move from the tiny harness to a fuller one, and know what each extra part is for.

**Time:** 1–2 sessions

**Before you start**

Needs 5.3. The fuller harness can be one you build with Claude or an open-source one. The teacher reads its README and code first, then updates these steps. Nothing suitable yet? Carry on to 5.5 with the tiny one, and come back.

**What's covered**

- Finding the same loop in a bigger program
- What to look for: game state as text, a short list of allowed actions, a model connection you can swap, a log of every turn
- Pointing it at your own engine instead of Claude
- Why a small local model needs more help than Claude: shorter descriptions, fewer choices, stricter checks

**Session outline**

1. Draw the tiny harness's loop from memory
2. Open the full harness, and find each part of that loop
3. List what it has that yours doesn't, and what each extra is for
4. Copy it before changing anything
5. Point it at your local engine, and run 10 turns
6. Compare one turn in both logs
7. If one of the four parts is missing, decide whether to add it now
8. Hands-on test

**Key commands**

```text
llama serve -hf bartowski/Qwen_Qwen3.5-9B-GGUF:Q4_K_M -c 8192 --alias local
llama service stop
```

**New terms**

- model connection
- configuration
- codebase

**Safety**

- If another Claude is building the harness with you, tell it what changed and why
- Check what else it can do besides press buttons, such as running commands or saving files, before the local model drives it

**Hands-on test:** Point to the same five parts in both harnesses: describe, ask, check, press, log. Then run 10 turns with your local model in the full one.

**Counts as learned on:** Windows or Linux

### 5.5 One small goal, scored

**Goal:** Measure how good your player really is against random button presses.

**Time:** 1–2 sessions

**Before you start**

These are the real runs, so use the fuller harness if 5.4 is done. The goal: from the saved point in the lab, get a starter Pokémon within a set number of presses.

**What's covered**

- Why one lucky run proves nothing
- A success the program can check itself: the number of Pokémon in your party goes from 0 to 1
- A baseline: random presses
- Same start, same limit, same number of tries
- Why identical runs repeat exactly, and adding a short random wait at the start to vary them

**Session outline**

1. Write down your prediction
2. Choose the press limit together, and don't change it later
3. Run 20 random tries. The game can run much faster than normal for this
4. Run 20 tries with the model, and watch a few
5. Fill in the table
6. Sort the failures: didn't understand, got lost, or harness problem
7. Hands-on test

**New terms**

- baseline
- success rate
- trial
- random seed

**Safety**

- Expect low scores. Even much larger models struggle with this game

**Hands-on test:** Show a table for the model and for random presses: tries, successes, and average presses used. Say what it does and doesn't prove.

**Counts as learned on:** Windows or Linux

### 5.6 Making it play better

**Goal:** Raise the score by improving the harness, one measured change at a time.

**Time:** 2–3 sessions

**Before you start**

Needs the table from 5.5.

**What's covered**

- What the model needs to be told, and what only distracts it
- A map in words: which directions are blocked, which are new
- Notes: a short memory the harness feeds back
- Bigger actions, such as “walk to the door”, instead of single presses
- Trying a different model with the same harness
- Next goals: win the first battle, then reach the second town

**Session outline**

1. Pick the commonest failure from 5.5
2. Change one thing, run 20 tries, and add a row to the table
3. Add short notes, and measure again
4. Undo anything that didn't help
5. Try the first battle as a new goal
6. Optional: aim for Viridian City, and watch it get lost
7. Hands-on test

**New terms**

- prompt
- memory notes
- ablation (removing one thing to see if it mattered)

**Safety**

- Copy the working harness before each change, and note where the copy is

**Hands-on test:** Show before-and-after scores for two changes, including one that didn't help.

**Counts as learned on:** Windows or Linux

### Buttonbury Gym

**Goal:** Give your AI a new goal in the game, find out why it fails, and prove whether your fix worked.

**Time:** 2 to 3 sessions

**Before you start**

Opens when 5.1 to 5.6 are learned. Save a fresh starting point first. Uses the tiny harness unless you choose the fuller one.

**What it draws on**

- Asking for an action (5.1)
- Controlling the game (5.2)
- The harness (5.3, 5.4)
- Scoring (5.5)
- Improving (5.6)

**The challenges**

1. New goal: the teacher names a small goal you haven't tried. Change the instructions, the success check and the turn limit to suit, and show one complete run
2. Who's to blame? Read a log you haven't seen. For three bad moves, say whether the model, the harness or the game's timing caused it, with your evidence
3. One change: fix the most common failure. Say what you expect, then run 10 tries before, 10 after and 10 with random presses
4. Judge the claim: “8 of 10 beats 5 of 10, so this version is better.” Say what those numbers do and don't show, and what you would run next
5. Bad input: feed the harness a button that doesn't exist, an empty reply, and game text that tells the AI to do something else. Show what happens each time, and close any gap

**Safety**

- Work on a copy of the saved game, and keep the original
- The harness only presses emulator buttons, always with a turn limit

**Scoring and retakes**

- Each challenge is worth 2 points: 2 for a right answer with the reason and no hints, 1 if it took a hint or the reason is incomplete, 0 if it's wrong
- Win the badge with 8 of 10 points and no zeros
- Lost? Go over the lessons behind the low scores, then retake those challenges with new material. Your 2-point scores carry over, and there's no limit on tries

**To win:** Score 8 of 10 on five challenges with no zeros, on a small goal you haven't tried before.

**Can be won on:** Windows or Linux

## Unit 6: Train your own

### 6.1 Two ways to train an AI

**Goal:** Explain the difference between learning from points and learning from examples, using a player small enough to watch.

**Time:** 1 session

**Before you start**

No graphics card or game needed. The teacher writes a tiny maze game with a player that learns.

**What's covered**

- From zero: the weights start random, and the player learns by getting points (reinforcement learning). Lesson 6.4
- Fine-tuning: the weights already know language, and examples nudge them. Lessons 6.5 and 6.6
- Exploring versus repeating what already works
- A policy: the thing being trained, which turns what it sees into a choice
- Loopholes: it learns what you reward, not what you meant
- Why this player can't chat or explain itself

**Session outline**

1. Watch the untrained player wander
2. Train it for a few seconds, and watch again
3. Print its numbers before and after. These are weights you made
4. Reward the wrong thing on purpose, and watch the loophole
5. Compare its size with your chat model's 9 billion weights
6. Predict what each kind of training will be better at. You check this in 6.7
7. Hands-on test

**New terms**

- reinforcement learning
- reward
- policy
- episode
- fine-tuning

**Hands-on test:** Predict what a bad reward will teach the tiny player, run it, and explain what happened. Then say which kind of training you would pick for three different jobs, and why.

**Counts as learned on:** Windows or Linux

### 6.2 Train a tiny one by hand

**Goal:** Make your own weights on paper, watch them change as you add examples, and measure whether the guesses got better.

**Time:** 1 to 2 sessions

**Before you start**

Needs 1.4, 1.5 and 6.1. Paper and a die are enough, or a blank spreadsheet. The last step is a short program, which needs Python.

**What's covered**

- The smallest language model there is: for each word, count which word follows it (a bigram model)
- Counts become chances: divide each count by its row's total. Those chances are your weights
- Writing with it: start at a word, roll for the next, repeat. This is the same loop as 1.1
- Scoring it: how surprised it was by the word that really came next. Lower is better (loss)
- Training text versus test text: doing well on sentences it has already seen proves little (memorizing)
- Zeros: a pair it never saw gets no chance at all, and how adding a little to every count fixes that
- Why it stays weak: it sees only one word back. Attention is what removes that limit
- How real training differs: it starts from random numbers, and nudges millions of weights a little after each guess instead of counting

**Session outline**

1. Write five short sentences about one subject, using the same words often. Keep a sixth aside as the test
2. Fill in the table of what follows what, and turn one row into chances
3. Write three sentences by rolling a die. Note where they go wrong
4. Score the sixth sentence: write the chance your model gave each real next word
5. Add five more sentences, update the table, and score the sixth again. Put before and after side by side
6. Add one strange sentence ten times and watch it take over. This is what bad or repeated examples do in 6.5
7. Now learn by nudging instead: start a row with equal chances, move 10% toward the right answer each time, and compare it with the counted row
8. Read a short Python version together, run it on a longer text of your own, and check one row by hand
9. Hands-on test

**New terms**

- bigram
- probability
- loss
- training set and test set
- overfitting
- learning rate

**Safety**

- Use text you wrote or that is free to use, with nothing private in it

**Hands-on test:** Given two new sentences, update your table and predict which next-word chances go up and which go down before working them out. Then name what the weights are in your model, and two things real training does differently.

**Counts as learned on:** Windows or Linux

### 6.3 Setting up a training run

**Goal:** Get the training tools running on your graphics card, and measure how fast your PC can practise.

**Time:** 2 sessions

**Before you start**

Several gigabytes of downloads, so agree to them first. Get the right PyTorch command from pytorch.org that day.

**What's covered**

- PyTorch: the toolkit that does the training arithmetic
- Stable-Baselines3: ready-made learning methods
- Many games at once, without windows
- Processor and memory limits, not just the graphics card
- Checkpoints: saving progress so a long run can be stopped

**Session outline**

1. Decide Windows or Linux. Some ready-made Pokémon training projects are written for Linux
2. Make a separate virtual environment for training
3. Install PyTorch for NVIDIA cards, then check it sees yours
4. Stop the chat model first, so the card's memory is free
5. Practise on the maze from 6.1
6. Measure 1, 4 and 8 Pokémon games at once, and pick the fastest safe number
7. Stop and resume from a checkpoint
8. Hands-on test

**Key commands**

```text
py -m venv train-env
train-env\Scripts\python -m pip install stable-baselines3 pyboy pillow
train-env\Scripts\python -c "import torch; print(torch.cuda.is_available())"
nvidia-smi
```

**New terms**

- PyTorch
- CUDA
- parallel environments
- checkpoint
- steps per second

**Safety**

- Training keeps the PC warm and busy. Say how long a run will take and how to stop it before starting
- Watch the graphics card's temperature on the first long run
- Checkpoints pile up. Agree how many to keep

**Hands-on test:** Prove the graphics card is being used, show practice steps per second for 1, 4 and 8 games at once, and stop and resume a run.

**Counts as learned on:** Windows or Linux

**Windows:** If torch.cuda.is_available() prints False, the plain version of PyTorch was installed. Use the NVIDIA command from pytorch.org.

**Linux:** On systems with a read-only base, run this in a container.

### 6.4 From zero: your own Pokémon player

**Goal:** Train a small AI to reach the Unit 5 goal, and understand every point you give it.

**Time:** 2–4 sessions, plus unattended training time

**Before you start**

Same goal, same starting point and same press limit as 5.5.

**What's covered**

- What it sees: a small grey picture, or a few numbers from memory
- What it can do: the same buttons
- Designing the reward: a big reward for the goal, small ones on the way
- Reading a training graph
- What others managed: one hobbyist's 12.5-million-weight player, on one RTX 3080 Ti gaming card, got a starter Pokémon in 52 of 100 tries. Random presses got none
- Why finishing the whole game took a team several much stronger computers

**Session outline**

1. Read how the public Pokémon Red projects reward progress
2. Write the reward in plain words first, then in code
3. Do a 10-minute run, and watch what it learned
4. Look for loopholes, and fix the reward
5. Estimate the longer run from your steps per second, and agree to it
6. Test checkpoints from the start, middle and end, 20 tries each
7. Hands-on test

**New terms**

- reward design
- observation
- training curve
- overfitting

**Safety**

- If you run someone else's training script, read it first. One popular Pokémon project shares your run on a public map by default; turn that off
- It may not work the first time. A run that fails and is understood still counts

**Hands-on test:** Show its success rate at the start, middle and end of training, and explain each line of your reward.

**Counts as learned on:** Windows or Linux

### 6.5 Collecting good examples

**Goal:** Build a small, checked set of game moves for a chat model to learn from.

**Time:** 2 sessions

**Before you start**

Needs your harness and its logs. No training happens yet.

**What's covered**

- What an example is: what the model was shown, and the move it should have made
- Why the examples must look exactly like what the harness sends
- Where they come from: your own play through the harness, and the best tries your 9B model made
- Quality beats quantity: bad examples teach bad habits
- Setting some aside: a model can memorize its lessons without learning
- A small starting model: Qwen3.5-2B, because the 9B is too big to fine-tune on 8 GB

**Session outline**

1. Look at one logged turn, and find the question and the answer in it
2. Play the goal yourself through the harness, from several starting spots, and log it
3. Add the 9B's successful tries, and cut out the wasted moves
4. Remove duplicates, and count how often each button appears
5. Set one starting spot aside for testing only
6. Score the untouched 2B model on the goal, 20 tries: this is the “before”
7. Hands-on test

**Key commands**

```text
llama serve -hf unsloth/Qwen3.5-2B-GGUF:Q8_0 -c 8192 --alias small
llama service stop
```

**New terms**

- training example
- dataset
- held-out test set
- memorizing

**Safety**

- The logs should hold only game text. Check for file paths or names before using them
- Keep the original logs, and work on a copy

**Hands-on test:** Pick ten examples at random and defend each one. Then show that none of the examples you set aside for testing are in the training set.

**Counts as learned on:** Windows or Linux

### 6.6 Fine-tuning a small chat model

**Goal:** Nudge an existing chat model's weights with your examples, and run the result in your own engine.

**Time:** 2–3 sessions, plus unattended training time

**Before you start**

Needs the examples and the “before” score from 6.5. Several more gigabytes to download, so agree first. Check Unsloth's install page that day.

**What's covered**

- Fine-tuning: a few passes over your examples, starting from weights that already work
- LoRA: training a small add-on instead of changing every weight
- What fits, by Unsloth's figures: 2B needs about 5 GB, 4B about 10 GB and 9B about 22 GB
- Watching for memorizing: the training score improves while the test score doesn't
- Turning the result into a GGUF file, so llama.cpp can run it
- Forgetting: getting better at one thing can make it worse at others

**Session outline**

1. Make a separate environment, and install Unsloth
2. Stop the chat model, so the card's memory is free
3. Do a tiny run on 20 examples, only to prove every step works
4. Say how long the real run will take, and agree to it
5. Train, and watch both scores
6. Export to a Q8_0 GGUF file, and start it in llama.cpp
7. Run the same 20 tries as before
8. Ask before and after five ordinary questions from lesson 1.3, and compare
9. Hands-on test

**Key commands**

```text
winget install --id=astral-sh.uv -e
uv venv unsloth_env --python 3.13
.\unsloth_env\Scripts\activate
uv pip install torchao
uv pip install unsloth --torch-backend=auto
llama serve -m <your-file>.gguf -c 8192 --alias tuned
```

**New terms**

- fine-tuning
- LoRA
- base model
- epoch
- overfitting
- forgetting

**Safety**

- The original model stays untouched: the result is a new file. Agree where it goes and how much space it takes
- Keep the result on this PC. Don't use the upload options
- If it answers nonsense in llama.cpp, suspect a mismatch in how messages are formatted (the chat template) before blaming the training

**Hands-on test:** Show the 2B model's score before and after on the starting spot it never saw, and show one thing it got worse at.

**Counts as learned on:** Windows or Linux

**Windows:** Unsloth's page says to install torchao first on Windows, or you can silently get an old version.

**Linux:** The install steps differ slightly, so follow the Linux ones on Unsloth's page.

### 6.7 From zero versus fine-tuned

**Goal:** Compare both kinds of training fairly, and explain from your own results how they differ.

**Time:** 1–2 sessions

**Before you start**

Needs the scores from 5.5 and 5.6, the trained player from 6.4 and both 2B scores from 6.5 and 6.6.

**What's covered**

- Five players, one goal: random presses, the 9B chat model, the 2B before, the 2B after, and your from-zero player
- Two fair questions: did fine-tuning help the same model? And how does it compare with starting from zero?
- Same start, limit and number of tries for all
- What differs: chat models read words, the from-zero player sees pixels or numbers
- Cost: your time, training time, examples needed, seconds per move, memory
- New situations: a starting spot none of them trained on
- Explaining a move: which can, and is the explanation true?

**Session outline**

1. Predict the ranking
2. Run 50 tries each
3. Move to the unseen starting spot, and run again without retraining
4. Fill in the table: success, presses, seconds per move, hours to build
5. Ask each chat model why it made a move, and check it against the log
6. Compare the results with your predictions from 6.1
7. Write the conclusion
8. Hands-on test

**New terms**

- generalization
- specialist versus general model
- trade-off

**Hands-on test:** Present one table and a one-page conclusion: what each kind of training is good for, what it costs, and what it could never do.

**Counts as learned on:** Windows or Linux

### Mount Repeat Gym

**Goal:** Plan, read and judge a training run, and say which kind of training suits a job.

**Time:** 2 to 3 sessions, plus unattended running time

**Before you start**

Opens when 6.1 to 6.7 are learned. Keep both trained players and their scores. No new training is needed.

**What it draws on**

- Two kinds of training (6.1)
- Changing weights by hand (6.2)
- Runs and rewards (6.3, 6.4)
- Examples and fine-tuning (6.5, 6.6)
- Comparing (6.7)
- Fair scoring from Unit 5

**The challenges**

1. The loophole: you get a reward for a new goal. Predict how a player would cheat it, rewrite it, and look for a loophole in your own version
2. Read the charts: three training runs, no labels. Say which is learning, which is memorizing and which is broken, and what you would do next with each
3. One step by hand: work out one weight update with new numbers. Then say what would happen with a step ten times bigger
4. The training plan: for a new job, choose from zero, fine-tuning or neither. Set out the examples or reward, the test kept aside, the score to beat, the cost and when you would stop
5. The unseen spot: predict the scores for random presses, your from-zero player and your fine-tuned model. Run 20 tries each from a new starting spot, then explain the biggest miss in your predictions

**Safety**

- Say how long the runs will take and how to stop them before starting
- Keep the trained players as they are, and write results to new files

**Scoring and retakes**

- Each challenge is worth 2 points: 2 for a right answer with the reason and no hints, 1 if it took a hint or the reason is incomplete, 0 if it's wrong
- Win the badge with 8 of 10 points and no zeros
- Lost? Go over the lessons behind the low scores, then retake those challenges with new material. Your 2-point scores carry over, and there's no limit on tries

**To win:** Score 8 of 10 on five challenges with no zeros, ending with your own players in a starting spot none of them has seen.

**Can be won on:** Windows or Linux

## Capstone (optional)

### Your AI as radio operator

**Goal:** Ask a question in plain words, such as “what's active on the FM band?”, and have your AI run the radio software, explain what it found and keep a log.

**Time:** Several sessions, optional

**Before you start**

Needs Units 1 to 5 and an RTL-SDR dongle (a small USB radio receiver), plugged into your PC.

**What's covered**

- Who does what: radio software handles the signals, the AI chooses and explains
- Frequencies, bandwidth, gain and what a spectrum shows
- Raw IQ: the unprocessed samples from the dongle
- Tools for the AI: scan, tune, record, and later decode
- Existing software such as AetherLink, versus writing four small tools of your own
- The same harness lessons: a short list of actions, checks, a log, and testing its claims

**Session outline**

1. Get the dongle working by hand first, with ordinary radio software
2. Find a strong FM station and note its frequency
3. Read AetherLink's code and permissions as in 3.3, then choose it or your own tools
4. Offer the AI only scan and tune, and check the results
5. Add record, then the log
6. Ask ten questions, and mark each answer true, false or unsupported
7. Hands-on test

**Key commands**

```text
rtl_test -t
```

**New terms**

- SDR
- IQ data
- spectrum
- bandwidth
- gain
- demodulate

**Safety**

- Receive only
- Rules on what you may listen to or decode vary by country. Stick to broadcast radio, weather, aircraft position signals and amateur bands, and check yours. Leave pagers and private messages alone
- On Windows the driver tool Zadig can replace the wrong device's driver. Pick only the dongle, and check twice
- Don't turn off Windows' Memory Integrity protection to make a driver work. Use a Linux computer for this instead

**Hands-on test:** Ask for a scan, have it tune to the strongest station, record 10 seconds, and write a log entry. Then check its claims yourself in ordinary radio software.

**Counts as learned on:** Windows or Linux

**Windows:** Only one program can use the dongle at a time, so close the radio software before the AI uses it.

### Extension: the radio on a small Linux board

**Goal:** Run the dongle on a small Linux board with no screen, stream raw IQ to your PC, and have your AI use it from there.

**Time:** Several sessions, optional

**Before you start**

Do the capstone above on the PC first: it shows whether you want this. Then any small Linux computer with USB and a network cable will do. Check that its maker offers a current Linux image before buying one.

**What's covered**

- Headless: no screen or keyboard, controlled over SSH
- rtl_tcp: a small program that sends raw samples over the network
- How much data: 2.4 million samples a second is about 38 megabits a second, so use a cable
- An SSH tunnel: a private pipe, because rtl_tcp has no password
- What must change in your radio tools to use a network dongle

**Session outline**

1. Install Linux on the board from the maker's current instructions
2. Log in over SSH with a key
3. Plug in the dongle and test it on the board
4. Start rtl_tcp, listening only to the board itself
5. Open the SSH tunnel from the PC, and connect ordinary radio software to it
6. Measure the data rate and dropped samples for 10 minutes
7. Point the AI's radio tools at the tunnel
8. Hands-on test

**Key commands**

```text
ssh user@<board-address>
rtl_test -t
rtl_tcp -a 127.0.0.1 -s 2400000
ssh -L 1234:127.0.0.1:1234 user@<board-address>
```

**New terms**

- headless
- SSH tunnel
- rtl_tcp
- sample rate
- megabits per second

**Safety**

- Keep rtl_tcp on 127.0.0.1 and use the tunnel. Listening on all addresses lets anyone on the network control the dongle
- Never write the board's real address on this page

**Hands-on test:** Restart the board. Without touching it, connect from the PC, stream, and repeat the operator test. Then show the stream isn't open to the rest of the network.

**Counts as learned on:** Windows or Linux

**Windows:** AetherLink's page describes USB dongles only, and its code has no network dongle support that we could find. Expect to write that link yourself.
