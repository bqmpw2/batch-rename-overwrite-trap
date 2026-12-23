# Batch Rename Files on Windows, Mac and Linux — Every Method That Works, and the Overwrite Trap Nobody Warns You About

Renaming two hundred photos one at a time takes an afternoon. Renaming them takes about twenty seconds once you know which button your operating system is hiding. Every major OS has a built-in batch rename, and every one of them has a failure mode that can mangle a folder faster than you can hit Ctrl+Z. This guide covers all of it: the built-in tools, the one free download that's actually worth it, the scripts for repeat jobs, and the renumbering trap that silently destroys files on Mac and Linux.

## Pick your method in ten seconds

| You want to… | Fastest way |
| --- | --- |
| Give every file one base name plus a number | Windows: F2 in File Explorer · Mac: Finder → Rename → Format · Linux: select files in GNOME Files or Dolphin, press F2 |
| Replace a word in every name | Windows: PowerRename · Mac: Finder → Replace Text · Linux: the `rename` command |
| Rename by rules: dates, EXIF data, regular expressions, custom numbering | PowerRename on Windows; scripts elsewhere |
| Run the same rename every week | A script: PowerShell, a shell loop, or Python |
| Get renamed copies while originals stay untouched | A browser-based renamer, or just copy the folder first |

One rule applies before any of these: **every new name must be unique.** A pattern without a number or the original name gives all files the same name, and depending on the tool that either stops the job halfway or quietly overwrites files. Decide the pattern first — a base name with a running number like `invoice_001.pdf`, the old name with something appended like `IMG_4821_lisbon.jpg`, or a text swap like `draft` → `final-review`.

## Windows

### File Explorer (already installed, good enough for simple numbering)

1. Open the folder and select your files (Ctrl+A for everything, Ctrl+click to pick).
2. Press **F2**, type a base name such as `holiday`, press **Enter**.
3. Explorer names them `holiday (1).jpg`, `holiday (2).jpg` and so on, keeping every original extension. **Ctrl+Z** undoes the whole batch.

That's it. No preview, no way to control the numbering format, no pattern support. For anything beyond "one name plus numbers," install PowerRename.

### PowerRename (free, from Microsoft) — the one worth installing

PowerRename comes with Microsoft PowerToys. After installing, select files in Explorer, right-click, and choose **Rename with PowerRename**. You get a live preview pane showing original and new names side by side, and you can untick individual files before committing.

What it can do that Explorer can't:

