# Copying and Verifying Files

## Check the Mounted Filesystems

```bash
# Check usage and filesystem types for mounted filesystems.
df -hT
```

| Option | Purpose |
| --- | --- |
| `-h` | Displays sizes in human-readable units, such as KB, MB, or GB. |
| `-T` | Adds the filesystem type column, such as `ext4`, `xfs`, or `cifs`. |

## List Active tmux Sessions

```bash
# List active tmux sessions.
tmux ls
```

## Inspect an Active tmux Session

```bash
# Show the current command and pane process ID in the rclone session.
tmux list-panes -t rclone_copy \
    -F 'window=#{window_index}.#{pane_index} command=#{pane_current_command} pane_pid=#{pane_pid}'
```

| Option | Purpose |
| --- | --- |
| `-t rclone_copy` | Selects the tmux session named `rclone_copy`. |
| `-F '...'` | Sets the output format. The placeholders show the window and pane indexes, current command, and pane process ID. |

```bash
# Display the current screen and recent output from the rclone session.
tmux capture-pane -pt rclone_copy
```

| Option | Purpose |
| --- | --- |
| `-p` | Prints the captured pane contents to standard output instead of placing it in tmux's paste buffer. |
| `-t rclone_copy` | Captures the pane from the tmux session named `rclone_copy`. |

## Start a tmux Session for a Long-Running Copy

Use tmux if the scan or copy may take a long time or the SSH connection may disconnect.

```bash
# Start a named tmux session for the rclone commands below.
tmux new -s rclone_copy
```

| Option | Purpose |
| --- | --- |
| `-s rclone_copy` | Creates a new tmux session and assigns it the name `rclone_copy`. |

Run the preview and copy commands below inside the tmux session. Detach with `Ctrl+B`, then `D`.

## Preview the Copy with rclone

```bash
# Preview missing files WITHOUT copying them and log the results.
source="/mnt/mfl"
destination="/mnt/scfs/dataplatform/datamarts/MFL"

rclone copy "$source/" "$destination/" \
    --include "**/Run Data/**" \
    --ignore-existing \
    --ignore-case \
    --dry-run \
    --transfers 1 \
    --checkers 2 \
    --max-backlog 1000 \
    --progress \
    --stats 10s \
    --log-level INFO \
    --log-file "$HOME/rclone_copy_11_27.log"
```

| Option | Purpose |
| --- | --- |
| `--include "**/Run Data/**"` | Includes only paths matching this pattern; files outside directories named `Run Data` are ignored. |
| `--ignore-existing` | Skips destination files that already exist instead of comparing or replacing them. |
| `--ignore-case` | Makes matching case-insensitive during include/exclude filtering. |
| `--dry-run` | Displays the operations rclone would perform without copying or deleting files. |
| `--transfers 1` | Limits the copy to one file transfer at a time. |
| `--checkers 2` | Uses two threads to compare source and destination files. |
| `--max-backlog 1000` | Limits the queued file-checking backlog to 1000 entries. |
| `--progress` | Shows live transfer progress while rclone runs. |
| `--stats 10s` | Refreshes the transfer statistics every 10 seconds. |
| `--log-level INFO` | Records informational messages and warnings to the log. |
| `--log-file "$HOME/rclone_copy_11_27.log"` | Writes rclone's log messages to this file. |

## Report Missing Files

```bash
# Set the source and destination paths for the missing-file report.
source="/mnt/mfl"
destination="/mnt/scfs/dataplatform/datamarts/MFL"

# Find missing files, write readable sizes to one report, and print their total.
find "$source" -type f -printf '%s\t%P\0' |
while IFS= read -r -d '' entry; do
    size="${entry%%$'\t'*}"
    file="${entry#*$'\t'}"

    if [ ! -e "$destination/$file" ]; then
        printf '%s\t%s\n' "$size" "$file"
    fi
done | numfmt --field=1 --to=iec-i --suffix=B \
    > "$HOME/missing_files.txt"

# Count the missing files listed in the human-readable report.
wc -l "$HOME/missing_files.txt"
```

