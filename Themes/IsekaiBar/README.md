# IsekaiBar theme for Windows 11 Taskbar Styler

**Author**: [Ahmed Shaikh (Fusionforge19)](https://github.com/Fusionforge19)

![Screenshot](screenshot.png)

## Notes

A full-width anime-inspired taskbar bar theme. The default configuration is **Shadow Sovereign**, and 8 additional presets are provided [below](#presets) via `styleConstants`.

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
  - BarBackground=<AcrylicBrush TintColor="#6F5BB5" TintOpacity="0.92" FallbackColor="#6F5BB5" />
  - ColorMode=Dark
  - BarCornerRadius=0
  - BarBorderThickness=0,1.5,0,0
  - BarBorderBrush=<SolidColorBrush Color="#9ED8FF" />
  - ButtonCornerRadius=0
  - ButtonMargin=1,0,1,0
  - ButtonBorderThickness=0
  - ButtonBorderBrush=<SolidColorBrush Color="Transparent" />
  - ButtonBgInactiveHover=#254A3A8C
  - ButtonBgActive=#354A3A8C
  - ButtonBgActiveHover=#459ED8FF
  - ButtonBgInactivePressed=#309ED8FF
  - ButtonBgActivePressed=#504A3A8C
  - ButtonBgMulti=#184A3A8C
  - ButtonBgMultiHover=#304A3A8C
  - ButtonBgMultiActive=#404A3A8C
  - IndicatorRadiusX=0
  - IndicatorRadiusY=0
  - IndicatorHeight=2
  - IndicatorWidth=20
  - IndicatorFill=#4A3A8C
  - IndicatorActiveFill=#9ED8FF
  - IndicatorActiveWidth=28
  - TrayBackground=<AcrylicBrush TintColor="#6F5BB5" TintOpacity="0.92" FallbackColor="#6F5BB5" />
  - TrayMargin=0
  - TrayCornerRadius=0
  - TrayBorderThickness=0,1.5,0,0
  - TrayBorderBrush=<SolidColorBrush Color="#9ED8FF" />
  - SearchCornerRadius=0
  - SearchBackground=#204A3A8C
controlStyles:
  - target: Taskbar.TaskbarFrame > Grid#RootGrid@DockingStates
    styles:
      - Tag=horizontal
      - Tag@DockedLeft=vertical
      - Tag@DockedRight=vertical
      - Tag=>taskbarDock
  - target: Taskbar.TaskbarFrame
    styles:
      - Margin=0
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:=$BarBackground
      - CornerRadius=$BarCornerRadius
      - BorderThickness=$BarBorderThickness
      - BorderBrush:=$BarBorderBrush
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid > Rectangle#BackgroundFill
    styles:
      - Visibility=Collapsed
  - target: Rectangle#BackgroundStroke
    styles:
      - Visibility=Collapsed
  - target: Grid#IconPanel@CommonStates > Border#BackgroundElement, Taskbar.TaskListLabeledButtonPanel@CommonStates > Border#BackgroundElement, Taskbar.TaskListButtonPanel@CommonStates > Grid > Border#BackgroundElement, Taskbar.TaskListButtonPanel@CommonStates > Border#BackgroundElement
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
      - Background@MultiWindowPressed=$ButtonBgActivePressed
  - target: Border#MultiWindowElement
    styles:
      - Visibility=Collapsed
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=$IndicatorRadiusX
      - RadiusY=$IndicatorRadiusY
      - Height={{taskbarDock==`vertical`?$IndicatorWidth:$IndicatorHeight}}
      - Width={{taskbarDock==`vertical`?$IndicatorHeight:$IndicatorWidth}}
      - Height@ActiveRunningIndicator={{taskbarDock==`vertical`?$IndicatorActiveWidth:$IndicatorHeight}}
      - Width@ActiveRunningIndicator={{taskbarDock==`vertical`?$IndicatorHeight:$IndicatorActiveWidth}}
      - Fill=$IndicatorFill
      - Fill@ActiveRunningIndicator=$IndicatorActiveFill
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=$TrayBackground
      - Margin=$TrayMargin
      - CornerRadius=$TrayCornerRadius
      - BorderThickness=$TrayBorderThickness
      - BorderBrush:=$TrayBorderBrush
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel@CommonStates > Grid > Border#BackgroundElement, SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel@CommonStates > Border#BackgroundElement, ComposerTaskbarUX.SystemComposerEntryButton > Grid@IconChromeStates > * > Grid#RootPanel > Border#BackgroundElement
    styles:
      - CornerRadius=$SearchCornerRadius
      - Margin=$ButtonMargin
      - BorderThickness=$ButtonBorderThickness
      - BorderBrush:=$ButtonBorderBrush
      - Background=$SearchBackground
      - Background@InactivePointerOver=$ButtonBgInactiveHover
      - Background@InactivePressed=$ButtonBgInactivePressed
      - Background@ActiveNormal=$ButtonBgActive
      - Background@ActivePointerOver=$ButtonBgActiveHover
      - Background@ActivePressed=$ButtonBgActivePressed
  - target: Grid#IconPanel, Taskbar.TaskListLabeledButtonPanel, Taskbar.ExperienceToggleButton > Taskbar.TaskListButtonPanel, Taskbar.OverflowToggleButton > Taskbar.TaskListButtonPanel, SearchUx.SearchUI.SearchButtonRootGrid, ComposerTaskbarUX.SystemComposerEntryButton > Grid, SystemTray.ChevronIconView, SystemTray.NotificationAreaIcons > ItemsPresenter, SystemTray.Stack#MainStack, SystemTray.Stack#NonActivatableStack, SystemTray.Stack#SecondaryClockStack, SystemTray.OmniButton
    styles:
      - RequestedTheme=$ColorMode
      - // Not set on the taskbar frame, since flyouts such as the hidden icons one would inherit it.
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
```
</details>

## Presets

To switch to a preset, replace the entire `styleConstants` section in the mod's textual settings with the preset's `styleConstants` block below.

### 06. Stone Ramparts

Heavy architectural block bar with sage bottom trim

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - BarBackground=<AcrylicBrush TintColor="#A9B59A" TintOpacity="0.92" FallbackColor="#A9B59A" />
  - ColorMode=Light
  - BarCornerRadius=0
  - BarBorderThickness=0,0,0,3
  - BarBorderBrush=<SolidColorBrush Color="#7E8C6C" />
  - ButtonCornerRadius=0
  - ButtonMargin=2,1,2,1
  - ButtonBorderThickness=1
  - ButtonBorderBrush=<SolidColorBrush Color="#E9DFC8" />
  - ButtonBgInactiveHover=#257E8C6C
  - ButtonBgActive=#357E8C6C
  - ButtonBgActiveHover=#45E9DFC8
  - ButtonBgInactivePressed=#30E9DFC8
  - ButtonBgActivePressed=#507E8C6C
  - ButtonBgMulti=#187E8C6C
  - ButtonBgMultiHover=#307E8C6C
  - ButtonBgMultiActive=#407E8C6C
  - IndicatorRadiusX=0
  - IndicatorRadiusY=0
  - IndicatorHeight=4
  - IndicatorWidth=18
  - IndicatorFill=#7E8C6C
  - IndicatorActiveFill=#E9DFC8
  - IndicatorActiveWidth=24
  - TrayBackground=<AcrylicBrush TintColor="#A9B59A" TintOpacity="0.92" FallbackColor="#A9B59A" />
  - TrayMargin=0
  - TrayCornerRadius=0
  - TrayBorderThickness=0,0,0,3
  - TrayBorderBrush=<SolidColorBrush Color="#7E8C6C" />
  - SearchCornerRadius=0
  - SearchBackground=#207E8C6C
```
</details>

### 18. Ashlands

Lifted volcanic tone with glowing ember bottom edge

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - BarBackground=<AcrylicBrush TintColor="#B5604A" TintOpacity="0.92" FallbackColor="#B5604A" />
  - ColorMode=Light
  - BarCornerRadius=0
  - BarBorderThickness=0,0,0,2.5
  - BarBorderBrush=<SolidColorBrush Color="#FFB067" />
  - ButtonCornerRadius=2
  - ButtonMargin=2,2,2,2
  - ButtonBorderThickness=0
  - ButtonBorderBrush=<SolidColorBrush Color="Transparent" />
  - ButtonBgInactiveHover=#258A3A2A
  - ButtonBgActive=#358A3A2A
  - ButtonBgActiveHover=#45FFB067
  - ButtonBgInactivePressed=#30FFB067
  - ButtonBgActivePressed=#508A3A2A
  - ButtonBgMulti=#188A3A2A
  - ButtonBgMultiHover=#308A3A2A
  - ButtonBgMultiActive=#408A3A2A
  - IndicatorRadiusX=0
  - IndicatorRadiusY=0
  - IndicatorHeight=3
  - IndicatorWidth=16
  - IndicatorFill=#8A3A2A
  - IndicatorActiveFill=#FFB067
  - IndicatorActiveWidth=22
  - TrayBackground=<AcrylicBrush TintColor="#B5604A" TintOpacity="0.92" FallbackColor="#B5604A" />
  - TrayMargin=0
  - TrayCornerRadius=0
  - TrayBorderThickness=0,0,0,2.5
  - TrayBorderBrush=<SolidColorBrush Color="#FFB067" />
  - SearchCornerRadius=2
  - SearchBackground=#208A3A2A
```
</details>

### 19. Sword Throne

Heavy plate with thick brushed-metal borders

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - BarBackground=<AcrylicBrush TintColor="#8C95A3" TintOpacity="0.92" FallbackColor="#8C95A3" />
  - ColorMode=Light
  - BarCornerRadius=0
  - BarBorderThickness=2,0,2,0
  - BarBorderBrush=<SolidColorBrush Color="#5F6877" />
  - ButtonCornerRadius=0
  - ButtonMargin=2,2,2,2
  - ButtonBorderThickness=1
  - ButtonBorderBrush=<SolidColorBrush Color="#F0946A" />
  - ButtonBgInactiveHover=#255F6877
  - ButtonBgActive=#355F6877
  - ButtonBgActiveHover=#45F0946A
  - ButtonBgInactivePressed=#30F0946A
  - ButtonBgActivePressed=#505F6877
  - ButtonBgMulti=#185F6877
  - ButtonBgMultiHover=#305F6877
  - ButtonBgMultiActive=#405F6877
  - IndicatorRadiusX=0
  - IndicatorRadiusY=0
  - IndicatorHeight=4
  - IndicatorWidth=18
  - IndicatorFill=#5F6877
  - IndicatorActiveFill=#F0946A
  - IndicatorActiveWidth=24
  - TrayBackground=<AcrylicBrush TintColor="#8C95A3" TintOpacity="0.92" FallbackColor="#8C95A3" />
  - TrayMargin=0
  - TrayCornerRadius=0
  - TrayBorderThickness=2,0,2,0
  - TrayBorderBrush=<SolidColorBrush Color="#5F6877" />
  - SearchCornerRadius=0
  - SearchBackground=#205F6877
```
</details>

### 22. Dwarven Forge

Riveted plate bar with molten copper lower border

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - BarBackground=<AcrylicBrush TintColor="#C9835A" TintOpacity="0.92" FallbackColor="#C9835A" />
  - ColorMode=Light
  - BarCornerRadius=6
  - BarBorderThickness=0,0,0,2.5
  - BarBorderBrush=<SolidColorBrush Color="#9B5A36" />
  - ButtonCornerRadius=4
  - ButtonMargin=2,2,2,2
  - ButtonBorderThickness=0
  - ButtonBorderBrush=<SolidColorBrush Color="Transparent" />
  - ButtonBgInactiveHover=#259B5A36
  - ButtonBgActive=#359B5A36
  - ButtonBgActiveHover=#45B8BEC6
  - ButtonBgInactivePressed=#30B8BEC6
  - ButtonBgActivePressed=#509B5A36
  - ButtonBgMulti=#189B5A36
  - ButtonBgMultiHover=#309B5A36
  - ButtonBgMultiActive=#409B5A36
  - IndicatorRadiusX=1
  - IndicatorRadiusY=1
  - IndicatorHeight=4
  - IndicatorWidth=16
  - IndicatorFill=#9B5A36
  - IndicatorActiveFill=#B8BEC6
  - IndicatorActiveWidth=22
  - TrayBackground=<AcrylicBrush TintColor="#C9835A" TintOpacity="0.92" FallbackColor="#C9835A" />
  - TrayMargin=0
  - TrayCornerRadius=6
  - TrayBorderThickness=0,0,0,2.5
  - TrayBorderBrush=<SolidColorBrush Color="#9B5A36" />
  - SearchCornerRadius=4
  - SearchBackground=#209B5A36
```
</details>

### 31. Hacker Terminal

Clean matrix-green bar with precision monospace dividers

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - BarBackground=<AcrylicBrush TintColor="#6FD08A" TintOpacity="0.92" FallbackColor="#6FD08A" />
  - ColorMode=Light
  - BarCornerRadius=0
  - BarBorderThickness=1,0,1,0
  - BarBorderBrush=<SolidColorBrush Color="#3FA85F" />
  - ButtonCornerRadius=0
  - ButtonMargin=1,0,1,0
  - ButtonBorderThickness=0
  - ButtonBorderBrush=<SolidColorBrush Color="Transparent" />
  - ButtonBgInactiveHover=#253FA85F
  - ButtonBgActive=#353FA85F
  - ButtonBgActiveHover=#45D7F5DE
  - ButtonBgInactivePressed=#30D7F5DE
  - ButtonBgActivePressed=#503FA85F
  - ButtonBgMulti=#183FA85F
  - ButtonBgMultiHover=#303FA85F
  - ButtonBgMultiActive=#403FA85F
  - IndicatorRadiusX=0
  - IndicatorRadiusY=0
  - IndicatorHeight=2
  - IndicatorWidth=16
  - IndicatorFill=#3FA85F
  - IndicatorActiveFill=#D7F5DE
  - IndicatorActiveWidth=24
  - TrayBackground=<AcrylicBrush TintColor="#6FD08A" TintOpacity="0.92" FallbackColor="#6FD08A" />
  - TrayMargin=0
  - TrayCornerRadius=0
  - TrayBorderThickness=1,0,1,0
  - TrayBorderBrush=<SolidColorBrush Color="#3FA85F" />
  - SearchCornerRadius=0
  - SearchBackground=#203FA85F
```
</details>

### 32. Corporate Dystopia

Ultra-thin brushed steel bar with warning top stripe

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - BarBackground=<AcrylicBrush TintColor="#8FA6BE" TintOpacity="0.92" FallbackColor="#8FA6BE" />
  - ColorMode=Light
  - BarCornerRadius=0
  - BarBorderThickness=2,0,0,0
  - BarBorderBrush=<SolidColorBrush Color="#F0827D" />
  - ButtonCornerRadius=0
  - ButtonMargin=1,0,1,0
  - ButtonBorderThickness=0
  - ButtonBorderBrush=<SolidColorBrush Color="Transparent" />
  - ButtonBgInactiveHover=#25667F99
  - ButtonBgActive=#35667F99
  - ButtonBgActiveHover=#45F0827D
  - ButtonBgInactivePressed=#30F0827D
  - ButtonBgActivePressed=#50667F99
  - ButtonBgMulti=#18667F99
  - ButtonBgMultiHover=#30667F99
  - ButtonBgMultiActive=#40667F99
  - IndicatorRadiusX=0
  - IndicatorRadiusY=0
  - IndicatorHeight=2
  - IndicatorWidth=18
  - IndicatorFill=#667F99
  - IndicatorActiveFill=#F0827D
  - IndicatorActiveWidth=24
  - TrayBackground=<AcrylicBrush TintColor="#8FA6BE" TintOpacity="0.92" FallbackColor="#8FA6BE" />
  - TrayMargin=0
  - TrayCornerRadius=0
  - TrayBorderThickness=2,0,0,0
  - TrayBorderBrush=<SolidColorBrush Color="#F0827D" />
  - SearchCornerRadius=0
  - SearchBackground=#20667F99
```
</details>

### 42. Glacier Rift

Frosted glass bar with icy bevelled top highlight

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - BarBackground=<AcrylicBrush TintColor="#7DB6CE" TintOpacity="0.88" FallbackColor="#7DB6CE" />
  - ColorMode=Light
  - BarCornerRadius=0
  - BarBorderThickness=1.5,0,0,0
  - BarBorderBrush=<SolidColorBrush Color="#E8F6FB" />
  - ButtonCornerRadius=6
  - ButtonMargin=2,2,2,2
  - ButtonBorderThickness=0
  - ButtonBorderBrush=<SolidColorBrush Color="Transparent" />
  - ButtonBgInactiveHover=#254F90B0
  - ButtonBgActive=#354F90B0
  - ButtonBgActiveHover=#45E8F6FB
  - ButtonBgInactivePressed=#30E8F6FB
  - ButtonBgActivePressed=#504F90B0
  - ButtonBgMulti=#184F90B0
  - ButtonBgMultiHover=#304F90B0
  - ButtonBgMultiActive=#404F90B0
  - IndicatorRadiusX=0
  - IndicatorRadiusY=0
  - IndicatorHeight=2
  - IndicatorWidth=16
  - IndicatorFill=#4F90B0
  - IndicatorActiveFill=#E8F6FB
  - IndicatorActiveWidth=24
  - TrayBackground=<AcrylicBrush TintColor="#7DB6CE" TintOpacity="0.88" FallbackColor="#7DB6CE" />
  - TrayMargin=0
  - TrayCornerRadius=0
  - TrayBorderThickness=1.5,0,0,0
  - TrayBorderBrush=<SolidColorBrush Color="#E8F6FB" />
  - SearchCornerRadius=4
  - SearchBackground=#204F90B0
```
</details>

### 44. Sky Meadow

Sky-blue bar with meadow-green accent line and leaf-dash indicators

<details>
<summary>Style constants (click to expand)</summary>

```yaml
styleConstants:
  - BarBackground=<AcrylicBrush TintColor="#8FD0F0" TintOpacity="0.9" FallbackColor="#8FD0F0" />
  - ColorMode=Light
  - BarCornerRadius=0
  - BarBorderThickness=2,0,0,0
  - BarBorderBrush=<SolidColorBrush Color="#A5D18F" />
  - ButtonCornerRadius=4
  - ButtonMargin=2,2,2,2
  - ButtonBorderThickness=0
  - ButtonBorderBrush=<SolidColorBrush Color="Transparent" />
  - ButtonBgInactiveHover=#256BB8DE
  - ButtonBgActive=#356BB8DE
  - ButtonBgActiveHover=#45A5D18F
  - ButtonBgInactivePressed=#30A5D18F
  - ButtonBgActivePressed=#506BB8DE
  - ButtonBgMulti=#186BB8DE
  - ButtonBgMultiHover=#306BB8DE
  - ButtonBgMultiActive=#406BB8DE
  - IndicatorRadiusX=1
  - IndicatorRadiusY=1
  - IndicatorHeight=3
  - IndicatorWidth=12
  - IndicatorFill=#6BB8DE
  - IndicatorActiveFill=#A5D18F
  - IndicatorActiveWidth=18
  - TrayBackground=<AcrylicBrush TintColor="#8FD0F0" TintOpacity="0.9" FallbackColor="#8FD0F0" />
  - TrayMargin=0
  - TrayCornerRadius=8
  - TrayBorderThickness=0
  - TrayBorderBrush=<SolidColorBrush Color="#A5D18F" />
  - SearchCornerRadius=4
  - SearchBackground=#206BB8DE
```
</details>
