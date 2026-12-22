# WaveSpun Privacy Policy

Last updated December 15, 2026

Evan Pierce publishes WaveSpun. You can make music without a WaveSpun account, without downloading AI models and without sharing usage data. WaveSpun claims no ownership of the music you create.

## Your music

WaveSpun processes microphone recordings, imported audio, sheet music images and musical prompts on your device. It asks for device permissions when you use features that need them. You can change those permissions in Settings. If you export music or share a project, you choose its destination. Device backups may include local files, depending on your Apple settings.

## Optional AI models and downloads

Google DeepMind developed the [Magenta](https://magenta.withgoogle.com/) models used in WaveSpun. Collider uses [Magenta RealTime 2](https://huggingface.co/google/magenta-realtime-2). Accompaniment and Describe a Sound share [Magenta RealTime 3](https://huggingface.co/google/magenta-realtime-3). Google LLC holds the copyright in the model weights and makes them available under [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/). Hugging Face hosts the files in Google’s repositories.

When you choose to download or repair a model, WaveSpun requests the files it needs over HTTPS. Hugging Face and its file delivery providers can receive your IP address, the requested file paths, the time of the request and technical information about the connection. This happens even if usage sharing is off. See the [Hugging Face privacy policy](https://huggingface.co/privacy).

WaveSpun generates audio on your device. It does not send your prompts, recordings, projects or generated audio to Google or Hugging Face for model downloads or generation. Automatic recovery checks local files. You can remove downloaded models in Project File → Manage Downloads without deleting your saved music.

## Optional iCloud Sync

If you turn on iCloud Sync in Project File, WaveSpun uses Apple’s CloudKit to sync saved projects, personal presets and the audio they reference to your private iCloud database. This can include audio you generated and saved. Active working music and Undo stay on your device. Turning sync off stops syncing on that device. To remove a synced item, delete it while sync is on so the deletion can reach other devices. Older copies may remain in recovery storage, exports or backups. You can manage your iCloud storage through Apple.

## Optional usage data

WaveSpun collects usage counts only if you turn on Share usage data on this device. If you previously agreed to share feature counts alone, WaveSpun asks again before collecting the expanded reports. You can decline or change your choice at any time in Project File → Usage Data. We use these counts to understand which features people use, which devices run WaveSpun and how often people return. We do not sell this data, use it for advertising or share it with third parties for their own use.

**Feature reports** count actions such as opening Explore or Edit, recording with the microphone or keyboard, importing audio, editing loops and combining saved layer sets. We count selections of individual factory presets. For personal sounds, we count categories such as presets created with Describe a Sound, randomized in Waveform, started from scratch or edited from a factory preset.

We also count use of Collider, Accompaniment and Describe a Sound, including model installations, repairs and removals. Generation counts can distinguish successful runs, cancellations, failures, recovery attempts and stops due to heat.

**Device activity reports** include your device family, such as iPhone or iPad, and a hardware model code shared by devices of that model. They count sessions and daily and monthly active installations. A gap of at least 30 minutes between recorded activities starts a new session. Each installation normally contributes once per day and once per month. Reinstalling the app, resetting its data or turning sharing off and back on can count an installation again.

Both report types include the activity day in UTC, a format version and a random batch ID to prevent duplicate counting when an upload is retried. We store feature totals separately from device activity totals. Feature reports omit the hardware model. Device activity reports omit feature names.

Usage reports exclude music, prompts, recordings, generated audio, project and file names, personal preset names and IDs, control values, recording lengths, temperature readings and error messages. They also exclude email addresses, personal device names and persistent user or device IDs.

## Upload verification and retention

When sharing is on, WaveSpun uses Google’s Firebase App Check and Apple’s App Attest to verify that uploads come from a genuine app installation. Google and Apple can process technical information about the app, device and verification request. Google Cloud Run receives the reports and Cloud Firestore stores the counts. Request logs can include IP addresses, request times and response codes. We use these logs for security and troubleshooting.

WaveSpun queues unsent reports on your device and discards reports outside a 30-day window when it next checks the queue. We set server records to expire after 90 days for aggregate totals and 33 days for duplicate-prevention receipts, measured from the reported day. Daily intake counts expire three days after receipt. Automatic deletion can take additional time. Our receiver request logs have a 30-day retention period. Google Cloud retains mandatory audit logs separately for 400 days.

Turning sharing off stops collection and clears queued reports on this device. An upload or verification request already underway may finish. Verification credentials can remain in secure device storage. Once we combine counts, we cannot identify and remove one person’s contribution from the totals.

## Purchases and support

Apple processes WaveSpun Pro purchases and restores. WaveSpun checks the StoreKit transaction to unlock Pro. Apple handles your payment details.

If you email feedback or a bug report, we receive the address you send from, your message and any attachments you choose. The draft includes the app build, OS version and device type. You can edit or remove those details before sending. To keep your usual address private, you can send from an email alias.

We use your correspondence to answer questions and investigate reports. We never sell your email address, message or attachments, or give them to third parties for their own use. Our support inbox uses Gmail to receive and store messages. We keep correspondence as long as needed to handle your request and meet applicable obligations.

## Privacy requests and policy changes

For questions or to request deletion of personal information we can identify, such as a support email, contact [wavemodfeedback@gmail.com](mailto:wavemodfeedback@gmail.com). Please identify the correspondence you mean. You can delete your music in the app and manage synced copies and backups with Apple.

We will update this policy and its date when our practices change. You can also read the [Apple privacy policy](https://www.apple.com/legal/privacy/) and [Google privacy policy](https://policies.google.com/privacy). Opening a link to an external site sends a request to that site, which handles it under its own privacy policy.