| Option | Purpose |
| --- | --- |
| `-type f` | Restricts `find` results to regular files. |
| `-printf '%s\t%P\0'` | Prints each file's byte size and relative path, separated by a tab and ending in a null byte for safe piping. |
| `--field=1` | Applies `numfmt` formatting to the first field, which contains each file size. |
| `--to=iec-i` | Converts sizes to IEC units such as KiB, MiB, or GiB. |
| `--suffix=B` | Appends `B` to the formatted size, producing values such as `1MiB`. |
| `-l` | Counts and displays the number of lines in the report. |

## Copy Missing Files with rclone

```bash
# Copy files that are not already at the destination with limited bandwidth.
source="/mnt/mfl"
destination="/mnt/scfs/dataplatform/datamarts/MFL"

rclone copy $source/ $destination/ \
    --include "**/Run Data/**" \
    --ignore-existing \
    --ignore-case \
    --transfers 2 \
    --checkers 2 \
    --buffer-size 8M \
    --max-backlog 1000 \
    --multi-thread-streams 0 \
    --bwlimit 25M \
    --retries 3 \
    --create-empty-src-dirs \
    --progress \
    --stats 10s \
    --log-level INFO \
    --log-file "$HOME/rclone_copy.log"
```

| Option | Purpose |
| --- | --- |
| `--include "**/Run Data/**"` | Includes only paths matching this pattern; files outside directories named `Run Data` are ignored. |
| `--ignore-existing` | Skips destination files that already exist. |
| `--ignore-case` | Makes include/exclude filtering case-insensitive. |
| `--transfers 2` | Allows up to two file transfers to run concurrently. |
| `--checkers 2` | Uses two threads to compare source and destination files. |
| `--buffer-size 8M` | Sets the memory buffer used for each transfer to 8 MiB. |
| `--max-backlog 1000` | Limits the queued file-checking backlog to 1000 entries. |
| `--multi-thread-streams 0` | Disables rclone's per-file multi-threaded streaming. |
| `--bwlimit 25M` | Limits transfer bandwidth to approximately 25 MiB per second. |
| `--retries 3` | Retries a failed operation up to three times. |
| `--create-empty-src-dirs` | Creates matching empty source directories at the destination. |
| `--progress` | Shows live transfer progress while rclone runs. |
| `--stats 10s` | Refreshes transfer statistics every 10 seconds. |
| `--log-level INFO` | Records informational messages and warnings to the log. |
| `--log-file "$HOME/rclone_copy.log"` | Writes rclone's log messages to this file. |

## Check for Files Still Missing

```bash
# Preview files that are still absent without copying or replacing anything.
rsync -rnhhh \
    --ignore-existing \
    --out-format="%l %n" \
    --stats \
    "$source/" "$destination/" \
    > "$HOME/missing_files.txt"
```

| Option | Purpose |
| --- | --- |
| `-r` | Recurses into subdirectories. |
| `-n` | Performs a dry run and reports changes without copying files. |
| `-h` | Requests human-readable output; repeated here to increase human-readability for file sizes. |
| `--ignore-existing` | Skips files that already exist at the destination. |
| `--out-format="%l %n"` | Formats each reported item as its size (`%l`) followed by its relative name (`%n`). |
| `--stats` | Adds summary statistics about transferred data and file counts. |

```bash
# Reattach to the named tmux session after detaching.
tmux attach -t rclone_copy
```

| Option | Purpose |
| --- | --- |
| `-t rclone_copy` | Reattaches to the tmux session named `rclone_copy`. |

## Remove the tmux Session When Complete

Run this after the copy and verification commands have finished.

```bash
# Close the completed tmux session.
tmux kill-session -t rclone_copy
```

| Option | Purpose |
| --- | --- |
| `-t rclone_copy` | Terminates the tmux session named `rclone_copy`. |
