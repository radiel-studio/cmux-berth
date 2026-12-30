# cmux-berth

The words cmux-berth's code, tests and docs use for the parts of cmux and the remote it ties together.

## The remote

**Host**:
The ssh host whose tmux **Sessions** cmux-berth lists and opens, set by `-H`, `CMUX_BERTH_HOST` or the config file's `host` key. There is no default.
_Avoid_: server, box

**Session**:
A tmux session on the **Host**, named `<repo>_<worktree>` for a worktree and `<repo>` for the main checkout.
_Avoid_: terminal, window

**Repo**:
The main repository a **Session** belongs to, found from the git common directory under the session's working directory, so a worktree's session still names its main repo.
_Avoid_: project

## The sidebar

**Row**:
One entry in the cmux sidebar, opened with `cmux ssh`, holding one attached **Session**.
_Avoid_: tab, workspace (cmux's own word for it in its API)

**Short name**:
The title a **Row** gets: the worktree part of the **Session** name, or `main` for the main checkout, or the full session name when it follows no convention.
_Avoid_: label

**Group**:
The sidebar group a **Row** is filed under, one per **Repo**.
_Avoid_: folder, section

**Group key**:
The `cmux-berth:<repo>` key cmux-berth gives each **Group** it creates, so the group is found again after a rename. A group named exactly `<repo>` with no key is adopted instead.

**Placeholder name**:
The `workspace-N` name cmux, or the remote end, gives a **Row** before or after cmux-berth names it.

**Late rename**:
The second and third sends of a new **Row**'s **Short name**, a few seconds apart (`rename_delays`), so a **Placeholder name** pushed back from the remote does not stick.

## Commands

**Picker**:
The fzf list `cmux-berth` opens with no arguments: every **Session** on the **Host**, grouped and coloured by **Repo**.
_Avoid_: menu, chooser

**Plain shell**:
A **Row** opened with `-n` in `~` on the **Host**, outside any **Group** and attached to no **Session**.
