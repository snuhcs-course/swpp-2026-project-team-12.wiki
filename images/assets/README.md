# TalkDock Wiki Assets

These visuals come from the checked-out `iteration-5-demo` revision. The web screenshots show that revision running with fictional family data and mocked API responses. [Source revision](https://github.com/snuhcs-course/swpp-2026-project-team-12/tree/7272be2814fb4daab9171b7dee695aea870fab24)

## Brand

| Preview | Asset | Use |
| --- | --- | --- |
| <img src="./brand/todak_logo.png" width="116" alt="TalkDock's roof mark and Korean wordmark"> | [TalkDock wordmark](./brand/todak_logo.png) | Overview and section introductions |
| <img src="./brand/todak_launcher_mark.png" width="64" alt="Grandmother and grandson beneath a roof"> | [Launcher mark](./brand/todak_launcher_mark.png) | Product summaries and Android documentation |
| <img src="./brand/web-favicon.svg" width="40" alt="TalkDock web mark"> | [Web favicon](./brand/web-favicon.svg) | Compact web platform marks |

![Android and web palettes with named color swatches and hex values](./brand/talkdock-palette.png)

The logos come from the Android drawable resources and `web/assets/favicon.svg`. The [palette](./brand/talkdock-palette.png) uses values from Android's `res/values/colors.xml` and the web styles in `web/assets/styles.css` and `web/assets/ui-modes.css`.

## Characters

| Artwork | Use |
| --- | --- |
| [Grandmother and grandson](./characters/td_art_together.png) | Family and welcome sections |
| [Grandmother](./characters/td_art_grandmother.png) · [Grandson](./characters/td_art_grandchild.png) | Family roles and feature explanations |
| [Sad grandson](./characters/td_art_grandchild_sad.png) | Connection and feed error documentation |
| [Android assistant](./characters/android-assistant.png) · [Web assistant](./characters/web-assistant.png) | Guided help and assistant walkthroughs |

Character art comes from Android's `assets/todak/`, Android's `res/drawable-nodpi/`, and `web/assets/assistant_character.png`.

## UI icons

The Android SVGs come from `client/app/src/main/assets/todak/`. The notification mark uses the app's vector paths with a dark fill and stroke for light backgrounds. The web SVGs reuse the geometry in `web/assets/icons.js` and the web ink color.

| Platform | Navigation | Actions and features |
| --- | --- | --- |
| Android | [Home](./icons/android/td_icon_home_active.svg), [family](./icons/android/td_icon_family_active.svg), [settings](./icons/android/td_icon_settings_active.svg), [back](./icons/android/td_icon_back.svg), [next](./icons/android/td_icon_next.svg), [close](./icons/android/td_icon_close.svg) | [Write](./icons/android/td_icon_write.svg), [photo](./icons/android/td_icon_photo.svg), [comment](./icons/android/td_icon_comment.svg), [microphone](./icons/android/td_icon_mic.svg), [listen](./icons/android/td_icon_listen.svg), [calendar](./icons/android/td_icon_calendar.svg), [notification](./icons/android/notification.svg) |
| Web | [Home](./icons/web/home.svg), [people](./icons/web/people.svg), [settings](./icons/web/settings.svg), [calendar](./icons/web/calendar.svg), [search](./icons/web/search.svg) | [Photo](./icons/web/photo.svg), [comment](./icons/web/comment.svg), [microphone](./icons/web/mic.svg), [listen](./icons/web/volume.svg), [AI](./icons/web/sparkle.svg), [book](./icons/web/book.svg) |

## Web screenshots

<p>
  <img src="./screenshots/web-standard-feed.png" width="250" alt="TalkDock web feed in standard mode">
  <img src="./screenshots/web-elder-feed.png" height="296" alt="TalkDock web feed in elderly mode with large labeled actions">
</p>

| Feature | Screens |
| --- | --- |
| Family feed | [Standard mode](./screenshots/web-standard-feed.png) · [Elderly mode](./screenshots/web-elder-feed.png) |
| Posting and replies | [Post composer](./screenshots/web-standard-post-composer.png) · [Standard comment sheet](./screenshots/web-standard-comments.png) · [Elderly inline reply](./screenshots/web-elder-reply.png) |
| Daily questions | [Multiple-choice family question](./screenshots/web-daily-question.png) |
| Daily Digest | [Standard calendar](./screenshots/web-standard-digest.png) · [Standard story](./screenshots/web-standard-digest-story.png) · [Elderly listening view](./screenshots/web-elder-digest.png) |
| Family memory search | [Answer with a supporting post](./screenshots/web-memory-search.png) |
| Family tree | [Family room and relationship tree](./screenshots/web-family-tree.png) |
| Guided help | [Elderly first-use guide](./screenshots/web-elder-guided-help.png) |
| Account validation | [Registration password feedback](./screenshots/web-password-error.png) |

Use paths relative to the wiki page. From a page at the wiki root, use the path shown here.

```markdown
![TalkDock's Korean wordmark](./images/assets/brand/todak_logo.png)
```
