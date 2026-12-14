<p align="center">
    <img src="https://limonluk.com/icon-gece.svg" width="80" alt="Limonluk logo: a lemon slice with six coloured segments" />
    <h2 align="center">Limonluk for tmux</h2>
</p>

<p align="center">A soft, dusky colour scheme where every ANSI colour is the colour its name says.<br><b>Gece</b> for the night, <b>Sabah</b> for the morning.</p>

## Usage

> [!WARNING]
> Icons use a [Nerd Font](https://www.nerdfonts.com/font-downloads) by default. Without one, set the icon options below to plain text.

1. Install [TPM](https://github.com/tmux-plugins/tpm).

2. Add the plugin to `~/.tmux.conf`:

   ```bash
   set -g @plugin 'limonluk-theme/tmux'
   set -g @plugin 'tmux-plugins/tpm'
   ```

3. Pick a variant:

   ```bash
   set -g @limonluk_variant 'gece' # or 'sabah'
   ```

4. Restart tmux, or press <kbd>Prefix + I</kbd> to install. <kbd>Prefix + U</kbd> updates.

5. Optional but recommended: Activate the extra modules, they are enabled by writing 'on' after the option name. Do NOT copy and paste this entire block, this is meant to be the whole option palette, not the recommended config (it doesn't work if all options are set on ;) )
```bash
set -g @limonluk_host 'on' # Enables hostname in the status bar
set -g @limonluk_hostname_short 'on' # Makes the hostname shorter by using tmux's '#h' format
set -g @limonluk_date_time '' # It accepts the date UNIX command format (man date for info)
set -g @limonluk_user 'on' # Turn on the username component in the statusbar
set -g @limonluk_directory 'on' # Turn on the current folder component in the status bar

set -g @limonluk_bar_bg_disable 'on' # Disables background color, for transparent terminal emulators
# If @limonluk_bar_bg_disable is set to 'on', uses the provided value to set the background color
# It can be any of the on tmux (named colors, 256-color set, `default` or hex colors)
# See more on http://man.openbsd.org/OpenBSD-current/man1/tmux.1#STYLES
set -g @limonluk_bar_bg_disabled_color_option 'default'

# Some of these are mutually exclusive, recommended to test which one you like
set -g @limonluk_only_windows 'on' # Leaves only the window module, for max focus and space
set -g @limonluk_window_status_separator "  " # Changes the default icon that appears between window names
set -g @limonluk_disable_active_window_menu 'on' # Disables the menu that shows the active window on the left
set -g @limonluk_default_window_behavior 'on' # Forces tmux default window list behaviour

set -g @limonluk_show_current_program 'on' # Forces tmux to show the current running program as window name
set -g @limonluk_show_pane_directory 'on' # Forces tmux to show the current directory as window name

# Example values for these can be:
set -g @limonluk_left_separator ' > ' # The strings to use as separators are 1-space padded
set -g @limonluk_right_separator ' < ' # Accepts both normal chars & nerdfont icons
set -g @limonluk_field_separator '  ' # Default is two-space-padded, but can be set to anything
set -g @limonluk_window_separator ' - ' # Replaces the default `:` between the window number and name

# These are not padded
set -g @limonluk_session_icon '' # Changes the default icon to the left of the session name
set -g @limonluk_current_window_icon '' # Changes the default icon to the left of the active window name
set -g @limonluk_folder_icon '' # Changes the default icon to the left of the current directory folder
set -g @limonluk_username_icon '' # Changes the default icon to the right of the hostname
set -g @limonluk_hostname_icon '󰒋' # Changes the default icon to the right of the hostname
set -g @limonluk_date_time_icon '󰃰' # Changes the default icon to the right of the date module

# Very beta and specific opt-in settings, tested on v3.4, look at issue #10
set -g @limonluk_prioritize_windows 'on' # Disables the right side functionality in a certain window count / terminal width
set -g @limonluk_width_to_hide '80' # Specify a terminal width to toggle off most of the right side functionality
set -g @limonluk_window_count '5' # Specify a number of windows, if there are more than the number, do the same as width_to_hide
```
- Most options are changeable on-the-fly. If they do not update with the tmux command `source-file ~/.tmux.conf` (or your conf location), you need to close the `tmux` instance and run it again (no sessions remaining).

- The separator options should go back to the defaults ( →, ← and | NerdFont characters) if the options are unset and you close all tmux sessions (a full restart)
- The `@limonluk_width_to_hide` and `limonluk_window_count` settings do not refresh automatically. They need to be refreshed manually, their current state is discussed [here](https://github.com/rose-pine/tmux/issues/10).

<br>

6. Integration with other status-bar plugins
- You can add, for example, the [tmux-mode-indicator](https://github.com/MunifTanjim/tmux-mode-indicator) plugin:
```bash
# Add to the beginning / end of the left and right sections your own.
set -g @limonluk_status_left_prepend_section '#{tmux_mode_indicator}'
set -g @limonluk_status_left_append_section 'It works'
set -g @limonluk_status_right_prepend_section 'with normal text'
set -g @limonluk_status_right_append_section 'too'
```

7. Better window names 
- If you desire better window names (combining both directory and open programs), the plugin
[tmux-window-name](https://github.com/ofirgall/tmux-window-name) works as intended, discussed and shown [here](https://github.com/rose-pine/tmux/issues/33).


Every option from Rosé Pine for tmux works the same way, with `@rose_pine_` renamed to `@limonluk_`.

## Credits

This port is adapted from [rose-pine/tmux](https://github.com/rose-pine/tmux) by the [Rosé Pine](https://rosepinetheme.com) team and contributors, which in turn drew on [Catppuccin for tmux](https://github.com/catppuccin/tmux) and [mcanueste/rose-pine-tmux](https://github.com/mcanueste/rose-pine-tmux). Limonluk keeps Rosé Pine's neutrals and soft character, and moves each accent to its canonical ANSI hue. Please consider supporting [the Rosé Pine project](https://github.com/rose-pine).
