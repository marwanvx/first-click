---
name: first-click
description: Finds where people will click the wrong thing in any interface, and fixes the names, order and places so they recognise what they need. Works on apps, websites, settings, dashboards, onboarding, mobile screens, command-line tools and docs. Use when the user says people get lost, cannot find something, click the wrong place or keep asking where things are; asks to make an interface clear, intuitive, easy to find or "like people think"; mentions mental model, information scent, findability, navigation or menu structure; or is naming or arranging pages, menus, buttons or commands. Not for colours, visual style or accessibility audits.
license: Apache-2.0
metadata:
  author: marwanvx
  version: "1.0.0"
---

# First click

People do not read an interface. They arrive with a wish in their own words, look for the closest match, and click it. If the first click is wrong, the design is wrong, not the person.

Example: someone wants to **download an invoice**. The menu says Workspace, Resources, Manage, Preferences. Invoices are under **Manage**. Every word is correct, and nobody finds them.

## Two ways to run it

**One problem** (`/first-click nobody finds the export button`): test that wish, and the few others that share its screens.

**Full scan** (`/first-click scan`, "scan my whole app", or no problem given): 
1. List every screen a person can reach, and how they get there. Say which ones you could not see.
2. Collect 15 to 30 wishes that cover all of them. Put what people do most, and what costs them most when it fails (paying, cancelling, deleting, getting help), first.
3. Run steps 2 to 4 of the method on all wishes, always from the place where people really start. Use a few readers in parallel, each with its own wishes.
4. Look across screens for the same thing with two names, one subject in two places, and pages nobody's wish leads to.
5. Report before changing anything: the score, then the failures ranked by how many people they hit and how badly. Recommend the first three to fix.

Fix in small groups and test again after each. Do not rearrange a whole app in one go.

## The method

Do the steps in order. Do not start by renaming things.

### 1. Collect the wishes
Write 8 to 15 things people come here to do, **in the words they would say before seeing the interface**: "make the text bigger", not "adjust subtitle size". Take them from support messages, issues, reviews, search logs and the user's own stories first. Mark the ones you made up as guesses.

Never use the interface's own words in a wish unless people really say them. If the button says "Workspace" and the wish says "change my workspace", the test proves nothing.

### 2. See what they see
Look at the running interface or its screenshots. If you can only read the code, say so. For each screen write down only what is visible, top to bottom: headings, labels, values, buttons, icons. Include what appears late, is hidden until something else is done, or needs scrolling or hovering.

### 3. Test the first click, cold
You know the code, so you cannot judge this fairly. Use a fresh reader:
- **With subagents:** start one that gets only the visible words of the first screen and the wishes, in mixed order. It must not see the code, the right answers or your opinion. Ask for each wish: what would you click first, what else tempted you, how sure are you? Show **one screen at a time**: a reader that has seen the next screen already knows the answers. Send the next screen only after it chose, also when it chose wrong.
- **Without subagents:** for each wish, list every visible item that shares a word or meaning with it. More than one good match, or none, is a failure.

A wish passes only if the first click is right **and** no rival was named that leads elsewhere. An AI reads every word; a person in a hurry does not, so what is only a rival for the reader is often the first click of a person. A real person who went wrong always outranks a reader who did not.

### 4. Name the cause
| Cause | Sign | Usual fix |
|---|---|---|
| **Our word, not theirs** | The label names a part of the system | Use the word from the wish |
| **False match** | A wrong item fits the wish better than the right one | Fix the wrong item first: say what it acts on |
| **Bare verb** | "Change", "Manage", "Edit", "Open" alone | Add the thing: "Change plan" |
| **Buried** | The thing people want most is inside something else | Move it up, straight to the action |
| **Split** | One subject in two places | Bring it together, or link the second place to the first |
| **Mixed** | One page holds unrelated things ("Security and theme") | Separate them by wish |
| **Late or missing** | It appears only after loading or another step | Keep it visible, say what it waits for |
| **No way back** | A wrong click ends in a dead end | Link to the place they probably wanted |
| **Silent state** | You must open it to know how it is set | Show the current choice beside the name |

### 5. Fix with the least change
Prefer, in this order: rename, reorder, move, add a link, and only then restructure. Do not add a search box, tour, tooltip or help text to excuse a bad name. Keep the look and the familiar conventions of the platform.

People who already use it have learned the old places. For a move, keep old links, commands and shortcuts working, and say in the release notes where things went.

Before editing, show the user the wishes, the failures and the proposed changes in one table, unless they already asked you to go ahead.

### 6. Test again
Repeat step 3 on the new version with a **new** cold reader and the same wishes. Fixing one wish often breaks another: every wish that passed before must still pass. Then use the real interface and follow each path to the end.

## Rules for names
1. Use the word people have in mind before they arrive.
2. Name the result or the thing, not the technology.
3. Two items that could answer the same wish need names that tell them apart.
4. One thing has one name everywhere: menu, page title, docs, error messages.
5. If a name needs an explanation, look for a better name first.
6. Judge a name in each language it is shown in. A good word may not translate.

## Other kinds of interface
The first click is whatever people try first.
- **Command line:** the first command or flag they type, and the first line of `--help` they stop at. A wrong guess should answer "did you mean".
- **Website:** the first link on the home page, or the search result that brings them.
- **Docs:** the first heading they jump to.
- **Phone:** the first tab or icon. An icon without a word is a guess.
- **API:** the first name they search or autocomplete.

## What to report
1. How many wishes passed the first click, before and after.
2. One table: wish, where people went, cause, fix.
3. What you did not test.

Say plainly that a cold reader is an AI, not a person. It finds clear mistakes cheaply; it does not prove that people will succeed. For that, offer the user this test:

> Ask 3 to 5 people who have never seen it. Give each one wish, in their words. Do not help, point or explain. Watch only the first click. If one goes wrong, change the interface, not the instructions.
