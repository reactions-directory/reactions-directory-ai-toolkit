# Releasing this plugin

For maintainers. This file is only on `main`.

## Two branches

| Branch | Who reads it | What is different |
|---|---|---|
| `main` | Cursor and Grok Build, Codex, Antigravity, Gemini CLI, Claude Code installs from GitHub, and everyone else | The full plugin, with logos |
| `claude` | Claude's plugin directory only | Only the files Claude uses: its manifest and icon, the server settings, the skills, the changelog, the licence and its own README |

Skills, server settings and versions are the same on both. Claude's README is
written in `.github/claude-readme.md` on `main`; Claude shows it as the
listing's description.

**Why:** Claude's directory refuses a new plugin that has any image besides its
icon, or text with install steps, commands, or names of settings files or images.
The other apps need their logo, their manifest and those setup steps, so one set
of files cannot suit both.

**Never edit `claude` by hand, and never merge it into `main`.** After every push
to `main`, the workflow in `workflows/validate-plugin.yml` checks the plugin and
then rebuilds `claude` from it. If a check fails, `claude` stays as it was.

## Each release

1. Change the files on `main`. Raise the version in every manifest and add an
   entry to `CHANGELOG.md`; the workflow fails if they differ. If skills or
   sign-in changed, update both `README.md` and `.github/claude-readme.md`.
2. Push `main`. In the Actions tab, wait for both jobs to pass: `validate` and
   `claude-branch`.
3. **Claude:** on the plugin's page, select **Check for new commits**. Otherwise
   it finds the commit at its next scheduled check. Publish the version if it
   does not publish by itself.
4. **ChatGPT and Codex:** build a new ZIP from `main` and upload it in the OpenAI
   dashboard. Its `mcp.json` needs OpenAI's sign-in settings, which are kept out
   of this repository because Claude's directory refuses them.
5. **Other apps** read `main`, so there is no separate branch to update.

## If something goes wrong

- **Claude reports an image again:** check that **Settings**, **Tracked branch or
  tag** on the plugin's page still says `claude`.
- **`claude-branch` fails and names a file:** a skill, the changelog or
  `claude-readme.md` has wording that Claude refuses. The error shows the word.
  Reword it on `main`.
- **Claude refuses wording that the job let through:** fix it on `main`, and add
  the word to `REFUSED` in the workflow. Claude does not publish its full list.
- **`claude-branch` cannot push:** the job needs write access to the repository's
  contents, and `claude` must not be protected against it.
- **A new app needs its own file or logo:** add it on `main`. Files that are not
  on the job's list never reach `claude`.
- **Claude accepts the plugin with only an icon, and you want to add images:**
  the directory treats added images in an update as a change to review.
