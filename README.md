# n8n node: Advanced Search TikTok API (free-watermark videos)

TikTok Search Scraper - Explore, discover, and analyze TikTok content with ease. Gain valuable insights and optimize your marketing efforts. Provides no-watermark download link.

This community node runs the [Advanced Search TikTok API (free-watermark videos)](https://apify.com/novi/advanced-search-tiktok-api?fpr=7hce1m) Actor on [Apify](https://apify.com?fpr=7hce1m) and
returns its results to your workflow, one n8n item per result. It also works as a tool for the n8n
AI Agent.

## Installation

1. In n8n, go to **Settings > Community Nodes**.
2. Select **Install**, enter `n8n-nodes-advanced-search-tiktok-api` and confirm.

For self-hosted n8n you can also run `npm install n8n-nodes-advanced-search-tiktok-api` in your n8n custom nodes folder.
See the [n8n community nodes docs](https://docs.n8n.io/integrations/community-nodes/installation/).

## Credentials

You need an [Apify account](https://console.apify.com/sign-up?fpr=7hce1m). In the node, pick one of:

- **API Key**: paste your token from [Apify Console > Settings > API & Integrations](https://console.apify.com/settings/integrations).
- **OAuth2**: sign in with Apify (n8n cloud).

The Actor is billed to your Apify account. See the pricing on the [Actor page](https://apify.com/novi/advanced-search-tiktok-api?fpr=7hce1m).

## Parameters

Only the fields you fill in are sent to the Actor; empty fields use the Actor's own defaults.

| Parameter | Type | Default | Description |
|---|---|---|---|
| **🔍 Keywords**<br>`keywords` | List |  | One keyword per line. Spaces are fine, e.g. funny cats. |
| **💯 Max videos per keyword** (required)<br>`limit` | Number | `50` | The scraper stops once it has at least this many results, so you may get a few more. Minimum: 30. |
| **♾️ Scrape all results**<br>`isUnlimited` | Boolean | `false` | Scrape as many results as TikTok returns, ignoring the limit. Slower, because the scraper has to get past TikTok's captcha. |
| **🌍 Country**<br>`region` | Option | `United States` | Country to scrape from. |
| **Sort by**<br>`sortType` | Number | `0` | 0 = Relevance, 1 = Most liked, 2 = Most recent. |
| **Publish date**<br>`publishTime` | Option | `All time` | Only videos published within this period. |
| **Include Search Terms**<br>`includeSearchTerms` | Boolean | `false` | If selected, a field will be added to each video with the search term that was used to find it. |
| **Fetch User Bio**<br>`fetchUserBio` | Boolean | `false` | If selected, the author's bio (signature) will be fetched and added to each video result as 'author.bio'. This makes additional API calls per unique author and incurs extra charges. |
| **Custom map function**<br>`customMapFunction` | Text |  | JavaScript function that receives each result and returns the object to save. Use it to add, rename or remove fields. It is not meant for filtering: dropping items this way can get runs blocked. |

## Output example

Each dataset item becomes one n8n item. A shortened example (the real items have more fields):

```json
{
  "added_sound_music_info": {
    "album": "silly cat",
    "allow_offline_music_to_detail_page": false,
    "artists": [
      {},
      {}
    ],
    "audition_duration": 60,
    "author": "Carpe & sakuracloud",
    "author_deleted": false,
    "author_position": null,
    "avatar_medium": {}
  },
  "ai_remix_info": {
    "has_entrance": false
  },
  "aigc_info": {
    "aigc_label_type": 0,
    "created_by_ai": false
  },
  "anchors": null,
  "anchors_extras": "",
  "animated_image_info": {
    "effect": 0,
    "type": 0
  },
  "author": {
    "accept_private_policy": false,
    "account_labels": null,
    "ad_cover_url": null,
    "advance_feature_item_order": null,
    "advanced_feature_info": null,
    "authority_status": 0,
    "avatar_168x168": {},
    "avatar_300x300": {}
  },
  "author_enable_visual_search": true,
  "author_user_id": 7318276594403902000,
  "aweme_acl": {
    "download_general": {},
    "download_mask_panel": {},
    "platform_list": null,
    "press_action_list": null,
    "share_action_list": null,
    "share_general": {},
    "share_list_status": 0
  },
  "aweme_id": "7704156146549918989",
  "aweme_type": 0,
  "banners": [
    {}
  ],
  "behind_the_song_music_ids": null,
  "behind_the_song_video_music_ids": null,
  "bodydance_score": 0,
  "bottom_products": null,
  "branded_content_accounts": null,
  "c2pa_info": {
    "aigc_src": "",
    "c2pa_extra_data": "{\"aigc_percentage_type\":0}",
    "dedup_err": "",
    "dedup_src": "",
    "first_aigc_src": "",
    "first_src": "",
    "is_capcut": false,
    "is_tiktok": false
  },
  "cc_template_info": {
    "author_name": "",
    "clip_count": 0,
    "desc": "",
    "duration_milliseconds": 0,
    "related_music_id": "",
    "template_id": ""
  },
  "cha_list": [
    {}
  ],
  "challenge_position": null,
  "cmt_swt": false,
  "collect_stat": 0,
  "comment_at_tako_info": {
    "show_tako_account": 0
  }
}
```

## How it works

The node starts a run of the Actor with your parameters, waits for it to finish, and returns the
items of the run's dataset. If the run fails without producing any items, the node throws an error
with the run's status message (enable **Continue On Fail** to keep the workflow going).

## Changelog

- **0.1.2** (2026-12-02): fix the credential test, which called a non-existent Apify endpoint.
- **0.1.1** (2026-12-02): published from GitHub Actions with npm provenance; no code changes.
- **0.1.0** (2026-12-02): first release.

## Links

- [Actor on Apify Store](https://apify.com/novi/advanced-search-tiktok-api?fpr=7hce1m)
- [Apify integration with n8n](https://docs.apify.com/platform/integrations/n8n)
- [Report an issue](https://apify.com/novi/advanced-search-tiktok-api/issues)

## License

[MIT](LICENSE.md)
