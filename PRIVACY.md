# Privacy

Updated December 15, 2026

You don't need an account. Without one, your backups follow the Spotify username you're signed in with. An account adds your email, and lets you secure your backups so only you can restore them.

## What Syncify stores

- **A one-way hash of your Spotify username.** Syncify doesn't see your username or your Spotify password.
- **Your backups:** your 3 latest and a safety copy, and for a backup with items a restore leaves off by default, a copy without them for older versions of Syncify. Each holds what Marketplace keeps about your extensions, themes (with their color scheme), snippets and apps, what you set up manually in Spicetify's config, and the kind of computer it came from (Windows, macOS or Linux). With an account, you can name a backup on your account page.
- **Each install:** a random ID made when Syncify is installed, its version, and when it was first and last seen. Also the public half of a key the install makes for itself, which backups are its own, what confirmed that and when (a sign-in, or **That's me** from an install), when an install answered **Not me** about it, how many backups it stored today, and how many wrong codes it and the installs it shares backups with sent for **That's me** today.
- **Whose backups are whose:** a Spotify username is often public, so anyone can send backups under it. That's why each install's backups are its own: its 3 latest and a safety copy, which other installs can't replace or delete. Installs share their backups once you sign in to the same Syncify account on them, or once you press **That's me** on one and type the code shown in the other's Settings. The code is made from that install's key, so nothing more is stored for it. **Not me** keeps them apart and deletes nothing.
- **An install with no place yet:** a new install's backups are its own from its first backup. When all 10 places on a username are taken, or an older version of Syncify can't sign its backups, they are held apart instead: that install's 3 latest, with whether each was signed with its key, so it sees its own. They become its own once a place is free, or sooner with a sign-in or **That's me**. Held-apart backups are kept for the 20 installs that backed up last.
- **After Spotify empties Syncify's storage:** a Spotify update or reinstall can do that, and Syncify then starts again as a new install. So a new install is also shown the backups made on that username without an account, and can restore them, until an install answers about it or it signs in to an account that already has backups there. Backups an account secured are shown only to installs signed in to that account.
- **How many installs:** without an account, up to 10 installs keep their own backups on one username. One more gets a place only once one of the 10 has gone unused for 12 months, and that one's backups are deleted then.
- **New usernames:** one network can start backups for one new Spotify username a minute. Cloudflare counts this by IP address for that minute, and Syncify doesn't store the address.
- **Activity counts:** how many backups and restores you made, by month and by day of the week and hour, when you first had each item, the names of the items in your latest backup, and which items you added and removed each year. Your time zone is used to count these and isn't stored. Each account has its own counts on each Spotify username it secured. Without an account, a username has one set of counts, for the install in use there: once a newer install has been there for 7 days and the earlier one wasn't seen in that time, the newer one carries them on, so they survive Spotify emptying Syncify's storage. They become your account's when you secure the backup from that install.
- **With an account:** your email, the Spotify usernames you linked, when you linked each and the day your account last used Syncify there, and your signed-in devices, each with its user agent, the country it signed in from and when it was last used. IP addresses aren't stored.
- **Share codes:** for each code you create, its name if you give one, the Marketplace items in it, when it was made and changed, and how many Spotify usernames applied it. A code and its page are public: anyone with the code or the link can see its name and items. They don't hold extension settings or your Spicetify config.
- **Imports of share codes:** when you apply someone's code, the hash of your Spotify username is kept with that code, so each Spotify username counts once.
- **Your handle:** the name you pick when you first share a setup or on your account page, like @mellow-beat427, and when you last changed it. It's public: your share pages show it, and its profile page lists your codes. It's never made from your email or your Spotify username. When you change it or delete your account, the old one is held for 30 days so nobody else can take it while old links still point to it.
- **Your socials:** the GitHub, Reddit, X and Discord usernames you add on your account page, if any. They're public on your profile page. Delete one by emptying it. They're also deleted with your account, and when Syncify resets your handle.
- **Discover posts:** for each share code you post, its description, up to 3 images, when it was posted and changed, and whether it's public, waiting for a check or not allowed. A public post is public like its code: anyone can see it, its images and your handle. Images are checked by Cloudflare's Workers AI before anyone sees them, and its answer is kept with each one.
- **Hearts:** which setups you hearted and when, so you can heart each once, and how many hearts you gave or took back today, so one account can't give too many. Others see only how many hearts a setup has, never who gave them. Syncify also counts the hearts your setups get, in total and by month.
- **Reports:** when you report a setup or a handle, which one, why and when. The person you report never sees who reported them.
- **Moderation:** whether your account is banned, until when and why, and when it was stopped from posting to Discover, if it was. Each change an admin makes to your account is logged.

Syncify also keeps app-wide counts, like how many people backed up each day. Nothing in them points back to you, so they stay after your data is deleted.

## Supporting Syncify

Support goes through Ko-fi, which takes the payment. What you give Ko-fi is covered by [its privacy policy](https://more.ko-fi.com/privacy). Ko-fi then tells Syncify about the payment, and Syncify keeps:

- **For each payment:** Ko-fi's ID for it, when it was made, whether it's monthly or one-time, a one-way hash of the email you used on Ko-fi, and the Syncify account it's linked to. Never the amount, your name or your message. Shop orders and commissions aren't kept at all.
- **Linking:** a payment links to the Syncify account with the same email. If you used another email on Ko-fi, your account page can send a code to it. While the code is valid, for 10 minutes, Syncify keeps it as a hash, with a hash of that email. Once you enter it, Syncify keeps that email's hash with your account, so its later payments link too.
- **As a supporter:** how many months or times you supported each year, when you last did, whether your badge shows, and the profile color, featured setup and pinned backups you pick. Your badge shows those years on your share pages, profile page and Discover posts, until you turn it off. It never shows an amount.
- **How long:** a payment no Syncify account has claimed loses its email hash after 12 months. Deleting your account unlinks your payments, replaces Ko-fi's ID for each with a random one, keeps only the month they were made, removes their email hash and forgets any other email you linked, so nothing ties them to you. They stay only as counts.

## Extension settings sync

With an account and a secured backup, Syncify copies the saved settings of your extensions, themes and custom apps between your devices.

- **What's stored:** only the keys each item lists in Syncify's public registry, with when each changed, its size and which install sent it. A removed key is kept without its value, so the removal reaches your other devices. Syncify also keeps which of these items your devices still have installed.
- **What never leaves your device:** keys the registry marks as secret, like API keys and tokens. They're never synced or backed up.
- **How long:** until you delete them. **Delete synced copy** in Syncify, or **Delete** on your account page, removes one item, and Syncify keeps that it's off so your other devices turn it off too. **Delete everything** removes them all. An item's synced copy is also deleted 30 days after none of your devices has it installed, or once its item is out of Syncify's registry and the copy hasn't changed for 30 days.

## For developers

Developers of extensions, themes and apps can sign in with GitHub at [syncify.wsoltani.com/developers](https://syncify.wsoltani.com/developers) to choose which of their item's settings sync. This sign-in is separate from a Syncify account.

- **What's stored:** your GitHub user ID and username, when you first and last signed in, your signed-in sessions with when each ends, and for each item you submit, its entry, its pull request and whether it's live or removed. Syncify reads your GitHub account once when you sign in, then gives up its access to it.
- **What's public:** what you submit becomes a pull request on Syncify's public registry, with your GitHub username in it, and its entry joins the registry once merged.
- **How long:** a session ends when you sign out or after 30 days. Your username and sign-in times are kept, and so is each item you submitted, marked removed once you remove it, so Syncify can see who added what. Pull requests stay on GitHub.

## Where it's stored

Syncify runs on Cloudflare, so your data can be handled outside your country:

- **Workers** run Syncify's server and website.
- **D1** databases hold your account, your Spotify usernames and installs, your activity counts, share codes, Discover posts, hearts, reports and Ko-fi payments. Your synced extension settings get a database of their own.
- **R2** holds your backup files with their extension settings, your share codes' files and your Discover images.
- **Workers KV** still holds backups made before October 24, 2026, from before Syncify moved to D1 and R2. Syncify only reads them, to bring them into D1 and R2 once, and stops reading KV when every one is in.
- **Workers Analytics Engine** keeps your username hash with each request for 3 months, to count how many people use Syncify.
- **Workers Logs** keep each request for 3 days, to fix problems.
- **Workers AI** checks Discover images.
- **Web Analytics** counts visits to the website and how fast its pages load. It doesn't use cookies or follow you across sites.

Sign-in codes go out by email through Resend, Brevo or Mailjet, so they see your email address. Syncify only emails you codes, to sign in, to link support from another email or to delete your account.

## How it's kept safe

Syncify follows common security practice:

- Everything travels over HTTPS, and Cloudflare encrypts the databases and files on disk. Backups aren't encrypted end to end though: Syncify can read them, so don't keep secrets in them.
- There's no password to leak. You sign in with a code sent to your email.
- Once you sign in, Syncify in Spotify is tied to a key that can't be copied off that install.
- IP addresses aren't stored, and limits on requests stop anyone from flooding Syncify.
- Deleted data is held for about 9 days so it can be brought back if Syncify is ever attacked, then erased.
- The extension is open source, so anyone can check what it sends.

## Securing your backup

1. In Syncify, open **Account**, press **Secure your backup** and sign in with the code sent to your email.
2. The backup is secured to your account at once: the backups of the installs you sign in on are your account's, and only your signed-in installs can see or restore them. Securing needs a backup that install made, so a new install backs up first.
3. An install that isn't signed in keeps its own backups and goes on backing up. It shows that the backup is secured, with your email partly hidden, like a\*\*\*e@example.com, until it answers **Not me**. That answer is kept on that install only and changes nothing else.
4. A Spotify username can't be proven, so up to 3 Syncify accounts can secure the same one, each only its own backups. Securing takes nothing from anyone: no account sees, replaces or deletes another's backups. When all 3 places are taken, one more account gets a place only once one of the 3 hasn't used Syncify there for 12 months, and that account's backups there are deleted then.

Syncify can undo securing if it turns out to be wrong. The backups stay as they are, and that account can't secure them again. For 30 days, Syncify and the account page tell that account its backup is no longer secured.

For this, Syncify keeps when your account secured each Spotify username, the day it last used Syncify there, and when securing was undone.

## Deleting your data

- **With an account:** sign in at [syncify.wsoltani.com](https://syncify.wsoltani.com/account) and press **Delete everything**. It deletes your account, your email, your signed-in devices, your share codes and their pages, your Discover posts and their images, the hearts you gave, your reports, your handle, your socials, your profile page and your supporter badge, and on every linked Spotify username your account's backups, its activity counts and the codes it imported. Backups an install made there without your account stay that install's. Your Ko-fi payments are unlinked and keep only the month and whether they were monthly. This can't be undone.
- **Without an account:** secure your backup first, then delete everything once it's secured.
- **One share code:** delete it in Syncify or on your account page. Its link stops working, and who imported it goes with it, with its Discover post and hearts.
- **One Discover post:** press **Remove from Discover** on your account page. Its images come off Discover at once, its hearts are deleted, and the code stays.
- **Data you stop using:** a Spotify username without a Syncify account that hasn't used Syncify for 12 months is deleted with all its backups and the codes it imported. On a username still in use, an install whose backups aren't secured by a Syncify account keeps only its latest backup and any pinned ones after 15 days without a new backup or a request from it: its older backups and its safety copy are deleted. That happens only when another install that has been on that username for over 15 days still uses Syncify there, and installs that share their backups count as one. Older versions of Syncify kept one set of backups for all the installs on a username. That set is handled the same way, and it is deleted entirely after 12 months without a new backup or a request from one of its installs, and only when another install that has been on that username for over 12 months still uses Syncify there. A Syncify account with no sign-in for 12 months, and none of its linked Spotify usernames using Syncify in that time, is deleted entirely, the same as Delete everything.

Deleted backups and share codes stay in storage for about 9 more days, out of reach, so they can be brought back if Syncify is ever attacked. Backups replaced by newer ones are held the same way. Images you take off a Discover post, or delete with it, stay about 9 more days at their own link, off Discover. When you change a share code, what it held before is kept for 8 days so Syncify can put it back, then held the same way. After that, all of it is erased.

Backups made before October 24, 2026 are brought in from Workers KV, so Delete everything and the 12-month cleanup delete them like any other. Their old copy stays in KV, which Syncify stops reading once every one is in. Until then, Syncify never brings back one deleted since mid-November 2026. One deleted before that wasn't recorded, so it can come back once, as a Spotify username without a Syncify account, and the 12-month cleanup deletes it again.

If an admin ever changed your account manually, for example by signing out your devices, that log entry keeps a one-way hash of your email after the account is deleted, so a later question about it can still be answered.

## Questions and problems

Ask about your data in the [Syncify Discord](https://syncify.wsoltani.com/discord) or at [syncify@wsoltani.com](mailto:syncify@wsoltani.com). If you find a security problem, report it privately from the [Security tab](https://github.com/wSoltani/Syncify/security) instead of in public. Wassim answers both.

You can ask for a copy of your data, or to have it corrected or deleted, and you can complain to your data protection authority.

This note is updated before Syncify starts storing anything new.
