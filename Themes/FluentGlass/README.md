# ✦ FluentGlass theme for Windows 11 Taskbar Styler

A Fluent Design-inspired glass taskbar theme for Windows 11. FluentGlass blends transparency, blur, and subtle depth visuals to create a clean, modern, and floating dock experience that feels native to Windows 11.

**Author**: [heartovation](https://github.com/heartovation)

![Screenshot](screenshot.png)

## ✨ Overview

FluentGlass reimagines the default taskbar with:

* Smooth glass-like blur
* Rounded floating layout
* Subtle borders and depth
* Polished hover and active states

Inspired by Microsoft’s Fluent Design System, this theme focuses on clarity, softness, and visual balance.

## Features

- **Fluent Glass Style**: Rich background blur powered natively by `WindhawkBlur`
- **Subtle Gradient Borders**: Linear gradient edge styling that highlights the float effect
- **Centered Layout**: Keeps taskbar content grouped nicely using a defined frame width
- **Interactive Feedback**: Integrated hover glows, enhanced pressed states, and clean running indicators utilizing your system's accent color

## Suggested Windows settings

- Use the default taskbar alignment (center).
- Works out-of-the-box with both Windows light and dark system modes.
- The theme sets the taskbar height itself (`TaskbarHeight` + `BottomGap`), so
  the [Taskbar height and icon size](https://windhawk.net/mods/taskbar-icon-size)
  mod isn't needed.

## Customization

To customize the theme's appearance, you can modify or append the following properties under the `styleConstants` section in the mod's settings.

### Taskbar Frame Width
Set `TaskbarFrameWidth` to match your screen real estate or layout preferences:
* `TaskbarFrameWidth=1280` → Standard wide layout (default)
* `TaskbarFrameWidth=1000` → Tighter, compact dock layout for smaller screens

### Taskbar Sizing
Modify `TaskbarHeight`, `BottomGap` and `IconHeight` to change the vertical sizing:
* `TaskbarHeight=50` → Custom taller height for the glass bar (default)
* `BottomGap=12` → Space between the glass bar and the bottom of the screen (default)
* `IconHeight=54` → Sizing constraint variable for the taskbar icons (default)

### Icon Spacing & Margins
Adjust the gap and hover target boundaries using the extracted variables:
* `ItemMargin=4,2,4,2` → Side-by-side gap spacing between individual buttons (default)
* `ItemPadding=8,6,8,6` → Internal spacing layout inside the icon hover background (default)

### Glass Blur Strength
Set `BlurAmount` to change the intensity of the glass blur:
* `BlurAmount="22"` → Balanced, legible glass effect (default)
* `BlurAmount="40"` → Heavy frosted glass appearance
* `BlurAmount="10"` → Ultra-clear translucent look

### Transparency & Tint Opacity
Modify `TintOpacity` to adjust how much the underlying system background color blends into the glass:
* `TintOpacity="0.15"` → Highly transparent glass (default)
* `TintOpacity="0.30"` → More solid, vibrant tinting

### Corner Radius
Set `GlobalRadius` to change the roundness of the taskbar and its elements:
* `GlobalRadius=8` → Subtle, native modern rounded corners (default)
* `GlobalRadius=16` → Aggressive rounded dock aesthetic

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
  - TaskbarFrameWidth=1280
  - TaskbarHeight=50
  - BottomGap=12
  - IconHeight=54
  - GlobalRadius=8
  - ItemMargin=4,2,4,2
  - ItemPadding=8,6,8,6
  - LiquidBackground=<WindhawkBlur BlurAmount="22" TintColor="{ThemeResource SystemAltLowColor}" TintOpacity="0.15" />
  - LiquidBorder=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#50808080" Offset="0.0" /><GradientStop Color="#50404040" Offset="1" /></LinearGradientBrush>
  - // Builds where the tray is an item of the taskbar frame, with a horizontal taskbar. The frame stays at the taskbar's left edge and the repeater at the frame's top left corner there, since Explorer places the tray, its flyouts and the jump lists as if the repeater started there.
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
controlStyles:
  - target: ScrollViewer > ScrollContentPresenter > Border > Grid
    styles:
      - ColumnDefinitions:=<ColumnDefinitionCollection><ColumnDefinition Width="*"/><ColumnDefinition Width="Auto"/><ColumnDefinition Width="Auto"/><ColumnDefinition Width="*"/></ColumnDefinitionCollection>
      - HorizontalAlignment=Stretch
  - target: Taskbar.TaskbarFrame > Grid#RootGrid@DockingStates
    styles:
      - Tag=horizontal
      - Tag@DockedLeft=vertical
      - Tag@DockedRight=vertical
      - Tag=>taskbarDock
  - target: Taskbar.TaskbarFrame
    styles:
      - Grid.Column=1
      - Width={{taskbarDock==`vertical`?skip():$TrayInFrame?`Auto`:$TaskbarFrameWidth}}
      - MinWidth={{$TrayInFrame?max(containerGridWidth,$TaskbarFrameWidth):skip()}}
      - // Spans the taskbar, so that an auto-hidden taskbar comes back wherever the pointer reaches the screen edge.
      - Height={{taskbarDock==`vertical`?skip():($TaskbarHeight+$BottomGap)}}
      - MinHeight={{$TaskbarHeight+$BottomGap}}
      - HorizontalAlignment={{$TrayInFrame?`Left`:`Center`}}
      - VerticalAlignment=Center
      - Padding=0
  - target: Taskbar.TaskbarBackground#BackgroundControl
    styles:
      - Visibility={{$TrayInFrame?`Visible`:`Collapsed`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`$LiquidBackground`:skip()}}
      - BorderBrush:={{$TrayInFrame?`$LiquidBorder`:skip()}}
      - BorderThickness={{$TrayInFrame?`0.5,1,0.5,1`:skip()}}
      - CornerRadius={{$TrayInFrame?$GlobalRadius:skip()}}
      - Margin={{$TrayInFrame?max((containerGridWidth-$TaskbarFrameWidth)/2,0):skip()}},0,{{$TrayInFrame?max((containerGridWidth-$TaskbarFrameWidth)/2,0):skip()}},$BottomGap
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid > Rectangle
    styles:
      - Visibility=Collapsed
  - target: Grid#RootGrid
    styles:
      - Background:={{$TrayInFrame?skip():`$LiquidBackground`}}
      - BorderBrush:={{$TrayInFrame?skip():`$LiquidBorder`}}
      - BorderThickness={{$TrayInFrame?0:`0.5,1,0.5,1`}}
      - CornerRadius={{$TrayInFrame?0:$GlobalRadius}}
      - Margin=0,0,0,{{$TrayInFrame?0:$BottomGap}}
      - // Where TrayInFrame is set, the taskbar background and the repeater take the bottom gap instead, since an auto-hidden taskbar doesn't come back on hover while the root grid has vertical margins.
      - Padding=0
  - target: SystemTray.SystemTrayFrame
    styles:
      - Grid.Column=1
      - HorizontalAlignment=Right
      - VerticalAlignment=Center
      - Height=$TaskbarHeight
      - MinWidth=250
      - Margin={{$TrayInFrame?max((containerGridWidth-$TaskbarFrameWidth)/2,0):0}},0,{{$TrayInFrame?-max((containerGridWidth-$TaskbarFrameWidth)/2,0):0}},{{$TrayInFrame?0:$BottomGap}}
      - // On builds where the tray is an item of the taskbar frame, moves the tray by the bar offset like the items. The negative right margin keeps the tray item's width independent of the offset.
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background=Transparent
      - BorderThickness=0
      - VerticalAlignment=Center
      - CornerRadius=$GlobalRadius
      - Height=50
      - Margin=0
  - target: StackPanel#SystemTrayStack
    styles:
      - VerticalAlignment=Center
  - target: Border#OverflowFlyoutBackgroundBorder
    styles:
      - Background:=$LiquidBackground
      - BorderBrush:=$LiquidBorder
      - BorderThickness=0.5,1,0.5,1
      - CornerRadius=$GlobalRadius
  - target: Taskbar.SearchBoxButton, SearchUx.SearchUI.SearchButtonControl, ComposerTaskbarUX.SystemComposerEntryButton
    styles:
      - Margin=$ItemMargin
      - Padding=$ItemPadding
      - VerticalAlignment=Center
      - Height=$IconHeight
  - target: Taskbar.AugmentedEntryPointButton
    styles:
      - Margin=$ItemMargin
      - RenderTransform:=<TranslateTransform X="{{$TrayInFrame?max((containerGridWidth-$TaskbarFrameWidth)/2,0):skip()}}" />
      - // Where TrayInFrame is set, moves the button by the bar offset without changing the layout, which keeps Explorer's gap after it.
      - Padding=$ItemPadding
      - VerticalAlignment=Center
      - Height=$IconHeight
  - target: Taskbar.TaskListButton, Taskbar.ExperienceToggleButton
    styles:
      - Margin={{$TrayInFrame?max((containerGridWidth-$TaskbarFrameWidth)/2,0):`$ItemMargin`}}{{$TrayInFrame?`,0,`:``}}{{$TrayInFrame?-max((containerGridWidth-$TaskbarFrameWidth)/2,0):``}}{{$TrayInFrame?`,0`:``}}
      - // On builds where the tray is an item of the taskbar frame, moves each item by the bar offset, with the item margin on its template root below. The negative right margin keeps the item's width, and so the repeater's, independent of the offset.
      - Padding=$ItemPadding
      - VerticalAlignment=Center
      - Height=$IconHeight
  - target: Taskbar.TaskListButton > Grid#IconPanel, Taskbar.TaskListButton > Taskbar.TaskListLabeledButtonPanel#IconPanel, Taskbar.ExperienceToggleButton > Taskbar.TaskListButtonPanel
    styles:
      - Margin={{$TrayInFrame?`$ItemMargin`:skip()}}
  - target: Grid#IconPanel@CommonStates > Border#BackgroundElement, Taskbar.TaskListLabeledButtonPanel@CommonStates > Border#BackgroundElement, Taskbar.TaskListButtonPanel@CommonStates > Grid > Border#BackgroundElement, Taskbar.TaskListButtonPanel@CommonStates > Border#BackgroundElement, SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel@CommonStates > Grid > Border#BackgroundElement, SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel@CommonStates > Border#BackgroundElement, ComposerTaskbarUX.SystemComposerEntryButton > Grid@IconChromeStates > * > Grid#RootPanel > Border#BackgroundElement
    styles:
      - CornerRadius=$GlobalRadius
      - BorderThickness=0
      - VerticalAlignment=Stretch
      - HorizontalAlignment=Stretch
      - Background@InactivePointerOver:=<WindhawkBlur BlurAmount="10" TintColor="{ThemeResource SystemAccentColor}" TintOpacity="0.18" />
      - Background@InactivePressed:=<WindhawkBlur BlurAmount="15" TintColor="{ThemeResource SystemAccentColor}" TintOpacity="0.25" />
      - Background@ActivePressed:=<WindhawkBlur BlurAmount="15" TintColor="{ThemeResource SystemAccentColor}" TintOpacity="0.25" />
      - Background@ActiveNormal:=<WindhawkBlur BlurAmount="4" TintColor="{ThemeResource SystemAccentColor}" TintOpacity="0.32" />
      - Background@ActivePointerOver:=<WindhawkBlur BlurAmount="4" TintColor="{ThemeResource SystemAccentColor}" TintOpacity="0.4" />
      - Background@MultiWindowPointerOver:=<WindhawkBlur BlurAmount="10" TintColor="{ThemeResource SystemAccentColor}" TintOpacity="0.18" />
      - Background@MultiWindowPressed:=<WindhawkBlur BlurAmount="15" TintColor="{ThemeResource SystemAccentColor}" TintOpacity="0.25" />
      - Background@MultiWindowActive:=<WindhawkBlur BlurAmount="4" TintColor="{ThemeResource SystemAccentColor}" TintOpacity="0.32" />
  - target: Rectangle#RunningIndicator
    styles:
      - Visibility=Visible
      - Fill={ThemeResource SystemAccentColor}
      - Height=4
      - Width=30
      - RadiusX=2
      - RadiusY=2
      - VerticalAlignment=Bottom
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - VerticalAlignment=Center
      - Margin={{$TrayInFrame?`0,0,0,$BottomGap`:skip()}}
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - Width={{$TrayInFrame?$TaskbarFrameWidth:skip()}}
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton
    styles:
      - Margin={{$TrayInFrame?max((containerGridWidth-$TaskbarFrameWidth)/2,0):skip()}},0,{{$TrayInFrame?-max((containerGridWidth-$TaskbarFrameWidth)/2,0):skip()}},0
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskbarExtensionElement > ContentPresenter > SearchUx.SearchUI.SearchButtonControl, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskbarExtensionElement > ContentPresenter > ComposerTaskbarUX.SystemComposerEntryButton
    styles:
      - RenderTransform:=<TranslateTransform X="{{$TrayInFrame?max((containerGridWidth-$TaskbarFrameWidth)/2,0):skip()}}" />
      - // The search and tray items keep Explorer's margins, which include the gap before the tray. A transform moves the search button, which keeps its item margin, and the tray takes the offset as a margin.
  - target: Grid#AugmentedEntryPointContentGrid
    styles:
      - Margin=5,0,0,0
      - VerticalAlignment=Center
  - target: Taskbar.TaskbarExtensionElement > ContentPresenter > SystemTray.SystemTrayFrame
    styles:
      - ActualWidth=>TrayInFrameWidth
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>containerGridWidth
```
</details>
