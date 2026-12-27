# first-click

**Your app makes sense to you. That's the problem.**

You built it, so you know where everything is. Everyone else opens it, looks for two seconds, and clicks the wrong thing. Then they ask you, or they leave.

`first-click` is a skill for AI coding agents. It finds where people will get lost in your app, and fixes it.

![Someone looks for an invoice, clicks three wrong things and gives up. After /first-click they find it with one click.](assets/demo.gif)

## Install

One command. It finds the AI agents on your computer (Claude Code, Codex, Cursor and others) and adds the skill to them:

```sh
npx skills add marwanvx/first-click -g
```

Or paste this to your AI agent:

```text
Install the skill from https://github.com/marwanvx/first-click for me, then tell me how to use it.
```

## Use it

<table>
<tr><th width="50%">Fix one thing</th><th width="50%">Scan the whole app</th></tr>
<tr><td>

```text
/first-click nobody finds the export button
```

You know where people get lost. Say it like you'd say it to a friend.

</td><td>

```text
/first-click scan
```

You don't know where they get lost. It checks every screen and tells you what to fix first.

</td></tr>
</table>

No `/` commands in your agent? Say it in words: *"use the first-click skill to scan my whole app"*.

**Best results:** let your agent open the running app, or give it screenshots. From code alone it can miss what people really see.

### What you get back

```text
First click right: 14 of 20

Wish                  They clicked   Why                             Fix
Download an invoice   Workspace      "Manage" doesn't say invoices   Manage → Billing and invoices
Cancel my plan        Settings       Buried under Billing > More     Move it up to Billing
Invite a teammate     Help           No item mentions people         Workspace → Team

Fix these three first.
```

Say yes, and it makes the changes and tests again.

## What it fixes

| People say | What is usually wrong |
|---|---|
| "Where do I change that?" | It's named after your code, not after what they want |
| "I clicked it, but it opened something else" | Another button sounds more right than the right one |
| "I didn't know it could do that" | It's buried three pages deep |
| "Is it on or off?" | The screen doesn't say |
| "I went back and gave up" | A wrong click leads to a dead end |

Works on websites, apps, dashboards, settings, onboarding, docs and command-line tools.

## How it works

1. **It lists what people come to do,** in their words, not yours: "cancel my plan", not "manage subscription".
2. **It asks a stranger.** A fresh AI that has never seen your code gets your screen and one wish: *what do you click first?*
3. **It finds out why** the wrong thing looked right.
4. **It makes the smallest fix.** A better name, order or place. Not a redesign. Old links and shortcuts keep working.
5. **It asks another stranger,** to make sure it worked and nothing else broke.

A full scan changes nothing until you say yes.

Want to be sure? Give 3 to 5 people one wish each, don't help, and watch only their first click.

## Update or remove

```sh
npx skills update first-click -g
npx skills remove first-click -g
```

## Licence

Apache 2.0
