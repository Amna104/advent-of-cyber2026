# Day 05

## What I did

Today I learned how public files can contain hidden information.

I checked a website and looked for pages that may not appear in normal search results.

First, I opened the website's `robots.txt` file. This file tells search engines which paths are not allowed to scan. It can also reveal useful hidden paths.

```bash
curl http://<target>/robots.txt
```

Then I opened the path shown in the `robots.txt` file. It led to an archive page that was not linked normally.

I found a report on the archive page and downloaded it.

```bash
wget http://<target>/<report-file>
```

After downloading the report, I checked its metadata using `exiftool`.

```bash
exiftool report.pdf
```

## What I found

The report had an `Author` field. This was useful because it showed a username.

The Author name could be used to identify the person who made the document or to find a reused username in other places.

This is an OSINT finding. OSINT means collecting information that is already public.

## What went wrong

I did not need to attack the website. The useful information was already public.

I only needed to:

1. Check `robots.txt`
2. Open a hidden or unlinked path
3. Download the public report
4. Read the metadata

## Useful note

To see only the Author field, I used:

```bash
exiftool -Author report.pdf
```

This is easier than reading the complete metadata output.

## What I learned

- `robots.txt` is public and easy to read.
- The `Disallow` paths in `robots.txt` can reveal pages that are not linked normally.
- Documents can store extra information in their metadata.
- Metadata may show names, usernames, software versions, or other details.
- Simple public files can help with document identification and OSINT.
- We should only use these skills in rooms or systems that we are allowed to test.
