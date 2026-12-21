# iLoveBook Privacy Policy

Effective Date: December 21, 2026

Your library and notes are stored on your device and in your own iCloud account. This policy explains online book lookup, iCloud sync, export to Calendar, the optional WeRead, Kindle, and Goodreads connections, and your choices about your data.

## At a Glance

- **On your device and in your iCloud**: Your library, bookshelf layouts, reading history, and highlights are stored on your device. They sync to your own iCloud account when signed in. The developer cannot see them.
- **No ad tracking**: The app has no ads or third-party behavioral analytics SDKs.
- **When the app goes online**: Book lookup, missing-cover downloads, iCloud sync, and connecting to WeRead, Kindle, or Goodreads each contact the service involved.

## 01 Scope and Contact

This policy applies to the iLoveBook iOS app provided by Yann and its public legal information website. Yann is the developer and operator. You can reach us at yesiyang@outlook.com.

iLoveBook helps you organize your personal book collection, arrange your bookshelves, and track your reading. This version does not require an account or use a developer-operated cloud database. Sync across devices uses your own iCloud account. This policy explains what data the developer, Apple services (iCloud and Calendar), and third-party book catalog services each process.


## 02 What Is Stored on Your Device

To provide its features, iLoveBook stores data you enter, choose, or edit, and data it obtains and saves from book catalog services. The developer does not automatically receive these complete records. When your device is signed in to iCloud, most of this data syncs to your iCloud account. See Section 05.

- Book details: title, author, ISBN, page count, publisher, publication year, cover, spine color and lettering style, date added, and categories.
- EPUB files selected in Files are copied to this device. The app stores file fingerprints, reading positions, layout preferences, highlighted text, the context needed to locate a passage, and your thoughts. Removing a local file keeps your progress and notes. Keep the original file to reopen the text later.
- Organization and display: category names and order, bookshelf layout, book and decoration positions, decoration choices, nameplate text, and interface preferences.
- Reading data: the current book and active timer, the book and start and end times of each reading session (including sessions you add or edit), reading status and finish dates, daily goals and their history, timer mode, Calendar export preferences and mappings used to update or delete exported entries, and a random device-local identifier used to distinguish which device created each record. This identifier is unrelated to device hardware and is never sent to the developer.
- WeRead data (only after you connect and choose to import or link a book): source book ID, title and author, book or audiobook type, cover URL, source book lists, finish status, last reading date, and import date. Linked notes also include chapter, highlighted passage, your thoughts and reviews, position in the source text, source creation date, and the time content was last fully retrieved. The connection key is stored separately in this device’s system Keychain, outside ordinary preferences and the notes database.
- Kindle data (only after you connect and choose to import): Amazon item number (ASIN), title and author, cover URL, and last annotation date; highlighted passages, your notes, color, page or location, Amazon’s annotation ID, and the time it was read. Your Amazon sign-in is kept in this app’s web data, separate from the notes database.
- Goodreads data (only after you connect, or choose an export file, and import): Goodreads book ID, title and series, author, ISBN, page count, publisher and year, shelves, finish date, your rating, review, and private notes, and the sync time. Your Goodreads sign-in is kept in this app’s web data.

## 03 When the App Makes Network Requests

Library search includes online book lookup. After you enter at least two characters or a valid ISBN, the app automatically sends the current query to the catalog service. The query can include a book title, author, or other text you entered. No extra confirmation is required. After scanning a book barcode, the app uses only the recognized ISBN for the same lookup. Camera images are never saved or uploaded. Selecting a result may request details and a cover for that edition.

Release builds first send your query to the developer’s book catalog service (api.jiuxueqian.xin), which looks up publicly available book information online, such as titles, authors, publication details, and covers. If that service is unreachable, returns an error, or finds no match, the app sends the same query directly from your device to NeoDB (neodb.social) and Open Library (openlibrary.org). Builds without the developer’s service configured use only these two sources. Covers come from the catalog service, Open Library Covers (covers.openlibrary.org), or image URLs supplied by the catalog results. Book lookup does not require signing in, does not use your third-party account keys or website cookies, and does not upload your full library, category names, bookshelf layout, or timers. The optional WeRead connection uses the personal key described in the next section.

After you save a book or open the app, books with missing covers may be queued for limited batches of background downloads. The app uses the linked edition details or first verifies the edition by valid ISBN. Without a reliable edition match, it does not broadly search for books of the same name. Downloads fill in missing JPEG covers and do not edit titles, authors, ISBNs, publishers, publication years, page counts, or spine colors. When a download fails, the app tracks retry and cooldown state locally and may try again when appropriate.

