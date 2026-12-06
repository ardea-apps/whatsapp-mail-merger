# WhatsApp Mail Merge

**Ardea Apps | Version 1.0**

A standalone, browser-based application for composing personalized WhatsApp messages and sending them individually to a list of recipients. No WhatsApp Business account, API key, subscription or backend is required.

## Installation

1. Extract the ZIP package.
2. Create a folder named `whatsapp-mail-merger` in your GitHub Pages repository.
3. Upload `index.html`, `whatsapp-mail-merge-v1.0.html`, `README.md` and `icon.png` to that folder.
4. Commit the files and allow GitHub Pages to publish the site.
5. Open https://apps.garcez.net/whatsapp-mail-merger/ once deployed.

Alternatively, open `index.html` directly in a browser. For consistent local storage, use the same browser and URL each time. On an iPhone, open the published URL in Safari, tap Share, then Add to Home Screen. The included `icon.png` is used for the Home Screen icon and browser favicon. If you previously added the old version, remove that Home Screen shortcut and add the published URL again if the icon does not refresh.

## How to use

### 1. Prepare and import recipients

Create a CSV file using Excel, LibreOffice Calc or another spreadsheet application. Use these column headers:

```csv
FirstName,LastName,Phone
John,Smith,+12125550123
Maria,Silva,+12125550124
Robert,Jones,+12125550125
```

- `FirstName` and `Phone` are required; `LastName` is optional.
- Use international phone numbers, including the country calling code (for example, `+1` for the US or `+55` for Brazil).
- Format the phone column as text before entering numbers so the spreadsheet preserves the plus sign and digits.
- For ten-digit local numbers without an international prefix, the application adds the configured default calling code (initially `1`). For international contacts, always use the full international number.
- Save as CSV, preferably UTF-8. Comma-separated and semicolon-separated files are supported.

In **1. Recipients**, select **Import CSV** and choose the file. Alternatively, use **Download sample CSV** as a starting point, or expand **Add a recipient manually**.

Imports append new recipients to the existing list. Duplicate normalized telephone numbers are skipped; existing contacts are not updated. Review any import errors and correct the affected rows. Use **Clear recipients** if you intend to replace the entire list.

### 2. Compose and preview a message

In **2. Compose message**, enter a template such as:

```text
Hi {{FirstName}},

I wanted to share a quick update about our community sailing initiative in Sunset Park.

Thank you for your support!
Nelson
```

Supported merge fields:

| Field | Replacement |
| --- | --- |
| `{{FirstName}}` | Recipient's first name |
| `{{LastName}}` | Recipient's last name (blank if omitted) |

Use the **Insert first name** and **Insert last name** buttons to insert these fields at the cursor. Select a recipient under **Preview recipient** to check the personalized message before sending. Line breaks, emoji and WhatsApp text formatting can be included in the template.

### 3. Send personalized messages

1. In **3. Send messages**, press **Open next unsent** (or **Open WhatsApp** beside a specific recipient).
2. The application opens WhatsApp with that recipient's number and personalized message prefilled.
3. Review the recipient and message in WhatsApp, then press **Send** manually.
4. Return to WhatsApp Mail Merge. Check the name shown under **Awaiting confirmation**. Press **Mark Sent & Open Next** only after sending in WhatsApp. This records the last opened recipient as sent and immediately opens the next unsent recipient.
5. Repeat. For the last recipient, or to stop without opening another conversation, press **Mark Sent Only**.

If you have not sent the current message, use **Reopen current recipient** instead. Individual **Mark sent**, **Undo sent** and **Open WhatsApp** controls remain available in the recipient list. The combined button is disabled when no other unsent recipient remains.

On a computer, WhatsApp may prompt you to open WhatsApp Web or the desktop application. Sign in or link your device if required. On a phone, follow the prompt to open WhatsApp. If nothing opens, check browser pop-up permissions and whether WhatsApp is available.

The progress bar shows manually recorded sent and unsent counts. Use **Show recipients** to filter the list. **Undo sent** reverses an incorrect marking; **Remove** deletes an individual recipient.

**Important:** Opening WhatsApp does not send a message or mark it as sent automatically. The application cannot verify sending, delivery, reading or whether a telephone number has an active WhatsApp account. Always confirm the send yourself before marking a recipient as sent.

### 4. Back up or transfer your work

In **4. Backup**:

- **Export JSON** saves recipients, message template, country calling code and sending status. Keep this file securely.
- **Restore JSON backup** imports a previously exported backup. Confirming restoration replaces the current data rather than merging it.
- **Export status CSV** creates a spreadsheet-compatible report with names, numbers and manually recorded sending statuses. It is a report, not a complete backup.

Data is automatically saved locally in the browser. It does not synchronize between browsers or devices. Export a JSON backup to transfer a campaign to another device or before clearing browser data.

### 5. Start another campaign

Export a backup of the completed campaign first. To reuse the same recipients, press **Reset sent status** and replace the message template. To use a different list, press **Clear recipients**, import the new CSV and compose the new message. Clearing recipients does not erase the message template.

The application maintains one active recipient list and message template at a time. Changing a template does not automatically reset sending statuses.

## Privacy and responsible use

Contacts, messages and statuses are stored in the browser's local storage, not uploaded to GitHub or an application server. Opening a recipient's conversation passes that recipient's telephone number and personalized message to WhatsApp via a `wa.me` link. Backups and CSV reports contain personal information; do not commit them to a public repository or share them indiscriminately.

The application URL is not access-controlled merely because it is omitted from a public homepage. Do not embed personal contact information in the HTML source.

Only contact people who reasonably expect your messages, respect requests not to receive further messages, and follow WhatsApp's applicable terms and messaging policies. This is an individual messaging aid, not an automated bulk-sending service.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| CSV rejected | Confirm the required headers, names and international phone numbers. |
| Recipient missing | Review import errors and skipped duplicates. |
| Name not substituted | Use the supported merge field spelling and double braces. |
| WhatsApp does not open | Check pop-up permissions, app installation and WhatsApp Web sign-in. |
| Next recipient is unchanged | Use Mark Sent & Open Next after sending, or Mark Sent Only to finish. |
| Data missing on another device | Restore your JSON backup; local storage does not synchronize. |

## Release files

- `index.html` — current deployment file
- `whatsapp-mail-merge-v1.0.html` — identical versioned release file
- `README.md` — installation and usage documentation
- `icon.png` — 512 × 512 browser and iPhone Home Screen icon

## Version history

**v1.0** — Initial release: CSV import, manual recipient entry, duplicate detection, first and last name merge fields, personalized preview, WhatsApp conversation launching, manual sending status tracking, combined Mark Sent & Open Next workflow, custom icon, local storage, JSON backup and restoration, and CSV status export.

Live WhatsApp integration and the iPhone workflow should be verified with a small test list before a full campaign.
