# RadReport — User manual

RadReport is made for radiologists who receive studies by email. It collects the images clinics send
you, keeps a list of the studies you still have to report, shows the images beside the report, lets
you write from complete templates, signs and stamps the report as a PDF, and helps you send it back
to the clinic, with or without connecting your email.

Everything stays on your own computer. Nothing is uploaded anywhere.

**Contents**

0. Installing RadReport
1. Start in five minutes
2. The first start
3. The screen at a glance
4. Clinics: the key to easy sending
5. Receiving studies
6. The worklist
7. Viewing images
8. The patient's details
9. Writing the report
10. Checking and signing
11. Sending the report back
12. Settings and appearance
13. Licence and buying
14. Your data and backups
15. Keyboard shortcuts
16. Questions and answers

---

## 0. Installing RadReport

1. **Download** `RadReport_Setup_v….exe` from the RadReport download page,
   **https://github.com/kazimradfar/RadReport/releases/latest** (always the newest version).
2. **Double-click** the file you downloaded.
3. **Windows shows a blue warning: "Windows protected your PC".** This is normal for RadReport. Windows
   shows it for programs from small independent developers that have not paid for a commercial digital
   signature. It does not mean anything is wrong with the program. You need two clicks, only once:
   1. click **More info**,
   2. click **Run anyway**.

![The two clicks past the Windows warning (illustration)](images/install_warning.png)

4. The installer opens and first shows the **licence agreement**: read it, choose **I accept the agreement**
   and press **Next**. Press **Next** a few times more and **Install**. No administrator password is needed;
   RadReport installs for your own Windows account. Tick **Create a desktop icon** if you like.
5. Start RadReport from the Start menu or the desktop icon. The welcome window appears (chapter 2).

**Only download RadReport from the official download page**, github.com/kazimradfar/RadReport
(or a link the author sent you). Each version on
that page lists a "SHA-256" checksum; people who want to can compare it with the downloaded file
(in PowerShell: `Get-FileHash RadReport_Setup_v….exe`).

**Updating**: download the newer installer and run it. Your studies, reports, settings and licence stay as
they are.

---

## 1. Start in five minutes

1. **Open RadReport.** The welcome window asks for your name and licence number (they appear on every
   signed report) and how studies reach you. Choose **From my Downloads folder** if you are not sure:
   nothing else to set up.
2. **Add your clinics.** Click **Clinics** in the left column, then **Add clinic**: type the clinic's
   name and the email address it sends studies from. Do this once for every clinic. This is what makes
   sending reports back quick and safe (chapter 4).
3. **Receive a study.** Download a study from the clinic's email as you do today, or let RadReport
   fetch it if you connected your email. It appears in the **worklist** in **bold**.
4. **Open it** with a double-click. The images are on the left, the report on the right.
5. **Choose a template** with **Ctrl+T**, for example *Normal – CT chest*. Change only what is abnormal.
6. **Sign** with **Sign** (or **Ctrl+Shift+S**). The signed PDF, with your signature and stamp, is saved.
7. **Send** with **Send to clinic…**: RadReport opens the clinic's email (or sends it for you if your
   email is connected). Check the patient and the clinic, and send.

That is the whole daily routine: **open → template → sign → send**, then **Ctrl+N** for the next study.

---

## 2. The first start

First, RadReport shows the **licence agreement and medical disclaimer** once, with its most important
points at the top. Tick **I have read and accept the licence agreement** and press **Accept** (Decline closes
RadReport). You can read it again any time: **Settings → Licence → About RadReport → Licence agreement**.

In short: RadReport is a reporting tool, not a certified medical device, and it does not diagnose. You are
responsible for every report you sign and send. Patient data stays on your computer, and backing it up is up
to you.

Then the welcome window opens. It takes about two minutes.

1. **Welcome**: the prices are shown here. Every feature is free for 30 days.
2. **Your profile**: your name, specialty, licence or registration number and practice name. Name and
   licence number are needed before you can sign. You can add your **signature** and **stamp** now or
   later (a scan or phone photo; a PNG with a transparent background looks best).
3. **How studies reach you**: three choices. You can change this later in **Settings → Receiving studies**.

![How studies reach you](images/first_start.png)

