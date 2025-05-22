# Notes and design decisions

- I've decided to not have separate staging and commits. If this turns out to be useful in the future it won't be difficult to add. For now though I'm merging the indended `add`, `scan` and `commit` commands into just one `add` command that can directly add files and folders to Photosphere.