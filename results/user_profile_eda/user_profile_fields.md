# User Profile CSV

## Notes

- API Used: [https://www.twittrapi.com/](TwittrAPI)
- `legacy` is X's name for the part of its API response that uses the older Twitter user data format - importantly, it does not mean that the values are old or outdated
- Blank cells mean an absent field or empty text
- Lists are stored as JSON
- Some internal X fields have no public definition (indicated below)
- "Viewer" refers to the API's viewing session
  Reference for [user_profiles_all.csv](../data/user_profiles_all.csv), collected on 11 November 2026. Examples come from different accounts; `…` means shortened.

## List of Fields

| Field                                                         | Meaning                                                                              | Example                                                         |
| ------------------------------------------------------------- | ------------------------------------------------------------------------------------ | --------------------------------------------------------------- |
| `user_id`                                                     | Numeric account ID; use for joins.                                                   | `324`                                                           |
| `checked_at_utc`                                              | Collection time in UTC.                                                              | `2026-11-10T19:38:00.275292+00:00`                              |
| `batch_number`                                                | Collection batch number.                                                             | `1`                                                             |
| `source_file`                                                 | Response file inside the archive.                                                    | `tasks/account_status/bulk_responses/batch_0001.json.gz`        |
| `endpoint`                                                    | API endpoint used.                                                                   | `https://api.twittrapi.com/user/users/by/ids`                   |
| `response_index`                                              | Position in the returned users list, starting at 1.                                  | `1`                                                             |
| `__typename`                                                  | X object type.                                                                       | `User`                                                          |
| `affiliates_highlighted_label`                                | Empty object when no affiliation/automation label was returned.                      | `{}`                                                            |
| `affiliates_highlighted_label.label.badge.url`                | Label badge image URL.                                                               | `https://pbs.twimg.com/profile_images/…/ztsaR0JW_bigger.jpg`    |
| `affiliates_highlighted_label.label.description`              | Short label description.                                                             | `OpenAI`                                                        |
| `affiliates_highlighted_label.label.longDescription.entities` | JSON annotations for mentions in the label text.                                     | `[{"fromIndex":13,"ref":{…},"toIndex":19}]`                     |
| `affiliates_highlighted_label.label.longDescription.text`     | Extended label text.                                                                 | `Automated by @Sk4tz`                                           |
| `affiliates_highlighted_label.label.url.url`                  | Link attached to the label.                                                          | `https://twitter.com/OpenAI`                                    |
| `affiliates_highlighted_label.label.url.urlType`              | X link type.                                                                         | `DeepLink`                                                      |
| `affiliates_highlighted_label.label.userLabelDisplayType`     | Label display style.                                                                 | `Badge`                                                         |
| `affiliates_highlighted_label.label.userLabelType`            | Label category, such as business or automation.                                      | `AutomatedLabel`                                                |
| `has_graduated_access`                                        | Internal account-access flag; exact meaning unclear.                                 | `true`                                                          |
| `id`                                                          | Encoded X identifier; use `user_id` for joins instead.                               | `VXNlcjozMjQ=`                                                  |
| `is_blue_verified`                                            | Blue-verification flag.                                                              | `true`                                                          |
| `legacy.blocked_by`                                           | Whether this account blocks the viewer.                                              | `false`                                                         |
| `legacy.blocking`                                             | Whether the viewer blocks this account.                                              | `false`                                                         |
| `legacy.can_dm`                                               | Whether the viewer can send this account a DM.                                       | `true`                                                          |
| `legacy.can_media_tag`                                        | Whether the viewer can tag this account in media.                                    | `true`                                                          |
| `legacy.created_at`                                           | Account creation time.                                                               | `Tue Jun 06 15:04:24 +0000 2006`                                |
| `legacy.default_profile`                                      | Legacy default-profile/settings flag; not a direct measure of bio customization.     | `true`                                                          |
| `legacy.default_profile_image`                                | Whether X marks the avatar as the default image.                                     | `true`                                                          |
| `legacy.description`                                          | Profile bio.                                                                         | `Longtime tech operator and investor @firstround.…`             |
| `legacy.entities.description`                                 | Empty bio-entity object when no nested data was returned.                            | `{}`                                                            |
| `legacy.entities.description.urls`                            | JSON list of links in the bio.                                                       | `[{"display_url":"dcharrison.bsky.social",…}]`                  |
| `legacy.entities.url.urls`                                    | JSON details of the profile website, including expanded URLs.                        | `[{"display_url":"linktr.ee/chrisfralic",…}]`                   |
| `legacy.fast_followers_count`                                 | Internal follower counter; exact meaning unclear. All values are zero here.          | `0`                                                             |
| `legacy.favourites_count`                                     | Reported count of likes made by the account.                                         | `85752`                                                         |
| `legacy.follow_request_sent`                                  | Whether the viewer has a pending follow request to this account.                     | `false`                                                         |
| `legacy.followed_by`                                          | Whether this account follows the viewer.                                             | `false`                                                         |
| `legacy.followers_count`                                      | Follower count.                                                                      | `46887`                                                         |
| `legacy.following`                                            | Whether the viewer follows this account.                                             | `false`                                                         |
| `legacy.friends_count`                                        | Number of accounts followed.                                                         | `13353`                                                         |
| `legacy.has_custom_timelines`                                 | Legacy custom-timeline flag; not a measure of recent activity.                       | `true`                                                          |
| `legacy.is_translator`                                        | Legacy translation-program flag.                                                     | `true`                                                          |
| `legacy.listed_count`                                         | Number of lists containing this account.                                             | `1108`                                                          |
| `legacy.location`                                             | User-written location; not verified geolocation.                                     | `Phillydelphia`                                                 |
| `legacy.media_count`                                          | Reported media-post count.                                                           | `10199`                                                         |
| `legacy.muting`                                               | Whether the viewer mutes this account.                                               | `false`                                                         |
| `legacy.name`                                                 | Display name.                                                                        | `Chris Fralic`                                                  |
| `legacy.needs_phone_verification`                             | Internal phone-verification requirement flag; not proof of a verified phone.         | `false`                                                         |
| `legacy.normal_followers_count`                               | Internal “normal followers” count; exact distinction from total followers unclear.   | `46887`                                                         |
| `legacy.notifications`                                        | Whether the viewer has notifications enabled for this account.                       | `false`                                                         |
| `legacy.pinned_tweet_ids_str`                                 | JSON list of pinned post IDs.                                                        | `["1853472509389127697"]`                                       |
| `legacy.possibly_sensitive`                                   | Potentially sensitive-content flag.                                                  | `true`                                                          |
| `legacy.profile_banner_url`                                   | Profile banner image URL.                                                            | `https://pbs.twimg.com/profile_banners/324/1743944289`          |
| `legacy.profile_image_url_https`                              | Profile-picture URL.                                                                 | `https://pbs.twimg.com/profile_images/…/COHUXFzo_normal.jpeg`   |
| `legacy.profile_interstitial_type`                            | Profile warning-screen type.                                                         | `sensitive_media`                                               |
| `legacy.protected`                                            | Whether the account is private/protected.                                            | `true`                                                          |
| `legacy.screen_name`                                          | Username without `@`.                                                                | `chrisfralic`                                                   |
| `legacy.statuses_count`                                       | Reported account post/status count.                                                  | `55118`                                                         |
| `legacy.time_zone`                                            | Legacy timezone setting. Entirely blank here.                                        | blank                                                           |
| `legacy.translator_type`                                      | Legacy translator classification.                                                    | `regular`                                                       |
| `legacy.url`                                                  | Profile website, often a shortened t.co URL.                                         | `https://t.co/wc5VRchlhb`                                       |
| `legacy.utc_offset`                                           | Legacy UTC offset in seconds. All values are zero here; not a usable timezone.       | `0`                                                             |
| `legacy.verified`                                             | Older verification flag, separate from blue verification. All values are false here. | `false`                                                         |
| `legacy.verified_type`                                        | Verification category when supplied.                                                 | `Business`                                                      |
| `legacy.want_retweets`                                        | Viewer setting for seeing this account's reposts.                                    | `false`                                                         |
| `legacy.withheld_description`                                 | Description of a withholding restriction. Entirely blank here.                       | blank                                                           |
| `legacy.withheld_in_countries`                                | JSON list of countries where access is withheld.                                     | `["AE"]`                                                        |
| `legacy.withheld_scope`                                       | Scope of a withholding restriction.                                                  | `user`                                                          |
| `parody_commentary_fan_label`                                 | Parody, commentary or fan designation; `None` means no label.                        | `Parody`                                                        |
| `professional.category`                                       | JSON list of professional categories.                                                | `[{"icon_name":"IconBriefcaseStroke","id":920,"name":"Other"}]` |
| `professional.professional_type`                              | Professional-account type.                                                           | `Business`                                                      |
| `professional.rest_id`                                        | Professional-profile object ID, not the user ID.                                     | `1604544315786764291`                                           |
| `profile_image_shape`                                         | Avatar display shape.                                                                | `Circle`                                                        |
| `rest_id`                                                     | Original numeric account ID; identical to `user_id`.                                 | `324`                                                           |
| `super_follow_eligible`                                       | Legacy creator-subscription eligibility flag.                                        | `true`                                                          |
| `super_followed_by`                                           | Whether this account has a paid subscription to the viewer.                          | `false`                                                         |
| `super_following`                                             | Whether the viewer has a paid subscription to this account.                          | `false`                                                         |
| `tipjar_settings`                                             | Empty object when no nested tipping settings were returned.                          | `{}`                                                            |
| `tipjar_settings.bandcamp_handle`                             | Bandcamp support destination.                                                        | `https://bandcamp.com/AdmiralMemo`                              |
| `tipjar_settings.bitcoin_handle`                              | Public Bitcoin tipping address.                                                      | `bc1qtxx9e2ym…`                                                 |
| `tipjar_settings.cash_app_handle`                             | Cash App handle.                                                                     | `mparekhcash`                                                   |
| `tipjar_settings.ethereum_handle`                             | Public Ethereum tipping address.                                                     | `0xE7e84204B7e…`                                                |
| `tipjar_settings.gofundme_handle`                             | GoFundMe destination.                                                                | `https://www.gofundme.com/f/AdmiralMemoBills`                   |
| `tipjar_settings.is_enabled`                                  | Whether tipping is enabled.                                                          | `true`                                                          |
| `tipjar_settings.patreon_handle`                              | Patreon handle.                                                                      | `astrorobb`                                                     |
| `tipjar_settings.pay_pal_handle`                              | PayPal destination. Entirely blank here.                                             | blank                                                           |
| `tipjar_settings.venmo_handle`                                | Venmo handle.                                                                        | `harper`                                                        |
