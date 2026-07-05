## Locales

By default, the bot uses the English locale and ships with Brazilian Portuguese as an alternative.

To add another locale, create a new JSON file in the `locales` folder and set `BOT_LOCALE` to that file name without changing the extension.

Use `en_US.json` as the source of truth. Your custom locale should keep the same keys:

```json
{
  "user_joined_call": "{member} joined the call.",
  "user_joined_call_everyone": "{member} joined the call! @everyone",
  "user_in_channel": "{member} joined {channel}",
  "user_left_channel": "{member} left {channel}",
  "user_moved_to_channel": "{member} moved from {old_channel} to {new_channel}",
  "leaderboard_title": "Voice Channel Leaderboard",
  "leaderboard_entry": "{position}. {name}: {count} joins",
  "leaderboard_empty": "There is no activity recorded yet.",
  "toggle_enabled": "Call notifications are now enabled.",
  "toggle_disabled": "Call notifications are now disabled.",
  "missing_manage_guild_permission": "You need the Manage Server permission to use this command.",
  "help_title": "Hello, {author}. Here are the available commands:",
  "help_leaders": "/leaders - Shows the ranking of members with the most joins.",
  "help_stats": "/stats - Shows your stats or another member's stats.",
  "help_toggle": "/toggle - Enables or disables call notifications.",
  "help_help": "/help - Shows this command list.",
  "stats_scope": "Tracking {count} monitored voice channel(s).",
  "stats_message": "{member} joined monitored voice channels {count} time(s). Last activity: {last_call_time}.",
  "stats_empty": "No call activity recorded yet for {member}.",
  "stats_never": "never"
}

```
