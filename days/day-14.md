# Day 14

## What I did

I tested a stand-in info-stealer tool to see how malware can collect saved login details.

First, I opened the directory where the recovered tool was stored:

```bash
cd <tool-directory>
ls
```

Then I ran the tool. It read browser-saved credentials and showed some passwords in plain text.

The output also contained the flag.

## What I found

Browsers can store passwords for users. If malware runs on that computer, it may be able to read or copy those saved passwords.

The main steps were:

1. Enter the recovered tool directory.
2. Confirm the tool is present with `ls`.
3. Run the stealer.
4. Read its output.
5. Find the browser credentials and flag.

This is important because malware does not always need to break a password. It can steal a password that is already stored on the computer.

## Password manager comparison

I tested a password manager vault using the vault target:

```bash
<tool-name> --target vault
```

A master-password-protected vault should return nothing because the passwords remain locked. The browser storage result may be easier for malware to access.

## Why this is dangerous

- Saved passwords are valuable to attackers.
- One stolen account password can lead to other accounts.
- People often reuse the same password.
- Malware can steal passwords without asking the user.

## How to stay safer

- Use unique passwords for every account.
- Use MFA whenever possible.
- Lock the computer when it is not in use.
- Use a password manager with a strong master password.
- Keep systems and security software updated.
- Do not run unknown programs or open suspicious files.

## What I learned

- Browser-saved passwords are useful, but they can also become an easy target.
- A password manager with a strong master password can provide better protection.
- MFA is important because a stolen password is not always enough for account access.
- The easiest way to reduce damage is to use unique passwords and turn on MFA.

