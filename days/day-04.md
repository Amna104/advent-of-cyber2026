# Day 04

## What I did

I navigated to the application directory and opened `call-ecto1.sh` in a pager.

I also checked the host's basic information so I could understand the environment before continuing the investigation.

```bash
cd /var/www/ecto1
ls
less call-ecto1.sh
```

After that, I moved to the home directory and checked the notes file, hostname, operating system, memory, and disk usage.

```bash
cd ~
ls
cat notes.txt
hostname
cat /etc/os-release
free -h
df -h
```

## What went wrong

I typed the directory name as `ectol` instead of `ecto1`, so my first attempts to enter the application directory did not work.

```bash
cd /var/www/ectol
cd ectol
```

I fixed the mistake and used the correct directory name:

```bash
cd /var/www/ecto1
```

## What I found

- The application is in `/var/www/ecto1`.
- `call-ecto1.sh` is the script I reviewed.
- Source review helps show how the application works and what logic or configuration may be important.
- Checking the hostname, distribution, memory, and disk usage gave me a basic picture of the host.

## Useful pager tip

I can jump directly to the flag pattern by using:

```bash
less +/THM{ call-ecto1.sh
```

Inside `less`, `/` starts another search and `n` moves to the next result.

## What I learned

- Check the path carefully before pressing Enter.
- A basic host check is useful before starting a deeper investigation.
- Reading source and configuration can reveal important behavior.
- It is important to record both successful steps and mistakes.
- A pager can search for text while the file is open.
