# Gallery Filename Mapper

A [Stash](https://github.com/stashapp/stash) UI plugin that matches a regular expression against gallery filenames (or folder names) and maps the captured text to gallery metadata fields, including **custom fields**. Each mapping can post-process the captured text with a secondary regex before it is saved. Everything is previewed before it is written.

This is the gallery counterpart of [Scene Filename Mapper](https://github.com/DrWigglesWeinerWagon/stashapp-FilenameMapper) and works the same way.

Version: **0.1.1**

## Features

- Adds a **Filename Mapper** button to the Galleries list toolbar (appended to the toolbar, with a floating button as a last resort).
- Works on the galleries currently loaded on the page, or only on the ticked galleries if any are selected.
- Handles both **zip galleries** and **folder galleries**. Match against:
  - the name without extension (for folder galleries, the folder name as is),
  - the name with extension,
  - the full path,
  - the parent folder name,
  - the gallery's current title (useful for galleries that have no file or folder).
- Named groups (`(?<title>…)`) and numbered groups.
- Any number of **mappings**, each with:
  - a **Source** template combining captured groups and literal text (`$<y>-$<m>-$<d>`),
  - a **Target** field,
  - an optional **secondary regex** (find, replace with, flags) applied to the source text before saving.
- Targets: Title, Studio Code, Details, Photographer, Date, URL(s), Studio, Performers, Tags, and any **custom field** (free-text name; created on first save).
- Studios, performers and tags are matched by name or alias (case-insensitive). Missing ones are skipped, or created if you tick the option.
- Dates may be `YYYY`, `YYYY-MM` or `YYYY-MM-DD`. Anything else is flagged and skipped.
- Preview shows, per gallery, the matched text and a before/after diff, plus a list of names that did not match.
- Remembers your last pattern, mappings and options, and keeps the **last 10 filename regexes** in a *Recent regexes* dropdown.
- Built-in **How to build a regex** popup with a cheat sheet and ready-to-use example patterns.
- Hover tooltips on the flag letters.

## Requirements

- A recent Stash release with plugin UI support.
- Only the fields used by your mappings are requested from the server. If a field does not exist on galleries in your Stash version (for example **Studio Code** on a version without gallery codes), the preview shows the server's error and nothing is written.
- The **URL(s)** target uses the gallery `urls` list.
- The **Custom field** target needs a Stash version that supports custom fields on galleries. If it is not supported, the preview says so and writes nothing.
- Partial dates (`YYYY`, `YYYY-MM`) require a Stash version that stores them. If the server rejects a value, that gallery is listed as failed after Apply and the rest are unaffected.
- A modern browser (named groups and lookbehind are used by the example patterns).

## Installation

**From a plugin source:** in Stash, go to **Settings → Plugins → Available Plugins → Add Source** and add the source URL that lists this plugin, then install it from the list.

**Manually:**

1. Find your Stash config directory and its `plugins` folder (create it if needed). For Docker, this is inside the volume mounted as `/root/.stash` (or your configured config path).
2. Copy these three files into a folder such as `plugins/galleryFilenameMapper/`:
   - `galleryFilenameMapper.yml`
   - `galleryFilenameMapper.js`
   - `galleryFilenameMapper.css`
3. In Stash, go to **Settings → Plugins** and click **Reload Plugins**.
4. Hard-refresh the browser (Ctrl+Shift+R).

## Usage

1. Go to **Galleries** and (optionally) tick the galleries to process.
2. Click **Filename Mapper**.
3. Choose what to **Match against** and enter the **Filename regex**. Use the **How to build a regex** button for help, or **Recent regexes…** to reuse an earlier pattern.
4. Add one or more **mappings**: a Source template, a Target, and optionally a secondary regex.
5. Choose the options (see below) and click **Preview**.
6. Check the diff and the unmatched list, then click **Apply to N galleries**. Use **Reload page** afterwards to see the new values.

> There is no undo. Take a backup of your Stash database before processing many galleries.

### Source templates and replacement syntax

The same syntax is used in the Source field and in the secondary "Replace with" field.

| Token | Meaning |
| --- | --- |
| `$<name>` | Named capture group |
| `$1` … `$99` | Numbered capture group |
| `$0` or `$&` | Whole match |
| `$$` | A literal `$` |
| `\U` … `\E` | Upper-case until `\E` |
| `\L` … `\E` | Lower-case until `\E` |
| `\u` / `\l` | Upper-case / lower-case the next character |
| `\\` | A literal backslash |

### Secondary regex

If *Secondary find* is filled in, it is applied to the Source text with the given flags (for example `g` to replace every match) and the *Replace with* template before the value is saved. An empty replacement deletes the matches. Typical uses:

- turn dots or underscores into spaces: find `[._]`, replace with one space, flags `g`
- change a date format: find `(\d{2})\.(\d{2})\.(\d{4})`, replace `$3-$2-$1`
- Title Case a value: find `\p{L}[\p{L}\p{N}']*`, replace `\u\L$&`, flags `gu`

### Lists (URLs, performers, tags)

The text is split with the **Split on** regex (default `\s*,\s*`) and each item is **added** to the gallery's existing values. Existing values are never removed.

### Options

| Option | Effect |
| --- | --- |
| Only fill empty fields | Never overwrite a value the gallery already has (single-value fields, studio and custom fields). |
| Create studios, performers and tags that don't exist yet | Missing names are created at Apply time. Otherwise they are skipped and shown in the preview. |
| Only the N selected galleries | Shown when galleries are ticked; limits the run to those galleries. |

A mapping that produces an empty value is ignored, so it never blanks a field.

### Flags

The filename regex offers `i` (ignore case), `u` (Unicode mode, enables `\p{L}`) and `s` (dot matches newline). Hover over a flag for a reminder. Secondary regex flags are typed in directly (`g`, `i`, `m`, `s`, `u`).

## Worked example

Folder or zip name (without extension): `[Jane Roe] Beach Day (2024-05-17)`

Filename regex:

```
^\[(?<photographer>[^\]]+)\]\s*(?<title>.+?)\s*\((?<date>\d{4}-\d{2}-\d{2})\)$
```

| Source | Target |
| --- | --- |
| `$<photographer>` | Photographer |
| `$<title>` | Title |
| `$<date>` | Date |

Result: photographer *Jane Roe*, title *Beach Day*, date *2024-05-17*.

More examples, including year-only and year-month names, are built into the **How to build a regex** popup, each with a **Use this regex** button.

## Limitations

- Only the galleries **loaded on the current page** are processed.
- For zip galleries only the **first file** is used. Galleries with neither a file nor a folder can only be matched against their current title.
- Image-level metadata is out of scope; this plugin only edits galleries.
- The regex engine is the browser's (JavaScript), so Perl/PCRE-only features are not available.
- Saved patterns, mappings and the recent-regex list are kept in your browser's local storage, so they are per browser and not shared between devices.
- Each gallery is fetched and updated with its own request, so large batches take a moment.
- The toolbar selectors can change between Stash releases. If the button floats at the bottom right, adjust the `ANCHORS` list at the top of the JS file.

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| Button does not appear | Reload plugins and hard-refresh. Make sure you are on the Galleries list page. Check the browser console for errors. |
| Nothing matches | Open **Show unmatched** in the preview to see the exact text being matched, and check the **Match against** setting (folder galleries have no extension to strip). |
| "Cannot query field …" | Your Stash version does not have that field on galleries. Remove the mapping to it. |
| "Custom fields not supported" | Your Stash version does not expose custom fields on galleries. |
| Performers or tags skipped as "not found" | Tick the create option, or create them in Stash first. Names are matched exactly (case-insensitive) against names and aliases. |
| Date skipped as invalid | Dates must be `YYYY`, `YYYY-MM` or `YYYY-MM-DD`. Use a secondary regex to reformat. |

## Changelog

- **0.1.1**: Guard against the script being run twice.
- **0.1.0**: Initial version, based on Scene Filename Mapper 0.2.0 and adapted for galleries.

## License

Released under the MIT License.
