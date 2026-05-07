# clipboard-helper

`clipstash` is a tiny command-line helper for saving reusable clipboard snippets and copying them back later.

## Install

```bash
chmod +x clipstash
cp clipstash ~/bin/clipstash
```

## Usage

```bash
clipstash save email-signature
printf 'thanks,\nCee' | clipstash save signoff
clipstash list
clipstash show signoff
clipstash copy signoff
clipstash search thanks
clipstash delete signoff
```

Snippets are stored outside the repo at:

```text
~/.local/share/clipstash/snippets
```

## Requirements

- `bash`
- One clipboard tool: `wl-copy`/`wl-paste`, `xclip`, or `xsel`
