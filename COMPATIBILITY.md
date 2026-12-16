# Compatibility · 2.0.4

[Back to the guide](README.md) · [Report a site issue](../../issues/new)

This is the sample data shipped with the app. **25 of 105 domains** had both an MP4 and an MP3 that passed a full decode. A scan can succeed even when a file cannot be saved. Results depend on the exact link, region, account and time of the test.

- **Item**, **List** and **Channel** show whether the sample could be read. An item can be audio only. A list can be an album or playlist.
- **MP4** and **MP3** describe separate file checks. **Yes** means a complete sample passed. **Silent** means video without audio. **Clip** covers only a short excerpt.
- **No** means that check failed on the sample. **—** means no conclusive result. A failed link alone does not establish that a site is closed.
- **Captions** lists observed tracks. A blank result does not rule out subtitles on a different video. Captions printed into the picture are part of the video.

## At least one successful scan or media check

| Domain | Item | List | Channel | MP4 | MP3 | Captions | Sample notes |
|---|:---:|:---:|:---:|:---:|:---:|---|---|
| **youtube.com** | Yes | Yes | Yes | Yes | Yes | en | Use a watch or Shorts link, a playlist URL, or a channel’s Videos tab. A channel scan can omit other tabs. Some videos require sign-in. |
| **instagram.com** | Yes | — | — | Yes | Yes | — | Use a public Reel. One Reel had no audio. A second produced a stereo MP4 and an MP3 with sound. The profile extractor is flagged as broken. |
| **tiktok.com** | Yes | No | Yes | Yes | Yes | — | Paste the full video URL or an @profile. A collection returned no items. Vertical 720p was tested. |
| **twitch.tv** | Yes | Yes | Yes | Clip | Clip | — | Paste a /videos replay, a /collections link or a creator’s Videos tab. Only a short segment was decoded. |
| **vkvideo.ru** | Yes | Yes | No | Yes | Yes | — | Use a direct /video link. One /playlist link listed items and another failed. The @channel page returned a cursor error. Matching vk.com video IDs are deduplicated. |
| **vk.com** | Yes | — | — | Yes | Yes | ru | Use a /video link. Russian subtitles and both file formats were checked on separate samples. Matching vkvideo.ru IDs are deduplicated. |
| **bilibili.com** | Yes | Yes | Yes | Yes | Yes | — | China · BV and AV links, Bangumi seasons, creator videos and lists on space.bilibili.com worked. The audio page failed. |
| **bilibili.tv** | Yes | Yes | — | Yes | Yes | — | International · Use /video or /play links. The series listed episodes, but one episode was blocked in this region. |
| **archive.org** | Yes | Yes | — | Yes | Yes | — | Internet Archive · Use /details/identifier for a recording or a multi-file item. Each listed file can be selected separately. Collection search pages were not tested. |
| **soundcloud.com** | Yes | Yes | Yes | No | Yes | — | Choose MP3 or M4A. Public tracks, /sets links and artist profiles were scanned. MP4 · Audio only. |
| **dailymotion.com** | Yes | Yes | Yes | Yes | Yes | — | Use a video, playlist or creator page. If a listing gives only IDs, the scan retrieves missing titles. |
| **facebook.com** | Yes | — | — | Yes | Yes | — | Use a public /videos/ post. Private posts require access. |
| **x.com** | Yes | — | — | Yes | Yes | — | Use the current /status link for a post with native video. An older twitter.com example failed. |
| **1news.co.nz** | Yes | — | — | Yes | Yes | — | Use a news page with an embedded video. Select Video for the first item. |
| **abc.net.au** | Yes | — | — | Yes | Yes | — | An ABC Australia Behind the News classroom video was recognized. |
| **abcnews.go.com** | Yes | — | — | Clip | Clip | en | Use a video page. English TTML captions were converted to WebVTT and checked. |
| **acfun.cn** | Yes | — | — | — | — | — | Use /v/ac… for an individual video. MP3 · Test size or time limit. |
| **ardmediathek.de** | Yes | No | — | Clip | Yes | deu | Use a direct episode. Enter de or deu for German subtitles. The sample series page returned HTTP 404. |
| **arte.tv** | Yes | Yes | — | — | — | — | Use an episode or a collection starting with RC-. Expired rights or the wrong language edition can block episodes. One episode was unavailable for the file checks. |
| **audius.co** | Yes | No | No | No | Yes | — | Select MP3 or M4A for a public track. The playlist and profile returned no usable items. MP4 · Audio only. |
| **bandcamp.com** | Yes | Yes | Yes | No | — | — | Choose MP3 or M4A. Use the artist’s subdomain with a /track or /album link, or the artist page. MP4 · Audio only. MP3 · Test size or time limit. |
| **bbc.com** | Yes | — | — | Yes | Yes | — | Use a news page with an embedded video. Select Video for the first item. |
| **bsky.app** | Yes | — | — | Yes | Yes | en | Bluesky · Use a post with a hosted video. The MP4 was decoded and its English subtitle track read back. |
| **cbc.ca** | Yes | — | — | — | — | — | Use Video mode on the article to select its first embedded player. MP3 · Test size or time limit. |
| **clyp.it** | Yes | — | — | No | Yes | — | Use a public track link. Select MP3 or M4A for audio. MP4 · Audio only. |
| **cnn.com** | Yes | — | — | — | — | en | Use a news page with an embedded video. Select Video for the first item. MP3 · Test size or time limit. |
| **commons.wikimedia.org** | Yes | — | — | No | Yes | de, en, eo, es, fi, fr, he, hi, id, it, ja, lo, ms, my, pl, pt, ro, sa, sr, sv, tr, tyv, zh, zh-Hant-TW | Use a File: page. Example.ogg was converted to MP3. Audio-only output omits subtitles. Another video page failed. MP4 · Audio only. |
| **coub.com** | Yes | — | — | Yes | Yes | — | Use a /view link for an individual loop. |
| **dr.dk** | Yes | Yes | — | — | — | — | Use a DRTV episode or season link. Both formats · Incomplete test excerpt. |
| **drive.google.com** | Yes | No | — | Yes | Yes | — | Use the public file page. Scanning the sample folder failed. |
| **dw.com** | Yes | — | — | Clip | Clip | — | Use a news page with an embedded video. Select Video for the first item. |
| **framatube.org** | Yes | — | — | — | — | — | PeerTube · A public watch page worked here. Other instances can have different permissions. MP3 · Test size or time limit. |
| **freesound.org** | Yes | — | — | No | Yes | — | Use a public track link. Select MP3 or M4A for audio. MP4 · Audio only. |
| **funk.net** | Yes | — | — | No | No | — | Use the episode page under /channel/. Both formats · Media URL unavailable. |
| **gamejolt.com** | Yes | — | — | Silent | No | — | Use a public /p/ post with video. The sample had no audio track to export. |
| **hearthis.at** | Yes | — | — | No | Yes | — | Use a public track link. Select MP3 or M4A for audio. MP4 · Audio only. |
| **imgur.com** | Yes | No | — | No | No | — | Use a video post. The tested album did not return usable media. The GIF-like post had no usable audio. No matching MP4 format was returned. |
| **ina.fr** | Yes | — | — | — | — | — | Use Video mode on a /video page. This resolves the individual recording. Both formats · Test size or time limit. |
| **jamendo.com** | Yes | Yes | — | No | Yes | — | Choose MP3 or M4A for a public track or album. MP4 · Audio only. |
| **kick.com** | Yes | — | Yes | — | — | — | A public clip and a creator’s Videos page worked. Live streams were not checked. Both formats · Test size or time limit. |
| **kickstarter.com** | Yes | — | — | — | — | — | Use the public project page with a campaign video. Both formats · Test size or time limit. |
| **lego.com** | Yes | — | — | — | — | — | Use a regional /videos/ page for a specific clip. MP4 · Incomplete test excerpt. MP3 · Test size or time limit. |
| **linkedin.com** | Yes | — | — | Yes | Yes | en | Use a public video post. English subtitles were detected. |
| **mixcloud.com** | Yes | Yes | Yes | No | — | — | Choose MP3 or M4A. Paste a show, playlist or profile link. MP4 · Audio only. MP3 · Incomplete test excerpt. |
| **nbcnews.com** | Yes | — | — | — | — | — | Use a news page with an embedded video. Select Video for the first item. MP3 · Test size or time limit. |
| **nicovideo.jp** | Yes | Yes | Yes | — | Yes | — | Use a watch page, a mylist or a ch.nicovideo.jp video list. Comments are not counted as subtitles. MP4 · Incomplete test excerpt. |
| **odysee.com** | Yes | Yes | Yes | No | Clip | — | Use the media page, a public playlist or an @channel link. MP4 · Audio only. |
| **ok.ru** | Yes | — | — | Yes | Yes | — | Use an Odnoklassniki /video link with a numeric ID. |
| **pbs.org** | Yes | — | — | Clip | Clip | en | Use a public episode page. The sample offered English captions. |
| **peertube.debian.social** | — | Yes | — | — | — | — | PeerTube · Public playlist on this instance. Use the /w/p/ link. |
| **pinterest.ca** | — | Yes | — | — | — | — | A public board listed media. Still images do not become videos. |
| **pinterest.com** | Yes | — | — | Yes | Yes | — | Use a video Pin. For boards see pinterest.ca. |
| **podcasts.apple.com** | Yes | — | — | No | — | — | Use Video mode and an episode link with the i parameter. Choose M4A or MP3. MP4 · Audio only. MP3 · Incomplete test excerpt. |
| **radiofrance.fr** | Yes | No | No | No | — | — | Choose MP3 or M4A and Video mode for a specific podcast episode. The tested show and profile listings failed. MP4 · Audio only. MP3 · Incomplete test excerpt. |
| **raiplay.it** | Yes | Yes | — | — | — | it | Use a replay under /video or an episode list under /programmi. Italian subtitles were detected. Both formats · Incomplete test excerpt. |
| **rottentomatoes.com** | Yes | — | — | — | — | — | Use an individual trailer page, not the movie overview. MP3 · Test size or time limit. |
| **rtve.es** | Yes | Yes | — | Clip | — | — | Use an RTVE Play episode or the program page for a list. MP3 · Incomplete test excerpt. |
| **rumble.com** | Yes | — | No | Yes | Yes | — | Use a direct video link. The creator page returned no items. |
| **rutube.ru** | Yes | Yes | Yes | Yes | Yes | — | Use /video, /plst or /channel/.../videos links. |
| **simplecast.com** | Yes | — | — | No | Clip | — | Use the player.simplecast.com episode link. Select MP3. MP4 · Audio only. |
| **sohu.com** | Yes | — | — | — | Yes | — | The test used a my.tv.sohu.com video page. MP4 · Incomplete test excerpt. |
| **spreaker.com** | Yes | — | — | No | Clip | — | Use an episode link on api.spreaker.com. Select MP3. MP4 · Audio only. |
| **streamable.com** | Yes | — | — | Yes | Yes | — | Use a public video page with its short ID. |
| **ted.com** | Yes | Yes | — | Yes | Yes | ar, en, es, fr, he, hu, it, ja, ko, pt-br, ro, ru, tr, vi, zh-cn, zh-tw | Use /talks or /playlists. French and English tracks were embedded in one MP4 and read back. Other codes were listed in the scan. |
| **tv.nrk.no** | Yes | No | — | — | — | nb-nor, nb-ttv | Use Video mode on the program page. Season listing failed. Both formats · Incomplete test excerpt. |
| **videopress.com** | Yes | — | — | — | — | — | Use a public /embed/ player link. Both formats · Incomplete test excerpt. |
| **vimeo.com** | No | Yes | No | — | — | — | Two video pages required login. A public album listed items. |
| **vod.tvp.pl** | Yes | Yes | — | — | Yes | — | Use an episode page or the series overview. MP4 · Incomplete test excerpt. |
| **w3schools.com** | Yes | — | — | Yes | Yes | — | Use the direct HTTPS link to the public MP4, not the tutorial page. |
| **weibo.com** | Yes | — | Yes | — | — | — | Use a video post or the Videos tab on a user profile. Both formats · Incomplete test excerpt. |
| **zdf.de** | Yes | — | Yes | Clip | Clip | deu | Use an episode or a program page. Enter de or deu for German tracks. |

