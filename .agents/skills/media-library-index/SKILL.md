---
name: media-library-index
description: The index Constructive Media reads to find a library of voices, sounds and faces by its name. Use when asked to "list a library", "add my library to the index", "find a sound library", "why can't media library add find it", "keep an index of our own", or when changing media-index.json.
compatibility: Python 3.9+ for the check; Constructive Media (`media`) to search and to check a library before listing it
metadata:
  author: constructive-io
  version: "0.1.0"
---

# The library index

One file, `media-index.json`, lists libraries and where each one is. The
engine reads it when no other index is named.

```sh
media library search                 # every library listed
media library search weather sounds  # those with every word in them
media library add foley              # add one by its name
```

## The rule that comes first

**Never list a voice without consent, and never list what not everybody can
fetch.** Before adding a library, read its `media-library.json`: every voice
says whose it is and by what right. A private library is not listed.

## List a library

1. Clone it and run `media library check FOLDER`. It must say `ok`.
2. Add an object to `libraries` in `media-index.json`, in the order of names:

   ```json
   {
     "name": "lighthouse",
     "source": "harbour-office/lighthouse-voices",
     "summary": "The keepers of the light, and the weather they keep it in.",
     "license": "CC-BY-4.0",
     "holds": ["voices", "banks"],
     "tags": ["weather", "sea"]
   }
   ```

   `name` is what the library calls itself. `source` is `owner/name` or an
   address that starts `https://`, `ssh://` or `git@`, never a path. `holds`
   is any of `voices`, `banks`, `faces`.
3. Add the same row to the table in `README.md`.
4. Run `python3 scripts/check.py`. It must print `ok`.

Nothing but the index lives here: no sounds, no clips, no pictures.

## An index of your own

A folder or a repository with a `media-index.json` is an index. Name it first
and it is read first; this is how a team finds its private libraries by name:

```sh
export CONSTRUCTIVE_MEDIA_LIBRARY_INDEX=~/indexes/ours,constructive-io/media-engine-libraries
```

An index says where a library is and nothing more. The engine checks each
library when it is added, and a project pins commits in `media-libraries.json`.

## Before you say it is done

- `python3 scripts/check.py` printed `ok`, and `media library check` did for
  every library you added. Say which you ran.
- The file and the README's table list the same libraries, in the same order.

## Related skills

| Skill | Where | For |
| --- | --- | --- |
| `voice-library` | [media-engine-boilerplates](https://github.com/constructive-io/media-engine-boilerplates) | making a library to list |
| `constructive-media` | [media-engine](https://github.com/constructive-io/media-engine) | the engine and `media library` |
