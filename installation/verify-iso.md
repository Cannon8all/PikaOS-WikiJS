# Verify the PikaOS ISO {#verify-the-pikaos-iso}

**Check that your downloaded ISO is complete and uncorrupted before writing it to USB.** This page covers getting the published checksum, generating the local one, and comparing the two. For why this matters, see [Why Verify the ISO?](/installation/prepare-usb#why-verify-the-iso).

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

<div class="fault-head">

<span style="background:#ffde34; color:#16181d; border-radius:6px; padding:3px 8px; font-weight:800; font-size:13px; line-height:1; text-align:center;">Step 1</span>
## Get the MD5 or SHA-256 hash {#step-1-get-the-published-md5-checksum}

</div>

1. Go to the [official PikaOS download page](https://pika-os.com/#editions)
2. Click the **MD5** or **SHA-256** link
3. A new tab opens with the full checksum

![The MD5 and SHA-256 links on the download page](/changeisotomd5edit.png)

*Expected result:* A single line with the hash string: 32 characters for MD5, 64 characters for SHA-256

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

<div class="fault-head">

<span style="background:#ffde34; color:#16181d; border-radius:6px; padding:3px 8px; font-weight:800; font-size:13px; line-height:1; text-align:center;">Step 2</span>
## Generate the MD5 or SHA-256 from your ISO {#step-2-generate-local-md5-hash}

</div>

Open your terminal application and navigate to your download folder, or the folder that has the downloaded PikaOS ISO:

```bash
cd ~/Downloads
```

Run the MD5 command followed by your exact ISO filename:

```bash
md5sum filename.iso
```

Or, for SHA-256:

```bash
sha256sum filename.iso
```

![Running md5sum in the terminal](/checkmd5.png)

*Expected output:* one line with the hash and the filename, for example:

```text
a1b2c3d4e5f6789012345678901234  filename.iso
```

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

<div class="fault-head">

<span style="background:#ffde34; color:#16181d; border-radius:6px; padding:3px 8px; font-weight:800; font-size:13px; line-height:1; text-align:center;">Step 3</span>
## Compare the checksums {#step-3-compare-checksums}

</div>

Compare the string of characters from your terminal with the text obtained in Step 1.

![Comparing the checksums side by side](/comparemd5.png)

| Result         | Action Required                                                |
|:--------------:|:-------------------------------------------------------------- |
| **Match**      | Download is successful and uncorrupted. Proceed to USB creation |
| **Mismatch**   | Delete the file and download the ISO again from the official source |

> **Warning:** Never install an ISO where the checksums do not match. This indicates a corrupted download or a compromised file. Do not proceed until you have a verified download.

</div>