When you choose to download KingHwa OldSong or LXGW WenKai in the ebook reader’s layout panel, the app downloads that font file from the developer’s font server (fonts.jiuxueqian.xin, hosted by Cloudflare). The request contains no book, note, or account information; the developer’s font server and Cloudflare receive connection information such as the request IP address, time, and HTTP headers. Fonts are stored only on your device, are not synced with iCloud or included in device backups, and can be deleted at any time from the layout panel.

The developer’s book catalog service and third-party services that your device contacts directly receive query text or resource identifiers, as well as connection information such as the request IP address, time, and HTTP headers. The developer’s service temporarily caches queries and results in memory to combine duplicate requests and reduce requests to upstream services. Third parties process and retain information they receive under their own rules.

Optional iLoveBook Pro purchases are processed through Apple StoreKit. The app gets product information from Apple and checks verified transactions and subscription status on your device to show or restore your membership. The developer does not receive your payment card information or run a server to store transactions. Apple handles payment and Apple Account information under its own rules.


## 04 Optional WeRead Connection

When you enter the personal connection key supplied by WeRead, the app contacts the WeRead Agent API Gateway (i.weread.qq.com) directly from your device over HTTPS to verify the connection and list books with notes. When you open bookshelf import, it retrieves the books, audiobooks, and groups on your current shelf. It requests edition details for the entries you import and retrieves personal highlights and thoughts for linked books. The key identifies your WeRead account. Requests include the key and relevant book identifiers and parameters. WeRead also receives connection information such as your IP address and request times.

These requests do not pass through a developer-operated server. The feature does not modify WeRead highlights, thoughts, or shelves, and does not send retrieved notes to AI models. The network session does not persist HTTP responses or cookies from this API. Successfully retrieved notes and import source records are stored in the local database and sync with your library to your other devices when library sync is enabled. The connection key stays on the current device. Connect separately on each device. Imported covers are downloaded in image requests that do not include the key. Importing does not add to local reading time. WeRead’s own rules govern its service and access records.


## 05 Optional Kindle Connection

When you choose to connect Kindle, the app opens the Amazon site for your region in a web view, and you sign in on Amazon’s own page. The app does not read or store the account name, password, or verification codes you enter. Once you are signed in, the app reads your Kindle notebook page (for example, read.amazon.com/notebook) inside that web view to list your annotated books and to retrieve the highlights and notes of the books you choose to import. Amazon receives the same information as when you browse its site, such as your sign-in, cookies, IP address, and request times, and handles it under its own rules.

Reading happens only when you tap Connect or Sync, never in the background. These requests go directly from your device to Amazon. They do not pass through a developer-operated server, do not change your content on Amazon, and retrieved notes are not sent to AI models. The sign-in and cookies stay on the current device and are not synced, so each device signs in separately. Saved highlights and notes are stored in the local database and sync with your library to your other devices when library sync is enabled. Covers for new books are downloaded in image requests that do not include your Amazon sign-in.


## 06 Optional Goodreads Connection

When you choose to connect Goodreads, the app opens Goodreads in a web view, and you sign in on its own page. You can also sign in there with an Amazon account or Apple Account. The app does not read or store the account name, password, or verification codes you enter. Once you are signed in, the app requests the library export that Goodreads officially offers from inside that web view, waits for the file, and reads it. It reads no other pages. Goodreads receives the same information as when you browse its site, such as your sign-in, cookies, IP address, and request times, and handles it under its own rules.

You choose the shelves and books for the first import. After that, the app syncs at most once a day when you open it: it adds new books from the shelves you chose and updates reading statuses and finish dates that came from Goodreads. It does not sync while the app is closed. These requests go directly from your device to Goodreads. They do not pass through a developer-operated server, do not change your content on Goodreads, and retrieved content is not sent to AI models. The sign-in and cookies stay on the current device and are not synced. Imported books and source records are stored in the local database and sync with your library when library sync is enabled. Instead of signing in, you can choose a library export file you downloaded from Goodreads yourself. The file is read only on your device.


## 07 iCloud Sync

Pro library sync requires your device to be signed in to your Apple Account with iCloud enabled. iLoveBook uses Apple CloudKit to sync your library to a private database in your own iCloud account. Apple transfers and stores this data, which counts toward your iCloud storage. It does not pass through the developer’s servers, and the developer cannot view your private database.

Synced data includes book details and saved covers, categories and their order, bookcase layouts and decorations, shelf names and nameplate text, personal notes, ebook file fingerprints, reading progress, highlight locations, reading sessions (book, start and end time, and originating device identifier), reading status, finish dates, daily goals, WeRead import source records and saved notes, highlights and notes saved from Kindle, and import source records from Goodreads.

EPUB files, reader layout preferences, active timers, timer modes, Calendar export settings and mappings, WeRead connection keys, the Amazon and Goodreads sign-ins and their sync settings, catalog lookup and cover caches, and the local copy saved before the first sync are excluded from sync.