- **Search and replace across all names.** With "Match all occurrences" enabled, `powertoys-powerrename.txt` becomes `supertoys-superrename.txt`; with it off, only the first match changes. Matching is case-insensitive by default, with a case-sensitive toggle when you need it.
- **Apply changes to the filename only, the extension only, or both.** Handy when you want to fix `.jpeg` to `.jpg` without touching anything before the dot.
- **Counters.** The patterns `${}` (a counter starting at zero), `${increment=X}`, `${padding=X}` (leading zeros), and `${start=X}` can be combined and used multiple times in one replace string — proper `001, 002, 003` numbering instead of Explorer's `(1), (2)`.
- **Date and time variables.** Search for `powertoys` and replace with `$MMM-$DD-$YY-powertoys`, and a file created November 2, 2020 becomes `Nov-02-20-powertoys.png`. There are variables for the full year, month names, weekday names, hours, minutes, seconds, even milliseconds.
- **Photo metadata.** Rename a batch of photos from their EXIF/XMP data: `$DATE_TAKEN_YYYY`, `$CAMERA_MAKE`, `$CAMERA_MODEL`, `$ISO`, `$APERTURE`, `$FOCAL`, `$WIDTH`, `$HEIGHT`, GPS coordinates and more. If you've ever wanted a folder sorted into `2023-07-14 Canon 50mm` style names automatically, this is it.
- **Regular expressions.** Toggle "Use Regular Expressions" (and keep "Match all occurrences" on while you're at it). The grammar is ECMAScript, same as JavaScript. Two patterns that earn their keep immediately:
  - Search `(.*).png`, replace `foo_$1.png` — prepends `foo_` to every PNG while leaving other files alone.
  - Search `(\d{2})-(\d{2})-(\d{4})`, replace `$3-$2-$1` — turns `29-03-2020` into `2020-03-29` so names sort chronologically.

  PowerRename uses the standard library by default; enable "Use Boost library" in the PowerToys settings if you need extended features like lookbehind. If regex isn't your thing, Copilot will write one for you from a plain-English description.

Because PowerRename renames through Explorer, **Ctrl+Z in Explorer undoes the entire batch** right afterwards — a safety net most third-party renamers don't have.

### PowerShell (built in, scriptable)

For text replacements across a folder, one line does it:

powershell
Get-ChildItem -File -Filter '*draft*' | Rename-Item -NewName { $_.Name -replace 'draft', 'final' }


Add `-WhatIf` to the end to preview without changing anything — PowerShell prints what it *would* rename. Remove the flag to run it for real. `Rename-Item` refuses to overwrite an existing file, which is good news, but in a long batch it means a few files can fail partway through, so read the red errors before walking away.

## Mac: the Finder dialog most people never find

Select multiple files in Finder — Shift-click, Command-click, or Cmd+A — and the File menu's **Rename** item suddenly grows three dots. That's the batch rename tool, with three modes:

- **Replace Text** swaps matching text in every selected name, with a live example shown at the bottom of the dialog. It works on extensions too: find `.jpeg`, replace with `.jpg`, and files without that extension stay untouched.
- **Add Text** prepends or appends text to the existing names.
- **Format** rebuilds names around your text plus an index, a counter, or a date. **Name and Index** numbers files sequentially and can start anywhere — 101 is a popular choice. **Name and Counter** pads numbers with leading zeros, which Macs don't need for sorting but some TVs reading photos off a USB stick do. **Name and Date** stamps the *current* time on every file, not each file's own date, so all files end up identically named — useful almost only for archiving a mixed folder.

Two Finder tricks worth knowing:

- Leave the custom format field blank in Format mode and Finder keeps each original name, just appending the index or counter to it.
- **Numbering follows the order you selected the files, not the order they're listed.** Command-click files in the sequence you want — first, second, third — then apply Name and Index with a *new* base name (reusing the old name causes conflicts mid-rename). You can use this to manually reorder a folder, not just rename it.

**Cmd+Z immediately afterwards** restores every original name, even across hundreds of files.

The Finder tool is basic, though. For regex, EXIF data, or find-and-replace with preview across thousands of files, you're into Terminal territory or a third-party app.

## Linux: two rename commands and one trap

GNOME Files and KDE Dolphin both open a batch rename dialog when you select several files and press F2. On the command line, a loop with `mv` works everywhere:

bash
for f in *.jpeg; do echo mv -n -- "$f" "${f%.jpeg}.jpg"; done


The `echo` makes it print each command instead of running it — a dry run. Remove `echo` to execute. `-n` means "never overwrite an existing file"; `--` protects filenames that start with dashes.

Most distributions also ship a `rename` command, and here's where Linux bites: there are **two different programs with that name**. Debian and Ubuntu carry the Perl version; Fedora and Arch typically carry the util-linux version. Run `rename --version` to see which you have. Both support dry runs, but they look different:

bash
# Perl rename (Debian/Ubuntu): replace spaces with underscores, preview first
rename -n 's/ /_/g' *

# util-linux rename (Fedora/Arch): needs -v to show the plan
rename -nv IMG_ photo_ *


## The trap: renumbering silently overwrites files

This is the part that turns a five-minute job into a bad evening, and none of the built-in dialogs warn you about it.

Say you renumber `1.txt, 2.txt, 3.txt` to `2.txt, 3.txt, 4.txt`. A simple loop renames `1.txt → 2.txt` first — and on Linux and macOS, a plain `mv` or Python's `os.rename` **overwrites the original 2.txt without a word**. Your data is gone, not moved. Windows fails instead, leaving the folder half-renamed, which is annoying but at least recoverable.

The fix is to rename in two phases: move every file to a temporary name first, then move each one to its final name. Or rename into a new, empty folder. Tools and scripts that do this exist for a reason — if you're writing your own loop, build it in.

A related wrinkle: on Windows and macOS, `Photo.JPG` and `photo.jpg` are the *same* file, so collision checks must ignore case. It also means that on a default macOS disk, a case-only change like `IMG.JPG` → `IMG.jpg` isn't safe with `mv -n` — it sees the target as already existing and skips the file without an error. Do those in two steps through a temporary name.

## Four mistakes that turn a quick job into a bad evening

1. **Hidden extensions.** Windows and macOS hide extensions by default, so `report` and `report.docx` look identical until a rename mangles one of them. Turn them on: File Explorer → View → Show → File name extensions; Finder → Settings → Advanced → Show all filename extensions.
2. **Unexpected order.** Numbering follows the current sort order of the window, or the order a command lists files. Sort by name or date *before* you start, or on a Mac, select in the order you want.
3. **Numbers without leading zeros.** In many programs, `file_10` sorts *before* `file_2`. Use `001, 002, 003` — PowerRename's `${padding=X}` and Finder's Counter mode both handle this.
4. **No way back.** File managers can undo the last rename; scripts usually can't. Preview everything — `-WhatIf` in PowerShell, `-n` for `rename` and `echo` in shell loops — or run the script on copies first. If you want renamed copies with originals untouched, a browser-based renamer runs entirely on your device without uploading files, though it saves results as a ZIP of copies rather than renaming in place.

## If you're shipping your own rename tool

Everything above serves people *using* rename utilities. This last section is for a different reader — the one writing one. A surprising share of the good renaming tools and file utilities out there are one-person software businesses, and the part that trips up indie developers isn't the code; it's getting paid from 190+ countries without drowning in VAT, GST, and sales tax paperwork.

[👉 Creem](https://www.creem.io/affiliate?code=AFFPITIGS8RX) is a merchant of record built for exactly this: it becomes the legal seller on every transaction, calculates, collects, files, and remits sales tax, VAT and GST globally, issues compliant invoices, and handles fraud screening and chargebacks — so you never touch a tax form. Cards, Apple Pay, and Google Pay are supported, buyers pay in their own currency, and there's no separate international card fee.

| Plan | Price | What's included |
| --- | --- | --- |
| Pay as you go | 3.9% + $0.40 per successful transaction, no setup or monthly fees | Global tax handling in 50+ countries, automatic invoicing, subscriptions, usage-based billing and custom meters, built-in affiliate programs, revenue splits, license keys, fraud and chargeback protection, payouts on the 1st and 15th to a bank account or USDC wallet |
| Custom pricing | Negotiated lower transaction rates | For higher volume; adds dedicated payments support and card issuing |

Honest math, since headline rates mislead. Creem's own calculator puts a seller doing $50,000/month at $50 average order value at $235 in monthly fees — versus $300 at Paddle (5% + $0.50), $400 at Lemon Squeezy (7% + $0.50), and $500 at Gumroad (10%), at the rates those platforms list for international card subscriptions. Know the costs beyond the transaction fee too: bank payouts carry their own fee, currently 7 USD/EUR or 1% of the amount, whichever is higher — negligible once individual payouts pass $700, worth modeling if you're withdrawing small amounts twice a month.

And to be fair to the obvious alternative: Stripe charges 2.9% + $0.30, less per transaction than Creem. But Stripe is a payment processor, not a merchant of record — taxes, compliance, and filings stay your problem, usually patched together with third-party tools. If you sell only domestically and already have tax handled, Stripe is the cheaper path. If you're selling a utility to customers in dozens of countries from day one, the flat rate that includes all of it is usually the better deal.

Full disclosure, since I'd rather you hear it from me: the link above is my referral link. If you sign up through it, I earn a commission from Creem and it costs you nothing extra — your rate is the rate on their pricing page either way. Check the current numbers there yourself before committing; what's written here reflects Creem's published pricing as of December 2026.