| Choice | Best for | What you do |
|---|---|---|
| **From my Downloads folder** (recommended) | Doctors who do not want to connect their email | Keep using Gmail as today. Download the study; it appears in RadReport by itself. |
| **Connect my email** | Fully automatic work | Create an *app password* once. RadReport fetches new studies and sends reports back for you. |
| **From a separate folder** | Shared computers, special setups | Save attachments into *Documents\RadReport Inbox* yourself. |

---

## 3. The screen at a glance

![The worklist](images/worklist.png)

- **Left column**: **Worklist** (your studies), **Clinics**, **Templates**, **Settings**, **Help** (this
  manual) and **About**. The left column hides while a study is open, so the images have more room.
- **Top bar**: your name and the **trial / licence** button (click it to buy or enter a licence key).
- **The window title** shows the patient of the open study, so you always see whose study you are reporting.
- **Colours**: by default RadReport looks like Windows (light or dark, like your taskbar). You can choose
  other colours in **Settings → Report design → App colours**. The image area is always dark, for reading.

---

## 4. Clinics: the key to easy sending

A **clinic** in RadReport is a name, a colour and the email address(es) that clinic sends studies from.
Adding your clinics takes a minute each and pays off every day:

- **The worklist shows the clinic's name and colour** instead of an email address, so you see at a
  glance where each study came from.
- **"All clinics" filter**: show only one clinic's studies, for example when a clinic calls about its patients.
- **Sending back becomes one tap**, in both ways of working:
  - *Email connected*: the **Send** window has a button for each clinic. One tap fills in the right address.
  - *Email not connected*: RadReport opens the clinic's own email in your browser, and you just press
    **Reply** (chapter 11).
- **Wrong-clinic warning**: if a report is about to go to a *different* clinic than the one the study came
  from, RadReport shows a red **WRONG CLINIC?** warning before anything is sent.
- **Clinic addresses are trusted for receiving**: when your email is connected, studies from these addresses
  are imported automatically.

![Clinics](images/clinics.png)

### Adding a clinic

1. Click **Clinics** in the left column.
2. Press **Add clinic**.
3. Type the **clinic name**, for example *Sultani Radiology*.
4. Pick a **colour**.
5. Type its **email addresses**, one per line:
   - a full address, such as `reception@sultaniradiology.example`, or
   - `@sultaniradiology.example` for **everyone** at that clinic.
6. Press **Save clinic**.

Each address can belong to one clinic only. A full address wins over an `@clinic.com` entry, so you can
put one person of a large hospital in a clinic of its own.

### Faster: from the worklist

- **Right-click a study → Name this clinic…** takes the sender's address for you. Type a name and save.
- Studies that did **not** come by email (Downloads or a folder) have no sender address.
  **Right-click → Set clinic** tells RadReport which clinic they belong to. The report then goes back to
  the right clinic, and the wrong-clinic warning protects it too.

---

## 5. Receiving studies

### From the Downloads folder (no email connection)

Choose **Take studies from Downloads** in **Settings → Receiving studies** (or on the first start).

- Keep using your email as today. When you **download** a study (ZIP, RAR, 7-Zip, DICOM, pictures or a
  folder), it appears in the worklist by itself, with a Windows notification.
- RadReport only looks at downloads made **after** you turned this on, and only at files that can be
  studies. Your own documents, photos and installers are left alone.
- A download with **DICOM** images is added at once.
- A download with **only pictures** (JPEG/PNG) could be your own photo, so it is not added by itself. A bar
  above the worklist says so: press **Review**, then **Add to worklist** or **Not a study**.
- Nothing in Downloads is ever moved, renamed or deleted.

### By connecting your email

**Settings → Receiving studies → Connect email…**

1. Type your email address. RadReport finds the server settings itself (Gmail, Google Workspace,
   Yahoo, iCloud, Zoho, Yandex, AOL, GMX, Mail.ru and many others).
2. Follow the short steps shown for your provider to create an **app password**. For Gmail: open the
   app password page, type "RadReport", press Create and copy the 16-letter password. Your normal password
   is never used. The app password is kept in the Windows Credential Manager, never in RadReport's files.
3. Press **Connect**. RadReport checks receiving and sending, then saves. If something is wrong, it says
   what, in plain words.