When another device makes changes, Apple’s push service tells the app to download them without displaying a notification. iCloud is subject to the iCloud terms and privacy policy for your region. Sync pauses when storage is full or the network is unavailable. You can continue to use the app on your device.


## 08 Exporting to Calendar

Calendar export is included in Pro and is off by default. When you enable it in the app’s Settings, iOS requests permission. Declining permission does not affect other features.

Calendar requires Full Access so the app can create its calendar and edit or delete the events it writes. Events go only to a dedicated Reading calendar. Each includes a title such as “Reading ‘Book Title’,” start and end times, actual time spent reading if the session was paused, and a link containing an internal book ID that opens the book in iLoveBook. The app accesses other calendars only as needed to determine which account should hold the new calendar and does not read your other events. The app first tries to create the Reading calendar in your default calendar’s account. It may use another account that supports creating calendars or store it on your device. That account’s provider stores and syncs the events under its own rules.

When devices sync via iCloud, each device exports only the reading sessions it recorded, to avoid duplicates.

When you turn off Calendar export, you can keep or delete the events already written. You can revoke access in iOS Settings and manage exported events in Calendar. Deleting the Reading calendar stops export. The app does not automatically recreate it.


## 09 Ads, Analytics, and System Permissions

The app has no ads, third-party behavioral analytics SDKs, or developer-operated analytics or crash reporting. It does not actively read advertising identifiers or build profiles for cross-app ad tracking.

Permissions are requested when you use the relevant feature. Declining leaves other features available. The first time you set a reading countdown, the app requests notification permission for locally scheduled reminders. Calendar permission is requested when you enable export, as described in Section 06. Camera access is requested when you scan an ISBN or photograph text from a page. Images are analyzed on the device. iOS may request add-only access to Photos when you choose to save a book list poster. The app does not request access to the microphone, full photo library, contacts, or location.

You can choose an image for a cover with the system photo or file picker. The app receives only the item you select and processes it on your device. While timing a session, the current book title and duration can appear on the Lock Screen, Dynamic Island, or in reminders. You can turn off notifications or Live Activities for the app in iOS Settings. When you use Shortcuts or Siri to start or pause reading, Apple processes the voice input and commands.

The app may record errors using Apple’s system logging. When you or the system choose to share diagnostics with Apple, Apple’s settings and policies apply.


## 10 Third-Party Websites, Regions, and Email Support

The public privacy policy and terms are hosted on GitHub Pages. We add no advertising, analytics scripts, or cookies to the site. GitHub may process IP addresses and access logs to provide hosting and security, subject to its privacy statement. Once you open a webpage or external link, iLoveBook does not control how that service handles data.

Book catalog, image, web, email, and iCloud services may use servers in different countries or regions. Data may be processed outside your region. Apart from syncing to your own iCloud account, the app does not send your full library to any service.

When you email support, we receive your email address, message, and any attachments you choose to send. We use them only to answer your inquiry, troubleshoot, respond to data requests, or follow up as needed. Please avoid sending passwords, payment details, or unrelated personal information. We delete support messages when they are no longer needed and there is no legal requirement to keep them.


## 11 Retention, Backups, and Deletion

Library data and related settings generally stay on your device until you edit or delete the relevant content or choose Delete App in iOS. Deleting a bookcase removes its arrangement, while books stay in your library. Deleting a category keeps or moves the books as indicated when you confirm. To remove an individual book, use its Delete action. When library sync is enabled, edits and deletions sync to your other devices on the same account. Deleting the app removes only the local copy. The copy in iCloud remains and can be restored after reinstalling.

Deleting a book does not automatically erase all prior reading time, preferences, or layout identifiers. If you successfully replace or remove a cover manually, the app cancels the old background download and stores a suppression flag in a separate retry cache, so it does not restore a cover you removed. A cache write failure is recorded as an error. This flag may be lost if the cache is missing or damaged. To erase all local app data, choose Delete App. Offload App keeps documents and data. To erase the iCloud copy as well, remove iLoveBook data in your iCloud storage settings.

Catalog and cover HTTP caches follow the source’s HTTP caching instructions. The image cache may retain cover responses. A separate, size-limited cache stores parsed catalog results for up to about 10 minutes, or valid empty results for up to about 1 minute. Shorter or no-cache instructions from the service take precedence. The parsed cache does not store raw JSON responses or JPEGs. A separate retry cache stores edition references, attempt times, and cooldown state. Saved JPEG covers in your library are stored locally apart from these temporary caches and remain available offline.

