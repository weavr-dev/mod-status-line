# Status line

One line below your terminals: how many agents wait for you, work and have finished, and the time. A mod for the [Weavr](https://weavr.dev) app.

![The Weavr window with the status line along the bottom: 2 waiting, 2 working, 2 finished, the button Next, and the time](pictures/overview.png)

The pictures show a made-up shop. “Demo Agent” stands for the coding agent you use.

## What you get

One line along the bottom of the window, below the terminals. It counts the agents of all workspaces:

| Number | What it counts |
| --- | --- |
| **waiting** | Agents that asked something and do not go on without you |
| **working** | Agents that work, or that started something that still runs |
| **finished** | Agents that have finished, and you have not looked at their terminal yet |

At the right end is the time.

![The line from close: 2 waiting, 2 working, 2 finished, and the button Next](pictures/line.png)

When nobody needs you, the line says so and the button is gone:

![The line from close: 0 waiting, 6 working, 0 finished, Nobody waits for you](pictures/calm.png)

By itself it only counts. It opens no terminal and answers nothing. It speaks English and Turkish, as the app does.

The line takes the colours of the app, dark or light, or those of a theme:

![The same line in the light colours of the app](pictures/overview-light.png)

## How to use it

Press **Next**. It opens the terminal that has waited for you the longest; press it again for the one after that. When you have seen all that wait, it goes to those that have finished. It is the same as **Next one that needs you** in the command list (`F1`), which has the keys `Ctrl+Shift+G`.

The cross at the end closes the line. **Show Status line** in the command list brings it back.

## Settings

Press the sign with the two sliders at the end of the line. Weavr has this one for every mod with a panel:

| Setting | At first | What it does |
| --- | --- | --- |
| Where it stands | Bottom | Left, right, top, bottom, or in a window over the terminals. It is made for the bottom and the top |

## What it may do

| Permission | Why |
| --- | --- |
| `terminals` | To count what your agents are doing |

It cannot see what is written in a terminal, and it talks to nobody.

## Install

1. In the Weavr app open **Settings → Mods and themes → Browse** and choose **Status line**.
2. Press **Install**. It is copied to your computer, and nothing changes yet.
3. A window names what it may do. Read it and press **Turn on**.

Without the list it works too: enter `weavr-dev/mod-status-line` at the end of **Installed**.

To take it away, choose **Details** beside it under **Installed**, then **Remove**.

## Change it

Fork this repository and enter the address of your fork in the app. Or change the copy on your computer: **Open the folder** on the same page leads there, and the panel follows what you save. Installing this mod again replaces your changes; the app asks before it does. What a mod can do is in the [guide for authors](https://github.com/weavr-dev/weavr-app/blob/main/docs/mods.md).

## Licence

[Apache-2.0](LICENSE). Copyright 2026 The Weavr authors.
