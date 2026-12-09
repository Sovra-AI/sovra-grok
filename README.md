# Sovra Grok plugin

An official [Sovra](https://github.com/Sovra-AI/SovraHarness) plugin that lets
**Grok**, xAI's coding helper (Grok Build), do the coding in your Sovra
projects.

Install it with one click, press **Set up Grok** and **Sign in**, then choose
Grok under **More → Who does the coding** in any Code project. Sovra's own
helper stays, and you can switch between them project by project.

## What you get

Everything on Sovra's Code page works the same with Grok doing the coding:

- Every step, change and plan shows in the conversation, with your files beside it.
- **Ask first**, **Edits allowed**, **Plan only** and **Auto** decide what may happen
  without asking. Grok is told to ask before each change, and Sovra's own
  rules answer for you, so the same approval cards appear.
- **Stop** stops it. **Undo** puts your files back as the request found them.
- It can search what Sovra remembers about you and your work.
- Grok's own model choices appear under **More**.

## What you need

- A Grok plan that includes Grok Build, or a key from xAI's console. You sign in with xAI yourself, in
  xAI's own program. Sovra never sees or stores your password or key.
- Sovra with the **Who does the coding** choice under **More** in Code.

## Use it

1. In Sovra, open **Plugins → Made by Sovra** and press **Install** on **Grok**.
2. Press **Set up Grok**. Sovra installs what is missing; each step asks first.
3. Press **Sign in** and sign in with xAI in the browser window that opens.
4. Open **Code**, open a project, press **More** and choose **Grok** under
   **Who does the coding**.

## Skills

| Skill | What it is for |
| --- | --- |
| Set up Grok as my coding helper | Installs xAI's program, signs you in, shows where to choose it |
| Sign in to Grok | Signs in with a plan, or shows how to use a key; switches account |
| Check Grok is ready to code | Finds what is wrong when a request fails, and what each message means |
| Code with Grok | How to choose it, and what is the same and different when it codes |
| Remove Grok from this computer | Stops using it, signs out, or removes xAI's program |

## How it works

This plugin is instructions only: plain-English skills that Sovra's helper follows, with
every command shown on an approval card. It contains no code and starts nothing itself.

Sovra talks to Grok over the open
[Agent Client Protocol](https://agentclientprotocol.com). The command Sovra starts is
part of Sovra, not of this plugin (`grok agent stdio`), so a change to this repository can never
make Sovra run a different program.

xAI's terms decide what a Grok plan may be used for. You sign in to xAI's own program yourself; Sovra never receives or stores the sign-in.

Grok and Grok Build belong to xAI. This plugin is made by the Sovra team and
is not affiliated with or endorsed by xAI.

## Check a change

The **Check plugin** workflow runs Sovra's own import rules on every push, so what
Sovra would add from this repository is known before anyone installs it.

## Licence

[MIT](LICENSE).