iCloud sync holds the current library state. Accidental deletions sync to all devices. Before first syncing, the app saves a local copy of the library at that point in time. This copy does not sync and is removed when you delete the app. If you use iCloud device backups or computer backups, the system may include app data. System backups, diagnostic logs, and third-party network records may be retained under their own rules. Deleting local app data does not delete these copies. Manage them through the relevant service.

The developer cannot view, recover, or delete libraries on your device or in your iCloud account. Deletion and device failure can cause data loss. Keep your own copies of important information.

Calendar stores the exported events. When you turn off export, you can choose to delete the Reading calendar. You can manage exported events in Calendar after deleting iLoveBook.

Disconnecting WeRead removes the saved key and stops requests. Previously saved notes remain available offline. Remove local notes for an individual book, or go to Settings → WeRead to clear source records, links, and notes kept by all connections. Imported books stay in your library when source records are cleared and can be deleted separately from Book Details. These actions do not delete the originals in WeRead. A replacement key creates a separate connection and does not merge notes from different connections. Keychain items may survive app deletion. If you want to remove the key before deleting the app, disconnect first. The key is stored for this device only and is accessible only while the device is unlocked.

Disconnecting Kindle deletes the Amazon sign-in, cookies, and web data this app keeps on the current device and stops reading. Previously saved highlights remain available offline. Remove one book’s Kindle highlights from its notes page, or go to Settings → Kindle to clear all of them. Imported books stay in your library and can be deleted separately from Book Details. These actions do not delete the originals on Amazon.

Disconnecting Goodreads deletes the Goodreads sign-in, cookies, and web data this app keeps on the current device and stops automatic syncing. Imported books and their source records stay. Deleting a book also deletes its source record. These actions do not delete the originals on Goodreads.


## 12 Your Choices and Data Requests

You can view, change, or delete books, categories, shelf contents, and reading history in the app. You can organize books and time reading without providing a name, phone number, or email address.

There is no separate switch for online lookup or automatic cover downloads. To avoid catalog and image requests, use saved data offline and avoid opening external webpages or sending email. Online lookup and cover downloads will be unavailable. Avoid entering sensitive information unrelated to book lookup in the search field.

Manage iLoveBook’s iCloud access in iOS Settings under Apple Account → iCloud. Calendar export is off by default. Pro members can turn them on or off in the app’s Settings. You can revoke Calendar permission in iOS Settings. Notifications and Live Activities can be disabled in iOS Settings.

To access, obtain, correct, or delete personal information you sent to us by email, or to object to how it is handled, contact yesiyang@outlook.com. We will verify and respond to your request under applicable law and will never ask for your full library. This policy does not limit other rights you have under applicable law.

WeRead is entirely optional. You obtain a connection key from the official page and enter it yourself. Verification accesses an overview of your notes. You can then open shelf import and choose books, audiobooks, and destination categories. Import checks for duplicate editions and preserves manually entered data for existing books. You can also link a local book to its matching WeRead edition. Opening a linked notebook or requesting a refresh retrieves that book’s highlights and thoughts. Failed or incomplete requests leave the last successfully saved content in place.

Kindle is entirely optional. You choose your account’s region, which books to import, and which library book each belongs to. Highlights are not read for books you leave out.

Goodreads is entirely optional. You can choose which shelves to import, leave out single books, change how books are categorized, undo books that were added automatically, and disconnect at any time.


## 13 Minors, Safeguards, and Updates

iLoveBook is a general-purpose personal library app. It is not designed specifically for children and does not request age or information about a child’s identity. Minors should use online lookup and email support with a parent or guardian and avoid submitting personal information. Contact us if you believe we have received information about a minor that we should not process.

The app uses iOS isolation and storage mechanisms and connects to its configured catalog services via HTTPS. Apple protects iCloud data in transit and in storage. Keep your device, unlock credentials, and backups secure. No system or network can guarantee absolute security.

We update this policy and its effective date when app features or data handling change. Where separate notice or consent is legally required, we will follow the applicable requirements. The app includes an offline copy for the current version, and the website publishes the latest policy.


## Contact and References

Developer and Operator: Yann

Email: yesiyang@outlook.com

[Online version](https://yann-ar.github.io/ilovebook-privacy-support/en/privacy/)

- [Apple Standard License Agreement](https://www.apple.com/legal/internet-services/itunes/dev/stdeula/)
- [NeoDB Public API Documentation](https://neodb.net/api/)
- [NeoDB Instance Rules](https://neodb.social/pages/rules/)
- [Open Library API Documentation](https://openlibrary.org/developers/api)
- [Internet Archive Terms of Use and Privacy Policy](https://archive.org/about/terms)
- [GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement)
- [Apple Privacy Policy](https://www.apple.com/legal/privacy/)
- [iCloud Terms and Conditions](https://www.apple.com/legal/internet-services/icloud/)
