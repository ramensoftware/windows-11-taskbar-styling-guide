# ChristmasEve theme for Windows 11 Taskbar Styler

A floating pine-green glass taskbar with a string of fairy lights along the top edge, a red, gold and green ribbon border, and a gold clock.

**Author**: [Remoan-Toumani](https://github.com/Remoan-Toumani)

![Screenshot](screenshot.png)

## Notes

- Designed for dark mode, and tested on Windows 11 build 26300 at 125% scaling. In light mode, the taskbar and its flyouts keep the dark theme colors.
- Highlights that follow the Windows accent color look best with a red accent such as `#B01E36`.
- Based on the full-length variant of [WindowGlass](../WindowGlass/README.md) by [Nathaniel4JC](https://github.com/Nathaniel4JC).
- The tree in the screenshot is not part of the theme. It is a custom image set with the Start Button Replacer mod.
- Matching themes: [Start Menu](https://github.com/ramensoftware/windows-11-start-menu-styling-guide/blob/main/Themes/ChristmasEve/README.md), [Notification Center](https://github.com/ramensoftware/windows-11-notification-center-styling-guide/blob/main/Themes/ChristmasEve/README.md), [File Explorer](https://github.com/ramensoftware/windows-11-file-explorer-styling-guide/blob/main/Themes/ChristmasEve/README.md).

## Theme selection

The theme is integrated into the mod and can be selected directly from the mod's
settings:

* Open the Windows 11 Taskbar Styler mod in Windhawk.
* Go to the "Settings" tab.
* Select the theme and save the settings.

## Manual installation

The theme styles can also be imported manually. To do that, follow these steps:

* Open the Windows 11 Taskbar Styler mod in Windhawk.
* Go to the "Settings" tab and select "Textual mode".
* Copy the content below to the text box and click "Save settings".

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
  - 'Translucent=<WindhawkBlur BlurAmount="15" TintColor="#10808080"/>'
  - 'Glass=<WindhawkBlur BlurAmount="5" TintColor="{ThemeResource SystemChromeMediumColor}" TintOpacity="0.7" />'
  - 'Frosted=<WindhawkBlur BlurAmount="20" TintColor="{ThemeResource SystemChromeMediumColor}" TintOpacity="0.7" />'
  - 'Acrylic=<WindhawkBlur BlurAmount="30" TintColor="{ThemeResource SystemChromeMediumColor}" TintOpacity="0.8" />'
  - 'Background=<WindhawkBlur BlurAmount="18" TintColor="#0A3527" TintOpacity="0.80" FallbackColor="#0A3527"/>'
  - 'BorderBrush=<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Offset="0" Color="#FFE23B4E"/><GradientStop Offset="0.5" Color="#FFF6CF73"/><GradientStop Offset="1" Color="#FF2FA567"/></LinearGradientBrush>'
  - 'BorderBrush2=<WindhawkBlur BlurAmount="10" TintColor="#909090" TintOpacity="0.2"/>'
  - 'ElementBG=<SolidColorBrush Color="{ThemeResource SystemChromeLowColor}" Opacity="0.3" />'
  - 'ElementBorderThickness=0.3,0.3,0.3,1'
  - 'ElementBorderBrush=<SolidColorBrush Color="#FFF6CF73" Opacity="0.55"/>'
  - 'ElementCornerRadius=12'
  - 'ElementSysColor=<SolidColorBrush Color="{ThemeResource SystemAccentColorLight1}" Opacity="1" />'
  - 'ElementSysColor2=<SolidColorBrush Color="{ThemeResource SystemAccentColorLight2}" Opacity="1" />'
  - 'ElementSysColor3=<SolidColorBrush Color="{ThemeResource SystemAccentColorLight3}" Opacity="1" />'
  - 'ElementSysColor4=<SolidColorBrush Color="{ThemeResource SystemAccentColorDark1}" Opacity="1" />'
  - 'BorderThickness=1.5'
  - 'CornerRadius=20'
  - 'TrayPadding=2,4,2,4'
  - 'Height=70'
  - // Builds where the tray is an item of the taskbar frame, with a horizontal taskbar.
  - 'TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)'
controlStyles:
  - target: 'Taskbar.TaskbarFrame > Grid#RootGrid@DockingStates'
    styles:
      - 'Tag=horizontal'
      - 'Tag@DockedLeft=vertical'
      - 'Tag@DockedRight=vertical'
      - 'Tag=>taskbarDock'
  - target: 'Taskbar.TaskbarFrame'
    styles:
      - 'Width={{taskbarDock==`vertical`?skip():`Auto`}}'
      - 'RequestedTheme=Dark'
      - // The glass is dark in light mode too, so its icons and text use the dark theme colors.
  - target: 'Taskbar.TaskbarFrame > Grid#RootGrid'
    styles:
      - 'Margin={{$TrayInFrame?0:taskbarDock==`vertical`?0:`10,2,10,2`}}'
      - 'Padding=0'
  - target: 'Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid'
    styles:
      - 'Background:=$Background'
      - 'BorderBrush:=$BorderBrush'
      - 'BorderThickness=$BorderThickness'
      - 'CornerRadius=$CornerRadius'
      - 'Margin={{$TrayInFrame?`10,2,10,2`:taskbarDock==`vertical`?2:skip()}}'
      - // Where TrayInFrame is set, takes the root grid's margin, since an auto-hidden taskbar doesn't come back on hover where the root grid has margins. On a vertical taskbar, the items need its whole width.
      - // The border isn't on the root grid, since a border there can keep windows from being minimized by clicking their taskbar button.
  - target: 'Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater'
    styles:
      - 'Margin={{$TrayInFrame?`0,0,20,4`:skip()}}'
      - // Where TrayInFrame is set, keeps the repeater at the frame's top left corner with the background's size, and the items take the offset instead.
  - target: 'Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton'
    styles:
      - 'Margin={{$TrayInFrame?`10,2,-10,-2`:skip()}}'
  - target: 'Taskbar.TaskbarBackground#BackgroundControl > Windows.UI.Xaml.Controls.Grid > Windows.UI.Xaml.Shapes.Rectangle#BackgroundFill'
    styles:
      - 'Visibility=Collapsed'
  - target: 'Taskbar.TaskbarBackground#BackgroundControl > Windows.UI.Xaml.Controls.Grid > Windows.UI.Xaml.Shapes.Rectangle#BackgroundStroke'
    styles:
      - 'Visibility=Visible'
      - 'Height=16'
      - 'VerticalAlignment=Top'
      - 'Margin=16,0,16,0'
      - 'Fill:=<ImageBrush Stretch="UniformToFill" AlignmentY="Top" ImageSource="https://raw.githubusercontent.com/ramensoftware/windows-11-taskbar-styling-guide/refs/heads/main/Themes/ChristmasEve/Assets/taskbar-garland.png"/>'
  - target: 'Taskbar.AugmentedEntryPointButton#AugmentedEntryPointButton > Taskbar.TaskListButtonPanel#ExperienceToggleButtonRootPanel'
    styles:
      - 'Margin=0,4,0,4'
      - 'Background:=Transparent'
      - 'CornerRadius=0'
      - 'BorderThickness=1,0,1,0'
      - 'BorderBrush:=#20808080'
      - 'Padding=2,0,5,0'
      - 'MaxWidth:=200'
  - target: 'StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid'
    styles:
      - 'RequestedTheme=Dark'
      - 'Margin={{taskbarDock==`vertical`?0:`0,8,8,7`}}'
      - 'Background:=Transparent'
      - 'BorderBrush:=Transparent'
      - 'BorderThickness=$ElementBorderThickness'
      - 'CornerRadius=$ElementCornerRadius'
  - target: 'SystemTray.ChevronIconView'
    styles:
      - 'Padding=$TrayPadding'
      - 'CornerRadius=10'
      - 'Margin={{taskbarDock==`vertical`?0:`5,0,0,0`}}'
  - target: 'SystemTray.NotifyIconView#NotifyItemIcon'
    styles:
      - 'Padding=$TrayPadding'
      - 'CornerRadius=10'
      - 'Margin={{taskbarDock==`vertical`?0:`5,0,0,0`}}'
  - target: 'SystemTray.OmniButton'
    styles:
      - 'Padding=$TrayPadding'
      - 'CornerRadius=10'
  - target: 'SystemTray.OmniButton#ControlCenterButton > StackPanel'
    styles:
      - 'Padding=0,-4,0,-4'
  - target: 'SystemTray.CopilotIcon'
    styles:
      - 'Padding=$TrayPadding'
  - target: 'SystemTray.OmniButton#NotificationCenterButton > Grid > ContentPresenter > ItemsPresenter > StackPanel > ContentPresenter > SystemTray.IconView#SystemTrayIcon > Grid'
    styles:
      - 'Padding=$TrayPadding'
  - target: 'SystemTray.IconView#SystemTrayIcon > Grid#ContainerGrid > ContentPresenter#ContentPresenter > Grid#ContentGrid > SystemTray.TextIconContent > Grid#ContainerGrid'
    styles:
      - 'Padding=10'
      - 'CornerRadius=10'
  - target: 'SystemTray.StackListView#IconStack > ItemsPresenter > StackPanel > ContentPresenter > SystemTray.IconView#SystemTrayIcon'
    styles:
      - 'Padding=0'
  - target: 'SystemTray.Stack#ShowDesktopStack'
    styles:
      - 'Visibility=Visible'
  - target: 'Taskbar.Gripper#GripperControl'
    styles:
      - 'Width=Auto'
      - 'MinWidth=24'
  - target: 'Windows.UI.Xaml.Controls.Grid#AugmentedEntryPointContentGrid'
    styles:
      - 'Margin=4,0,0,0'
      - 'HorizontalAlignment=Left'
  - target: 'TextBlock#TimeInnerTextBlock'
    styles:
      - 'FontSize=13'
      - 'FontFamily=Segoe UI Variable Display'
      - 'Margin=0'
      - 'Padding=0'
      - 'RenderTransform:=<TranslateTransform X="0" Y="0" />'
      - 'Foreground=#FFF6CF73'
      - 'FontWeight=600'
  - target: 'TextBlock#DateInnerTextBlock'
    styles:
      - 'Visibility=Collapsed'
      - 'RenderTransform:=<TranslateTransform X="0" Y="-9" />'
      - 'FontSize=11'
      - 'FontFamily=vivo Sans EN VF'
  - target: 'TextBlock#InnerTextBlock[Text=], TextBlock#InnerTextBlock[Text=]'
    styles:
      - 'Text='
  - target: 'SystemTray.NotificationAreaOverflow > Grid#OverflowRootGrid, Grid#HoverFlyoutGrid, ToolTip, MenuFlyoutPresenter, WindowsInternal.ComposableShell.Experiences.Switcher.VirtualDesktopBarElement, Border#SnapBarBorder, Border#SnapPickerBorder'
    styles:
      - 'RequestedTheme=Dark'
  - target: 'Windows.UI.Xaml.Controls.Grid#ConfirmatorMainGrid'
    styles:
      - 'RequestedTheme=Dark'
      - 'CornerRadius=22'
      - 'BorderThickness=$BorderThickness'
      - 'BorderBrush:=$BorderBrush'
      - 'Background:=$Background'
  - target: 'TextBlock#SearchBoxTextBlock'
    styles:
      - 'Text=Search'
      - 'FontSize=10'
      - 'FontFamily=vivo Sans EN VF'
  - target: 'SystemTray.OmniButton#NotificationCenterButton > Grid > ContentPresenter > ItemsPresenter > StackPanel > ContentPresenter > SystemTray.IconView#SystemTrayIcon > Grid > Grid > SystemTray.TextIconContent'
    styles:
      - 'Visibility=Collapsed'
  - target: 'Windows.UI.Xaml.Controls.Button'
    styles:
      - 'BorderThickness=$BorderThickness'
  - target: 'WindowsInternal.ComposableShell.Experiences.Switcher.AltTab > Windows.UI.Xaml.Controls.Grid#ModalRootGrid > Windows.UI.Xaml.Controls.Border#BackgroundElement'
    styles:
      - 'BorderThickness=0'
      - 'Background=Transparent'
      - 'CornerRadius=$CornerRadius'
  - target: 'WindowsInternal.ComposableShell.Experiences.Switcher.AltTab > Windows.UI.Xaml.Controls.Grid#ModalRootGrid > Windows.UI.Xaml.Controls.Border#BackgroundElement > WindowsInternal.ComposableShell.Experiences.Switcher.SwitchItemList'
    styles:
      - 'Background:=$Background'
      - 'BorderThickness=$BorderThickness'
      - 'BorderBrush:=$BorderBrush'
      - 'CornerRadius=$CornerRadius'
  - target: 'WindowsInternal.ComposableShell.Experiences.Switcher.VirtualDesktopBarElement#VirtualDesktopBar > Grid > Border'
    styles:
      - 'BorderThickness=$BorderThickness'
      - 'BorderBrush:=$BorderBrush'
      - 'Background:=$Background'
      - 'CornerRadius=$CornerRadius'
  - target: 'WindowsInternal.ComposableShell.Experiences.Switcher.VirtualDesktopBarElement#VirtualDesktopBar'
    styles:
      - 'Width=Auto'
      - 'Visibility=Visible'
      - 'HorizontalAlignment=1'
  - target: 'Windows.UI.Xaml.Controls.Border#BackgroundDimmingLayer'
    styles:
      - 'Background:=Transparent'
  - target: 'Taskbar.TaskListButtonPanel#ExperienceToggleButtonRootPanel > Windows.UI.Xaml.Controls.Grid > Windows.UI.Xaml.Controls.Border#BackgroundElement, Taskbar.TaskListButtonPanel#ExperienceToggleButtonRootPanel > Windows.UI.Xaml.Controls.Border#BackgroundElement, SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel > Windows.UI.Xaml.Controls.Grid > Windows.UI.Xaml.Controls.Border#BackgroundElement, SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel > Windows.UI.Xaml.Controls.Border#BackgroundElement, ComposerTaskbarUX.SystemComposerEntryButton > Grid > * > Grid#RootPanel > Border#BackgroundElement, Taskbar.TaskListButtonPanel#OverflowToggleButtonRootPanel > Grid > Border#BackgroundElement, Taskbar.TaskListButtonPanel#OverflowToggleButtonRootPanel > Border#BackgroundElement'
    styles:
      - 'CornerRadius=10'
  - target: 'Taskbar.TaskListButton#TaskListButton'
    styles:
      - 'CornerRadius=10'
  - target: 'Windows.UI.Xaml.Controls.Border#SnapBarBorder'
    styles:
      - 'Background:=$Background'
      - 'BorderBrush:=$BorderBrush'
      - 'CornerRadius=$CornerRadius'
      - 'BorderThickness=$BorderThickness'
      - 'RenderTransform:=<TranslateTransform X="0" Y="10" />'
      - 'Margin=0,0,0,-10'
  - target: 'Windows.UI.Xaml.Controls.Border#SnapPickerBorder'
    styles:
      - 'Background:=$Background'
      - 'BorderBrush:=$BorderBrush'
      - 'CornerRadius=$CornerRadius'
      - 'BorderThickness=$BorderThickness'
  - target: 'Windows.UI.Xaml.Controls.Border#SearchPillBackgroundElement'
    styles:
      - 'BorderBrush:=$ElementBorderBrush'
      - 'CornerRadius=$ElementCornerRadius'
      - 'BorderThickness=$ElementBorderThickness'
      - 'MaxWidth:=100'
      - 'Width=Auto'
  - target: 'Grid#PillWidthDriver > Border#PillChrome'
    styles:
      - 'BorderBrush:=$ElementBorderBrush'
      - 'CornerRadius=$ElementCornerRadius'
      - 'BorderThickness=$ElementBorderThickness'
  - target: 'Taskbar.TaskListButtonPanel#ExperienceToggleButtonRootPanel'
    styles:
      - 'RenderTransform:=<TranslateTransform X="0" Y="0" />'
  - target: 'Windows.UI.Xaml.Controls.ToolTip > Windows.UI.Xaml.Controls.ContentPresenter#LayoutRoot'
    styles:
      - 'Background:=$Background'
      - 'BorderBrush:=$BorderBrush'
      - 'BorderThickness:=$BorderThickness'
      - 'CornerRadius=12'
  - target: 'SearchUx.SearchUI.SearchButtonControl, ComposerTaskbarUX.SystemComposerEntryButton'
    styles:
      - 'MaxWidth:=300'
      - 'MinWidth:=10'
      - 'Width=Auto'
      - 'Margin={{$TrayInFrame?`10,2,-10,-2`:0}}'
      - // The search and tray items keep Explorer's margins, which include the gap before the tray. The search button and the tray take the offset instead.
  - target: 'WindowsInternal.ComposableShell.Experiences.Switcher.VirtualDesktopBarElement > Windows.UI.Xaml.Controls.Grid#GridElement > Windows.UI.Xaml.Controls.Border#VirtualDesktopSwitcherBackground'
    styles:
      - 'Background:=$Background'
      - 'BorderBrush:=$BorderBrush'
      - 'BorderThickness=$BorderThickness'
      - 'CornerRadius=$CornerRadius'
  - target: 'Windows.UI.Xaml.Shapes.Rectangle#BackgroundFill'
    styles:
      - 'Fill:=$Background'
  - target: 'Windows.UI.Xaml.Controls.Border#OverflowFlyoutBackgroundBorder'
    styles:
      - 'Background:=$Background'
      - 'BorderBrush:=$BorderBrush'
      - 'BorderThickness=$BorderThickness'
      - 'CornerRadius=$CornerRadius'
  - target: 'Windows.UI.Xaml.Controls.MenuFlyoutPresenter > Windows.UI.Xaml.Controls.Border'
    styles:
      - 'Background:=$Background'
      - 'BorderBrush:=$BorderBrush'
      - 'BorderThickness=$BorderThickness'
      - 'CornerRadius=$CornerRadius'
  - target: 'Windows.UI.Xaml.Controls.Grid#HoverFlyoutGrid > Windows.UI.Xaml.Controls.Border#HoverFlyoutBackground'
    styles:
      - 'Background:=Transparent'
      - 'BorderBrush:=$BorderBrush'
      - 'BorderThickness=$BorderThickness'
      - 'CornerRadius=$CornerRadius'
  - target: 'Taskbar.TaskbarExtensionElement > ContentPresenter > SystemTray.SystemTrayFrame'
    styles:
      - 'ActualWidth=>TrayInFrameWidth'
      - 'Margin={{$TrayInFrame?`10,0,-20,-4`:skip()}}'
      - // Builds where the tray is an item of the taskbar frame. Cancels the repeater's right margin, so the tray keeps its place at the screen edge, and takes the items' horizontal offset.
  - target: 'Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator'
    styles:
      - 'Fill@InactiveRunningIndicator=#FFE23B4E'
      - 'Fill@ActiveRunningIndicator=#FFF6CF73'
      - 'Width@ActiveRunningIndicator={{taskbarDock==`vertical`?skip():20}}'
  - target: 'Grid#IconPanel@CommonStates > Border#BackgroundElement, Taskbar.TaskListLabeledButtonPanel@CommonStates > Border#BackgroundElement, Taskbar.TaskListButtonPanel@CommonStates > Grid > Border#BackgroundElement, Taskbar.TaskListButtonPanel@CommonStates > Border#BackgroundElement, SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel@CommonStates > Grid > Border#BackgroundElement, SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel@CommonStates > Border#BackgroundElement, ComposerTaskbarUX.SystemComposerEntryButton > Grid@IconChromeStates > * > Grid#RootPanel > Border#BackgroundElement'
    styles:
      - 'Background@InactivePointerOver=#40E23B4E'
      - 'Background@ActiveNormal=#38F6CF73'
      - 'Background@ActivePointerOver=#55F6CF73'
      - 'Background@InactivePressed=#60E23B4E'
      - 'Background@ActivePressed=#60F6CF73'
      - 'Background@MultiWindowPointerOver=#40E23B4E'
      - 'Background@MultiWindowPressed=#60E23B4E'
      - 'Background@MultiWindowActive=#38F6CF73'
```
</details>
