# Day 04 - Practical Record

## Objective

Practice locating application files and reviewing system and application information during an authorized investigation.

## Environment

- Target application directory: `/var/www/ecto1`
- Reviewed file: `call-ecto1.sh`
- Pager: `less`

## Practical Steps

### 1. Navigate to the application

Moved to `/var/www/ecto1`, listed the directory contents, and opened `call-ecto1.sh` for review.

```bash
cd /var/www/ecto1
ls
less call-ecto1.sh
```

**Finding:** Source review is useful for understanding application behavior and identifying relevant logic or configuration.

### 2. Check the host baseline

Checked the home directory and notes, then identified the hostname and basic operating-system, memory, and disk information.

```bash
cd ~
ls
cat notes.txt
hostname
cat /etc/os-release
free -h
df -h
```

**Finding:** A quick baseline of host identity and resources provides context for the rest of the investigation.

### 3. Correct a navigation error

The directory was initially written as `ectol` instead of `ecto1`.

```bash
cd /var/www/ectol
cd ectol
```

Both attempts failed. The directory name was then corrected.

```bash
cd /var/www/ecto1
```

**Finding:** Typing and reviewing paths carefully prevents wasted commands and makes unexpected output easier to identify.

## Pager Search Tip

To open a file directly at a matching value or flag pattern:

```bash
less +/THM{ call-ecto1.sh
```

Use `/` while viewing the file to search again, and press `n` to move to the next match.

## Evidence and Findings

- The application is located under `/var/www/ecto1`.
- `call-ecto1.sh` was available for source review.
- Host identity and resource information were captured as a baseline.
- A filename/typo issue was identified and corrected.

## Lessons Learned

- Establish host and resource context before investigating deeper.
- Verify directory names carefully before running navigation commands.
- Read application source and configuration to understand behavior.
- Record the command, result, and interpretation instead of only the command itself.

## Redaction and Safety

This record does not include passwords, private keys, or other sensitive values. Any screenshots or command output added later should also be checked for credentials and personal information.