Only emails from your **clinics** (chapter 4) and approved senders are imported. RadReport only *reads*
your mailbox: it never deletes, moves or marks emails as read. It checks every few minutes; **F5** checks now.

**Outlook, Hotmail and Live addresses** cannot be connected yet (Microsoft no longer allows programs to sign
in with a password). Use the Downloads folder instead; it works with every email service.

### From a folder, or one study by hand

- **Settings → Receiving studies → Use another folder…** watches a folder of your choice.
- The **Import…** button above the worklist adds one file or folder (for example from a USB stick or CD).

### What happens on import

- Each email, download, file or folder becomes **one study** in the worklist.
- DICOM, JPEG and PNG are recognised by their content, also inside **ZIP, RAR and 7-Zip** files, in
  sub-folders and in archives inside archives. RAR and 7-Zip use the unpacking built into Windows 11.
- RadReport tells you when an archive cannot be used, and why: **password-protected**, **one part of a split
  archive** (`study.part1.rar`, `part2`…: put all parts together, open the first with WinRAR and import the
  folder), or **does not end properly** (part of the file is missing: ask the clinic to send it again).
- **Received files are never changed or deleted.** They are stored read-only.
- **Possible duplicate**: if some or all images were received before, the study is marked and the warning says
  which earlier study has the same images. Nothing is merged or deleted; you decide.
- **Urgent**: words like "urgent" or "stat" in the email mark the study urgent. Add words in your language in
  **Settings → Receiving studies → Mailbox details (advanced)…**.
- Files RadReport could not use are listed in **Settings → Receiving studies → Files that were not imported…**.

---

## 6. The worklist

- By default it shows the studies **to report**, newest first. **Signed**, **Sent** and **All** show the others.
- **Search** by patient name or ID. **All clinics** shows one clinic's studies only.
- Studies you have **not opened yet** are **bold** with a blue dot, like unread email.
- **Status**: New, Draft, Signed, Sent. **Alerts**: urgent, possible duplicate, check warning.
- **Double-click** (or **Enter**) opens a study. **Ctrl+N** opens the next study to report.
- **Right-click** a study: name its clinic, set its clinic.

---

## 7. Viewing images

![A study: images on the left, report on the right](images/study.png)

**Tools** (top of the image area): **W/L** (brightness and contrast: drag left/right and up/down),
**Pan**, **Zoom**, **Measure** (distance in mm) and **Reset**.

**Moving through the slices**

- **Mouse wheel** or **arrow keys**: next slice (wheel down) or previous slice (wheel up).
- **Slice bar** under each image: drag it to move through hundreds of slices at once.
- **▶ Play** under each image runs through the whole series and starts again; **Space** plays or pauses.

**CT and MRI in three views**

- Axial CT and MRI series open in **3 views**: as acquired (axial) on the left, **coronal** and **sagittal**
  on the right. Coloured lines show where the views cut each other.
- **Double-click** a point to show it in all three views.
- **Right-click a view → Enlarge Coronal** (or Sagittal, Axial): that view fills the space of all three.
  **Back to 3 views** (toolbar), right-click again, or **Esc** returns.
- **1 view / 3 views** switches between one large image and the three views.

![An enlarged coronal view](images/enlarged_view.png)

**Other**

- Studies with several series: choose them in the list at the top right ("CT · Series 1 · 121 images").
- Pictures from one folder (for example a CT saved as one JPEG per slice) open as one stack you can scroll.
- The **divider** between images and report can be dragged. RadReport remembers where you left it.
- **Esc** returns to the worklist; **Next study** opens the next one to report.

---

## 8. The patient's details

The patient's **name and ID** are always shown above the images, and in the window title.

- **DICOM** studies take the details from the images.
- **Pictures (JPEG/PNG)** carry no patient details. RadReport suggests a name from the email and file names.
  **Edit details…** lets you type the name, ID, birth date, sex, study date, examination and body part, as
  often as you like. Nothing is mandatory; only a report **without a patient name** cannot be signed.
- **Correcting a DICOM study** (something typed wrongly at the scanner): **Edit details…** shows what the images
  say beside each change. The received images are never changed. A corrected name or ID is confirmed once more
  at signing.
- **Several patients in one email**: **Split by patient…** makes one study per patient. Nothing is lost.

---

## 9. Writing the report

The report is on the right: **clinical information** (optional), **findings** and **impression**.

