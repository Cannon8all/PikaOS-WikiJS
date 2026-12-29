---
title: "How to Verify ISO Integrity Using MD5 or SHA-256"
description: "- Go to the official PikaOS download page."
published: true
date: 2026-12-29T05:00:00.000Z
tags:
editor: markdown
dateCreated: 2026-12-29T05:00:00.000Z
---

## Step 1: Get the MD5 or SHA-256 hash

- Go to the official PikaOS download page.

- Click the MD5 or SHA-256 link.

- A new tab will open with the full checksum

## Step 2: Generate the MD5 or SHA-256 from your ISO

- Open your terminal application.

- Navigate to your download folder or the folder that has the downloaded PikaOS ISO:

cd ~/Downloads

### Run the MD5 command followed by your exact ISO filename:

md5

md5sum filename.iso

SHA-256

sha256sum filename.iso

## Step 3: Compare the Checksums

- Compare the string of characters from your terminal with the text obtained in Step 2.

- If the two strings match exactly, your download is successful and uncorrupted.

- If they do not match, delete the file and download the ISO again.

⚠️ Warning: Never install an ISO where the checksums do not match. This indicates a corrupted download or a compromised file.
<!-- wiki-sync -->
