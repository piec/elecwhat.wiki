Welcome to the elecwhat wiki!

# Css sheets

[@Axenide's fullscreen css](https://github.com/piec/elecwhat/issues/3#issuecomment-2945108293)
```css
div[id="app"] > div > div > div[tabindex="-1"] {
  width: 100% !important;
  max-width: 100% !important;
  height: 100% !important;
  max-height: 100% !important;

  position: absolute;
  top: 0 !important;
  left: 0 !important;
}
```

# Keyboard actions

Extracted from WhatsApp Web javascript:

* CONTACT_US
* DECREASE_PTT_SPEED
* GO_TO_NEXT_CHAT
* GO_TO_PREV_CHAT
* INCREASE_PTT_SPEED
* LOGOUT
* OPEN_NEW_CHAT
* OPEN_NEW_GROUP
* OPEN_PROFILE
* OPEN_SETTINGS
* CLOSE_CHAT
* SEARCH
* SEARCH_IN_CHAT
* TOGGLE_ARCHIVE
* TOGGLE_MUTE
* TOGGLE_PIN
* TOGGLE_UNREAD
* OPEN_EMOJI_PANEL
* OPEN_GIF_PANEL
* OPEN_STICKER_PANEL
* TOGGLE_STICKER_MAKER
* TOGGLE_COMMAND_PALETTE
* LOCK_SCREEN
* TOGGLE_BOLD
* TOGGLE_ITALIC
* TOGGLE_STRIKETHROUGH
* TOGGLE_CODE
* TOGGLE_INLINE_CODE
* TOGGLE_NUMBERED_LIST
* TOGGLE_BULLETED_LIST
* TOGGLE_QUOTE
* TOGGLE_THEME
* ZOOM_IN
* ZOOM_OUT
* ZOOM_RESET
* OPEN_CHAT_INFO
* BLOCK_CHAT
* REPLY
* REPLY_PRIVATE
* FORWARD
* STAR_MESSAGE
* OPEN
* OPEN_ATTACHMENT_DROPDOWN
* START_PTT_RECORDING
* PAUSE_PTT_RECORDING
* SEND_PTT
* EDIT_LAST_MESSAGE
* OPEN_NTH_CHAT: does not work in WhatsApp Web (noop)
