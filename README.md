# Omlibria

![Omlibria: the library list and the reader](preview.png)

An Omarchy shell plugin that allows you to browse and read eBooks (EPUB),
entirely inside Quickshell.

Works with a Calibre Library folder for cover and title sync.

- **Compact menu**: pressing the bar icon drops a compact list right under
  the button: covers, author, series and reading progress for every EPUB.
- **Reader stays compact**: picking a book reads it in that same small popup.
- **Expand**: the ⤢ button (or `e`) opens the reader in a normal tiled window,
  and back to the popup again. Position carries over.
- **Resume**: pressing the icon after closing reopens on the exact book and
  line you left, even after a font or size change.
- **List or cover grid**: `v` (or the ▦ button) swaps the library between
  the list of cards and a grid of covers. Your place in the library carries
  over either way.
- **Three panel sizes**: small, medium or large, in Settings. The tiled window
  takes its size from your window manager, so this only sets the popup.
- **Settings and About**: `,` (or the ⚙ button) opens panel size, library
  layout, reading typeface and text size, and the library folder, with About
  behind `?`.

No Hyprland bindings are installed. Keys only act while the popup or window
has focus.

## Install

```bash
omarchy plugin add https://github.com/NobleDoodle/omlibria --enable
```

That clones the plugin into
`~/.config/omarchy/plugins/io.github.nobledoodle.omlibria/`, turns it on, and
puts a book icon in your bar. There is no build step, and nothing requires
privileged access. Omarchy adds plugins *disabled* unless you pass `--enable`,
so you can also leave the flag off, read the code first, then run
`omarchy plugin enable io.github.nobledoodle.omlibria`.

**First run:** click the book icon. Omlibria lists any Calibre library it can
find (a folder containing `metadata.db`), or you can type a path.

You can create a library folder with Calibre so that it generates a
`metadata.db` file, but Calibre does not need to be installed to keep using the
plugin.

**Requirements:** Omarchy 4 (developed and tested on 4.0.4) and `python3`
(standard library only, nothing to install).

**Update or remove:**

```bash
omarchy plugin update io.github.nobledoodle.omlibria
omarchy plugin remove io.github.nobledoodle.omlibria
```

**Manual install:** download the repository as a ZIP from GitHub and unpack it
to `~/.config/omarchy/plugins/io.github.nobledoodle.omlibria/` (the folder name
must match the plugin id), then run:

```bash
omarchy-shell shell rescanPlugins
omarchy plugin enable io.github.nobledoodle.omlibria
```

Left-click the bar icon to open or close it; it resumes your book. Right-click
opens the library list even if you were mid-book.

## Keys

Press `?` in either view for the cheat sheet.

| Library | |
|---|---|
| `j` `k` / `↑` `↓` | move (a whole row in the grid) |
| `h` `l` / `←` `→` | previous / next cover, in the grid |
| `g` `G` | first / last |
| `Enter` `Space` | open book (`l` opens it in the list too) |
| `v` | list ↔ cover grid |
| `c` | continue last book |
| `/` | search (`Esc` clears) |
| `s` | cycle sort: recent, title, author, added |
| `r` / `o` | rescan / choose library |
| `,` | settings and about |
| `e` | menu ↔ tiled window |
| `Esc` `q` | close |

| Reading | |
|---|---|
| `Space` `→` `l` `j` `PgDn` | next page (`Shift+Space` `←` `h` `k` `PgUp` back) |
| click a link | follow it (cross-references, footnotes, web links) |
| `u` `Backspace` | back after following a link |
| `]` `[` | next / previous chapter |
| `g` `G` | chapter start / end |
| `t` | table of contents |
| `Tab` `Shift+Tab` | select the next / previous link |
| `Enter` | follow the selected link |
| `+` `−` `0` | font size |
| `f` | serif / sans |
| `,` | settings and about |
| `e` | menu ↔ tiled window |
| `Esc` `b` | back to library |
| `q` | close (resumes here) |

