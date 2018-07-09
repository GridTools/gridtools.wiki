# Documentation Guidelines

Version 0.1

## Contributing

Each contributor to the documentation should follow the rules listed below

- When submitting a new file or new paragraphs of a file, the contributor should indent and justify the paragraphs as best as it can. Line breaks should be put at a reasonable length.
- Before starting editing the working copy of the documentation should be updated with the version on the main remote repository (the paragraphs there may have been re-indented and/or re-justified and the next PR could be hard to inspect if the work did not start from a fresh copy).
- When modifying an existing paragraph, the paragraph should *not* be re-indented or re-justified. It may look horrible and nasty, but the diffs would show up much better if the other lines of the paragraph are untouched.
- The changes should be submitted as PRs to the branch `Documentation` on the main `eth-cscs` GridTools repositories.
- The editing should follow the rules listed here and the _macros_ listed in the file `defines.md` should be used whenever it is possible.
- Remember to put a new line at the end of a file (C++-like)

Each Editor should follow the tules listed below

- When reviewing a PR, the editor can do the merge and perform all the editorial changes that are required.
- When deciding if re-indentig or re-justifying paragraph the editor should be aware of incoming changes on that same files and paragraphs from other users. If there are not incoming changes foreseen, the re-indentation and re-justification can be done top make the source files more readable.
