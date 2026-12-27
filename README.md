![Zen with Zenppuccin in Mocha with a mauve accent and translucency on, showing the sidebar, the active tab bar and the themed Settings window](images/zenppuccin.png)

# Zenppuccin

A theme for [Zen Browser](https://zen-browser.app/), inspired by [Catppuccin's](https://catppuccin.com/) soothing palette, this theme prioritizes visual hierarchy, semantic color roles, and accessibility—ensuring a comfortable, high-legibility experience without sacrificing aesthetic warmth. It offers all four flavors, with your choice of accent color and optional translucency.

## Goals

1. Catppuccin applied consistently across Zen's window, components and settings pages. By default, every color comes from the palette.
2. Your choice of dark flavor (Frappé, Macchiato or Mocha; Latte in light mode), accent color and translucency.
3. Better contrast where Catppuccin falls short of WCAG, mainly Latte's light accents. Where we can, we raise contrast without leaving the palette. The optional high-contrast Latte setting does leave it: it darkens accents while keeping their hue and saturation.
4. CSS only. No scripts.

## Install

You can install Zenppuccin with the Sine mod manager or by hand. Both use the same files.

### With Sine

1. Open `about:preferences` and select **Sine Mods**. From Zen 1.27, Zen's Settings window gets you there through **More Settings**.
2. Paste this link into the install box and select **Install**:

   ```
   https://github.com/avodahrwx/zenppuccin
   ```

### By hand

This works without a mod manager. You set the options in `about:config` and update the files yourself.

1. In `about:config`, set `toolkit.legacyUserProfileCustomizations.stylesheets` to `true`.
2. Open `about:support` and select **Open Folder** next to **Profile Folder**. If the profile folder has no `chrome` folder, create one.
3. Put the theme in `chrome/zenppuccin`. Either clone it:

   ```
   git clone https://github.com/avodahrwx/zenppuccin.git chrome/zenppuccin
   ```

   or download the ZIP from GitHub and extract it there, so that `chrome/zenppuccin/userChrome.css` exists.
4. In the `chrome` folder, add this line to the top of `userChrome.css`, creating the file if it isn't there:

   ```css
   @import "zenppuccin/userChrome.css";
   ```

   Then add this line to the top of `userContent.css` in the same way:

   ```css
   @import "zenppuccin/userContent.css";
   ```

5. Restart Zen.

To update, run `git pull` in `chrome/zenppuccin` or extract a newer ZIP over it, then restart Zen.

Every option has a default, so the theme works before you set anything. To change an option, create the pref in `about:config` with the type and a value from the [preference names](#preference-names) table, then restart Zen.

## Options

Open the mod's options in Sine to choose, or set the prefs listed under [Preference names](#preference-names) if you installed by hand:

**Colors**

- **Accent color:** any of the 14 Catppuccin accents (default Mauve).
- **Dark mode flavor:** Frappé, Macchiato or Mocha (default). Light mode always uses Latte.
- **Latte accents: high contrast:** some Latte accents are too light for text and for buttons with text on them. This uses darker shades of the same hue that pass WCAG contrast for text, buttons, accent icons and the focus ring. It also shows links as plain text with an accent underline, makes selection a soft accent tint, and darkens secondary text slightly. It's off by default, so you get Catppuccin's exact colors, and it doesn't change the dark flavors.

**Background**

- **Translucency:** Off (default), Subtle, Medium or Strong. The sidebar and title area keep the flavor's colors, and the window backdrop shows through them, as with Zen's own transparency. The media player at the bottom of the sidebar turns more solid and blurs what's behind it whenever it covers your tabs, so it stays easy to read. It needs Mica on Windows 11, macOS, or Linux with Zen's transparency setting on. It has no effect when your system asks for reduced transparency, when the window is inactive on Windows, or in compact mode. See [Transparency settings](#transparency-settings).
- **Translucency: Settings window** and **Translucency: Little Zen:** their own level, or **Same as browser** (default), which uses the Translucency option above. In Settings, the sidebar takes the level and the main pane stays more solid so text is easy to read. Both go solid in the same cases as the main window.
- **Keep Zen's space gradients:** keeps Zen's per-space gradient backgrounds instead of the theme's. While it's off, Zen's **Edit Theme** dialog has no visible effect.

**Sidebar**

- **Toolbar and sidebar icons:** the accent color (default) or the text color.
- **Accent bar on the active tab:** marks the active tab with a short accent bar at its left edge. On by default.
- **Ring around Essentials tiles:** draws a thin ring around Essentials tiles.

**Media controls**

- **Expand on hover:** when the media player at the bottom of the sidebar shows the track title and progress bar, and fans out a stack of players. Right away (Zen's default), After a pause (half a second), or Never, which keeps just the playback buttons.

### Preference names

For a manual install, set these in `about:config`. Sine sets the same prefs from its options page.

| Option | Pref | Type | Values (default first) |
| --- | --- | --- | --- |
| Accent color | `zenppuccin.accent` | String | `mauve`, `rosewater`, `flamingo`, `pink`, `red`, `maroon`, `peach`, `yellow`, `green`, `teal`, `sky`, `sapphire`, `blue`, `lavender` |
| Dark mode flavor | `zenppuccin.dark-flavor` | String | `mocha`, `frappe`, `macchiato` |
| Latte accents: high contrast | `zenppuccin.latte-contrast` | Boolean | `false`, `true` |
| Translucency | `zenppuccin.translucency` | String | `off`, `subtle`, `medium`, `strong` |
| Translucency: Settings window | `zenppuccin.settings-translucency` | String | `same`, `off`, `subtle`, `medium`, `strong` |
| Translucency: Little Zen | `zenppuccin.little-window-translucency` | String | `same`, `off`, `subtle`, `medium`, `strong` |
| Keep Zen's space gradients | `zenppuccin.keep-space-gradients` | Boolean | `false`, `true` |
| Toolbar and sidebar icons | `zenppuccin.icon-color` | String | `accent`, `text` |
| Accent bar on the active tab | `zenppuccin.active-tab-bar` | Boolean | `true`, `false` |
| Ring around Essentials tiles | `zenppuccin.essentials-ring` | Boolean | `false`, `true` |
| Expand on hover | `zenppuccin.media-expand` | String | `hover`, `delay`, `never` |

## Transparency settings

The Translucency option only decides how much of the flavor color covers the window. What shows through comes from your system and from Zen's own settings, which aren't in Zen's settings:

| Setting | Where | What it does |
| --- | --- | --- |
| **Transparency effects** | Windows **Settings → Personalization → Colors** | Must be on, or Windows draws no backdrop and the option has no effect. |
| `widget.windows.mica.toplevel-backdrop` | `about:config` | The Windows backdrop material. `2`, Zen's default, is Acrylic: frosted glass that blurs whatever is behind the window. `1` is Mica: a soft tint taken from your wallpaper, which barely looks transparent. |
| `zen.theme.acrylic-sidebar` | `about:config` | Zen's own blur behind the sidebar, including the floating sidebar in compact mode. |
| `zen.theme.acrylic-urlbar` | `about:config` | Blurs what's behind the open address bar. With Translucency on, the open address bar then lets some of it through, a little more at each level, and stays easy to read. With this setting off, the open address bar stays solid. |
| `zen.widget.linux.transparency` | `about:config` | Turns on transparency on Linux. |

Restart Zen after changing any of them.

## Light and dark mode

Zen has two separate light and dark settings, and the theme follows both:

| Setting | What it changes | Where to find it |
| --- | --- | --- |
| **Browser appearance** | The browser window: sidebar, tabs, menus and address bar | Right-click the tab sidebar, select **Edit Theme**, and use the auto, light and dark icons at the top. |
| **Website appearance** | Web pages and Zen's own pages, such as `about:` pages and the new tab page | `about:preferences` → **General** → **Website appearance** (from Zen's Settings window, **More Settings**) |

## Related

Zenppuccin is the browser theme in my own setup. These are the projects around it:

- **[dotfiles-windows](https://github.com/avodahrwx/dotfiles-windows)**: My whole Windows setup, managed with chezmoi: `~/.config`, the PowerShell profile, apps, keys and secrets. The other projects here are either used by it or published from it.
- **[catelier](https://github.com/avodahrwx/catelier)**: A Catppuccin theme for the yasb status bar, in all four flavors with your choice of accent. It's the bar in w11dwm-config and dotfiles-windows.
- **[w11dwm-config](https://github.com/avodahrwx/w11dwm-config)**: The keyboard-driven tiling desktop (komorebi, AutoHotkey, yasb, Flow Launcher, wpm), copied out of dotfiles-windows to share and discuss. Its key bindings, app launcher and window switcher are built on Legend.ahk.
- **[Legend.ahk](https://github.com/avodahrwx/Legend.ahk)**: An AutoHotkey v2 library: an Alt+/ overlay of the shortcuts for the app you're in, which-key style chord menus, pickers and a window switcher. It runs the keys in w11dwm-config and dotfiles-windows.
- **[DotForge](https://github.com/avodahrwx/DotForge)**: A PowerShell module that installs and configures command-line tools: XDG paths, fzf pickers, completions, shell hooks. The PowerShell profile in dotfiles-windows loads it, and it sets up Starship to read the starship-p9cat config.
- **[starship-p9cat](https://github.com/avodahrwx/starship-p9cat)**: A Starship prompt in the powerlevel9k style, in Catppuccin colors. It's the prompt in dotfiles-windows, and a port of the CatPow theme from poshcat.omp.
- **[poshcat.omp](https://github.com/avodahrwx/poshcat.omp)**: Catppuccin themes for Oh My Posh, including CatPow, a powerlevel10k-style theme. It was my prompt before Starship; starship-p9cat carries CatPow over.

## Credits

Colors are from [Catppuccin](https://github.com/catppuccin/catppuccin). The styles started from [Catppuccin for Zen Browser](https://github.com/catppuccin/zen-browser). Both are MIT-licensed; see [LICENSE](LICENSE).
