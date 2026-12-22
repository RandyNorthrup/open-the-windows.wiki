# History and Undo

History lists every change this app and the `otw` command line made, newest first. From here you can
undo one setting, a whole run, or everything.

**When to use it:** when something stopped working after you applied changes, when you changed your
mind, or when you want to know what was done to a PC and when.

![The History page: runs grouped by day on the left, the settings of the selected run on the right](https://raw.githubusercontent.com/RandyNorthrup/open-the-windows/main/assets/screenshots/history.png)

## Undo something

| I want to undo… | Do this |
| --- | --- |
| **one setting** | Select the run, select the setting on the right, then **Undo setting…** The rest of the run stays. |
| **a whole run** | Select the run, then **Undo run…** |
| **everything** | Select **Undo everything…** Every run that is not undone yet is undone, newest first. |

You are asked to confirm each time. The app puts back the exact values that were there before, and
the undo is itself recorded in History.

**Not sure which setting caused a problem?** Undo the newest run first. If that fixes it, apply the
settings again in smaller groups until you find the one.

### What cannot be undone

- **Removed apps.** Windows has no undo for removing one. The setting says how to get the app back,
  usually from the Microsoft Store.
- **A run whose record was changed or damaged.** The app never replays a record it cannot trust.

If only part of a run could be put back, the message says how many settings were undone and why the
rest were not.

### Why an undo can be refused

| Reason | What to do |
| --- | --- |
| It was already undone | Nothing |
| A later run changed the same settings | Undo the later run first |
| The run did not finish (a crash or power loss) | Nothing. The next apply or undo settles it first. |

## Reading the list

| Mark | Meaning |
| --- | --- |
| ✓ icon | A run that changed settings |
| ↶ icon and **Undo** | A run that undid an earlier one. It cannot be undone itself; apply the settings again instead. |
| **Undone** | A later run undid some or all of this one |
| **Completed** | Every change was made and checked |
| **Rolled back** | Something failed, so everything the run changed was put back |
| **Failed** | The run failed and could not be fully put back. The record shows what is left. |
| **Journal does not verify**, **Journal unreadable** | The record failed its integrity check, so it is never used for an undo |

Runs from the desktop app are named after the page or profile (*Privacy settings*, *Home profile*).
Runs of a single setting carry its title. Pausing updates and turning startup apps on or off show up
here too.

The records are in `%ProgramData%\OpenTheWindows\journal`. They stay when you uninstall the app.

## On the command line

```powershell
otw history
otw revert last
otw revert <run-id> --entry <id>
otw revert --all
```

See the [Command-Line Reference](Command-Line-Reference) for every option, and
[Safety and Reversibility](Safety-and-Reversibility#revert) for the checks behind an undo.
