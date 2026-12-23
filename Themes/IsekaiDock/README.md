# IsekaiDock theme for Windows 11 Taskbar Styler

**Author**: [Ahmed Shaikh (Fusionforge19)](https://github.com/Fusionforge19)

![Screenshot](screenshot.png)

## Notes

A floating anime-inspired taskbar dock, with the system tray in a matching pill at the far right. The default configuration is **Frost Realm**, and 48 additional color/shape presets are provided [below](#presets) via `styleConstants`.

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
  - FrameMarginX=60
  - FrameTopGap=0
  - FrameBottomGap=6
  - DockBackground=<AcrylicBrush TintColor="#B4DFEA" TintOpacity="0.88" FallbackColor="#B4DFEA" />
  - DockCornerRadius=14
  - DockBorderThickness=1
  - DockBorderBrush=<SolidColorBrush Color="#60FFFFFF" />
  - ButtonCornerRadius=8
  - ButtonMargin=2,2,2,2
  - ButtonBorderThickness=1
  - ButtonBorderBrush=<SolidColorBrush Color="#F4FBFF" />
  - ButtonBgInactiveHover=#256FA9C4
  - ButtonBgActive=#356FA9C4
  - ButtonBgActiveHover=#45F4FBFF
  - ButtonBgInactivePressed=#30F4FBFF
  - ButtonBgActivePressed=#506FA9C4
  - ButtonBgMulti=#186FA9C4
  - ButtonBgMultiHover=#306FA9C4
  - ButtonBgMultiActive=#406FA9C4
  - IndicatorRadiusX=3
  - IndicatorRadiusY=3
  - IndicatorHeight=6
  - IndicatorWidth=6
  - IndicatorFill=#6FA9C4
  - IndicatorActiveFill=#F4FBFF
  - IndicatorActiveWidth=8
  - TrayBackground=<AcrylicBrush TintColor="#B4DFEA" TintOpacity="0.88" FallbackColor="#B4DFEA" />
  - TrayMargin=0,4,8,4
  - TrayCornerRadius=6
  - TrayBorderThickness=1
  - TrayBorderBrush=<SolidColorBrush Color="#60FFFFFF" />
  - SearchCornerRadius=8
  - SearchBackground=#206FA9C4
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - DockOffset=max(min((DockContainerWidth-DockRepeaterWidth-16+TrayInFrameWidth)/2,DockContainerWidth-DockRepeaterWidth-16),0)
  - TrayGap=max(DockContainerWidth-DockRepeaterWidth-8-$DockOffset,0)
controlStyles:
  - target: Taskbar.TaskbarFrame > Grid#RootGrid@DockingStates
    styles:
      - Tag=horizontal
      - Tag@DockedLeft=vertical
      - Tag@DockedRight=vertical
      - Tag=>taskbarDock
  - target: Taskbar.TaskbarFrame
    styles:
      - Width={{taskbarDock==`vertical`?skip():`Auto`}}
      - HorizontalAlignment={{taskbarDock==`vertical`?skip():$TrayInFrame?`Left`:`Center`}}
      - Margin={{$TrayInFrame?0:$FrameMarginX}},{{$TrayInFrame?0:$FrameTopGap}},{{$TrayInFrame?0:$FrameMarginX}},{{$TrayInFrame?0:$FrameBottomGap}}
      - MinWidth={{$TrayInFrame?$DockOffset+DockRepeaterWidth-TrayInFrameWidth+16:skip()}}
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>DockContainerWidth
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:={{$TrayInFrame?skip():`$DockBackground`}}
      - Padding={{$TrayInFrame?0:`8,0,8,0`}}
      - CornerRadius={{$TrayInFrame?0:`$DockCornerRadius`}}
      - BorderThickness={{$TrayInFrame?0:`$DockBorderThickness`}}
      - BorderBrush:={{$TrayInFrame?skip():`$DockBorderBrush`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - ActualWidth=>DockRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton
    styles:
      - Margin={{$TrayInFrame?8+$DockOffset:skip()}},{{$TrayInFrame?$FrameTopGap:skip()}},{{$TrayInFrame?-(8+$DockOffset):skip()}},{{$TrayInFrame?$FrameBottomGap:skip()}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`$DockBackground`:skip()}}
      - Margin={{$TrayInFrame?$DockOffset:skip()}},{{$TrayInFrame?$FrameTopGap:skip()}},{{$TrayInFrame?max(TrayInFrameWidth-16-$DockOffset,0):skip()}},{{$TrayInFrame?$FrameBottomGap:skip()}}
      - CornerRadius={{$TrayInFrame?`$DockCornerRadius`:skip()}}
      - BorderThickness={{$TrayInFrame?`$DockBorderThickness`:skip()}}
      - BorderBrush:={{$TrayInFrame?`$DockBorderBrush`:skip()}}
  - target: Taskbar.TaskbarExtensionElement > ContentPresenter > SystemTray.SystemTrayFrame
    styles:
      - ActualWidth=>TrayInFrameWidth
      - Margin={{$TrayInFrame?$TrayGap:skip()}},0,{{$TrayInFrame?-$TrayGap:skip()}},0
  - target: Taskbar.TaskbarExtensionElement
    styles:
      - Margin={{$TrayInFrame?8+$DockOffset:skip()}},0,{{$TrayInFrame?-(8+$DockOffset):skip()}},0
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid > Rectangle#BackgroundFill
    styles:
      - Visibility=Collapsed
  - target: Rectangle#BackgroundStroke
    styles:
      - Visibility=Collapsed
  - target: Taskbar.TaskListButtonPanel@CommonStates > Grid > Border#BackgroundElement, Taskbar.TaskListButtonPanel@CommonStates > Border#BackgroundElement
    styles:
      - CornerRadius=$ButtonCornerRadius
      - Margin=$ButtonMargin
      - BorderThickness=$ButtonBorderThickness
      - BorderBrush:=$ButtonBorderBrush
      - Background@InactivePointerOver=$ButtonBgInactiveHover
      - Background@ActiveNormal=$ButtonBgActive
      - Background@ActivePointerOver=$ButtonBgActiveHover
      - Background@InactivePressed=$ButtonBgInactivePressed
      - Background@ActivePressed=$ButtonBgActivePressed
      - Background@MultiWindowNormal=$ButtonBgMulti
      - Background@MultiWindowPointerOver=$ButtonBgMultiHover
      - Background@MultiWindowActive=$ButtonBgMultiActive
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=$IndicatorRadiusX
      - RadiusY=$IndicatorRadiusY
      - Height=$IndicatorHeight
      - Width=$IndicatorWidth
      - Fill=$IndicatorFill
      - Fill@ActiveRunningIndicator=$IndicatorActiveFill
      - Width@ActiveRunningIndicator=$IndicatorActiveWidth
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=$TrayBackground
      - Margin=$TrayMargin
      - CornerRadius=$TrayCornerRadius
      - BorderThickness=$TrayBorderThickness
      - BorderBrush:=$TrayBorderBrush
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=$SearchCornerRadius
      - Background:=$SearchBackground
  - target: SystemTray.ChevronIconView
    styles:
      - Padding=0
  - target: SystemTray.NotifyIconView#NotifyItemIcon
    styles:
      - Padding=0
  - target: SystemTray.OmniButton
    styles:
      - Padding=0
  - target: SystemTray.CopilotIcon
    styles:
      - Padding=0
  - target: SystemTray.Stack#ShowDesktopStack
    styles:
      - Margin=0,-4,-8,-4
```
</details>

## Presets

To switch to a preset, replace the entire `styleConstants` section in the mod's textual settings with the preset's `styleConstants` block below.

### 03. Golden Ascent

Slanted parallelogram dock with luminous gold border

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - FrameMarginX=120
  - FrameTopGap=0
  - FrameBottomGap=6
  - DockBackground=<AcrylicBrush TintColor="#F6C84C" TintOpacity="0.9" FallbackColor="#F6C84C" />
  - DockCornerRadius=16,4,16,4
  - DockBorderThickness=2
  - DockBorderBrush=<SolidColorBrush Color="#FFF4CF" />
  - ButtonCornerRadius=8,2,8,2
  - ButtonMargin=3,2,3,2
  - ButtonBorderThickness=0
  - ButtonBorderBrush=<SolidColorBrush Color="Transparent" />
  - ButtonBgInactiveHover=#253F86D6
  - ButtonBgActive=#353F86D6
  - ButtonBgActiveHover=#45FFF4CF
  - ButtonBgInactivePressed=#30FFF4CF
  - ButtonBgActivePressed=#503F86D6
  - ButtonBgMulti=#183F86D6
  - ButtonBgMultiHover=#303F86D6
  - ButtonBgMultiActive=#403F86D6
  - IndicatorRadiusX=2
  - IndicatorRadiusY=2
  - IndicatorHeight=4
  - IndicatorWidth=14
  - IndicatorFill=#3F86D6
  - IndicatorActiveFill=#FFF4CF
  - IndicatorActiveWidth=22
  - TrayBackground=<AcrylicBrush TintColor="#F6C84C" TintOpacity="0.9" FallbackColor="#F6C84C" />
  - TrayMargin=-2,-4,-2,-4
  - TrayCornerRadius=12,3,12,3
  - TrayBorderThickness=1.5
  - TrayBorderBrush=<SolidColorBrush Color="#FFF4CF" />
  - SearchCornerRadius=8,2,8,2
  - SearchBackground=#203F86D6
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - DockOffset=max(min((DockContainerWidth-DockRepeaterWidth-16+TrayInFrameWidth)/2,DockContainerWidth-DockRepeaterWidth-16),0)
  - TrayGap=max(DockContainerWidth-DockRepeaterWidth-8-$DockOffset,0)
```
</details>

### 04. Moonlit Blade

Slim floating teal pill with double thin border

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - FrameMarginX=150
  - FrameTopGap=0
  - FrameBottomGap=8
  - DockBackground=<AcrylicBrush TintColor="#5FB3AE" TintOpacity="0.9" FallbackColor="#5FB3AE" />
  - DockCornerRadius=22
  - DockBorderThickness=1.5
  - DockBorderBrush=<SolidColorBrush Color="#2E8C88" />
  - ButtonCornerRadius=12
  - ButtonMargin=1,2,1,2
  - ButtonBorderThickness=0
  - ButtonBorderBrush=<SolidColorBrush Color="Transparent" />
  - ButtonBgInactiveHover=#252E8C88
  - ButtonBgActive=#352E8C88
  - ButtonBgActiveHover=#45F2A6A0
  - ButtonBgInactivePressed=#30F2A6A0
  - ButtonBgActivePressed=#502E8C88
  - ButtonBgMulti=#182E8C88
  - ButtonBgMultiHover=#302E8C88
  - ButtonBgMultiActive=#402E8C88
  - IndicatorRadiusX=1.5
  - IndicatorRadiusY=1.5
  - IndicatorHeight=3
  - IndicatorWidth=12
  - IndicatorFill=#2E8C88
  - IndicatorActiveFill=#F2A6A0
  - IndicatorActiveWidth=18
  - TrayBackground=<AcrylicBrush TintColor="#5FB3AE" TintOpacity="0.9" FallbackColor="#5FB3AE" />
  - TrayMargin=-2,-4,-2,-4
  - TrayCornerRadius=18
  - TrayBorderThickness=1.5
  - TrayBorderBrush=<SolidColorBrush Color="#2E8C88" />
  - SearchCornerRadius=16
  - SearchBackground=#202E8C88
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - DockOffset=max(min((DockContainerWidth-DockRepeaterWidth-16+TrayInFrameWidth)/2,DockContainerWidth-DockRepeaterWidth-16),0)
  - TrayGap=max(DockContainerWidth-DockRepeaterWidth-8-$DockOffset,0)
```
</details>

### 05. Cursed Night

Chamfered indigo bar with soft inner glow

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - FrameMarginX=0
  - FrameTopGap=2
  - FrameBottomGap=0
  - DockBackground=<AcrylicBrush TintColor="#7C86D6" TintOpacity="0.9" FallbackColor="#7C86D6" />
  - DockCornerRadius=8
  - DockBorderThickness=1
  - DockBorderBrush=<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#5560B8" Offset="0"/><GradientStop Color="#D8CCFF" Offset="0.5"/><GradientStop Color="#5560B8" Offset="1"/></LinearGradientBrush>
  - ButtonCornerRadius=6
  - ButtonMargin=2,2,2,2
  - ButtonBorderThickness=0
  - ButtonBorderBrush=<SolidColorBrush Color="Transparent" />
  - ButtonBgInactiveHover=#255560B8
  - ButtonBgActive=#355560B8
  - ButtonBgActiveHover=#45D8CCFF
  - ButtonBgInactivePressed=#30D8CCFF
  - ButtonBgActivePressed=#505560B8
  - ButtonBgMulti=#185560B8
  - ButtonBgMultiHover=#305560B8
  - ButtonBgMultiActive=#405560B8
  - IndicatorRadiusX=1.5
  - IndicatorRadiusY=1.5
  - IndicatorHeight=3
  - IndicatorWidth=16
  - IndicatorFill=#5560B8
  - IndicatorActiveFill=#D8CCFF
  - IndicatorActiveWidth=22
  - TrayBackground=<AcrylicBrush TintColor="#7C86D6" TintOpacity="0.9" FallbackColor="#7C86D6" />
  - TrayMargin=-2,-3,-2,-3
  - TrayCornerRadius=8
  - TrayBorderThickness=1
  - TrayBorderBrush=<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#5560B8" Offset="0"/><GradientStop Color="#D8CCFF" Offset="0.5"/><GradientStop Color="#5560B8" Offset="1"/></LinearGradientBrush>
  - SearchCornerRadius=8
  - SearchBackground=#205560B8
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - DockOffset=max(min((DockContainerWidth-DockRepeaterWidth-16+TrayInFrameWidth)/2,DockContainerWidth-DockRepeaterWidth-16),0)
  - TrayGap=max(DockContainerWidth-DockRepeaterWidth-8-$DockOffset,0)
```
</details>

### 07. Sunset Voyage

Wide rounded rectangle with warm apricot floating gap

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - FrameMarginX=60
  - FrameTopGap=0
  - FrameBottomGap=6
  - DockBackground=<AcrylicBrush TintColor="#5EB8D8" TintOpacity="0.88" FallbackColor="#5EB8D8" />
  - DockCornerRadius=14
  - DockBorderThickness=1.5
  - DockBorderBrush=<SolidColorBrush Color="#FFC98A" />
  - ButtonCornerRadius=8
  - ButtonMargin=2,2,2,2
  - ButtonBorderThickness=0
  - ButtonBorderBrush=<SolidColorBrush Color="Transparent" />
  - ButtonBgInactiveHover=#252F8DB5
  - ButtonBgActive=#352F8DB5
  - ButtonBgActiveHover=#45FFC98A
  - ButtonBgInactivePressed=#30FFC98A
  - ButtonBgActivePressed=#502F8DB5
  - ButtonBgMulti=#182F8DB5
  - ButtonBgMultiHover=#302F8DB5
  - ButtonBgMultiActive=#402F8DB5
  - IndicatorRadiusX=1.5
  - IndicatorRadiusY=1.5
  - IndicatorHeight=3
  - IndicatorWidth=16
  - IndicatorFill=#2F8DB5
  - IndicatorActiveFill=#FFC98A
  - IndicatorActiveWidth=22
  - TrayBackground=<AcrylicBrush TintColor="#5EB8D8" TintOpacity="0.88" FallbackColor="#5EB8D8" />
  - TrayMargin=-2,-4,-2,-4
  - TrayCornerRadius=12
  - TrayBorderThickness=1.5
  - TrayBorderBrush=<SolidColorBrush Color="#FFC98A" />
  - SearchCornerRadius=10
  - SearchBackground=#202F8DB5
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - DockOffset=max(min((DockContainerWidth-DockRepeaterWidth-16+TrayInFrameWidth)/2,DockContainerWidth-DockRepeaterWidth-16),0)
  - TrayGap=max(DockContainerWidth-DockRepeaterWidth-8-$DockOffset,0)
```
</details>

### 08. Hidden Village

Compact centered bar with warm amber underline

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - FrameMarginX=160
  - FrameTopGap=0
  - FrameBottomGap=6
  - DockBackground=<AcrylicBrush TintColor="#F0A66F" TintOpacity="0.9" FallbackColor="#F0A66F" />
  - DockCornerRadius=20
  - DockBorderThickness=0,0,0,3
  - DockBorderBrush=<SolidColorBrush Color="#D97A34" />
  - ButtonCornerRadius=10
  - ButtonMargin=2,2,2,2
  - ButtonBorderThickness=0
  - ButtonBorderBrush=<SolidColorBrush Color="Transparent" />
  - ButtonBgInactiveHover=#25D97A34
  - ButtonBgActive=#35D97A34
  - ButtonBgActiveHover=#458FC47E
  - ButtonBgInactivePressed=#308FC47E
  - ButtonBgActivePressed=#50D97A34
  - ButtonBgMulti=#18D97A34
  - ButtonBgMultiHover=#30D97A34
  - ButtonBgMultiActive=#40D97A34
  - IndicatorRadiusX=2
  - IndicatorRadiusY=2
  - IndicatorHeight=4
  - IndicatorWidth=14
  - IndicatorFill=#D97A34
  - IndicatorActiveFill=#8FC47E
  - IndicatorActiveWidth=20
  - TrayBackground=<AcrylicBrush TintColor="#F0A66F" TintOpacity="0.9" FallbackColor="#F0A66F" />
  - TrayMargin=-2,-4,-2,-4
  - TrayCornerRadius=16
  - TrayBorderThickness=0,0,0,3
  - TrayBorderBrush=<SolidColorBrush Color="#D97A34" />
  - SearchCornerRadius=14
  - SearchBackground=#20D97A34
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - DockOffset=max(min((DockContainerWidth-DockRepeaterWidth-16+TrayInFrameWidth)/2,DockContainerWidth-DockRepeaterWidth-16),0)
  - TrayGap=max(DockContainerWidth-DockRepeaterWidth-8-$DockOffset,0)
```
</details>

### 09. Spirit Blade

Split monochrome dock with crisp coral accents

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - FrameMarginX=180
  - FrameTopGap=0
  - FrameBottomGap=8
  - DockBackground=<AcrylicBrush TintColor="#9AA3B5" TintOpacity="0.9" FallbackColor="#9AA3B5" />
  - DockCornerRadius=0
  - DockBorderThickness=1
  - DockBorderBrush=<SolidColorBrush Color="#6B7488" />
  - ButtonCornerRadius=0
  - ButtonMargin=2,2,2,2
  - ButtonBorderThickness=0
  - ButtonBorderBrush=<SolidColorBrush Color="Transparent" />
  - ButtonBgInactiveHover=#256B7488
  - ButtonBgActive=#356B7488
  - ButtonBgActiveHover=#45FFA46B
  - ButtonBgInactivePressed=#30FFA46B
  - ButtonBgActivePressed=#506B7488
  - ButtonBgMulti=#186B7488
  - ButtonBgMultiHover=#306B7488
  - ButtonBgMultiActive=#406B7488
  - IndicatorRadiusX=0
  - IndicatorRadiusY=0
  - IndicatorHeight=3
  - IndicatorWidth=16
  - IndicatorFill=#6B7488
  - IndicatorActiveFill=#FFA46B
  - IndicatorActiveWidth=22
  - TrayBackground=<AcrylicBrush TintColor="#9AA3B5" TintOpacity="0.9" FallbackColor="#9AA3B5" />
  - TrayMargin=-2,-4,-2,-4
  - TrayCornerRadius=0
  - TrayBorderThickness=1
  - TrayBorderBrush=<SolidColorBrush Color="#6B7488" />
  - SearchCornerRadius=0
  - SearchBackground=#206B7488
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - DockOffset=max(min((DockContainerWidth-DockRepeaterWidth-16+TrayInFrameWidth)/2,DockContainerWidth-DockRepeaterWidth-16),0)
  - TrayGap=max(DockContainerWidth-DockRepeaterWidth-8-$DockOffset,0)
```
</details>

### 10. Ember Hunter

Soft terracotta outlined bar with warm sand highlights

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - FrameMarginX=0
  - FrameTopGap=2
  - FrameBottomGap=0
  - DockBackground=<AcrylicBrush TintColor="#A8574A" TintOpacity="0.92" FallbackColor="#A8574A" />
  - DockCornerRadius=4
  - DockBorderThickness=2
  - DockBorderBrush=<SolidColorBrush Color="#7D3A30" />
  - ButtonCornerRadius=3
  - ButtonMargin=2,2,2,2
  - ButtonBorderThickness=0
  - ButtonBorderBrush=<SolidColorBrush Color="Transparent" />
  - ButtonBgInactiveHover=#257D3A30
  - ButtonBgActive=#357D3A30
  - ButtonBgActiveHover=#45E8D5C4
  - ButtonBgInactivePressed=#30E8D5C4
  - ButtonBgActivePressed=#507D3A30
  - ButtonBgMulti=#187D3A30
  - ButtonBgMultiHover=#307D3A30
  - ButtonBgMultiActive=#407D3A30
  - IndicatorRadiusX=1
  - IndicatorRadiusY=1
  - IndicatorHeight=4
  - IndicatorWidth=14
  - IndicatorFill=#7D3A30
  - IndicatorActiveFill=#E8D5C4
  - IndicatorActiveWidth=20
  - TrayBackground=<AcrylicBrush TintColor="#A8574A" TintOpacity="0.92" FallbackColor="#A8574A" />
  - TrayMargin=-2,-3,-2,-3
  - TrayCornerRadius=4
  - TrayBorderThickness=2
  - TrayBorderBrush=<SolidColorBrush Color="#7D3A30" />
  - SearchCornerRadius=4
  - SearchBackground=#207D3A30
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - DockOffset=max(min((DockContainerWidth-DockRepeaterWidth-16+TrayInFrameWidth)/2,DockContainerWidth-DockRepeaterWidth-16),0)
  - TrayGap=max(DockContainerWidth-DockRepeaterWidth-8-$DockOffset,0)
```
</details>

### 11. Neon Runner

One-sided asymmetric bevel with soft electric border

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - FrameMarginX=80
  - FrameTopGap=0
  - FrameBottomGap=6
  - DockBackground=<AcrylicBrush TintColor="#6FD3E6" TintOpacity="0.9" FallbackColor="#6FD3E6" />
  - DockCornerRadius=16,0,16,0
  - DockBorderThickness=1.5
  - DockBorderBrush=<SolidColorBrush Color="#E9D84A" />
  - ButtonCornerRadius=8,0,8,0
  - ButtonMargin=2,2,2,2
  - ButtonBorderThickness=0
  - ButtonBorderBrush=<SolidColorBrush Color="Transparent" />
  - ButtonBgInactiveHover=#25E9D84A
  - ButtonBgActive=#35E9D84A
  - ButtonBgActiveHover=#45FF8CBF
  - ButtonBgInactivePressed=#30FF8CBF
  - ButtonBgActivePressed=#50E9D84A
  - ButtonBgMulti=#18E9D84A
  - ButtonBgMultiHover=#30E9D84A
  - ButtonBgMultiActive=#40E9D84A
  - IndicatorRadiusX=1
  - IndicatorRadiusY=1
  - IndicatorHeight=3
  - IndicatorWidth=16
  - IndicatorFill=#E9D84A
  - IndicatorActiveFill=#FF8CBF
  - IndicatorActiveWidth=24
  - TrayBackground=<AcrylicBrush TintColor="#6FD3E6" TintOpacity="0.9" FallbackColor="#6FD3E6" />
  - TrayMargin=-2,-4,-2,-4
  - TrayCornerRadius=12,0,12,0
  - TrayBorderThickness=1.5
  - TrayBorderBrush=<SolidColorBrush Color="#E9D84A" />
  - SearchCornerRadius=8,0,8,0
  - SearchBackground=#20E9D84A
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - DockOffset=max(min((DockContainerWidth-DockRepeaterWidth-16+TrayInFrameWidth)/2,DockContainerWidth-DockRepeaterWidth-16),0)
  - TrayGap=max(DockContainerWidth-DockRepeaterWidth-8-$DockOffset,0)
```
</details>

### 12. Letter Writer

Thin elegant bar with soft lavender radius and hairline gold border

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - FrameMarginX=110
  - FrameTopGap=0
  - FrameBottomGap=6
  - DockBackground=<AcrylicBrush TintColor="#CDB8EC" TintOpacity="0.9" FallbackColor="#CDB8EC" />
  - DockCornerRadius=6
  - DockBorderThickness=1
  - DockBorderBrush=<SolidColorBrush Color="#F3E3BB" />
  - ButtonCornerRadius=4
  - ButtonMargin=3,2,3,2
  - ButtonBorderThickness=0
  - ButtonBorderBrush=<SolidColorBrush Color="Transparent" />
  - ButtonBgInactiveHover=#25A48ACF
  - ButtonBgActive=#35A48ACF
  - ButtonBgActiveHover=#45F3E3BB
  - ButtonBgInactivePressed=#30F3E3BB
  - ButtonBgActivePressed=#50A48ACF
  - ButtonBgMulti=#18A48ACF
  - ButtonBgMultiHover=#30A48ACF
  - ButtonBgMultiActive=#40A48ACF
  - IndicatorRadiusX=1
  - IndicatorRadiusY=1
  - IndicatorHeight=3
  - IndicatorWidth=12
  - IndicatorFill=#A48ACF
  - IndicatorActiveFill=#F3E3BB
  - IndicatorActiveWidth=18
  - TrayBackground=<AcrylicBrush TintColor="#CDB8EC" TintOpacity="0.9" FallbackColor="#CDB8EC" />
  - TrayMargin=-2,-4,-2,-4
  - TrayCornerRadius=6
  - TrayBorderThickness=1
  - TrayBorderBrush=<SolidColorBrush Color="#F3E3BB" />
  - SearchCornerRadius=6
  - SearchBackground=#20A48ACF
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - DockOffset=max(min((DockContainerWidth-DockRepeaterWidth-16+TrayInFrameWidth)/2,DockContainerWidth-DockRepeaterWidth-16),0)
  - TrayGap=max(DockContainerWidth-DockRepeaterWidth-8-$DockOffset,0)
```
</details>

### 13. Spirit Bathhouse

Arch-topped dock with lantern-red trim

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - FrameMarginX=100
  - FrameTopGap=0
  - FrameBottomGap=6
  - DockBackground=<AcrylicBrush TintColor="#E58A82" TintOpacity="0.9" FallbackColor="#E58A82" />
  - DockCornerRadius=16,16,0,0
  - DockBorderThickness=1.5
  - DockBorderBrush=<SolidColorBrush Color="#C25A55" />
  - ButtonCornerRadius=8,8,0,0
  - ButtonMargin=2,2,2,2
  - ButtonBorderThickness=0
  - ButtonBorderBrush=<SolidColorBrush Color="Transparent" />
  - ButtonBgInactiveHover=#25C25A55
  - ButtonBgActive=#35C25A55
  - ButtonBgActiveHover=#45FFD98F
  - ButtonBgInactivePressed=#30FFD98F
  - ButtonBgActivePressed=#50C25A55
  - ButtonBgMulti=#18C25A55
  - ButtonBgMultiHover=#30C25A55
  - ButtonBgMultiActive=#40C25A55
  - IndicatorRadiusX=1.5
  - IndicatorRadiusY=1.5
  - IndicatorHeight=3
  - IndicatorWidth=14
  - IndicatorFill=#C25A55
  - IndicatorActiveFill=#FFD98F
  - IndicatorActiveWidth=20
  - TrayBackground=<AcrylicBrush TintColor="#E58A82" TintOpacity="0.9" FallbackColor="#E58A82" />
  - TrayMargin=-2,-4,-2,-4
  - TrayCornerRadius=12,12,0,0
  - TrayBorderThickness=1.5
  - TrayBorderBrush=<SolidColorBrush Color="#C25A55" />
  - SearchCornerRadius=10,10,0,0
  - SearchBackground=#20C25A55
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - DockOffset=max(min((DockContainerWidth-DockRepeaterWidth-16+TrayInFrameWidth)/2,DockContainerWidth-DockRepeaterWidth-16),0)
  - TrayGap=max(DockContainerWidth-DockRepeaterWidth-8-$DockOffset,0)
```
</details>

### 14. Hero Campus

Bold rounded rectangle with energetic emerald styling

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - FrameMarginX=70
  - FrameTopGap=0
  - FrameBottomGap=6
  - DockBackground=<AcrylicBrush TintColor="#78CF9A" TintOpacity="0.9" FallbackColor="#78CF9A" />
  - DockCornerRadius=12
  - DockBorderThickness=2
  - DockBorderBrush=<SolidColorBrush Color="#48A874" />
  - ButtonCornerRadius=8
  - ButtonMargin=3,2,3,2
  - ButtonBorderThickness=0
  - ButtonBorderBrush=<SolidColorBrush Color="Transparent" />
  - ButtonBgInactiveHover=#2548A874
  - ButtonBgActive=#3548A874
  - ButtonBgActiveHover=#45FF8D95
  - ButtonBgInactivePressed=#30FF8D95
  - ButtonBgActivePressed=#5048A874
  - ButtonBgMulti=#1848A874
  - ButtonBgMultiHover=#3048A874
  - ButtonBgMultiActive=#4048A874
  - IndicatorRadiusX=2
  - IndicatorRadiusY=2
  - IndicatorHeight=4
  - IndicatorWidth=16
  - IndicatorFill=#48A874
  - IndicatorActiveFill=#FF8D95
  - IndicatorActiveWidth=22
  - TrayBackground=<AcrylicBrush TintColor="#78CF9A" TintOpacity="0.9" FallbackColor="#78CF9A" />
  - TrayMargin=-2,-4,-2,-4
  - TrayCornerRadius=10
  - TrayBorderThickness=2
  - TrayBorderBrush=<SolidColorBrush Color="#48A874" />
  - SearchCornerRadius=10
  - SearchBackground=#2048A874
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - DockOffset=max(min((DockContainerWidth-DockRepeaterWidth-16+TrayInFrameWidth)/2,DockContainerWidth-DockRepeaterWidth-16),0)
  - TrayGap=max(DockContainerWidth-DockRepeaterWidth-8-$DockOffset,0)
```
</details>

### 15. Dungeon Feast

Plank-style rounded rectangle with warm honey wood border

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - FrameMarginX=90
  - FrameTopGap=0
  - FrameBottomGap=6
  - DockBackground=<AcrylicBrush TintColor="#D9A66C" TintOpacity="0.9" FallbackColor="#D9A66C" />
  - DockCornerRadius=8
  - DockBorderThickness=1.5
  - DockBorderBrush=<SolidColorBrush Color="#B87D42" />
  - ButtonCornerRadius=6
  - ButtonMargin=2,2,2,2
  - ButtonBorderThickness=1
  - ButtonBorderBrush=<SolidColorBrush Color="#F4E2C0" />
  - ButtonBgInactiveHover=#25B87D42
  - ButtonBgActive=#35B87D42
  - ButtonBgActiveHover=#45F4E2C0
  - ButtonBgInactivePressed=#30F4E2C0
  - ButtonBgActivePressed=#50B87D42
  - ButtonBgMulti=#18B87D42
  - ButtonBgMultiHover=#30B87D42
  - ButtonBgMultiActive=#40B87D42
  - IndicatorRadiusX=1.5
  - IndicatorRadiusY=1.5
  - IndicatorHeight=4
  - IndicatorWidth=14
  - IndicatorFill=#B87D42
  - IndicatorActiveFill=#F4E2C0
  - IndicatorActiveWidth=20
  - TrayBackground=<AcrylicBrush TintColor="#D9A66C" TintOpacity="0.9" FallbackColor="#D9A66C" />
  - TrayMargin=-2,-4,-2,-4
  - TrayCornerRadius=8
  - TrayBorderThickness=1.5
  - TrayBorderBrush=<SolidColorBrush Color="#B87D42" />
  - SearchCornerRadius=6
  - SearchBackground=#20B87D42
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - DockOffset=max(min((DockContainerWidth-DockRepeaterWidth-16+TrayInFrameWidth)/2,DockContainerWidth-DockRepeaterWidth-16),0)
  - TrayGap=max(DockContainerWidth-DockRepeaterWidth-8-$DockOffset,0)
```
</details>

### 16. Wizard Academy

Gothic pointed-arch ends with double gold border

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - FrameMarginX=130
  - FrameTopGap=0
  - FrameBottomGap=8
  - DockBackground=<AcrylicBrush TintColor="#A65A6B" TintOpacity="0.92" FallbackColor="#A65A6B" />
  - DockCornerRadius=20,4,20,4
  - DockBorderThickness=1
  - DockBorderBrush=<SolidColorBrush Color="#E8C872" />
  - ButtonCornerRadius=10,2,10,2
  - ButtonMargin=2,2,2,2
  - ButtonBorderThickness=0
  - ButtonBorderBrush=<SolidColorBrush Color="Transparent" />
  - ButtonBgInactiveHover=#257A3348
  - ButtonBgActive=#357A3348
  - ButtonBgActiveHover=#45E8C872
  - ButtonBgInactivePressed=#30E8C872
  - ButtonBgActivePressed=#507A3348
  - ButtonBgMulti=#187A3348
  - ButtonBgMultiHover=#307A3348
  - ButtonBgMultiActive=#407A3348
  - IndicatorRadiusX=1
  - IndicatorRadiusY=1
  - IndicatorHeight=3
  - IndicatorWidth=14
  - IndicatorFill=#7A3348
  - IndicatorActiveFill=#E8C872
  - IndicatorActiveWidth=20
  - TrayBackground=<AcrylicBrush TintColor="#A65A6B" TintOpacity="0.92" FallbackColor="#A65A6B" />
  - TrayMargin=-2,-4,-2,-4
  - TrayCornerRadius=14,3,14,3
  - TrayBorderThickness=1
  - TrayBorderBrush=<SolidColorBrush Color="#E8C872" />
  - SearchCornerRadius=10,2,10,2
  - SearchBackground=#207A3348
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - DockOffset=max(min((DockContainerWidth-DockRepeaterWidth-16+TrayInFrameWidth)/2,DockContainerWidth-DockRepeaterWidth-16),0)
  - TrayGap=max(DockContainerWidth-DockRepeaterWidth-8-$DockOffset,0)
```
</details>

### 17. Green Hills

Soft floating bar with wide gap and large organic radius

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - FrameMarginX=140
  - FrameTopGap=0
  - FrameBottomGap=10
  - DockBackground=<AcrylicBrush TintColor="#A9D688" TintOpacity="0.9" FallbackColor="#A9D688" />
  - DockCornerRadius=28
  - DockBorderThickness=1
  - DockBorderBrush=<SolidColorBrush Color="#79B75A" />
  - ButtonCornerRadius=14
  - ButtonMargin=3,2,3,2
  - ButtonBorderThickness=0
  - ButtonBorderBrush=<SolidColorBrush Color="Transparent" />
  - ButtonBgInactiveHover=#2579B75A
  - ButtonBgActive=#3579B75A
  - ButtonBgActiveHover=#45F3E7A6
  - ButtonBgInactivePressed=#30F3E7A6
  - ButtonBgActivePressed=#5079B75A
  - ButtonBgMulti=#1879B75A
  - ButtonBgMultiHover=#3079B75A
  - ButtonBgMultiActive=#4079B75A
  - IndicatorRadiusX=2
  - IndicatorRadiusY=2
  - IndicatorHeight=4
  - IndicatorWidth=14
  - IndicatorFill=#79B75A
  - IndicatorActiveFill=#F3E7A6
  - IndicatorActiveWidth=20
  - TrayBackground=<AcrylicBrush TintColor="#A9D688" TintOpacity="0.9" FallbackColor="#A9D688" />
  - TrayMargin=-2,-4,-2,-4
  - TrayCornerRadius=22
  - TrayBorderThickness=1
  - TrayBorderBrush=<SolidColorBrush Color="#79B75A" />
  - SearchCornerRadius=18
  - SearchBackground=#2079B75A
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - DockOffset=max(min((DockContainerWidth-DockRepeaterWidth-16+TrayInFrameWidth)/2,DockContainerWidth-DockRepeaterWidth-16),0)
  - TrayGap=max(DockContainerWidth-DockRepeaterWidth-8-$DockOffset,0)
```
</details>

### 20. Hunter's Road

Compact beveled leather-strap bar with warm amber stitching

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - FrameMarginX=150
  - FrameTopGap=0
  - FrameBottomGap=6
  - DockBackground=<AcrylicBrush TintColor="#8FA39A" TintOpacity="0.9" FallbackColor="#8FA39A" />
  - DockCornerRadius=10
  - DockBorderThickness=1
  - DockBorderBrush=<SolidColorBrush Color="#64796F" />
  - ButtonCornerRadius=6
  - ButtonMargin=2,2,2,2
  - ButtonBorderThickness=0
  - ButtonBorderBrush=<SolidColorBrush Color="Transparent" />
  - ButtonBgInactiveHover=#2564796F
  - ButtonBgActive=#3564796F
  - ButtonBgActiveHover=#45E6C36A
  - ButtonBgInactivePressed=#30E6C36A
  - ButtonBgActivePressed=#5064796F
  - ButtonBgMulti=#1864796F
  - ButtonBgMultiHover=#3064796F
  - ButtonBgMultiActive=#4064796F
  - IndicatorRadiusX=1.5
  - IndicatorRadiusY=1.5
  - IndicatorHeight=3
  - IndicatorWidth=12
  - IndicatorFill=#64796F
  - IndicatorActiveFill=#E6C36A
  - IndicatorActiveWidth=18
  - TrayBackground=<AcrylicBrush TintColor="#8FA39A" TintOpacity="0.9" FallbackColor="#8FA39A" />
  - TrayMargin=-2,-4,-2,-4
  - TrayCornerRadius=8
  - TrayBorderThickness=1
  - TrayBorderBrush=<SolidColorBrush Color="#64796F" />
  - SearchCornerRadius=8
  - SearchBackground=#2064796F
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - DockOffset=max(min((DockContainerWidth-DockRepeaterWidth-16+TrayInFrameWidth)/2,DockContainerWidth-DockRepeaterWidth-16),0)
  - TrayGap=max(DockContainerWidth-DockRepeaterWidth-8-$DockOffset,0)
```
</details>

### 21. Elven Forest

Leaf-like asymmetric radius with soft silver-green accents

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - FrameMarginX=120
  - FrameTopGap=0
  - FrameBottomGap=8
  - DockBackground=<AcrylicBrush TintColor="#7CC7A1" TintOpacity="0.9" FallbackColor="#7CC7A1" />
  - DockCornerRadius=24,0,24,0
  - DockBorderThickness=1
  - DockBorderBrush=<SolidColorBrush Color="#4FA37C" />
  - ButtonCornerRadius=12,0,12,0
  - ButtonMargin=2,2,2,2
  - ButtonBorderThickness=0
  - ButtonBorderBrush=<SolidColorBrush Color="Transparent" />
  - ButtonBgInactiveHover=#254FA37C
  - ButtonBgActive=#354FA37C
  - ButtonBgActiveHover=#45DCE9F0
  - ButtonBgInactivePressed=#30DCE9F0
  - ButtonBgActivePressed=#504FA37C
  - ButtonBgMulti=#184FA37C
  - ButtonBgMultiHover=#304FA37C
  - ButtonBgMultiActive=#404FA37C
  - IndicatorRadiusX=1.5
  - IndicatorRadiusY=1.5
  - IndicatorHeight=3
  - IndicatorWidth=14
  - IndicatorFill=#4FA37C
  - IndicatorActiveFill=#DCE9F0
  - IndicatorActiveWidth=20
  - TrayBackground=<AcrylicBrush TintColor="#7CC7A1" TintOpacity="0.9" FallbackColor="#7CC7A1" />
  - TrayMargin=-2,-4,-2,-4
  - TrayCornerRadius=16,0,16,0
  - TrayBorderThickness=1
  - TrayBorderBrush=<SolidColorBrush Color="#4FA37C" />
  - SearchCornerRadius=12,0,12,0
  - SearchBackground=#204FA37C
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - DockOffset=max(min((DockContainerWidth-DockRepeaterWidth-16+TrayInFrameWidth)/2,DockContainerWidth-DockRepeaterWidth-16),0)
  - TrayGap=max(DockContainerWidth-DockRepeaterWidth-8-$DockOffset,0)
```
</details>

### 23. Arcane Library

Rune-style corner accents with antique gold outline

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - FrameMarginX=110
  - FrameTopGap=0
  - FrameBottomGap=6
  - DockBackground=<AcrylicBrush TintColor="#9F84D6" TintOpacity="0.9" FallbackColor="#9F84D6" />
  - DockCornerRadius=10
  - DockBorderThickness=1
  - DockBorderBrush=<SolidColorBrush Color="#F0D890" />
  - ButtonCornerRadius=6
  - ButtonMargin=2,2,2,2
  - ButtonBorderThickness=0
  - ButtonBorderBrush=<SolidColorBrush Color="Transparent" />
  - ButtonBgInactiveHover=#257659B5
  - ButtonBgActive=#357659B5
  - ButtonBgActiveHover=#45F0D890
  - ButtonBgInactivePressed=#30F0D890
  - ButtonBgActivePressed=#507659B5
  - ButtonBgMulti=#187659B5
  - ButtonBgMultiHover=#307659B5
  - ButtonBgMultiActive=#407659B5
  - IndicatorRadiusX=1.5
  - IndicatorRadiusY=1.5
  - IndicatorHeight=3
  - IndicatorWidth=14
  - IndicatorFill=#7659B5
  - IndicatorActiveFill=#F0D890
  - IndicatorActiveWidth=20
  - TrayBackground=<AcrylicBrush TintColor="#9F84D6" TintOpacity="0.9" FallbackColor="#9F84D6" />
  - TrayMargin=-2,-4,-2,-4
  - TrayCornerRadius=10
  - TrayBorderThickness=1
  - TrayBorderBrush=<SolidColorBrush Color="#F0D890" />
  - SearchCornerRadius=8
  - SearchBackground=#207659B5
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - DockOffset=max(min((DockContainerWidth-DockRepeaterWidth-16+TrayInFrameWidth)/2,DockContainerWidth-DockRepeaterWidth-16),0)
  - TrayGap=max(DockContainerWidth-DockRepeaterWidth-8-$DockOffset,0)
```
</details>

### 24. Dragon's Hoard

Wide bar with rounded bottom corners and gold trim

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - FrameMarginX=50
  - FrameTopGap=0
  - FrameBottomGap=6
  - DockBackground=<AcrylicBrush TintColor="#C9605C" TintOpacity="0.92" FallbackColor="#C9605C" />
  - DockCornerRadius=0,0,16,16
  - DockBorderThickness=1.5
  - DockBorderBrush=<SolidColorBrush Color="#F0C868" />
  - ButtonCornerRadius=0,0,8,8
  - ButtonMargin=2,2,2,2
  - ButtonBorderThickness=0
  - ButtonBorderBrush=<SolidColorBrush Color="Transparent" />
  - ButtonBgInactiveHover=#25A03A3A
  - ButtonBgActive=#35A03A3A
  - ButtonBgActiveHover=#45F0C868
  - ButtonBgInactivePressed=#30F0C868
  - ButtonBgActivePressed=#50A03A3A
  - ButtonBgMulti=#18A03A3A
  - ButtonBgMultiHover=#30A03A3A
  - ButtonBgMultiActive=#40A03A3A
  - IndicatorRadiusX=1.5
  - IndicatorRadiusY=1.5
  - IndicatorHeight=3
  - IndicatorWidth=16
  - IndicatorFill=#A03A3A
  - IndicatorActiveFill=#F0C868
  - IndicatorActiveWidth=22
  - TrayBackground=<AcrylicBrush TintColor="#C9605C" TintOpacity="0.92" FallbackColor="#C9605C" />
  - TrayMargin=-2,-4,-2,-4
  - TrayCornerRadius=0,0,12,12
  - TrayBorderThickness=1.5
  - TrayBorderBrush=<SolidColorBrush Color="#F0C868" />
  - SearchCornerRadius=0,0,10,10
  - SearchBackground=#20A03A3A
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - DockOffset=max(min((DockContainerWidth-DockRepeaterWidth-16+TrayInFrameWidth)/2,DockContainerWidth-DockRepeaterWidth-16),0)
  - TrayGap=max(DockContainerWidth-DockRepeaterWidth-8-$DockOffset,0)
```
</details>

### 25. Necromancer's Crypt

Narrow tall centered dock with soft moss glow

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - FrameMarginX=160
  - FrameTopGap=0
  - FrameBottomGap=8
  - DockBackground=<AcrylicBrush TintColor="#9CC48A" TintOpacity="0.9" FallbackColor="#9CC48A" />
  - DockCornerRadius=6,6,0,0
  - DockBorderThickness=1
  - DockBorderBrush=<SolidColorBrush Color="#6E9C5C" />
  - ButtonCornerRadius=4,4,0,0
  - ButtonMargin=2,2,2,2
  - ButtonBorderThickness=0
  - ButtonBorderBrush=<SolidColorBrush Color="Transparent" />
  - ButtonBgInactiveHover=#256E9C5C
  - ButtonBgActive=#356E9C5C
  - ButtonBgActiveHover=#45E5E0CC
  - ButtonBgInactivePressed=#30E5E0CC
  - ButtonBgActivePressed=#506E9C5C
  - ButtonBgMulti=#186E9C5C
  - ButtonBgMultiHover=#306E9C5C
  - ButtonBgMultiActive=#406E9C5C
  - IndicatorRadiusX=1
  - IndicatorRadiusY=1
  - IndicatorHeight=3
  - IndicatorWidth=12
  - IndicatorFill=#6E9C5C
  - IndicatorActiveFill=#E5E0CC
  - IndicatorActiveWidth=18
  - TrayBackground=<AcrylicBrush TintColor="#9CC48A" TintOpacity="0.9" FallbackColor="#9CC48A" />
  - TrayMargin=-2,-4,-2,-4
  - TrayCornerRadius=6,6,0,0
  - TrayBorderThickness=1
  - TrayBorderBrush=<SolidColorBrush Color="#6E9C5C" />
  - SearchCornerRadius=6,6,0,0
  - SearchBackground=#206E9C5C
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - DockOffset=max(min((DockContainerWidth-DockRepeaterWidth-16+TrayInFrameWidth)/2,DockContainerWidth-DockRepeaterWidth-16),0)
  - TrayGap=max(DockContainerWidth-DockRepeaterWidth-8-$DockOffset,0)
```
</details>

### 26. Celestial Astral

Floating glass capsule with star-dust border

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - FrameMarginX=130
  - FrameTopGap=0
  - FrameBottomGap=8
  - DockBackground=<AcrylicBrush TintColor="#7F90D8" TintOpacity="0.88" FallbackColor="#7F90D8" />
  - DockCornerRadius=24
  - DockBorderThickness=1
  - DockBorderBrush=<SolidColorBrush Color="#F5E9A8" />
  - ButtonCornerRadius=14
  - ButtonMargin=2,2,2,2
  - ButtonBorderThickness=0
  - ButtonBorderBrush=<SolidColorBrush Color="Transparent" />
  - ButtonBgInactiveHover=#255666B8
  - ButtonBgActive=#355666B8
  - ButtonBgActiveHover=#45F5E9A8
  - ButtonBgInactivePressed=#30F5E9A8
  - ButtonBgActivePressed=#505666B8
  - ButtonBgMulti=#185666B8
  - ButtonBgMultiHover=#305666B8
  - ButtonBgMultiActive=#405666B8
  - IndicatorRadiusX=2
  - IndicatorRadiusY=2
  - IndicatorHeight=3
  - IndicatorWidth=14
  - IndicatorFill=#5666B8
  - IndicatorActiveFill=#F5E9A8
  - IndicatorActiveWidth=22
  - TrayBackground=<AcrylicBrush TintColor="#7F90D8" TintOpacity="0.88" FallbackColor="#7F90D8" />
  - TrayMargin=-2,-4,-2,-4
  - TrayCornerRadius=18
  - TrayBorderThickness=1
  - TrayBorderBrush=<SolidColorBrush Color="#F5E9A8" />
  - SearchCornerRadius=16
  - SearchBackground=#205666B8
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - DockOffset=max(min((DockContainerWidth-DockRepeaterWidth-16+TrayInFrameWidth)/2,DockContainerWidth-DockRepeaterWidth-16),0)
  - TrayGap=max(DockContainerWidth-DockRepeaterWidth-8-$DockOffset,0)
```
</details>

### 27. Fae Twilight

Rounded bubble segments with luminous cyan highlights

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - FrameMarginX=100
  - FrameTopGap=0
  - FrameBottomGap=8
  - DockBackground=<AcrylicBrush TintColor="#E39BCB" TintOpacity="0.88" FallbackColor="#E39BCB" />
  - DockCornerRadius=18
  - DockBorderThickness=1
  - DockBorderBrush=<SolidColorBrush Color="#7FDCD0" />
  - ButtonCornerRadius=12
  - ButtonMargin=3,2,3,2
  - ButtonBorderThickness=1
  - ButtonBorderBrush=<SolidColorBrush Color="#7FDCD0" />
  - ButtonBgInactiveHover=#25C46FAA
  - ButtonBgActive=#35C46FAA
  - ButtonBgActiveHover=#457FDCD0
  - ButtonBgInactivePressed=#307FDCD0
  - ButtonBgActivePressed=#50C46FAA
  - ButtonBgMulti=#18C46FAA
  - ButtonBgMultiHover=#30C46FAA
  - ButtonBgMultiActive=#40C46FAA
  - IndicatorRadiusX=2
  - IndicatorRadiusY=2
  - IndicatorHeight=4
  - IndicatorWidth=14
  - IndicatorFill=#C46FAA
  - IndicatorActiveFill=#7FDCD0
  - IndicatorActiveWidth=20
  - TrayBackground=<AcrylicBrush TintColor="#E39BCB" TintOpacity="0.88" FallbackColor="#E39BCB" />
  - TrayMargin=-2,-4,-2,-4
  - TrayCornerRadius=16
  - TrayBorderThickness=1
  - TrayBorderBrush=<SolidColorBrush Color="#7FDCD0" />
  - SearchCornerRadius=14
  - SearchBackground=#20C46FAA
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - DockOffset=max(min((DockContainerWidth-DockRepeaterWidth-16+TrayInFrameWidth)/2,DockContainerWidth-DockRepeaterWidth-16),0)
  - TrayGap=max(DockContainerWidth-DockRepeaterWidth-8-$DockOffset,0)
```
</details>

### 28. Desert Oasis

Soft warm sand bar with turquoise accents

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - FrameMarginX=60
  - FrameTopGap=0
  - FrameBottomGap=6
  - DockBackground=<AcrylicBrush TintColor="#EBC98E" TintOpacity="0.9" FallbackColor="#EBC98E" />
  - DockCornerRadius=12
  - DockBorderThickness=0,0,0,3
  - DockBorderBrush=<SolidColorBrush Color="#D0A05C" />
  - ButtonCornerRadius=8
  - ButtonMargin=2,2,2,2
  - ButtonBorderThickness=0
  - ButtonBorderBrush=<SolidColorBrush Color="Transparent" />
  - ButtonBgInactiveHover=#25D0A05C
  - ButtonBgActive=#35D0A05C
  - ButtonBgActiveHover=#4552C2B9
  - ButtonBgInactivePressed=#3052C2B9
  - ButtonBgActivePressed=#50D0A05C
  - ButtonBgMulti=#18D0A05C
  - ButtonBgMultiHover=#30D0A05C
  - ButtonBgMultiActive=#40D0A05C
  - IndicatorRadiusX=1.5
  - IndicatorRadiusY=1.5
  - IndicatorHeight=4
  - IndicatorWidth=16
  - IndicatorFill=#D0A05C
  - IndicatorActiveFill=#52C2B9
  - IndicatorActiveWidth=22
  - TrayBackground=<AcrylicBrush TintColor="#EBC98E" TintOpacity="0.9" FallbackColor="#EBC98E" />
  - TrayMargin=-2,-4,-2,-4
  - TrayCornerRadius=10
  - TrayBorderThickness=0,0,0,3
  - TrayBorderBrush=<SolidColorBrush Color="#D0A05C" />
  - SearchCornerRadius=10
  - SearchBackground=#20D0A05C
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - DockOffset=max(min((DockContainerWidth-DockRepeaterWidth-16+TrayInFrameWidth)/2,DockContainerWidth-DockRepeaterWidth-16),0)
  - TrayGap=max(DockContainerWidth-DockRepeaterWidth-8-$DockOffset,0)
```
</details>

### 29. Witch's Cottage

Rounded rectangle with cozy botanical styling

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - FrameMarginX=80
  - FrameTopGap=0
  - FrameBottomGap=6
  - DockBackground=<AcrylicBrush TintColor="#9DB57A" TintOpacity="0.9" FallbackColor="#9DB57A" />
  - DockCornerRadius=10
  - DockBorderThickness=1
  - DockBorderBrush=<SolidColorBrush Color="#7A9457" />
  - ButtonCornerRadius=6
  - ButtonMargin=3,2,3,2
  - ButtonBorderThickness=0
  - ButtonBorderBrush=<SolidColorBrush Color="Transparent" />
  - ButtonBgInactiveHover=#257A9457
  - ButtonBgActive=#357A9457
  - ButtonBgActiveHover=#45C78FB9
  - ButtonBgInactivePressed=#30C78FB9
  - ButtonBgActivePressed=#507A9457
  - ButtonBgMulti=#187A9457
  - ButtonBgMultiHover=#307A9457
  - ButtonBgMultiActive=#407A9457
  - IndicatorRadiusX=1.5
  - IndicatorRadiusY=1.5
  - IndicatorHeight=3
  - IndicatorWidth=14
  - IndicatorFill=#7A9457
  - IndicatorActiveFill=#C78FB9
  - IndicatorActiveWidth=20
  - TrayBackground=<AcrylicBrush TintColor="#9DB57A" TintOpacity="0.9" FallbackColor="#9DB57A" />
  - TrayMargin=-2,-4,-2,-4
  - TrayCornerRadius=10
  - TrayBorderThickness=1
  - TrayBorderBrush=<SolidColorBrush Color="#7A9457" />
  - SearchCornerRadius=8
  - SearchBackground=#207A9457
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - DockOffset=max(min((DockContainerWidth-DockRepeaterWidth-16+TrayInFrameWidth)/2,DockContainerWidth-DockRepeaterWidth-16),0)
  - TrayGap=max(DockContainerWidth-DockRepeaterWidth-8-$DockOffset,0)
```
</details>

### 30. Neon Grid

Compact flat bar with dual neon outlines and subtle gradient

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - FrameMarginX=120
  - FrameTopGap=0
  - FrameBottomGap=6
  - DockBackground=<LinearGradientBrush StartPoint="0,0" EndPoint="1,1"><GradientStop Color="#E58AD6" Offset="0"/><GradientStop Color="#B65DB0" Offset="1"/></LinearGradientBrush>
  - DockCornerRadius=4
  - DockBorderThickness=1.5
  - DockBorderBrush=<SolidColorBrush Color="#B65DB0" />
  - ButtonCornerRadius=2
  - ButtonMargin=2,2,2,2
  - ButtonBorderThickness=1
  - ButtonBorderBrush=<SolidColorBrush Color="#7FE3F0" />
  - ButtonBgInactiveHover=#25B65DB0
  - ButtonBgActive=#35B65DB0
  - ButtonBgActiveHover=#457FE3F0
  - ButtonBgInactivePressed=#307FE3F0
  - ButtonBgActivePressed=#50B65DB0
  - ButtonBgMulti=#18B65DB0
  - ButtonBgMultiHover=#30B65DB0
  - ButtonBgMultiActive=#40B65DB0
  - IndicatorRadiusX=1
  - IndicatorRadiusY=1
  - IndicatorHeight=3
  - IndicatorWidth=16
  - IndicatorFill=#B65DB0
  - IndicatorActiveFill=#7FE3F0
  - IndicatorActiveWidth=24
  - TrayBackground=<LinearGradientBrush StartPoint="0,0" EndPoint="1,1"><GradientStop Color="#E58AD6" Offset="0"/><GradientStop Color="#B65DB0" Offset="1"/></LinearGradientBrush>
  - TrayMargin=-2,-4,-2,-4
  - TrayCornerRadius=4
  - TrayBorderThickness=1.5
  - TrayBorderBrush=<SolidColorBrush Color="#B65DB0" />
  - SearchCornerRadius=4
  - SearchBackground=#20B65DB0
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - DockOffset=max(min((DockContainerWidth-DockRepeaterWidth-16+TrayInFrameWidth)/2,DockContainerWidth-DockRepeaterWidth-16),0)
  - TrayGap=max(DockContainerWidth-DockRepeaterWidth-8-$DockOffset,0)
```
</details>

### 33. Vaporwave Mall

Rounded rectangle with pastel sunset gradient fill

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - FrameMarginX=70
  - FrameTopGap=0
  - FrameBottomGap=6
  - DockBackground=<LinearGradientBrush StartPoint="0,0" EndPoint="1,1"><GradientStop Color="#F3A9D6" Offset="0"/><GradientStop Color="#C77FBF" Offset="1"/></LinearGradientBrush>
  - DockCornerRadius=14
  - DockBorderThickness=1
  - DockBorderBrush=<SolidColorBrush Color="#8EE6DE" />
  - ButtonCornerRadius=8
  - ButtonMargin=2,2,2,2
  - ButtonBorderThickness=0
  - ButtonBorderBrush=<SolidColorBrush Color="Transparent" />
  - ButtonBgInactiveHover=#25C77FBF
  - ButtonBgActive=#35C77FBF
  - ButtonBgActiveHover=#458EE6DE
  - ButtonBgInactivePressed=#308EE6DE
  - ButtonBgActivePressed=#50C77FBF
  - ButtonBgMulti=#18C77FBF
  - ButtonBgMultiHover=#30C77FBF
  - ButtonBgMultiActive=#40C77FBF
  - IndicatorRadiusX=2
  - IndicatorRadiusY=2
  - IndicatorHeight=4
  - IndicatorWidth=14
  - IndicatorFill=#C77FBF
  - IndicatorActiveFill=#8EE6DE
  - IndicatorActiveWidth=20
  - TrayBackground=<LinearGradientBrush StartPoint="0,0" EndPoint="1,1"><GradientStop Color="#F3A9D6" Offset="0"/><GradientStop Color="#C77FBF" Offset="1"/></LinearGradientBrush>
  - TrayMargin=-2,-4,-2,-4
  - TrayCornerRadius=12
  - TrayBorderThickness=1
  - TrayBorderBrush=<SolidColorBrush Color="#8EE6DE" />
  - SearchCornerRadius=10
  - SearchBackground=#20C77FBF
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - DockOffset=max(min((DockContainerWidth-DockRepeaterWidth-16+TrayInFrameWidth)/2,DockContainerWidth-DockRepeaterWidth-16),0)
  - TrayGap=max(DockContainerWidth-DockRepeaterWidth-8-$DockOffset,0)
```
</details>

### 34. Amber CRT

Monitor-bezel styling with warm phosphor amber glow

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - FrameMarginX=60
  - FrameTopGap=0
  - FrameBottomGap=6
  - DockBackground=<AcrylicBrush TintColor="#B7823F" TintOpacity="0.9" FallbackColor="#B7823F" />
  - DockCornerRadius=12
  - DockBorderThickness=1.5
  - DockBorderBrush=<SolidColorBrush Color="#8A5C22" />
  - ButtonCornerRadius=6
  - ButtonMargin=2,2,2,2
  - ButtonBorderThickness=1
  - ButtonBorderBrush=<SolidColorBrush Color="#F3D28C" />
  - ButtonBgInactiveHover=#258A5C22
  - ButtonBgActive=#358A5C22
  - ButtonBgActiveHover=#45F3D28C
  - ButtonBgInactivePressed=#30F3D28C
  - ButtonBgActivePressed=#508A5C22
  - ButtonBgMulti=#188A5C22
  - ButtonBgMultiHover=#308A5C22
  - ButtonBgMultiActive=#408A5C22
  - IndicatorRadiusX=1
  - IndicatorRadiusY=1
  - IndicatorHeight=3
  - IndicatorWidth=14
  - IndicatorFill=#8A5C22
  - IndicatorActiveFill=#F3D28C
  - IndicatorActiveWidth=20
  - TrayBackground=<AcrylicBrush TintColor="#B7823F" TintOpacity="0.9" FallbackColor="#B7823F" />
  - TrayMargin=-2,-4,-2,-4
  - TrayCornerRadius=10
  - TrayBorderThickness=1.5
  - TrayBorderBrush=<SolidColorBrush Color="#8A5C22" />
  - SearchCornerRadius=8
  - SearchBackground=#208A5C22
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - DockOffset=max(min((DockContainerWidth-DockRepeaterWidth-16+TrayInFrameWidth)/2,DockContainerWidth-DockRepeaterWidth-16),0)
  - TrayGap=max(DockContainerWidth-DockRepeaterWidth-8-$DockOffset,0)
```
</details>

### 35. Orbital Station

Symmetric capsule dock with clean cyan accents

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - FrameMarginX=140
  - FrameTopGap=0
  - FrameBottomGap=8
  - DockBackground=<AcrylicBrush TintColor="#9EB8D0" TintOpacity="0.9" FallbackColor="#9EB8D0" />
  - DockCornerRadius=22
  - DockBorderThickness=1
  - DockBorderBrush=<SolidColorBrush Color="#5CD0E8" />
  - ButtonCornerRadius=12
  - ButtonMargin=2,2,2,2
  - ButtonBorderThickness=0
  - ButtonBorderBrush=<SolidColorBrush Color="Transparent" />
  - ButtonBgInactiveHover=#257896B4
  - ButtonBgActive=#357896B4
  - ButtonBgActiveHover=#455CD0E8
  - ButtonBgInactivePressed=#305CD0E8
  - ButtonBgActivePressed=#507896B4
  - ButtonBgMulti=#187896B4
  - ButtonBgMultiHover=#307896B4
  - ButtonBgMultiActive=#407896B4
  - IndicatorRadiusX=2
  - IndicatorRadiusY=2
  - IndicatorHeight=3
  - IndicatorWidth=14
  - IndicatorFill=#7896B4
  - IndicatorActiveFill=#5CD0E8
  - IndicatorActiveWidth=20
  - TrayBackground=<AcrylicBrush TintColor="#9EB8D0" TintOpacity="0.9" FallbackColor="#9EB8D0" />
  - TrayMargin=-2,-4,-2,-4
  - TrayCornerRadius=18
  - TrayBorderThickness=1
  - TrayBorderBrush=<SolidColorBrush Color="#5CD0E8" />
  - SearchCornerRadius=16
  - SearchBackground=#207896B4
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - DockOffset=max(min((DockContainerWidth-DockRepeaterWidth-16+TrayInFrameWidth)/2,DockContainerWidth-DockRepeaterWidth-16),0)
  - TrayGap=max(DockContainerWidth-DockRepeaterWidth-8-$DockOffset,0)
```
</details>

### 36. Biopunk Lab

Asymmetric organic radius with lime-glow segmented tray

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - FrameMarginX=90
  - FrameTopGap=0
  - FrameBottomGap=6
  - DockBackground=<AcrylicBrush TintColor="#A8D95F" TintOpacity="0.9" FallbackColor="#A8D95F" />
  - DockCornerRadius=20,10,24,8
  - DockBorderThickness=1
  - DockBorderBrush=<SolidColorBrush Color="#79B033" />
  - ButtonCornerRadius=10,4,12,4
  - ButtonMargin=2,2,2,2
  - ButtonBorderThickness=0
  - ButtonBorderBrush=<SolidColorBrush Color="Transparent" />
  - ButtonBgInactiveHover=#2579B033
  - ButtonBgActive=#3579B033
  - ButtonBgActiveHover=#454FCFC0
  - ButtonBgInactivePressed=#304FCFC0
  - ButtonBgActivePressed=#5079B033
  - ButtonBgMulti=#1879B033
  - ButtonBgMultiHover=#3079B033
  - ButtonBgMultiActive=#4079B033
  - IndicatorRadiusX=1.5
  - IndicatorRadiusY=1.5
  - IndicatorHeight=4
  - IndicatorWidth=14
  - IndicatorFill=#79B033
  - IndicatorActiveFill=#4FCFC0
  - IndicatorActiveWidth=20
  - TrayBackground=<AcrylicBrush TintColor="#A8D95F" TintOpacity="0.9" FallbackColor="#A8D95F" />
  - TrayMargin=-2,-4,-2,-4
  - TrayCornerRadius=16,8,18,6
  - TrayBorderThickness=1
  - TrayBorderBrush=<SolidColorBrush Color="#79B033" />
  - SearchCornerRadius=12,6,14,4
  - SearchBackground=#2079B033
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - DockOffset=max(min((DockContainerWidth-DockRepeaterWidth-16+TrayInFrameWidth)/2,DockContainerWidth-DockRepeaterWidth-16),0)
  - TrayGap=max(DockContainerWidth-DockRepeaterWidth-8-$DockOffset,0)
```
</details>

### 37. Sakura Season

Extra-round floating pastel pill with soft blush border

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - FrameMarginX=130
  - FrameTopGap=0
  - FrameBottomGap=8
  - DockBackground=<AcrylicBrush TintColor="#F5B5CB" TintOpacity="0.9" FallbackColor="#F5B5CB" />
  - DockCornerRadius=26
  - DockBorderThickness=1
  - DockBorderBrush=<SolidColorBrush Color="#D98AA6" />
  - ButtonCornerRadius=16
  - ButtonMargin=3,2,3,2
  - ButtonBorderThickness=0
  - ButtonBorderBrush=<SolidColorBrush Color="Transparent" />
  - ButtonBgInactiveHover=#25D98AA6
  - ButtonBgActive=#35D98AA6
  - ButtonBgActiveHover=#45FFEEF4
  - ButtonBgInactivePressed=#30FFEEF4
  - ButtonBgActivePressed=#50D98AA6
  - ButtonBgMulti=#18D98AA6
  - ButtonBgMultiHover=#30D98AA6
  - ButtonBgMultiActive=#40D98AA6
  - IndicatorRadiusX=2
  - IndicatorRadiusY=2
  - IndicatorHeight=4
  - IndicatorWidth=12
  - IndicatorFill=#D98AA6
  - IndicatorActiveFill=#FFEEF4
  - IndicatorActiveWidth=18
  - TrayBackground=<AcrylicBrush TintColor="#F5B5CB" TintOpacity="0.9" FallbackColor="#F5B5CB" />
  - TrayMargin=-2,-4,-2,-4
  - TrayCornerRadius=20
  - TrayBorderThickness=1
  - TrayBorderBrush=<SolidColorBrush Color="#D98AA6" />
  - SearchCornerRadius=18
  - SearchBackground=#20D98AA6
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - DockOffset=max(min((DockContainerWidth-DockRepeaterWidth-16+TrayInFrameWidth)/2,DockContainerWidth-DockRepeaterWidth-16),0)
  - TrayGap=max(DockContainerWidth-DockRepeaterWidth-8-$DockOffset,0)
```
</details>

### 38. Midnight Rain

Slim dark-slate bar with reflective neon-pink highlight

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - FrameMarginX=0
  - FrameTopGap=2
  - FrameBottomGap=0
  - DockBackground=<AcrylicBrush TintColor="#6E82A6" TintOpacity="0.92" FallbackColor="#6E82A6" />
  - DockCornerRadius=8
  - DockBorderThickness=0,0,0,1.5
  - DockBorderBrush=<SolidColorBrush Color="#FF7DA8" />
  - ButtonCornerRadius=4
  - ButtonMargin=2,2,2,2
  - ButtonBorderThickness=0
  - ButtonBorderBrush=<SolidColorBrush Color="Transparent" />
  - ButtonBgInactiveHover=#254B5F84
  - ButtonBgActive=#354B5F84
  - ButtonBgActiveHover=#45FF7DA8
  - ButtonBgInactivePressed=#30FF7DA8
  - ButtonBgActivePressed=#504B5F84
  - ButtonBgMulti=#184B5F84
  - ButtonBgMultiHover=#304B5F84
  - ButtonBgMultiActive=#404B5F84
  - IndicatorRadiusX=1
  - IndicatorRadiusY=1
  - IndicatorHeight=3
  - IndicatorWidth=14
  - IndicatorFill=#4B5F84
  - IndicatorActiveFill=#FF7DA8
  - IndicatorActiveWidth=20
  - TrayBackground=<AcrylicBrush TintColor="#6E82A6" TintOpacity="0.92" FallbackColor="#6E82A6" />
  - TrayMargin=-2,-3,-2,-3
  - TrayCornerRadius=6
  - TrayBorderThickness=0,0,0,1.5
  - TrayBorderBrush=<SolidColorBrush Color="#FF7DA8" />
  - SearchCornerRadius=6
  - SearchBackground=#204B5F84
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - DockOffset=max(min((DockContainerWidth-DockRepeaterWidth-16+TrayInFrameWidth)/2,DockContainerWidth-DockRepeaterWidth-16),0)
  - TrayGap=max(DockContainerWidth-DockRepeaterWidth-8-$DockOffset,0)
```
</details>

### 39. Pixel Arcade

Stepped pixel corners with vibrant retro border

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - FrameMarginX=80
  - FrameTopGap=0
  - FrameBottomGap=6
  - DockBackground=<AcrylicBrush TintColor="#5B6FD6" TintOpacity="0.9" FallbackColor="#5B6FD6" />
  - DockCornerRadius=2
  - DockBorderThickness=2.5
  - DockBorderBrush=<SolidColorBrush Color="#FFE066" />
  - ButtonCornerRadius=1
  - ButtonMargin=2,2,2,2
  - ButtonBorderThickness=1
  - ButtonBorderBrush=<SolidColorBrush Color="#FF6B8A" />
  - ButtonBgInactiveHover=#25FF6B8A
  - ButtonBgActive=#35FF6B8A
  - ButtonBgActiveHover=#45FFE066
  - ButtonBgInactivePressed=#30FFE066
  - ButtonBgActivePressed=#50FF6B8A
  - ButtonBgMulti=#18FF6B8A
  - ButtonBgMultiHover=#30FF6B8A
  - ButtonBgMultiActive=#40FF6B8A
  - IndicatorRadiusX=0
  - IndicatorRadiusY=0
  - IndicatorHeight=4
  - IndicatorWidth=16
  - IndicatorFill=#FF6B8A
  - IndicatorActiveFill=#FFE066
  - IndicatorActiveWidth=22
  - TrayBackground=<AcrylicBrush TintColor="#5B6FD6" TintOpacity="0.9" FallbackColor="#5B6FD6" />
  - TrayMargin=-2,-4,-2,-4
  - TrayCornerRadius=2
  - TrayBorderThickness=2.5
  - TrayBorderBrush=<SolidColorBrush Color="#FFE066" />
  - SearchCornerRadius=2
  - SearchBackground=#20FF6B8A
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - DockOffset=max(min((DockContainerWidth-DockRepeaterWidth-16+TrayInFrameWidth)/2,DockContainerWidth-DockRepeaterWidth-16),0)
  - TrayGap=max(DockContainerWidth-DockRepeaterWidth-8-$DockOffset,0)
```
</details>

### 40. Powder Meadow

Floating cloud bar with soft white inner glow and circular icon plates

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - FrameMarginX=150
  - FrameTopGap=0
  - FrameBottomGap=8
  - DockBackground=<AcrylicBrush TintColor="#BFE6EE" TintOpacity="0.92" FallbackColor="#BFE6EE" />
  - DockCornerRadius=22
  - DockBorderThickness=0
  - DockBorderBrush=<SolidColorBrush Color="Transparent" />
  - ButtonCornerRadius=20
  - ButtonMargin=3,2,3,2
  - ButtonBorderThickness=0
  - ButtonBorderBrush=<SolidColorBrush Color="Transparent" />
  - ButtonBgInactiveHover=#258DCBD8
  - ButtonBgActive=#358DCBD8
  - ButtonBgActiveHover=#45F7D8E8
  - ButtonBgInactivePressed=#30F7D8E8
  - ButtonBgActivePressed=#508DCBD8
  - ButtonBgMulti=#188DCBD8
  - ButtonBgMultiHover=#308DCBD8
  - ButtonBgMultiActive=#408DCBD8
  - IndicatorRadiusX=3
  - IndicatorRadiusY=3
  - IndicatorHeight=6
  - IndicatorWidth=6
  - IndicatorFill=#8DCBD8
  - IndicatorActiveFill=#F7D8E8
  - IndicatorActiveWidth=8
  - TrayBackground=<AcrylicBrush TintColor="#BFE6EE" TintOpacity="0.92" FallbackColor="#BFE6EE" />
  - TrayMargin=-2,-4,-2,-4
  - TrayCornerRadius=20
  - TrayBorderThickness=0
  - TrayBorderBrush=<SolidColorBrush Color="Transparent" />
  - SearchCornerRadius=18
  - SearchBackground=#208DCBD8
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - DockOffset=max(min((DockContainerWidth-DockRepeaterWidth-16+TrayInFrameWidth)/2,DockContainerWidth-DockRepeaterWidth-16),0)
  - TrayGap=max(DockContainerWidth-DockRepeaterWidth-8-$DockOffset,0)
```
</details>

### 41. Powder Twilight

Reference shallow bowl dock (0,0,40,40) with matching floating pill tray and lilac accent

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - FrameMarginX=160
  - FrameTopGap=0
  - FrameBottomGap=4
  - DockBackground=<SolidColorBrush Color="#6DB9F2" />
  - DockCornerRadius=0,0,40,40
  - DockBorderThickness=0
  - DockBorderBrush=<SolidColorBrush Color="Transparent" />
  - ButtonCornerRadius=8
  - ButtonMargin=2,2,2,2
  - ButtonBorderThickness=0
  - ButtonBorderBrush=<SolidColorBrush Color="Transparent" />
  - ButtonBgInactiveHover=#25B7DDF7
  - ButtonBgActive=#35B7DDF7
  - ButtonBgActiveHover=#45E4D8FF
  - ButtonBgInactivePressed=#30E4D8FF
  - ButtonBgActivePressed=#50B7DDF7
  - ButtonBgMulti=#18B7DDF7
  - ButtonBgMultiHover=#30B7DDF7
  - ButtonBgMultiActive=#40B7DDF7
  - IndicatorRadiusX=2
  - IndicatorRadiusY=2
  - IndicatorHeight=3
  - IndicatorWidth=14
  - IndicatorFill=#B7DDF7
  - IndicatorActiveFill=#E4D8FF
  - IndicatorActiveWidth=20
  - TrayBackground=<SolidColorBrush Color="#6DB9F2" />
  - TrayMargin=0,4,12,4
  - TrayCornerRadius=20
  - TrayBorderThickness=0
  - TrayBorderBrush=<SolidColorBrush Color="Transparent" />
  - SearchCornerRadius=10
  - SearchBackground=#20B7DDF7
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - DockOffset=max(min((DockContainerWidth-DockRepeaterWidth-16+TrayInFrameWidth)/2,DockContainerWidth-DockRepeaterWidth-16),0)
  - TrayGap=max(DockContainerWidth-DockRepeaterWidth-8-$DockOffset,0)
```
</details>

### 43. Glacier Dawn

Mid-height bar with warm peach bottom gradient glow

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - FrameMarginX=70
  - FrameTopGap=0
  - FrameBottomGap=6
  - DockBackground=<AcrylicBrush TintColor="#A9CFE0" TintOpacity="0.9" FallbackColor="#A9CFE0" />
  - DockCornerRadius=6
  - DockBorderThickness=0,0,0,2
  - DockBorderBrush=<SolidColorBrush Color="#F7C9A0" />
  - ButtonCornerRadius=12
  - ButtonMargin=2,2,2,2
  - ButtonBorderThickness=0
  - ButtonBorderBrush=<SolidColorBrush Color="Transparent" />
  - ButtonBgInactiveHover=#256DA8C4
  - ButtonBgActive=#356DA8C4
  - ButtonBgActiveHover=#45F7C9A0
  - ButtonBgInactivePressed=#30F7C9A0
  - ButtonBgActivePressed=#506DA8C4
  - ButtonBgMulti=#186DA8C4
  - ButtonBgMultiHover=#306DA8C4
  - ButtonBgMultiActive=#406DA8C4
  - IndicatorRadiusX=2
  - IndicatorRadiusY=2
  - IndicatorHeight=4
  - IndicatorWidth=8
  - IndicatorFill=#6DA8C4
  - IndicatorActiveFill=#F7C9A0
  - IndicatorActiveWidth=12
  - TrayBackground=<AcrylicBrush TintColor="#A9CFE0" TintOpacity="0.9" FallbackColor="#A9CFE0" />
  - TrayMargin=-2,-4,-2,-4
  - TrayCornerRadius=8
  - TrayBorderThickness=0,0,0,2
  - TrayBorderBrush=<SolidColorBrush Color="#F7C9A0" />
  - SearchCornerRadius=10
  - SearchBackground=#206DA8C4
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - DockOffset=max(min((DockContainerWidth-DockRepeaterWidth-16+TrayInFrameWidth)/2,DockContainerWidth-DockRepeaterWidth-16),0)
  - TrayGap=max(DockContainerWidth-DockRepeaterWidth-8-$DockOffset,0)
```
</details>

### 45. Sky Starfall

Slim floating capsule with starlight gold border and circular plates

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - FrameMarginX=150
  - FrameTopGap=0
  - FrameBottomGap=8
  - DockBackground=<AcrylicBrush TintColor="#5A8FD6" TintOpacity="0.88" FallbackColor="#5A8FD6" />
  - DockCornerRadius=24
  - DockBorderThickness=1
  - DockBorderBrush=<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#3F6DB5" Offset="0"/><GradientStop Color="#F7E2A0" Offset="1"/></LinearGradientBrush>
  - ButtonCornerRadius=18
  - ButtonMargin=2,2,2,2
  - ButtonBorderThickness=0
  - ButtonBorderBrush=<SolidColorBrush Color="Transparent" />
  - ButtonBgInactiveHover=#253F6DB5
  - ButtonBgActive=#353F6DB5
  - ButtonBgActiveHover=#45F7E2A0
  - ButtonBgInactivePressed=#30F7E2A0
  - ButtonBgActivePressed=#503F6DB5
  - ButtonBgMulti=#183F6DB5
  - ButtonBgMultiHover=#303F6DB5
  - ButtonBgMultiActive=#403F6DB5
  - IndicatorRadiusX=3
  - IndicatorRadiusY=3
  - IndicatorHeight=6
  - IndicatorWidth=6
  - IndicatorFill=#3F6DB5
  - IndicatorActiveFill=#F7E2A0
  - IndicatorActiveWidth=8
  - TrayBackground=<AcrylicBrush TintColor="#5A8FD6" TintOpacity="0.88" FallbackColor="#5A8FD6" />
  - TrayMargin=-2,-4,-2,-4
  - TrayCornerRadius=20
  - TrayBorderThickness=1
  - TrayBorderBrush=<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#3F6DB5" Offset="0"/><GradientStop Color="#F7E2A0" Offset="1"/></LinearGradientBrush>
  - SearchCornerRadius=16
  - SearchBackground=#203F6DB5
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - DockOffset=max(min((DockContainerWidth-DockRepeaterWidth-16+TrayInFrameWidth)/2,DockContainerWidth-DockRepeaterWidth-16),0)
  - TrayGap=max(DockContainerWidth-DockRepeaterWidth-8-$DockOffset,0)
```
</details>

### 46. Aurora Trail

Wide glass bar with soft aurora-gradient top border

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - FrameMarginX=30
  - FrameTopGap=0
  - FrameBottomGap=6
  - DockBackground=<AcrylicBrush TintColor="#63C3B8" TintOpacity="0.88" FallbackColor="#63C3B8" />
  - DockCornerRadius=12
  - DockBorderThickness=1,1.5,1,1
  - DockBorderBrush=<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#3E9C93" Offset="0"/><GradientStop Color="#D3DCF7" Offset="0.5"/><GradientStop Color="#3E9C93" Offset="1"/></LinearGradientBrush>
  - ButtonCornerRadius=8
  - ButtonMargin=2,2,2,2
  - ButtonBorderThickness=0
  - ButtonBorderBrush=<SolidColorBrush Color="Transparent" />
  - ButtonBgInactiveHover=#253E9C93
  - ButtonBgActive=#353E9C93
  - ButtonBgActiveHover=#45D3DCF7
  - ButtonBgInactivePressed=#30D3DCF7
  - ButtonBgActivePressed=#503E9C93
  - ButtonBgMulti=#183E9C93
  - ButtonBgMultiHover=#303E9C93
  - ButtonBgMultiActive=#403E9C93
  - IndicatorRadiusX=1.5
  - IndicatorRadiusY=1.5
  - IndicatorHeight=3
  - IndicatorWidth=16
  - IndicatorFill=#3E9C93
  - IndicatorActiveFill=#D3DCF7
  - IndicatorActiveWidth=24
  - TrayBackground=<AcrylicBrush TintColor="#63C3B8" TintOpacity="0.88" FallbackColor="#63C3B8" />
  - TrayMargin=-2,-4,-2,-4
  - TrayCornerRadius=12
  - TrayBorderThickness=1,1.5,1,1
  - TrayBorderBrush=<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#3E9C93" Offset="0"/><GradientStop Color="#D3DCF7" Offset="0.5"/><GradientStop Color="#3E9C93" Offset="1"/></LinearGradientBrush>
  - SearchCornerRadius=10
  - SearchBackground=#203E9C93
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - DockOffset=max(min((DockContainerWidth-DockRepeaterWidth-16+TrayInFrameWidth)/2,DockContainerWidth-DockRepeaterWidth-16),0)
  - TrayGap=max(DockContainerWidth-DockRepeaterWidth-8-$DockOffset,0)
```
</details>

### 47. Heroic Dawn

Chunky color-block segments with two-tone crimson and azure border

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - FrameMarginX=40
  - FrameTopGap=0
  - FrameBottomGap=6
  - DockBackground=<AcrylicBrush TintColor="#EE7B86" TintOpacity="0.9" FallbackColor="#EE7B86" />
  - DockCornerRadius=10
  - DockBorderThickness=1.5
  - DockBorderBrush=<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#C9505E" Offset="0"/><GradientStop Color="#C9505E" Offset="0.5"/><GradientStop Color="#7DB2F2" Offset="0.501"/><GradientStop Color="#7DB2F2" Offset="1"/></LinearGradientBrush>
  - ButtonCornerRadius=8
  - ButtonMargin=3,2,3,2
  - ButtonBorderThickness=0
  - ButtonBorderBrush=<SolidColorBrush Color="Transparent" />
  - ButtonBgInactiveHover=#25C9505E
  - ButtonBgActive=#35C9505E
  - ButtonBgActiveHover=#457DB2F2
  - ButtonBgInactivePressed=#307DB2F2
  - ButtonBgActivePressed=#50C9505E
  - ButtonBgMulti=#18C9505E
  - ButtonBgMultiHover=#30C9505E
  - ButtonBgMultiActive=#40C9505E
  - IndicatorRadiusX=2
  - IndicatorRadiusY=2
  - IndicatorHeight=4
  - IndicatorWidth=14
  - IndicatorFill=#C9505E
  - IndicatorActiveFill=#7DB2F2
  - IndicatorActiveWidth=20
  - TrayBackground=<AcrylicBrush TintColor="#EE7B86" TintOpacity="0.9" FallbackColor="#EE7B86" />
  - TrayMargin=-2,-4,-2,-4
  - TrayCornerRadius=10
  - TrayBorderThickness=1.5
  - TrayBorderBrush=<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#C9505E" Offset="0"/><GradientStop Color="#C9505E" Offset="0.5"/><GradientStop Color="#7DB2F2" Offset="0.501"/><GradientStop Color="#7DB2F2" Offset="1"/></LinearGradientBrush>
  - SearchCornerRadius=8
  - SearchBackground=#20C9505E
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - DockOffset=max(min((DockContainerWidth-DockRepeaterWidth-16+TrayInFrameWidth)/2,DockContainerWidth-DockRepeaterWidth-16),0)
  - TrayGap=max(DockContainerWidth-DockRepeaterWidth-8-$DockOffset,0)
```
</details>

### 48. Quiet Bloom

Floating dock with alternating petal-shaped radii

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - FrameMarginX=140
  - FrameTopGap=0
  - FrameBottomGap=8
  - DockBackground=<AcrylicBrush TintColor="#B8D8C8" TintOpacity="0.9" FallbackColor="#B8D8C8" />
  - DockCornerRadius=24,8,24,8
  - DockBorderThickness=1
  - DockBorderBrush=<SolidColorBrush Color="#8FB8A8" />
  - ButtonCornerRadius=14,5,14,5
  - ButtonMargin=3,2,3,2
  - ButtonBorderThickness=0
  - ButtonBorderBrush=<SolidColorBrush Color="Transparent" />
  - ButtonBgInactiveHover=#258FB8A8
  - ButtonBgActive=#358FB8A8
  - ButtonBgActiveHover=#45F0B8C0
  - ButtonBgInactivePressed=#30F0B8C0
  - ButtonBgActivePressed=#508FB8A8
  - ButtonBgMulti=#188FB8A8
  - ButtonBgMultiHover=#308FB8A8
  - ButtonBgMultiActive=#408FB8A8
  - IndicatorRadiusX=2
  - IndicatorRadiusY=2
  - IndicatorHeight=4
  - IndicatorWidth=12
  - IndicatorFill=#8FB8A8
  - IndicatorActiveFill=#F0B8C0
  - IndicatorActiveWidth=18
  - TrayBackground=<AcrylicBrush TintColor="#B8D8C8" TintOpacity="0.9" FallbackColor="#B8D8C8" />
  - TrayMargin=-2,-4,-2,-4
  - TrayCornerRadius=20,6,20,6
  - TrayBorderThickness=1
  - TrayBorderBrush=<SolidColorBrush Color="#8FB8A8" />
  - SearchCornerRadius=16,5,16,5
  - SearchBackground=#208FB8A8
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - DockOffset=max(min((DockContainerWidth-DockRepeaterWidth-16+TrayInFrameWidth)/2,DockContainerWidth-DockRepeaterWidth-16),0)
  - TrayGap=max(DockContainerWidth-DockRepeaterWidth-8-$DockOffset,0)
```
</details>

### 49. April Melody

Slim blush capsule with piano-key dividers

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - FrameMarginX=50
  - FrameTopGap=0
  - FrameBottomGap=6
  - DockBackground=<AcrylicBrush TintColor="#F0B6CD" TintOpacity="0.9" FallbackColor="#F0B6CD" />
  - DockCornerRadius=22
  - DockBorderThickness=1
  - DockBorderBrush=<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#A6CCF2" Offset="0"/><GradientStop Color="#C98BA8" Offset="0.5"/><GradientStop Color="#A6CCF2" Offset="1"/></LinearGradientBrush>
  - ButtonCornerRadius=2
  - ButtonMargin=0,4,0,4
  - ButtonBorderThickness=1,0,1,0
  - ButtonBorderBrush=<SolidColorBrush Color="#A6CCF2" />
  - ButtonBgInactiveHover=#25C98BA8
  - ButtonBgActive=#35C98BA8
  - ButtonBgActiveHover=#45A6CCF2
  - ButtonBgInactivePressed=#30A6CCF2
  - ButtonBgActivePressed=#50C98BA8
  - ButtonBgMulti=#18C98BA8
  - ButtonBgMultiHover=#30C98BA8
  - ButtonBgMultiActive=#40C98BA8
  - IndicatorRadiusX=1.5
  - IndicatorRadiusY=1.5
  - IndicatorHeight=3
  - IndicatorWidth=14
  - IndicatorFill=#C98BA8
  - IndicatorActiveFill=#A6CCF2
  - IndicatorActiveWidth=20
  - TrayBackground=<AcrylicBrush TintColor="#F0B6CD" TintOpacity="0.9" FallbackColor="#F0B6CD" />
  - TrayMargin=-2,-4,-2,-4
  - TrayCornerRadius=20
  - TrayBorderThickness=1
  - TrayBorderBrush=<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#A6CCF2" Offset="0"/><GradientStop Color="#C98BA8" Offset="0.5"/><GradientStop Color="#A6CCF2" Offset="1"/></LinearGradientBrush>
  - SearchCornerRadius=18
  - SearchBackground=#20C98BA8
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - DockOffset=max(min((DockContainerWidth-DockRepeaterWidth-16+TrayInFrameWidth)/2,DockContainerWidth-DockRepeaterWidth-16),0)
  - TrayGap=max(DockContainerWidth-DockRepeaterWidth-8-$DockOffset,0)
```
</details>

### 50. Seaside Dusk

Gently curved floating dock with soft horizon gradient

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - FrameMarginX=160
  - FrameTopGap=0
  - FrameBottomGap=8
  - DockBackground=<LinearGradientBrush StartPoint="0.5,0" EndPoint="0.5,1"><GradientStop Color="#F1B9A6" Offset="0"/><GradientStop Color="#F08F9E" Offset="0.55"/><GradientStop Color="#6F8FC7" Offset="1"/></LinearGradientBrush>
  - DockCornerRadius=24,14,24,14
  - DockBorderThickness=1
  - DockBorderBrush=<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#F08F9E" Offset="0"/><GradientStop Color="#F1B9A6" Offset="0.5"/><GradientStop Color="#6F8FC7" Offset="1"/></LinearGradientBrush>
  - ButtonCornerRadius=10
  - ButtonMargin=3,2,3,2
  - ButtonBorderThickness=0
  - ButtonBorderBrush=<SolidColorBrush Color="Transparent" />
  - ButtonBgInactiveHover=#256F8FC7
  - ButtonBgActive=#356F8FC7
  - ButtonBgActiveHover=#45F08F9E
  - ButtonBgInactivePressed=#30F08F9E
  - ButtonBgActivePressed=#506F8FC7
  - ButtonBgMulti=#186F8FC7
  - ButtonBgMultiHover=#306F8FC7
  - ButtonBgMultiActive=#406F8FC7
  - IndicatorRadiusX=2
  - IndicatorRadiusY=2
  - IndicatorHeight=4
  - IndicatorWidth=14
  - IndicatorFill=#6F8FC7
  - IndicatorActiveFill=#F08F9E
  - IndicatorActiveWidth=22
  - TrayBackground=<LinearGradientBrush StartPoint="0.5,0" EndPoint="0.5,1"><GradientStop Color="#F1B9A6" Offset="0"/><GradientStop Color="#F08F9E" Offset="0.55"/><GradientStop Color="#6F8FC7" Offset="1"/></LinearGradientBrush>
  - TrayMargin=-2,-4,-2,-4
  - TrayCornerRadius=18,18,8,8
  - TrayBorderThickness=1
  - TrayBorderBrush=<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#F08F9E" Offset="0"/><GradientStop Color="#F1B9A6" Offset="0.5"/><GradientStop Color="#6F8FC7" Offset="1"/></LinearGradientBrush>
  - SearchCornerRadius=14
  - SearchBackground=#206F8FC7
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - DockOffset=max(min((DockContainerWidth-DockRepeaterWidth-16+TrayInFrameWidth)/2,DockContainerWidth-DockRepeaterWidth-16),0)
  - TrayGap=max(DockContainerWidth-DockRepeaterWidth-8-$DockOffset,0)
```
</details>

### 51. MHA Plus Ultra

Slanted dock with uneven corners and a soft red, gold and sky-blue gradient

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - FrameMarginX=140
  - FrameTopGap=0
  - FrameBottomGap=8
  - DockBackground=<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#FF8A80" Offset="0"/><GradientStop Color="#FFD36E" Offset="0.5"/><GradientStop Color="#8EC9FF" Offset="1"/></LinearGradientBrush>
  - DockCornerRadius=22,3,22,3
  - DockBorderThickness=1.5
  - DockBorderBrush=<SolidColorBrush Color="#CCFFFFFF" />
  - ButtonCornerRadius=10
  - ButtonMargin=3,2,3,2
  - ButtonBorderThickness=0
  - ButtonBorderBrush=<SolidColorBrush Color="Transparent" />
  - ButtonBgInactiveHover=#258EC9FF
  - ButtonBgActive=#358EC9FF
  - ButtonBgActiveHover=#45FFFFFF
  - ButtonBgInactivePressed=#30FFFFFF
  - ButtonBgActivePressed=#508EC9FF
  - ButtonBgMulti=#188EC9FF
  - ButtonBgMultiHover=#308EC9FF
  - ButtonBgMultiActive=#408EC9FF
  - IndicatorRadiusX=2
  - IndicatorRadiusY=2
  - IndicatorHeight=4
  - IndicatorWidth=14
  - IndicatorFill=#FF8A80
  - IndicatorActiveFill=#FFFFFF
  - IndicatorActiveWidth=22
  - TrayBackground=<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#FF8A80" Offset="0"/><GradientStop Color="#FFD36E" Offset="0.5"/><GradientStop Color="#8EC9FF" Offset="1"/></LinearGradientBrush>
  - TrayMargin=-2,-4,-2,-4
  - TrayCornerRadius=16,3,16,3
  - TrayBorderThickness=1.5
  - TrayBorderBrush=<SolidColorBrush Color="#CCFFFFFF" />
  - SearchCornerRadius=14
  - SearchBackground=#208EC9FF
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - DockOffset=max(min((DockContainerWidth-DockRepeaterWidth-16+TrayInFrameWidth)/2,DockContainerWidth-DockRepeaterWidth-16),0)
  - TrayGap=max(DockContainerWidth-DockRepeaterWidth-8-$DockOffset,0)
```
</details>

### 52. Azure Reverie

Long capsule with a thin white inner border and a sky-blue, periwinkle and mint gradient

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - FrameMarginX=120
  - FrameTopGap=0
  - FrameBottomGap=8
  - DockBackground=<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#6EC6FF" Offset="0"/><GradientStop Color="#9FA8FF" Offset="0.5"/><GradientStop Color="#A8F0E0" Offset="1"/></LinearGradientBrush>
  - DockCornerRadius=25
  - DockBorderThickness=1
  - DockBorderBrush=<SolidColorBrush Color="#CCFFFFFF" />
  - ButtonCornerRadius=10
  - ButtonMargin=3,2,3,2
  - ButtonBorderThickness=0
  - ButtonBorderBrush=<SolidColorBrush Color="Transparent" />
  - ButtonBgInactiveHover=#256EC6FF
  - ButtonBgActive=#356EC6FF
  - ButtonBgActiveHover=#45FFFFFF
  - ButtonBgInactivePressed=#30FFFFFF
  - ButtonBgActivePressed=#506EC6FF
  - ButtonBgMulti=#186EC6FF
  - ButtonBgMultiHover=#306EC6FF
  - ButtonBgMultiActive=#406EC6FF
  - IndicatorRadiusX=2
  - IndicatorRadiusY=2
  - IndicatorHeight=4
  - IndicatorWidth=14
  - IndicatorFill=#9FA8FF
  - IndicatorActiveFill=#FFFFFF
  - IndicatorActiveWidth=22
  - TrayBackground=<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#6EC6FF" Offset="0"/><GradientStop Color="#9FA8FF" Offset="0.5"/><GradientStop Color="#A8F0E0" Offset="1"/></LinearGradientBrush>
  - TrayMargin=-2,-4,-2,-4
  - TrayCornerRadius=18
  - TrayBorderThickness=1
  - TrayBorderBrush=<SolidColorBrush Color="#CCFFFFFF" />
  - SearchCornerRadius=14
  - SearchBackground=#206EC6FF
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - DockOffset=max(min((DockContainerWidth-DockRepeaterWidth-16+TrayInFrameWidth)/2,DockContainerWidth-DockRepeaterWidth-16),0)
  - TrayGap=max(DockContainerWidth-DockRepeaterWidth-8-$DockOffset,0)
```
</details>

### 53. Your Name Comet Sunset

Wide arch with a peach, magenta and twilight-blue gradient

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - FrameMarginX=130
  - FrameTopGap=0
  - FrameBottomGap=8
  - DockBackground=<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#FFB88C" Offset="0"/><GradientStop Color="#E86FA8" Offset="0.5"/><GradientStop Color="#6C7CE0" Offset="1"/></LinearGradientBrush>
  - DockCornerRadius=26,26,4,4
  - DockBorderThickness=1
  - DockBorderBrush=<SolidColorBrush Color="#99FFFFFF" />
  - ButtonCornerRadius=10
  - ButtonMargin=3,2,3,2
  - ButtonBorderThickness=0
  - ButtonBorderBrush=<SolidColorBrush Color="Transparent" />
  - ButtonBgInactiveHover=#256C7CE0
  - ButtonBgActive=#356C7CE0
  - ButtonBgActiveHover=#45FFD6EB
  - ButtonBgInactivePressed=#30FFD6EB
  - ButtonBgActivePressed=#506C7CE0
  - ButtonBgMulti=#186C7CE0
  - ButtonBgMultiHover=#306C7CE0
  - ButtonBgMultiActive=#406C7CE0
  - IndicatorRadiusX=2
  - IndicatorRadiusY=2
  - IndicatorHeight=4
  - IndicatorWidth=14
  - IndicatorFill=#E86FA8
  - IndicatorActiveFill=#FFD6EB
  - IndicatorActiveWidth=22
  - TrayBackground=<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#FFB88C" Offset="0"/><GradientStop Color="#E86FA8" Offset="0.5"/><GradientStop Color="#6C7CE0" Offset="1"/></LinearGradientBrush>
  - TrayMargin=-2,-4,-2,-4
  - TrayCornerRadius=16,16,4,4
  - TrayBorderThickness=1
  - TrayBorderBrush=<SolidColorBrush Color="#99FFFFFF" />
  - SearchCornerRadius=14
  - SearchBackground=#206C7CE0
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - DockOffset=max(min((DockContainerWidth-DockRepeaterWidth-16+TrayInFrameWidth)/2,DockContainerWidth-DockRepeaterWidth-16),0)
  - TrayGap=max(DockContainerWidth-DockRepeaterWidth-8-$DockOffset,0)
```
</details>

### 54. Violet Evergarden

Slim pill with a gold border and a lavender, pink and gold gradient

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - FrameMarginX=170
  - FrameTopGap=0
  - FrameBottomGap=6
  - DockBackground=<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#C9B3FF" Offset="0"/><GradientStop Color="#FFC2E2" Offset="0.5"/><GradientStop Color="#FFE3A3" Offset="1"/></LinearGradientBrush>
  - DockCornerRadius=19
  - DockBorderThickness=1
  - DockBorderBrush=<SolidColorBrush Color="#E8C46A" />
  - ButtonCornerRadius=10
  - ButtonMargin=3,2,3,2
  - ButtonBorderThickness=0
  - ButtonBorderBrush=<SolidColorBrush Color="Transparent" />
  - ButtonBgInactiveHover=#25C9B3FF
  - ButtonBgActive=#35C9B3FF
  - ButtonBgActiveHover=#45FFFFFF
  - ButtonBgInactivePressed=#30FFFFFF
  - ButtonBgActivePressed=#50C9B3FF
  - ButtonBgMulti=#18C9B3FF
  - ButtonBgMultiHover=#30C9B3FF
  - ButtonBgMultiActive=#40C9B3FF
  - IndicatorRadiusX=2
  - IndicatorRadiusY=2
  - IndicatorHeight=4
  - IndicatorWidth=14
  - IndicatorFill=#E8C46A
  - IndicatorActiveFill=#FFFFFF
  - IndicatorActiveWidth=22
  - TrayBackground=<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#C9B3FF" Offset="0"/><GradientStop Color="#FFC2E2" Offset="0.5"/><GradientStop Color="#FFE3A3" Offset="1"/></LinearGradientBrush>
  - TrayMargin=-2,-4,-2,-4
  - TrayCornerRadius=15
  - TrayBorderThickness=1
  - TrayBorderBrush=<SolidColorBrush Color="#E8C46A" />
  - SearchCornerRadius=14
  - SearchBackground=#20C9B3FF
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - DockOffset=max(min((DockContainerWidth-DockRepeaterWidth-16+TrayInFrameWidth)/2,DockContainerWidth-DockRepeaterWidth-16),0)
  - TrayGap=max(DockContainerWidth-DockRepeaterWidth-8-$DockOffset,0)
```
</details>

### 55. Toradora Tiger Sky

Rounded rectangle with an orange, cream and sky-blue gradient

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - FrameMarginX=130
  - FrameTopGap=0
  - FrameBottomGap=8
  - DockBackground=<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#FFB36B" Offset="0"/><GradientStop Color="#FFF1D6" Offset="0.5"/><GradientStop Color="#8FD3FF" Offset="1"/></LinearGradientBrush>
  - DockCornerRadius=11
  - DockBorderThickness=1
  - DockBorderBrush=<SolidColorBrush Color="#FFFFFF" />
  - ButtonCornerRadius=10
  - ButtonMargin=3,2,3,2
  - ButtonBorderThickness=0
  - ButtonBorderBrush=<SolidColorBrush Color="Transparent" />
  - ButtonBgInactiveHover=#258FD3FF
  - ButtonBgActive=#358FD3FF
  - ButtonBgActiveHover=#45FFFFFF
  - ButtonBgInactivePressed=#30FFFFFF
  - ButtonBgActivePressed=#508FD3FF
  - ButtonBgMulti=#188FD3FF
  - ButtonBgMultiHover=#308FD3FF
  - ButtonBgMultiActive=#408FD3FF
  - IndicatorRadiusX=2
  - IndicatorRadiusY=2
  - IndicatorHeight=4
  - IndicatorWidth=14
  - IndicatorFill=#FFB36B
  - IndicatorActiveFill=#FFFFFF
  - IndicatorActiveWidth=22
  - TrayBackground=<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#FFB36B" Offset="0"/><GradientStop Color="#FFF1D6" Offset="0.5"/><GradientStop Color="#8FD3FF" Offset="1"/></LinearGradientBrush>
  - TrayMargin=-2,-4,-2,-4
  - TrayCornerRadius=9
  - TrayBorderThickness=1
  - TrayBorderBrush=<SolidColorBrush Color="#FFFFFF" />
  - SearchCornerRadius=14
  - SearchBackground=#208FD3FF
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - DockOffset=max(min((DockContainerWidth-DockRepeaterWidth-16+TrayInFrameWidth)/2,DockContainerWidth-DockRepeaterWidth-16),0)
  - TrayGap=max(DockContainerWidth-DockRepeaterWidth-8-$DockOffset,0)
```
</details>

### 56. Kaguya Council Rose

Sharp-cornered badge with a crisp gold border and a rose, white and gold gradient

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - FrameMarginX=140
  - FrameTopGap=0
  - FrameBottomGap=8
  - DockBackground=<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#FF7A8A" Offset="0"/><GradientStop Color="#FFF4F4" Offset="0.5"/><GradientStop Color="#FFD27A" Offset="1"/></LinearGradientBrush>
  - DockCornerRadius=5
  - DockBorderThickness=2
  - DockBorderBrush=<SolidColorBrush Color="#FFD27A" />
  - ButtonCornerRadius=10
  - ButtonMargin=3,2,3,2
  - ButtonBorderThickness=0
  - ButtonBorderBrush=<SolidColorBrush Color="Transparent" />
  - ButtonBgInactiveHover=#25FF7A8A
  - ButtonBgActive=#35FF7A8A
  - ButtonBgActiveHover=#45FFD27A
  - ButtonBgInactivePressed=#30FFD27A
  - ButtonBgActivePressed=#50FF7A8A
  - ButtonBgMulti=#18FF7A8A
  - ButtonBgMultiHover=#30FF7A8A
  - ButtonBgMultiActive=#40FF7A8A
  - IndicatorRadiusX=2
  - IndicatorRadiusY=2
  - IndicatorHeight=4
  - IndicatorWidth=14
  - IndicatorFill=#FF7A8A
  - IndicatorActiveFill=#FFD27A
  - IndicatorActiveWidth=22
  - TrayBackground=<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#FF7A8A" Offset="0"/><GradientStop Color="#FFF4F4" Offset="0.5"/><GradientStop Color="#FFD27A" Offset="1"/></LinearGradientBrush>
  - TrayMargin=-2,-4,-2,-4
  - TrayCornerRadius=5
  - TrayBorderThickness=2
  - TrayBorderBrush=<SolidColorBrush Color="#FFD27A" />
  - SearchCornerRadius=14
  - SearchBackground=#20FF7A8A
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - DockOffset=max(min((DockContainerWidth-DockRepeaterWidth-16+TrayInFrameWidth)/2,DockContainerWidth-DockRepeaterWidth-16),0)
  - TrayGap=max(DockContainerWidth-DockRepeaterWidth-8-$DockOffset,0)
```
</details>

### 57. Edgerunners Neon Rain

Slanted parallelogram-style dock with a cyan, magenta and yellow gradient

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - FrameMarginX=120
  - FrameTopGap=0
  - FrameBottomGap=8
  - DockBackground=<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#7DF3FF" Offset="0"/><GradientStop Color="#FF7AD9" Offset="0.5"/><GradientStop Color="#FFF27A" Offset="1"/></LinearGradientBrush>
  - DockCornerRadius=26,2,26,2
  - DockBorderThickness=1.5
  - DockBorderBrush=<SolidColorBrush Color="#7DF3FF" />
  - ButtonCornerRadius=10
  - ButtonMargin=3,2,3,2
  - ButtonBorderThickness=0
  - ButtonBorderBrush=<SolidColorBrush Color="Transparent" />
  - ButtonBgInactiveHover=#25FF7AD9
  - ButtonBgActive=#35FF7AD9
  - ButtonBgActiveHover=#45FFF27A
  - ButtonBgInactivePressed=#30FFF27A
  - ButtonBgActivePressed=#50FF7AD9
  - ButtonBgMulti=#18FF7AD9
  - ButtonBgMultiHover=#30FF7AD9
  - ButtonBgMultiActive=#40FF7AD9
  - IndicatorRadiusX=2
  - IndicatorRadiusY=2
  - IndicatorHeight=4
  - IndicatorWidth=14
  - IndicatorFill=#7DF3FF
  - IndicatorActiveFill=#FFF27A
  - IndicatorActiveWidth=22
  - TrayBackground=<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#7DF3FF" Offset="0"/><GradientStop Color="#FF7AD9" Offset="0.5"/><GradientStop Color="#FFF27A" Offset="1"/></LinearGradientBrush>
  - TrayMargin=-2,-4,-2,-4
  - TrayCornerRadius=18,2,18,2
  - TrayBorderThickness=1.5
  - TrayBorderBrush=<SolidColorBrush Color="#7DF3FF" />
  - SearchCornerRadius=14
  - SearchBackground=#20FF7AD9
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - DockOffset=max(min((DockContainerWidth-DockRepeaterWidth-16+TrayInFrameWidth)/2,DockContainerWidth-DockRepeaterWidth-16),0)
  - TrayGap=max(DockContainerWidth-DockRepeaterWidth-8-$DockOffset,0)
```
</details>

### 58. Natsume Moss Lantern

Leaf-shaped dock with one pointed corner and a mint, moss and lantern-yellow gradient

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - FrameMarginX=150
  - FrameTopGap=0
  - FrameBottomGap=8
  - DockBackground=<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#B8F0C8" Offset="0"/><GradientStop Color="#8CCB9B" Offset="0.5"/><GradientStop Color="#FFE9A0" Offset="1"/></LinearGradientBrush>
  - DockCornerRadius=2,22,22,22
  - DockBorderThickness=1
  - DockBorderBrush=<SolidColorBrush Color="#8CCB9B" />
  - ButtonCornerRadius=10
  - ButtonMargin=3,2,3,2
  - ButtonBorderThickness=0
  - ButtonBorderBrush=<SolidColorBrush Color="Transparent" />
  - ButtonBgInactiveHover=#258CCB9B
  - ButtonBgActive=#358CCB9B
  - ButtonBgActiveHover=#45FFFFFF
  - ButtonBgInactivePressed=#30FFFFFF
  - ButtonBgActivePressed=#508CCB9B
  - ButtonBgMulti=#188CCB9B
  - ButtonBgMultiHover=#308CCB9B
  - ButtonBgMultiActive=#408CCB9B
  - IndicatorRadiusX=2
  - IndicatorRadiusY=2
  - IndicatorHeight=4
  - IndicatorWidth=14
  - IndicatorFill=#FFE9A0
  - IndicatorActiveFill=#FFFFFF
  - IndicatorActiveWidth=22
  - TrayBackground=<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#B8F0C8" Offset="0"/><GradientStop Color="#8CCB9B" Offset="0.5"/><GradientStop Color="#FFE9A0" Offset="1"/></LinearGradientBrush>
  - TrayMargin=-2,-4,-2,-4
  - TrayCornerRadius=2,16,16,16
  - TrayBorderThickness=1
  - TrayBorderBrush=<SolidColorBrush Color="#8CCB9B" />
  - SearchCornerRadius=14
  - SearchBackground=#208CCB9B
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - DockOffset=max(min((DockContainerWidth-DockRepeaterWidth-16+TrayInFrameWidth)/2,DockContainerWidth-DockRepeaterWidth-16),0)
  - TrayGap=max(DockContainerWidth-DockRepeaterWidth-8-$DockOffset,0)
```
</details>
