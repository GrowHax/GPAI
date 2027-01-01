# Privacy Policy
This is the privacy policy for GPAI. By using the bot, you accept the terms of this policy. You may opt out of certain aspects of the bot via the `/opt` command in Discord. You may also opt out of these features or request data export/deletion by contacting me directly (information at the bottom of this page).

Last updated on `January 1st, 2027`

## Stored Data
Some data must be stored in a local database for certain features to work. Some of it may be viewable by all members via commands, viewable only by server moderators, or completely hidden.

1) **Punishment Data**: If any punishments are applied to you (warning, timeout, captcha, kick, ban), this is logged for server moderators to view. This data is stored *as long as required to maintain safety*, unless deletion is requested (see bottom of policy).
    - You cannot opt out of this feature.
2) **Memory Data**: When using Generative AI features, the bot may be asked to remember something you said. This data is stored *until* you ask to remove it, and the AI model can view it if asked.
    - You can opt out by opting out of Generative AI features entirely, or by never asking the bot to remember something.
3) **Reminders**: When using Generative AI features, the bot may be asked to set a reminder. This data is stored *until* the reminder is fulfilled.
    - You can opt out by opting out of Generative AI features entirely, or by never asking the bot to set a reminder.
4) **Reputation Points**: Users can use the `+rep` and `-rep` commands on other users. These points are logged and viewable via the `$rep` command. This data is stored *as long as required to maintain safety*, unless deletion is requested (see bottom of policy).
    - You cannot opt out of this feature.
5) **Malware Scans**: When you upload executables, scripts or similar files, the bot automatically scans them. Scan data is stored *as long as required to maintain safety*, unless deletion is requested (see bottom of policy).
    - You cannot opt out of this feature.
6) **Messages**: When you send a message in a channel with the bot, it is kept for a short time in memory only. A rolling history of about 10 messages is temporarily stored.
    - You can opt out by running `/opt aspect: Generative AI option: Disabled` in any Discord server with GPAI, or in DMs.

Stored data is kept securely on an encrypted LVM disk on a Linux server. Information such as your user ID, username, punishment logs and the other items listed above is stored internally and does not leave the server, except information included when you interact with Generative AI features.

## Accessed Data
This is data that is accessed but never stored.

1) **Online Status**: Checked when users use the @there command/mention.
    - You can opt out by running `/opt aspect: Online Status option: Disabled` in any Discord server with GPAI, or in DMs.
2) **Guild Members**: The bot must access the server member list when applying or removing punishments, and for listing members in Generative AI features.
    - You cannot opt out of this access overall, but if you opt out of Generative AI features, your data will not be used there.

## Shared Data
We do not sell or share your data with third parties for advertising. However, prompts are sent to third-party AI providers (Google, Cerebras, OpenRouter), and when using their free-tier models, your prompts may be used for model training.

You may fully opt out of this collection with the following command:

`/opt aspect: Generative AI option: Disabled`

| Router | Description | Privacy Policy |
| ------ | ----------- | -------------- |
| `openRouter` | Depends heavily on the chosen model | Depends on the model; use `$get-model` in the channel and search at https://openrouter.ai |
| `google` | We use the free tier, so data is subject to collection. | https://ai.google.dev/gemini-api/terms |
| `cerebras` | We use the free tier, so data is subject to collection. | https://www.cerebras.ai/policies |

## Request Data Export and Deletion
You may request a data export and/or a partial or full data deletion by emailing me (yuhkil) at `yuhki@growhax.org`. I will respect this choice even if you are not in a country with strong data protection laws like the GDPR. Please allow up to 30 days for a confirmation. I will ask questions to verify who you are.

However, a full data deletion (including punishment logs and reputation points) requires that you be removed from the servers where the bot operates. GPAI is not a public bot; it only operates in servers where I am also an admin. To protect members and stop scammers from erasing negative reputation or previous punishment logs, you must be removed from the server(s). Consider it the same as deleting your account on a website. You may come back on a new account, but not on the account you requested deletion for. Removal is done via a Discord ban. Discord keeps its own records of server actions, and we cannot delete those on your behalf.
