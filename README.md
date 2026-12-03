# chriha.de

A single static page (`index.html`), deployed to GitHub Pages via `.github/workflows/pages-deploy.yml`.

## Colors

Uses [Catppuccin](https://catppuccin.com/palette), following the system setting (`prefers-color-scheme`):

- **Light:** Latte
- **Dark:** Mocha

All colors are CSS custom properties in `index.html`. Use only Catppuccin palette colors.

## Terminal

After the intro (`neofetch`, `ls ~/projects`), the last prompt is a real input. Click or tap the terminal to type.

**Keys:** `↑`/`↓` history · `Tab` completes commands and project names · `Ctrl+C` cancels the line · `Ctrl+L` clears the screen

**Listed in `help`:**

| Command | What it does |
| --- | --- |
| `neofetch` (`about`) | Prints the about block again |
| `ls` (`ls ~/projects`, `dir`) | Lists the projects |
| `open <project>` | Opens the project on GitHub |
| `contact` (`social`) | GitHub and Twitter links |
| `history` | Commands typed so far |
| `clear` | Clears the terminal |

**Easter eggs (spoilers):**

| Command | Output |
| --- | --- |
| `gude`, `hi`, `hello`, `hey`, `hallo`, `moin` | "Gude!" with the Frankfurt translation |
| `grie soss`, `gruene sosse`, `grüne soße` | The seven Grüne Soße herbs |
| `ls -a`, `ll` | Shows the hidden files `.ebbelwoi` and `.plans` |
| `cat .ebbelwoi`, `ebbelwoi`, `apfelwein` | An ASCII Bembel. Prost! |
| `cat .plans` | The agent-era plan |
| `cat` | A cat |
| `claude`, `ai`, `ask` | A fake agent run |
| `coffee`, `tea`, `make coffee` | 418 I'm a teapot |
| `git push --force` | A different answer on Fridays |
| `git blame` | It was the AI |
| `sudo …` | Not in the sudoers file |
| `sudo make me a sandwich`, `make me a sandwich` | xkcd 149 |
| `rm -rf …` | The terminal shakes |
| `vim`, `vi`, `nvim`, `emacs`, `nano` | Editor jokes |
| `:q`, `:q!`, `:wq`, `:x` | You're not in vim |
| `cowsay <text>` | A cow says it |
| `whoami`, `pwd`, `date`, `uptime`, `echo <text>` | Shell classics, with a twist |
| `weather` | Frankfurt weather, accurately |
| `cd …`, `man`, `make`, `ping`, `42`, `xyzzy`, `exit`, `logout`, `quit` | Small jokes |
| Konami code (`↑ ↑ ↓ ↓ ← → ← → b a`) | Toggles party mode |

The DevTools console also has a short message.

To add a command, add an entry to the `commands` object in the `<script>` of `index.html`. Each entry gets the text after the command name as `args` and prints output with `out(html, cls)`. Escape user input with `esc()`. Aliases are set in the `Object.assign(commands, …)` block below it.
