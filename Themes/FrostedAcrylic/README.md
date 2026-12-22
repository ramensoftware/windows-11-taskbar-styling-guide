# FrostedAcrylic theme for Windows 11 Taskbar Styler

**Author:** [Evan](https://github.com/EvanYFWong) \
**License:** MIT

## Overview
This is a Frosted Acrylic appearance theme for the Windows 11 Taskbar Styler. It gives the taskbar and system tray a unified, semi‑transparent frosted acrylic look while keeping a clean icon‑only layout.

## Tested resolutions & scaling
This theme has been tested and verified under the following display configurations:
- 1920×1080 @ 125%
- 1920×1080 @ 100%
- 1366×768 @ 125%
- 1680×1050 @ 125%

## Taskbar height and icon size (recommended pairing)
Use these settings with your height/icon size mod to reproduce the example visuals exactly:
```yaml
TaskbarHeight: 60 
IconSize: 40 
TaskbarButtonWidth: 48 
IconSizeSmall: 25 
TaskbarButtonWidthSmall: 30
```

You paste them into your height/icon size mod’s configuration.

## Screenshots
![Taskbar preview](assets/screenshot-1920x1080.png)

### Preview / Popup screenshots
Applied frost to: Alt+Tab, overflow flyouts, task thumbnail preview, input switcher

![Alt+Tab preview](assets/AltTab.png)

![Task list / overflow preview](assets/TaskList.png)

![Input switcher preview](assets/inputSwitcher.png)

![Thumbnail preview](assets/thumbnail%20preview.png)

## Customization tips
To change the bar’s maximum width, gutters, or button sizing, override the constants in "Style constants" in the mod settings (for example: TaskbarFrameWidth, SideMargin, TrayRightMargin, TaskbarButtonWidth).

## Contributing and feedback
Pull requests are welcome. If you encounter issues on a specific Windows/Explorer version or scaling value, please open an issue and include:

* Windows build/version
* display resolution and scaling (DPI%)
* a screenshot of the taskbar showing the problem

Contributions that improve compatibility across scaling/DPI, add presets, or include additional screenshots are appreciated.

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
  - SideMargin=40
  - TrayRightMargin=50
  - Translucent=<WindhawkBlur BlurAmount="15" TintColor="#10808080"/>
  - Glass=<WindhawkBlur BlurAmount="12" TintColor="#20FFFFFF" TintOpacity="0.3" />
  - Frosted=<WindhawkBlur BlurAmount="20" TintColor="#30D0D0D0" TintOpacity="0.2" />
  - Acrylic=<WindhawkBlur BlurAmount="30" TintColor="#40B0B0B0" TintOpacity="0.25" />
  - Background=$Glass
  - BorderBrush=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#50808080" Offset="0.0" /><GradientStop Color="#30404040" Offset="0.25" /><GradientStop Color="#40808080" Offset="1" /></LinearGradientBrush>
  - BorderThickness=0.5,1,0.5,1
  - CornerRadius=4
  - ElementBorderThickness=0.3,0.3,0.3,1
  - ElementCornerRadius=12
  - TrayPadding=2,4,2,4
  - // Builds where the tray is an item of the taskbar frame, with a horizontal taskbar. The repeater stays at the frame's top left corner there, since Explorer places the tray, its flyouts and the jump lists as if it started at the left edge.
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)

