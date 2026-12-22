# Review and Apply

Every change you make from a settings page or a profile goes through the same window. It shows what
will change, asks you to confirm, applies the changes, and reports the result.

## 1. Review

![The review step lists every setting that will change, with its risk](https://raw.githubusercontent.com/RandyNorthrup/open-the-windows/main/assets/screenshots/apply-review.png)

The app first compares your choices with this PC, so the list shows what would really happen:

| Label | Meaning |
| --- | --- |
| **Will apply** | It will be changed |
| **Already set** | Already in place; nothing to do |
| **Managed by policy** | Your organization controls it, so it is skipped |
| **Not applicable** | It does not apply to this PC |
| **Blocked** | Something it needs is missing, for example another setting it depends on |
| **Refused** | A safety rule forbids it |
| **Conflicts with another entry** | Two of your choices cannot go together. Cancel and untick one of them. |

Tick **Show technical details** to see the id of each setting and the exact registry values,
services, tasks or apps it changes:

![The review step with technical details](https://raw.githubusercontent.com/RandyNorthrup/open-the-windows/main/assets/screenshots/apply-review-details.png)

**Restart File Explorer when done** shows up when a change needs it. Your open folders close; your
apps stay open.

Select **Apply** to go on, or **Cancel** to leave without changing anything.

## 2. Confirm

- **Safe** and **Caution** settings need no extra step. Their side effects are listed with the
  setting.
- **Advanced** settings are listed together in one question. Read them, then confirm.
- **Breaking** settings are asked about one by one. The app says what will stop working, and you
  type the setting's id to go ahead:

![The confirmation for a Breaking setting: it says what will stop working and asks for the setting's id](https://raw.githubusercontent.com/RandyNorthrup/open-the-windows/main/assets/screenshots/confirm-breaking.png)

This is on purpose. A Breaking setting should never be the result of a quick click.

## 3. Apply

The app asks Windows for a restore point (if that is on in **Settings**), writes down the current
value of everything it is about to change, makes each change, and reads it back to check that it
took. If anything fails, everything in the run is put back. Leave the window open until it is done.

## 4. Result

![The result step: seven settings applied, one skipped and one managed by policy](https://raw.githubusercontent.com/RandyNorthrup/open-the-windows/main/assets/screenshots/apply-result.png)

| Label | Meaning |
| --- | --- |
| **Applied** | The setting was changed, checked and recorded |
| **Skipped** | It was already set, so there was nothing to do |
| **Managed** | Your organization controls it, so it was left alone |
| **Refused** | It was not attempted. The line below says why. |
| **Rolled back** | Something in the run failed, so this change was put back |
| **Failed** | It could not be changed. The rest of the run was put back. |

The line at the top says whether you need to restart File Explorer, sign out or restart the PC.

### "Nothing was changed"

The app refuses to start when it would not be safe, and says why:

| Message | What to do |
| --- | --- |
| Windows is waiting for a restart to finish earlier work. | Restart the PC, then try again |
| Changes need administrator rights. | Close the app and start it as an administrator |
| Windows setup is not finished. | Complete it, then try again |
| This PC is in Safe Mode. | Start Windows normally, then try again |

## Changed your mind?

Open [History](History-and-Undo) and undo the run, or just one setting of it. How all of this works
underneath is on [Safety and Reversibility](Safety-and-Reversibility).
