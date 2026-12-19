# iULayAcrylic theme for Windows 11 Taskbar Styler

One dark acrylic material for the taskbar flyouts: tray overflow (^), thumbnail previews and the taskbar context menu. The taskbar itself is not changed, so it can be combined with any taskbar theme.

The same recipe is used in every piece, so the shell looks like a single surface: blur 24, tint `#202020` at 80%, 1 px border `#26FFFFFF` (white at 15%) and corner radius 8. Companion themes with the same recipe exist for the other styler mods (taskbar flyouts, notification center and jump lists, Start menu, File Explorer menus, Settings).

**Author**: [weslleyrufinow](https://github.com/weslleyrufinow)

![Screenshot](screenshot.png)

## Notes

- Designed and tested for dark mode on Windows 11 26H2 (build 26300), Windows 11 Taskbar Styler version 1.11.2.
- To change the material, replace `TintOpacity="0.8"` (and `TintColor`) in all targets.

## Manual installation

To import the theme manually, follow these steps:

* Open the **Windows 11 Taskbar Styler** mod in Windhawk.
* Go to the **Settings** tab and select **Textual mode**.
* Copy the content below into the text box and click **Save settings**.

<details>
<summary>Content to import (click to expand)</summary>

```yaml
controlStyles:
  - target: 'Border#OverflowFlyoutBackgroundBorder'
    styles:
      - 'Background:=<WindhawkBlur BlurAmount="24" TintColor="#202020" TintOpacity="0.8" />'
      - 'BorderBrush=#26FFFFFF'
      - 'BorderThickness=1'
      - 'CornerRadius=8'
  - target: 'Taskbar.TaskbarBackground#HoverFlyoutBackgroundControl > Grid > Rectangle#BackgroundFill'
    styles:
      - 'Fill=Transparent'
  - target: 'Border#HoverFlyoutBackground'
    styles:
      - 'Background:=<WindhawkBlur BlurAmount="24" TintColor="#202020" TintOpacity="0.8" />'
      - 'BorderBrush=#26FFFFFF'
      - 'BorderThickness=1'
      - 'CornerRadius=8'
  - target: 'MenuFlyoutPresenter'
    styles:
      - 'CornerRadius=8'
  - target: 'MenuFlyoutPresenter > Border'
    styles:
      - 'Background:=<WindhawkBlur BlurAmount="24" TintColor="#202020" TintOpacity="0.8" />'
      - 'BorderBrush=#26FFFFFF'
      - 'BorderThickness=1'
      - 'CornerRadius=8'
```

</details>