- **Templates (Ctrl+T)**: templates for this study's modality and body part come first. The 16 built-in
  **"Normal – …"** templates are complete normal reports (chest X-ray, ultrasound abdomen, kidneys, pelvis,
  thyroid, breast, mammography, CT head, sinuses, chest, abdomen-pelvis, MRI brain, lumbar spine, knee, and
  more). Change only what is abnormal and sign.
- **Your own templates**: **Templates** in the left column. Add, edit, delete, export and import. In your own
  templates, `[[like this]]` marks something to fill in: signing waits until it is replaced.
- **Phrase shortcuts**: type a short word and press Space or Tab to insert a whole sentence
  (**Settings → Report design → Phrase shortcuts…**).
- **Right to left**: tick the box for Persian, Arabic or other right-to-left report text.
- The draft **saves automatically** while you type.
- **Preview** (**Ctrl+P**) shows the PDF inside RadReport, marked "DRAFT – NOT SIGNED".

---

## 10. Checking and signing

**Check (F7)** lists everything before signing:

- **Please fix before signing**: for example an empty impression, a template mark `[[…]]` left in the
  text, a patient name missing, or a report header that does not match the images.
- **Still to confirm**: things you only need to look at, such as a possible duplicate, the patient name and
  ID of pictures, or a left/right word that does not match the side recorded in the DICOM images.

**Sign (Ctrl+Shift+S)** shows the patient one last time. After signing:

- The PDF, with your signature and stamp, is saved and **cannot be changed**.
- The report is **locked**. To correct it, use **Add addendum…**: the addendum is dated, signed and added
  below the original in a **new PDF version** (v2, v3…). Earlier versions are kept.
- **Open PDF** opens the newest version.

---

## 11. Sending the report back

Press **Send to clinic…** (**Ctrl+Shift+E**). What happens depends on whether your email is connected.
In both cases nothing is sent without your final check of the **patient**, the **clinic** and the **attachment**.

### A. Your email is connected: RadReport sends it

![Sending with a connected email](images/send_email.png)

1. The window shows the **patient** in large letters and **To clinic: …** in the clinic's colour.
2. **To**: for a study that came by email, the clinic's address is already there (the reply goes into the same
   email conversation). Otherwise tap the **clinic button** under the address: one tap fills in the right
   address. Recent addresses are offered too.
3. Check the **attachment** (press **View** to see the exact PDF).
4. Red warnings appear if the address is not the one the images came from, belongs to a **different clinic**,
   or already received this version.
5. Tick **"I checked the patient, the recipient and the attachment"** and press **Send** (or **Ctrl+Enter**).

RadReport sends only the PDF you signed. If the file was changed on disk, it refuses.
**Reply from my mailbox instead…** switches to way B.

### B. Your email is not connected: you send it from your own mailbox

![Sending the report yourself](images/send_yourself.png)

1. The first time, RadReport asks **where you read your email**: your address, Gmail / Yahoo / Outlook, the
   browser you use (Chrome, Edge…), and for Gmail **which account** if you have several (**Check it** opens
   that inbox so you can see it is the right one). This is asked once; change it in
   **Settings → Receiving studies → Where I read my email…**.
