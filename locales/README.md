## Locales

By default, the bot uses the English locale and ships with Brazilian Portuguese as an alternative.

To add another locale, create a new JSON file in the `locales` folder and set `BOT_LOCALE` to that file name without changing the extension.

Use `en_US.json` as the source of truth. Your custom locale should keep the same keys:

```json
{
  "user_joined_call": "{member} joined the call! @everyone",
  "user_in_channel": "{member} joined {channel}",
  "user_left_channel": "{member} left {channel}",
  "user_moved_to_channel": "{member} left {old_channel} and went to {new_channel}",
  "leaderboard_title": "Entry Leaderboard:",
  "leaderboard_entry": "{position}. {name}: {count} times",
  "leaderboard_empty": "There is no activity recorded yet.",
  "toggle_enabled": "Functionality to send a message when someone enters a call is now enabled.",
  "toggle_disabled": "Functionality to send a message when someone enters a call is now disabled.",
  "missing_manage_guild_permission": "You need the Manage Server permission to use this command.",
  "help_title": "Hello, {author}! Here's the list of available commands:",
  "help_leaders": "/leaders - Shows how many times each user entered calls.",
  "help_stats": "/stats - Shows your stats or another member's stats.",
  "help_toggle": "/toggle - Turns on/off the functionality of sending a message when someone enters a call.",
  "help_help": "/help - Get a list of commands.",
  "stats_scope": "Tracking {count} monitored voice channel(s).",
  "stats_message": "{member} joined monitored voice channels {count} time(s). Last activity: {last_call_time}.",
  "stats_empty": "No call activity recorded yet for {member}.",
  "stats_never": "never"
}

```