| Settings | |
|---|---|
| `1` `2` `3` | panel size: small, medium, large |
| `v` | library list ↔ cover grid |
| `f` | serif / sans |
| `+` `−` `0` | text size |
| `o` / `r` | change library folder / rescan |
| `?` | about, and back |
| `Esc` `,` | back to where you were |

Pages break on whole lines and turn with a short side-to-side slide; the
mouse wheel and clicking the left or right edge of the page turn pages too.
Clicking anywhere outside the card closes the popup, the bar included.

The footer shows where you are in the whole book: an estimated global page
number and how far through you are. Both come from each chapter's share of
the book's text, so they carry across chapters rather than restarting.

## IPC

For your own bindings or scripts (nothing is bound for you):

```sh
omarchy-shell omlibria toggle | open | close | shelf   # toggle/open drop from the top right
omarchy-shell omlibria expand | collapse | toggleExpanded
omarchy-shell omlibria settings           # settings, over the shelf or the reader
omarchy-shell omlibria next | prev        # turn a page
omarchy-shell omlibria library "/path/to/Calibre Library"
```

## Files

- `~/.local/state/omarchy/settings/omlibria.json`: library, last book,
  per-book position, font size, panel size, library layout.
- `~/.cache/omarchy/omlibria/`: extracted EPUBs and sanitized cover copies,
  safe to delete. Extracted books, with everything kept beside them, are capped
  at 2 GB in all (the books opened longest ago are removed first) and covers
  at 256 MB.

## Limits

Chapters are rendered with Qt rich text, so complex CSS layouts, fixed-layout
EPUBs and embedded fonts are not supported. Links land on the page that
contains their target. DRM-protected
books will not open.

## Security

Omarchy plugins run as unsandboxed code inside `omarchy-shell`, so read what
you install. For Omlibria:

- **Reads** your Calibre library folder (the database is opened read-only) and
  the book you are reading. **Writes** only its own state file and its cache
  (see Files), and the cache is private to your user.
- **No network access.** The only outside action is `xdg-open` on a web link:
  one you click in a book (`http` and `https` only), or one of the three fixed
  addresses in About — this repository, its issue form, and the author's
  coffee page.
- **Books are treated as hostile.** A book's file paths cannot reach outside the
  book, zip and XML bombs are capped, and Calibre's `metadata.db` paths cannot
  climb out of the library. What the reader works out about a book is cached
  beside the extracted copy rather than inside it, and checked field by field
  before it is believed.
- **Images are stripped before they are shown.** A book's PNG, JPEG and GIF
  images *and the library's cover files* are copied into the cache with every
  metadata chunk removed, so no attacker-chosen metadata reaches the renderer's
  decoders; other formats are refused rather than handed to a decoder of their
  own, and a cover that cannot be sanitized is shown as a plain initial.
- **A section has a budget.** The reader lays a whole section out at once on
  the shell's own thread, so one section may hold at most 256 MB of decoded
  images (200 of them, 12 megapixels each), 1.2 million characters, 160,000
  elements and 6,000 table cells; tables nest two deep and anything deeper is
  flattened. Past a limit the section ends with a note saying so. JPEGs with
  more scans than encoders write are refused, and the helper itself runs under
  fixed processor, time and memory limits. Markup is scanned in time
  proportional to its length, so no arrangement of unclosed tags can stall it.
- **Every label renders plain text.** A title, a library path or an error
  message is never sniffed for markup, so nothing a book carries can make the
  shell request a URL.
- The helper is `python3` run with argument lists, never through a shell.
- It registers no Hyprland keybindings and never calls `hyprctl`.

Found a problem? Please open an issue.

## Development

```bash
omarchy plugin validate .        # check the manifest against the shell's rules
python3 tests/test_security.py   # hostile-input tests for the helper
python3 tests/test_qml.py        # source checks for the shell's QML
```

## License

MIT. See [LICENSE](LICENSE).