## No successful sample recorded

| Domain | Item | List | Channel | MP4 | MP3 | Captions | Sample notes |
|---|:---:|:---:|:---:|:---:|:---:|---|---|
| **reddit.com** | No | — | — | — | — | — | The tested post required authentication. This app has no Reddit sign-in. |
| **3sat.de** | No | — | — | — | — | — | The sample page was not found. This does not confirm that the domain closed. |
| **9news.com.au** | No | — | — | — | — | — | The tested page produced no reusable media. Check the original link and the activity log. |
| **audiomack.com** | No | No | — | — | — | — | The tested page produced no reusable media. Check the original link and the activity log. |
| **bbc.co.uk** | No | — | — | — | — | — | The tested page produced no reusable media. Check the original link and the activity log. |
| **biliintl.com** | No | — | — | — | — | — | Both international examples returned HTTP 404. Use an existing bilibili.tv page if the publisher provides one. |
| **cbsnews.com** | No | — | — | — | — | — | The sample page was not found. This does not confirm that the domain closed. |
| **cbssports.com** | No | — | — | — | — | — | The server rejected this request. |
| **cnnindonesia.com** | No | — | — | — | — | — | The tested page produced no reusable media. Check the original link and the activity log. |
| **crowdbunker.com** | No | — | — | — | — | — | The server refused access. No retry was made. |
| **douyin.com** | No | — | — | — | — | — | The service requested fresh cookies. This app has no Douyin sign-in. |
| **flickr.com** | No | — | — | — | — | — | The server reported a gateway error. |
| **france.tv** | No | — | — | — | — | — | The examples returned an unavailable ID and HTTP 404. Check that the episode is still available. |
| **gopro.com** | No | — | — | — | — | — | The tested page produced no reusable media. Check the original link and the activity log. |
| **imdb.com** | No | No | — | — | — | — | The tested page produced no reusable media. Check the original link and the activity log. |
| **iqiyi.com** | No | — | — | — | — | — | The tested page produced no reusable media. Check the original link and the activity log. |
| **lemonde.fr** | No | — | — | — | — | — | The tested page produced no reusable media. Check the original link and the activity log. |
| **live.bilibili.com** | No | — | — | — | — | — | The tested room was offline. A successful live recording was not verified. |
| **mediasetinfinity.mediaset.it** | No | — | — | — | — | — | The tested episode was unavailable in this region. |
| **music.yandex.ru** | No | No | No | — | — | — | The tested page produced no reusable media. Check the original link and the activity log. |
| **newgrounds.com** | No | — | — | — | — | — | The server refused access. No retry was made. |
| **news.sky.com** | No | — | — | — | — | — | The server refused access. No retry was made. |
| **nhk.or.jp** | No | — | — | — | — | — | The tested NHK World stream had expired and another link returned HTTP 404. |
| **on.orf.at** | No | — | — | — | — | — | No playable item was returned for the tested replay. |
| **redbull.tv** | No | — | — | — | — | — | The tested page produced no reusable media. Check the original link and the activity log. |
| **rtbf.be** | No | — | — | — | — | — | The tested page produced no reusable media. Check the original link and the activity log. |
| **rtl.nl** | No | — | — | — | — | — | The sample page was not found. This does not confirm that the domain closed. |
| **svtplay.se** | No | No | — | — | — | — | The tested episode was restricted to Sweden. The series returned no reusable links. |
| **tagesschau.de** | No | — | — | — | — | — | The tested page produced no reusable media. Check the original link and the activity log. |
| **tv.naver.com** | No | — | — | — | — | — | The tested page produced no reusable media. Check the original link and the activity log. |
| **tver.jp** | No | — | — | — | — | — | The service explicitly reported a regional restriction on the episode. |
| **xiaohongshu.com** | No | — | — | — | — | — | The tested page produced no reusable media. Check the original link and the activity log. |
| **yandex.ru** | No | — | — | — | — | — | The tested page produced no reusable media. Check the original link and the activity log. |
| **youku.com** | No | No | — | — | — | — | The tested page produced no reusable media. Check the original link and the activity log. |