controlStyles:
  - target: ':root > ScrollViewer > ScrollContentPresenter > Border'
    styles:
      - ActualWidth=>containerGridWidth
  - target: Taskbar.TaskbarFrame > Grid#RootGrid@DockingStates
    styles:
      - Tag=horizontal
      - Tag@DockedLeft=vertical
      - Tag@DockedRight=vertical
      - Tag=>taskbarDock
  - target: Taskbar.TaskbarFrame
    styles:
      - Width={{taskbarDock==`vertical`?skip():`Auto`}}
      - MaxWidth={{containerGridWidth>0?containerGridWidth:`Infinity`}}
      - Margin=0
      - Background:=Transparent
      - HorizontalAlignment=Stretch
      - Padding=0
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Width=Auto
      - HorizontalAlignment=Stretch
      - Margin={{$TrayInFrame?0:`$SideMargin,2,$SideMargin,3`}}
      - BorderThickness={{$TrayInFrame?0:`$BorderThickness`}}
      - BorderBrush:={{$TrayInFrame?skip():`$BorderBrush`}}
      - CornerRadius={{$TrayInFrame?0:$CornerRadius}}
      - Background:={{$TrayInFrame?skip():`$Background`}}
      - Padding=0
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`$Background`:skip()}}
      - BackgroundSizing={{$TrayInFrame?`OuterBorderEdge`:skip()}}
      - BorderThickness={{$TrayInFrame?`$BorderThickness`:skip()}}
      - BorderBrush:={{$TrayInFrame?`$BorderBrush`:skip()}}
      - CornerRadius={{$TrayInFrame?`$CornerRadius`:skip()}}
      - Margin={{$TrayInFrame?`$SideMargin,2,$SideMargin,3`:skip()}}
      - // Draws the root grid's background and border where TrayInFrame is set, since a border on the root grid would offset the repeater, and an auto-hidden taskbar doesn't come back on hover where the root grid has margins or rounded corners.
  - target: Taskbar.TaskbarBackground#BackgroundControl > Windows.UI.Xaml.Controls.Grid > Windows.UI.Xaml.Shapes.Rectangle#BackgroundFill
    styles:
      - Visibility=Collapsed
  - target: Taskbar.TaskbarBackground#BackgroundControl > Windows.UI.Xaml.Controls.Grid > Windows.UI.Xaml.Shapes.Rectangle#BackgroundStroke
    styles:
      - Visibility=Collapsed
  - target: SystemTray.SystemTrayFrame
    styles:
      - Width=Auto
      - HorizontalAlignment=Right
      - Height=40
      - VerticalAlignment=Center
      - Margin=0,0,$TrayRightMargin,0
      - Background:=$Background
  - target: Taskbar.TaskbarExtensionElement > ContentPresenter > SystemTray.SystemTrayFrame
    styles:
      - ActualWidth=>TrayInFrameWidth
      - Margin={{$TrayInFrame?2*$SideMargin-$TrayRightMargin:0}},{{$TrayInFrame?2:0}},{{$TrayInFrame?$TrayRightMargin-2*$SideMargin:0}},{{$TrayInFrame?-2:0}}
      - // Where TrayInFrame is set, the tray item ends twice SideMargin before the frame's right edge. Moves the tray to TrayRightMargin from the edge as on other builds, without changing the item's width.
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=Transparent
      - CornerRadius=6
  - target: SearchUx.SearchUI.SearchIconButton
    styles:
      - Width=48
      - MinWidth=48
      - MaxWidth=48
      - Margin=0
  - target: ComposerTaskbarUX.SystemComposerEntryButton > Grid > * > Grid#RootPanel
    styles:
      - Margin=2,0,2,0
  - target: Taskbar.TaskListButton
    styles:
      - Height=60
      - MinHeight=60
      - MaxHeight=60
      - Padding=0
      - Margin=0
      - VerticalAlignment=Center
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - Margin={{$TrayInFrame?0:skip()}},0,{{2*$SideMargin}},5
      - // Where TrayInFrame is set, keeps the repeater at the frame's top left corner with the background's size, and the items take the background's offset instead.
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton
    styles:
      - Margin={{$TrayInFrame?$SideMargin:skip()}},2,{{-($SideMargin)}},-2
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskbarExtensionElement > ContentPresenter > SearchUx.SearchUI.SearchButtonControl, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskbarExtensionElement > ContentPresenter > ComposerTaskbarUX.SystemComposerEntryButton
    styles:
      - Margin={{$TrayInFrame?$SideMargin:skip()}},2,{{-($SideMargin)}},-2
      - // The search and tray items keep Explorer's margins, which include the gap before the tray. The search button and the tray take the offset instead.
  - target: Taskbar.TaskListButton > Grid#IconPanel, Taskbar.TaskListButton > Taskbar.TaskListLabeledButtonPanel
    styles:
      - Height=60
      - MinHeight=60
      - MaxHeight=60
      - Padding=2,4,2,4
      - Margin=0
      - VerticalAlignment=Center
  - target: Taskbar.TaskListButton > Grid#IconPanel
    styles:
      - ColumnDefinitions:=<ColumnDefinitionCollection><ColumnDefinition Width="44"/><ColumnDefinition Width="*"/></ColumnDefinitionCollection>
  - target: Taskbar.TaskListButton > Taskbar.TaskListLabeledButtonPanel#IconPanel
    styles:
      - ColumnDefinitions:=<ColumnDefinitionCollection><ColumnDefinition Width="44"/><ColumnDefinition Width="Auto"/></ColumnDefinitionCollection>
  - target: Taskbar.TaskListButton > Grid#IconPanel > Border#BackgroundElement, Taskbar.TaskListButton > Taskbar.TaskListLabeledButtonPanel > Border#BackgroundElement
    styles:
      - Margin=2,0,2,0
  - target: Taskbar.TaskListButtonPanel > Grid > TextBlock, Taskbar.TaskListButtonPanel > TextBlock, SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid > Grid > TextBlock, SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid > TextBlock
    styles:
      - Visibility=Collapsed
      - Margin=0
  - target: Taskbar.TaskListButtonPanel > Grid > Grid > TextBlock
    styles:
      - Visibility=Collapsed
      - Opacity=0
      - Width=0
      - MinWidth=0
      - MaxWidth=0
  - target: Taskbar.TaskListButtonPanel > Grid > ContentPresenter > TextBlock
    styles:
      - Visibility=Collapsed
      - Opacity=0
      - Width=0
      - MinWidth=0
      - MaxWidth=0
  - target: Taskbar.TaskListButtonPanel > Grid > StackPanel > TextBlock, Taskbar.TaskListButtonPanel > StackPanel > TextBlock
    styles:
      - Visibility=Collapsed
      - Opacity=0
      - Width=0
      - MinWidth=0
      - MaxWidth=0
  - target: Taskbar.OverflowToggleButton#OverflowButton > Taskbar.TaskListButtonPanel#OverflowToggleButtonRootPanel > Windows.UI.Xaml.Controls.Grid > Windows.UI.Xaml.Controls.FontIcon#FontIcon > Windows.UI.Xaml.Controls.Grid > Windows.UI.Xaml.Controls.TextBlock, Taskbar.OverflowToggleButton#OverflowButton > Taskbar.TaskListButtonPanel#OverflowToggleButtonRootPanel > Windows.UI.Xaml.Controls.FontIcon#FontIcon > Windows.UI.Xaml.Controls.Grid > Windows.UI.Xaml.Controls.TextBlock
    styles:
      - Text=
  - target: SystemTray.Stack#ShowDesktopStack
    styles:
      - Visibility=Visible
  - target: Windows.UI.Xaml.Shapes.Rectangle#MostRecentlyUsedDivider
    styles:
      - Height=32
      - Width=2
  - target: Windows.UI.Xaml.Shapes.Rectangle#LeftOverflowButtonDivider
    styles:
      - Visibility=Collapsed
  - target: Windows.UI.Xaml.Shapes.Rectangle#RightOverflowButtonDivider
    styles:
      - Visibility=Collapsed
  - target: Windows.UI.Xaml.Controls.Border#OverflowFlyoutBackgroundBorder
    styles:
      - Background:=$Background
      - BorderBrush:=$BorderBrush
      - BorderThickness=$BorderThickness
      - CornerRadius=$CornerRadius
  - target: Windows.UI.Xaml.Controls.Grid#ConfirmatorMainGrid
    styles:
      - CornerRadius=22
      - BorderThickness=$BorderThickness
      - BorderBrush:=$BorderBrush
      - Background:=$Background
  - target: WindowsInternal.ComposableShell.Experiences.Switcher.VirtualDesktopBarElement#VirtualDesktopBar > Grid > Border
    styles:
      - BorderThickness=$BorderThickness
      - BorderBrush:=$BorderBrush
      - Background:=$Background
      - CornerRadius=$CornerRadius
  - target: Windows.UI.Xaml.Controls.Border#SnapBarBorder
    styles:
      - Background:=$Background
      - BorderBrush:=$BorderBrush
      - CornerRadius=$CornerRadius
      - BorderThickness=$BorderThickness
  - target: Windows.UI.Xaml.Controls.Border#SnapPickerBorder
    styles:
      - Background:=$Background
      - BorderBrush:=$BorderBrush
      - CornerRadius=$CornerRadius
      - BorderThickness=$BorderThickness
  - target: Windows.UI.Xaml.Controls.ToolTip > Windows.UI.Xaml.Controls.ContentPresenter#LayoutRoot
    styles:
      - Background:=$Background
      - BorderBrush:=$BorderBrush
      - BorderThickness=$BorderThickness
      - CornerRadius=1
  - target: Taskbar.TaskItemThumbnailView > Grid#BackgroundGrid > Border#BackgroundElement
    styles:
      - Background:=$Background
      - BorderBrush:=$BorderBrush
      - BorderThickness=$BorderThickness
      - CornerRadius=$CornerRadius
  - target: Taskbar.TaskItemThumbnailView > Border#BackgroundElement
    styles:
      - Background:=$Background
      - BorderBrush:=$BorderBrush
      - BorderThickness=$BorderThickness
      - CornerRadius=$CornerRadius
  - target: Taskbar.TaskItemThumbnailView > Grid > Windows.UI.Xaml.Shapes.Rectangle#BackgroundFill
    styles:
      - Fill:=$Background
      - Visibility=Visible
  - target: Popup > Windows.UI.Xaml.Controls.Border#BackgroundBorder
    styles:
      - Background:=$Background
      - BorderBrush:=$BorderBrush
      - BorderThickness=$BorderThickness
      - CornerRadius=$CornerRadius
  - target: Popup > Grid > Border
    styles:
      - Background:=$Background
      - BorderBrush:=$BorderBrush
      - BorderThickness=$BorderThickness
      - CornerRadius=$CornerRadius
  - target: WindowsInternal.ComposableShell.Experiences.Switcher.AltTab > Grid#ModalRootGrid > Border#BackgroundElement
    styles:
      - Background=Transparent
      - BorderThickness=0
      - CornerRadius=$CornerRadius
  - target: WindowsInternal.ComposableShell.Experiences.Switcher.AltTab > Grid#ModalRootGrid > Border#BackgroundElement > WindowsInternal.ComposableShell.Experiences.Switcher.SwitchItemList
    styles:
      - Background:=$Background
      - BorderBrush:=$BorderBrush
      - BorderThickness=$BorderThickness
      - CornerRadius=$CornerRadius
  - target: WindowsInternal.ComposableShell.Experiences.TextInput.Common.InputSwitcher
    styles:
      - Background:=$Background
      - BorderBrush:=$BorderBrush
      - BorderThickness=$BorderThickness
      - CornerRadius=$CornerRadius
      - Padding=6
  - target: WindowsInternal.ComposableShell.Experiences.TextInput.Common.InputSwitcher > ContentControl > ContentPresenter > Grid
    styles:
      - Background:=$Background
      - BorderBrush:=$BorderBrush
      - BorderThickness=$BorderThickness
      - CornerRadius=$CornerRadius
  - target: WindowsInternal.ComposableShell.Experiences.TextInput.Common.InputSwitcher > ContentControl > ContentPresenter > Grid > Border
    styles:
      - Background:=$Background
      - BorderBrush:=$BorderBrush
      - BorderThickness=$BorderThickness
      - CornerRadius=$CornerRadius
  - target: Popup > Windows.UI.Xaml.Controls.Border#InputSwitcherPopupBorder
    styles:
      - Background:=$Background
      - BorderBrush:=$BorderBrush
      - BorderThickness=$BorderThickness
      - CornerRadius=$CornerRadius
  - target: Taskbar.TaskbarBackground#HoverFlyoutBackgroundControl > Grid > Rectangle#BackgroundFill
    styles:
      - Fill:=$Background
      - Visibility=Visible
themeResourceVariables:
  - MediumTaskbarButtonExtent=48
  - SmallTaskbarButtonExtent=48
```
</details>