2. Press **Open the clinic's email**. Your mailbox opens in your browser, already showing the email the study
   came in (Gmail finds it by the attachment's name). RadReport's main window steps aside, so only your browser
   and the small report window are on the screen.
3. In your mailbox, press **Reply**.
4. **Drag the report** from the small window into your reply. The file is named after the patient, for example
   `Hekmatullah - ID 01 - CT CHEST - RR-000005.pdf`, so you can see that it is the right one.
5. Press **Send** in your mailbox.
6. Back in RadReport: tick **"I attached this report to my reply and sent it"** and press **Mark as sent**.
   RadReport comes back, and the study moves to **Sent**.

Also in this window: **Save a copy…**, **Open folder** and **Copy file**, for any other way of sending.
For Outlook.com and other mailboxes, the attachment's name is copied: paste it into your mailbox's search box.

**Why clinics matter here**: with the clinic named, the window says **Reply to Sultani Radiology** in the clinic's
colour, so you always know where the report must go, even for studies that came from Downloads.

---

## 12. Settings and appearance

Click **Settings** in the left column. Each page shows how things are now, with buttons to change them.

![Settings](images/settings_design.png)

- **My profile & stamp**: name, specialty, licence number, practice name, logo, signature and stamp.
- **Report design**: how the report PDF looks (**Modern**, **Classic** or **Compact**, and a colour), paper size
  and text direction. Signed reports keep the design they were signed with.
  - **How RadReport looks**: **App font** (Inter or Windows), **Text size** (Normal, Large, Larger), and
    **App colours**: **Windows** (like your taskbar, the default), **White**, **Navy**, **Graphite**, **Teal**,
    **Forest** or **Plum**. Changes apply at once.
  - **Templates** and **Phrase shortcuts**.
- **Receiving studies**: Downloads, email or folder; where you read your email; files that were not imported;
  mailbox details.
- **Clinics**: manage your clinics (chapter 4).
- **Licence**: trial, licence key, user manual and About.

![Receiving studies](images/settings_receiving.png)

---

## 13. Licence and buying

Every feature is free for **30 days**. Then:

- **Yearly**: $5 per month, billed once a year ($60).
- **Lifetime**: $100 once, on one computer.

![Licence](images/licence.png)

To buy, click the **trial** button at the top (or **About → Buy a licence…**):

1. Choose **Yearly** or **Lifetime** and check the **name on the licence**.
2. Press **Email the author** (a written email opens, with your machine code) or **WhatsApp** (a chat opens;
   the message is copied, paste it with Ctrl+V).
3. Payment is online, or in person to someone the author introduces. The author replies with the details and
   then sends your **licence key**.
4. Paste the key into the same window and press **Install licence key**.

The licence works on the computer whose **machine code** is shown. When the trial ends, you can still open
studies and view, open and send signed reports; writing and signing new reports needs a licence.

---

## 14. Your data and backups

Everything stays on your computer, in `%APPDATA%\RadReport`:

- `radreport.db`: worklist, reports and history
- `store\`: received images (read-only)
- `reports\`: signed PDFs, by year and month
- `logs\audit.jsonl`: a tamper-evident record of opening, signing and sending (no patient names)

**Back this folder up regularly**, for example every week to an external drive.

---

## 15. Keyboard shortcuts

| Key | Action |
|---|---|
| Ctrl+N | Next study to report |
| Enter | Open the selected study |
| Esc | Back to 3 views; again: back to the worklist |
| Mouse wheel, arrow keys | Next / previous slice |
| Space | Play / pause the slices |
| Ctrl+T | Choose a template |
| Ctrl+P | Preview the PDF |
| F7 | Check the report |
| Ctrl+Shift+S | Sign |
| Ctrl+Shift+E | Send to clinic |
| Ctrl+Enter | Send (in the Send window) |
| F5 | Check email now |
| Ctrl+O / Ctrl+Shift+O | Open a file / a folder |
| F1 | This manual |

---

## 16. Questions and answers

**A study I downloaded does not appear.**
Check that **Take studies from Downloads** is on (**Settings → Receiving studies**). Only downloads made after
it was turned on are taken. Pictures-only downloads wait under **Review** above the worklist. Files RadReport
could not use are listed under **Files that were not imported…**.

**A RAR file cannot be opened.**
RadReport says why: password-protected, part of a split archive, or incomplete. On Windows 10, extract the RAR
with WinRAR and use **Import…** on the folder.

**Gmail opens the wrong account.**
**Settings → Receiving studies → Where I read my email…**, choose the right **Gmail account** (First, Second…)
and press **Check it**.

**I cannot sign: "patient name missing".**
Press **Edit details…** and type the patient's name. Every report must name its patient.

**The report went to the wrong place / I need to correct a signed report.**
A signed report is never changed. Use **Add addendum…**; the corrected version (v2) can then be sent.

**Windows says "Windows protected your PC" when I install.**
Click **More info**, then **Run anyway** (chapter 0). This appears because RadReport has no paid commercial
signature, not because something is wrong.

**My antivirus asks about RadReport.**
Some antivirus programs are careful with new programs. Allow RadReport if it was downloaded from the official
page.

**The text is too small or too large.**
**Settings → Report design → Text size**: Normal, Large or Larger.

**Where do I get help?**
Email **Kazim.radfar7@gmail.com** or WhatsApp **@KRadfar**.
