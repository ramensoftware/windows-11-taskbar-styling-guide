# Isekai Dock Anime Taskbar Themes for Windows 11 Taskbar Styler

**Author**: [Ahmed Shaikh (Fusionforge19)](https://github.com/Fusionforge19)

A collection of 58 anime-inspired and aesthetic Windows 11 taskbar themes extracted from [Isekai Dock](https://github.com/Fusionforge19). All dock-style themes include `$TrayInFrame` positioning so the system tray stays at the far right on modern Windows 11 builds.

## How to import a theme

1. Install and open the **Windows 11 Taskbar Styler** mod in Windhawk.
2. Go to the **Settings** tab and switch to **Textual mode**.
3. Expand any theme below, copy the YAML content, paste it into the text box, and click **Save settings**.

---

## 01. Anime Dock Style - Frost Realm

**Category**: Fantasy Worlds  
**Description**: Wide floating dock with thin double silver outline, snowflake-dot indicators, and flat rounded-square tray  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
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
      - Margin={{$TrayInFrame?0:60}},0,{{$TrayInFrame?0:60}},{{$TrayInFrame?0:6}}
      - MinWidth={{$TrayInFrame?$DockOffset+DockRepeaterWidth-TrayInFrameWidth+16:skip()}}
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>DockContainerWidth
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:={{$TrayInFrame?skip():`<AcrylicBrush TintColor="#B4DFEA" TintOpacity="0.88" FallbackColor="#B4DFEA" />`}}
      - Padding={{$TrayInFrame?0:`8,0,8,0`}}
      - CornerRadius={{$TrayInFrame?0:14}}
      - BorderThickness={{$TrayInFrame?0:1}}
      - BorderBrush={{$TrayInFrame?skip():`#60FFFFFF`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - ActualWidth=>DockRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton
    styles:
      - Margin={{$TrayInFrame?8+$DockOffset:skip()}},0,{{$TrayInFrame?-(8+$DockOffset):skip()}},{{$TrayInFrame?6:skip()}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`<AcrylicBrush TintColor="#B4DFEA" TintOpacity="0.88" FallbackColor="#B4DFEA" />`:skip()}}
      - Margin={{$TrayInFrame?$DockOffset:skip()}},0,{{$TrayInFrame?max(TrayInFrameWidth-16-$DockOffset,0):skip()}},{{$TrayInFrame?6:skip()}}
      - CornerRadius={{$TrayInFrame?14:skip()}}
      - BorderThickness={{$TrayInFrame?1:skip()}}
      - BorderBrush={{$TrayInFrame?`#60FFFFFF`:skip()}}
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
      - CornerRadius=8
      - Margin=2,2,2,2
      - BorderThickness=1
      - BorderBrush=#F4FBFF
      - Background@InactivePointerOver=#256FA9C4
      - Background@ActiveNormal=#356FA9C4
      - Background@ActivePointerOver=#45F4FBFF
      - Background@InactivePressed=#30F4FBFF
      - Background@ActivePressed=#506FA9C4
      - Background@MultiWindowNormal=#186FA9C4
      - Background@MultiWindowPointerOver=#306FA9C4
      - Background@MultiWindowActive=#406FA9C4
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=3
      - RadiusY=3
      - Height=6
      - Width=6
      - Fill=#6FA9C4
      - Fill@ActiveRunningIndicator=#F4FBFF
      - Width@ActiveRunningIndicator=8
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#B4DFEA" TintOpacity="0.88" FallbackColor="#B4DFEA" />
      - Margin=0,4,8,4
      - CornerRadius=6
      - BorderThickness=1
      - BorderBrush=#60FFFFFF
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=8
      - Background:=#206FA9C4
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

## 02. Anime Dock Style - Shadow Sovereign

**Category**: Anime-Inspired Moods  
**Description**: Full-width dusty violet bar with luminous violet top edge  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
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
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#6F5BB5" TintOpacity="0.92" FallbackColor="#6F5BB5" />
      - Padding=8,0,8,0
      - CornerRadius=0
      - BorderThickness=0,1.5,0,0
      - BorderBrush=#9ED8FF
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid > Rectangle#BackgroundFill
    styles:
      - Visibility=Collapsed
  - target: Rectangle#BackgroundStroke
    styles:
      - Visibility=Collapsed
  - target: Taskbar.TaskListButtonPanel@CommonStates > Grid > Border#BackgroundElement, Taskbar.TaskListButtonPanel@CommonStates > Border#BackgroundElement
    styles:
      - CornerRadius=0
      - Margin=1,0,1,0
      - Background@InactivePointerOver=#254A3A8C
      - Background@ActiveNormal=#354A3A8C
      - Background@ActivePointerOver=#459ED8FF
      - Background@InactivePressed=#309ED8FF
      - Background@ActivePressed=#504A3A8C
      - Background@MultiWindowNormal=#184A3A8C
      - Background@MultiWindowPointerOver=#304A3A8C
      - Background@MultiWindowActive=#404A3A8C
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=0
      - RadiusY=0
      - Height=2
      - Width=20
      - Fill=#4A3A8C
      - Fill@ActiveRunningIndicator=#9ED8FF
      - Width@ActiveRunningIndicator=28
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#6F5BB5" TintOpacity="0.92" FallbackColor="#6F5BB5" />
      - Margin=0
      - CornerRadius=0
      - BorderThickness=0,1.5,0,0
      - BorderBrush=#9ED8FF
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=0
      - Background:=#204A3A8C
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

## 03. Anime Dock Style - Golden Ascent

**Category**: Fantasy Worlds  
**Description**: Slanted parallelogram dock with luminous gold border  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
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
      - Margin={{$TrayInFrame?0:120}},0,{{$TrayInFrame?0:120}},{{$TrayInFrame?0:6}}
      - MinWidth={{$TrayInFrame?$DockOffset+DockRepeaterWidth-TrayInFrameWidth+16:skip()}}
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>DockContainerWidth
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:={{$TrayInFrame?skip():`<AcrylicBrush TintColor="#F6C84C" TintOpacity="0.9" FallbackColor="#F6C84C" />`}}
      - Padding={{$TrayInFrame?0:`8,0,8,0`}}
      - CornerRadius={{$TrayInFrame?0:`16,4,16,4`}}
      - BorderThickness={{$TrayInFrame?0:2}}
      - BorderBrush={{$TrayInFrame?skip():`#FFF4CF`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - ActualWidth=>DockRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton
    styles:
      - Margin={{$TrayInFrame?8+$DockOffset:skip()}},0,{{$TrayInFrame?-(8+$DockOffset):skip()}},{{$TrayInFrame?6:skip()}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`<AcrylicBrush TintColor="#F6C84C" TintOpacity="0.9" FallbackColor="#F6C84C" />`:skip()}}
      - Margin={{$TrayInFrame?$DockOffset:skip()}},0,{{$TrayInFrame?max(TrayInFrameWidth-16-$DockOffset,0):skip()}},{{$TrayInFrame?6:skip()}}
      - CornerRadius={{$TrayInFrame?`16,4,16,4`:skip()}}
      - BorderThickness={{$TrayInFrame?2:skip()}}
      - BorderBrush={{$TrayInFrame?`#FFF4CF`:skip()}}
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
      - CornerRadius=8,2,8,2
      - Margin=3,2,3,2
      - Background@InactivePointerOver=#253F86D6
      - Background@ActiveNormal=#353F86D6
      - Background@ActivePointerOver=#45FFF4CF
      - Background@InactivePressed=#30FFF4CF
      - Background@ActivePressed=#503F86D6
      - Background@MultiWindowNormal=#183F86D6
      - Background@MultiWindowPointerOver=#303F86D6
      - Background@MultiWindowActive=#403F86D6
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=2
      - RadiusY=2
      - Height=4
      - Width=14
      - Fill=#3F86D6
      - Fill@ActiveRunningIndicator=#FFF4CF
      - Width@ActiveRunningIndicator=22
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#F6C84C" TintOpacity="0.9" FallbackColor="#F6C84C" />
      - Margin=-2,-4,-2,-4
      - CornerRadius=12,3,12,3
      - BorderThickness=1.5
      - BorderBrush=#FFF4CF
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=8,2,8,2
      - Background:=#203F86D6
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

## 04. Anime Dock Style - Moonlit Blade

**Category**: Anime-Inspired Moods  
**Description**: Slim floating teal pill with double thin border  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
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
      - Margin={{$TrayInFrame?0:150}},0,{{$TrayInFrame?0:150}},{{$TrayInFrame?0:8}}
      - MinWidth={{$TrayInFrame?$DockOffset+DockRepeaterWidth-TrayInFrameWidth+16:skip()}}
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>DockContainerWidth
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:={{$TrayInFrame?skip():`<AcrylicBrush TintColor="#5FB3AE" TintOpacity="0.9" FallbackColor="#5FB3AE" />`}}
      - Padding={{$TrayInFrame?0:`8,0,8,0`}}
      - CornerRadius={{$TrayInFrame?0:22}}
      - BorderThickness={{$TrayInFrame?0:1.5}}
      - BorderBrush={{$TrayInFrame?skip():`#2E8C88`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - ActualWidth=>DockRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton
    styles:
      - Margin={{$TrayInFrame?8+$DockOffset:skip()}},0,{{$TrayInFrame?-(8+$DockOffset):skip()}},{{$TrayInFrame?8:skip()}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`<AcrylicBrush TintColor="#5FB3AE" TintOpacity="0.9" FallbackColor="#5FB3AE" />`:skip()}}
      - Margin={{$TrayInFrame?$DockOffset:skip()}},0,{{$TrayInFrame?max(TrayInFrameWidth-16-$DockOffset,0):skip()}},{{$TrayInFrame?8:skip()}}
      - CornerRadius={{$TrayInFrame?22:skip()}}
      - BorderThickness={{$TrayInFrame?1.5:skip()}}
      - BorderBrush={{$TrayInFrame?`#2E8C88`:skip()}}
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
      - CornerRadius=12
      - Margin=1,2,1,2
      - Background@InactivePointerOver=#252E8C88
      - Background@ActiveNormal=#352E8C88
      - Background@ActivePointerOver=#45F2A6A0
      - Background@InactivePressed=#30F2A6A0
      - Background@ActivePressed=#502E8C88
      - Background@MultiWindowNormal=#182E8C88
      - Background@MultiWindowPointerOver=#302E8C88
      - Background@MultiWindowActive=#402E8C88
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=1.5
      - RadiusY=1.5
      - Height=3
      - Width=12
      - Fill=#2E8C88
      - Fill@ActiveRunningIndicator=#F2A6A0
      - Width@ActiveRunningIndicator=18
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#5FB3AE" TintOpacity="0.9" FallbackColor="#5FB3AE" />
      - Margin=-2,-4,-2,-4
      - CornerRadius=18
      - BorderThickness=1.5
      - BorderBrush=#2E8C88
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=16
      - Background:=#202E8C88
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

## 05. Anime Dock Style - Cursed Night

**Category**: Anime-Inspired Moods  
**Description**: Chamfered indigo bar with soft inner glow  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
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
      - Margin=0,{{$TrayInFrame?0:2}},0,0
      - MinWidth={{$TrayInFrame?$DockOffset+DockRepeaterWidth-TrayInFrameWidth+16:skip()}}
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>DockContainerWidth
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:={{$TrayInFrame?skip():`<AcrylicBrush TintColor="#7C86D6" TintOpacity="0.9" FallbackColor="#7C86D6" />`}}
      - Padding={{$TrayInFrame?0:`8,0,8,0`}}
      - CornerRadius={{$TrayInFrame?0:8}}
      - BorderThickness={{$TrayInFrame?0:1}}
      - BorderBrush:={{$TrayInFrame?skip():`<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#5560B8" Offset="0"/><GradientStop Color="#D8CCFF" Offset="0.5"/><GradientStop Color="#5560B8" Offset="1"/></LinearGradientBrush>`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - ActualWidth=>DockRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton
    styles:
      - Margin={{$TrayInFrame?8+$DockOffset:skip()}},{{$TrayInFrame?2:skip()}},{{$TrayInFrame?-(8+$DockOffset):skip()}},0
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`<AcrylicBrush TintColor="#7C86D6" TintOpacity="0.9" FallbackColor="#7C86D6" />`:skip()}}
      - Margin={{$TrayInFrame?$DockOffset:skip()}},{{$TrayInFrame?2:skip()}},{{$TrayInFrame?max(TrayInFrameWidth-16-$DockOffset,0):skip()}},0
      - CornerRadius={{$TrayInFrame?8:skip()}}
      - BorderThickness={{$TrayInFrame?1:skip()}}
      - BorderBrush:={{$TrayInFrame?`<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#5560B8" Offset="0"/><GradientStop Color="#D8CCFF" Offset="0.5"/><GradientStop Color="#5560B8" Offset="1"/></LinearGradientBrush>`:skip()}}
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
      - CornerRadius=6
      - Margin=2,2,2,2
      - Background@InactivePointerOver=#255560B8
      - Background@ActiveNormal=#355560B8
      - Background@ActivePointerOver=#45D8CCFF
      - Background@InactivePressed=#30D8CCFF
      - Background@ActivePressed=#505560B8
      - Background@MultiWindowNormal=#185560B8
      - Background@MultiWindowPointerOver=#305560B8
      - Background@MultiWindowActive=#405560B8
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=1.5
      - RadiusY=1.5
      - Height=3
      - Width=16
      - Fill=#5560B8
      - Fill@ActiveRunningIndicator=#D8CCFF
      - Width@ActiveRunningIndicator=22
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#7C86D6" TintOpacity="0.9" FallbackColor="#7C86D6" />
      - Margin=-2,-3,-2,-3
      - CornerRadius=8
      - BorderThickness=1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#5560B8" Offset="0"/><GradientStop Color="#D8CCFF" Offset="0.5"/><GradientStop Color="#5560B8" Offset="1"/></LinearGradientBrush>
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=8
      - Background:=#205560B8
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

## 06. Anime Dock Style - Stone Ramparts

**Category**: Fantasy Worlds  
**Description**: Heavy architectural block bar with sage bottom trim  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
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
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#A9B59A" TintOpacity="0.92" FallbackColor="#A9B59A" />
      - Padding=8,0,8,0
      - CornerRadius=0
      - BorderThickness=0,0,0,3
      - BorderBrush=#7E8C6C
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid > Rectangle#BackgroundFill
    styles:
      - Visibility=Collapsed
  - target: Rectangle#BackgroundStroke
    styles:
      - Visibility=Collapsed
  - target: Taskbar.TaskListButtonPanel@CommonStates > Grid > Border#BackgroundElement, Taskbar.TaskListButtonPanel@CommonStates > Border#BackgroundElement
    styles:
      - CornerRadius=0
      - Margin=2,1,2,1
      - BorderThickness=1
      - BorderBrush=#E9DFC8
      - Background@InactivePointerOver=#257E8C6C
      - Background@ActiveNormal=#357E8C6C
      - Background@ActivePointerOver=#45E9DFC8
      - Background@InactivePressed=#30E9DFC8
      - Background@ActivePressed=#507E8C6C
      - Background@MultiWindowNormal=#187E8C6C
      - Background@MultiWindowPointerOver=#307E8C6C
      - Background@MultiWindowActive=#407E8C6C
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=0
      - RadiusY=0
      - Height=4
      - Width=18
      - Fill=#7E8C6C
      - Fill@ActiveRunningIndicator=#E9DFC8
      - Width@ActiveRunningIndicator=24
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#A9B59A" TintOpacity="0.92" FallbackColor="#A9B59A" />
      - Margin=0
      - CornerRadius=0
      - BorderThickness=0,0,0,3
      - BorderBrush=#7E8C6C
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=0
      - Background:=#207E8C6C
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

## 07. Anime Dock Style - Sunset Voyage

**Category**: Fantasy Worlds  
**Description**: Wide rounded rectangle with warm apricot floating gap  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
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
      - Margin={{$TrayInFrame?0:60}},0,{{$TrayInFrame?0:60}},{{$TrayInFrame?0:6}}
      - MinWidth={{$TrayInFrame?$DockOffset+DockRepeaterWidth-TrayInFrameWidth+16:skip()}}
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>DockContainerWidth
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:={{$TrayInFrame?skip():`<AcrylicBrush TintColor="#5EB8D8" TintOpacity="0.88" FallbackColor="#5EB8D8" />`}}
      - Padding={{$TrayInFrame?0:`8,0,8,0`}}
      - CornerRadius={{$TrayInFrame?0:14}}
      - BorderThickness={{$TrayInFrame?0:1.5}}
      - BorderBrush={{$TrayInFrame?skip():`#FFC98A`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - ActualWidth=>DockRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton
    styles:
      - Margin={{$TrayInFrame?8+$DockOffset:skip()}},0,{{$TrayInFrame?-(8+$DockOffset):skip()}},{{$TrayInFrame?6:skip()}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`<AcrylicBrush TintColor="#5EB8D8" TintOpacity="0.88" FallbackColor="#5EB8D8" />`:skip()}}
      - Margin={{$TrayInFrame?$DockOffset:skip()}},0,{{$TrayInFrame?max(TrayInFrameWidth-16-$DockOffset,0):skip()}},{{$TrayInFrame?6:skip()}}
      - CornerRadius={{$TrayInFrame?14:skip()}}
      - BorderThickness={{$TrayInFrame?1.5:skip()}}
      - BorderBrush={{$TrayInFrame?`#FFC98A`:skip()}}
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
      - CornerRadius=8
      - Margin=2,2,2,2
      - Background@InactivePointerOver=#252F8DB5
      - Background@ActiveNormal=#352F8DB5
      - Background@ActivePointerOver=#45FFC98A
      - Background@InactivePressed=#30FFC98A
      - Background@ActivePressed=#502F8DB5
      - Background@MultiWindowNormal=#182F8DB5
      - Background@MultiWindowPointerOver=#302F8DB5
      - Background@MultiWindowActive=#402F8DB5
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=1.5
      - RadiusY=1.5
      - Height=3
      - Width=16
      - Fill=#2F8DB5
      - Fill@ActiveRunningIndicator=#FFC98A
      - Width@ActiveRunningIndicator=22
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#5EB8D8" TintOpacity="0.88" FallbackColor="#5EB8D8" />
      - Margin=-2,-4,-2,-4
      - CornerRadius=12
      - BorderThickness=1.5
      - BorderBrush=#FFC98A
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=10
      - Background:=#202F8DB5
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

## 08. Anime Dock Style - Hidden Village

**Category**: Anime-Inspired Moods  
**Description**: Compact centered bar with warm amber underline  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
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
      - Margin={{$TrayInFrame?0:160}},0,{{$TrayInFrame?0:160}},{{$TrayInFrame?0:6}}
      - MinWidth={{$TrayInFrame?$DockOffset+DockRepeaterWidth-TrayInFrameWidth+16:skip()}}
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>DockContainerWidth
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:={{$TrayInFrame?skip():`<AcrylicBrush TintColor="#F0A66F" TintOpacity="0.9" FallbackColor="#F0A66F" />`}}
      - Padding={{$TrayInFrame?0:`8,0,8,0`}}
      - CornerRadius={{$TrayInFrame?0:20}}
      - BorderThickness={{$TrayInFrame?0:`0,0,0,3`}}
      - BorderBrush={{$TrayInFrame?skip():`#D97A34`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - ActualWidth=>DockRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton
    styles:
      - Margin={{$TrayInFrame?8+$DockOffset:skip()}},0,{{$TrayInFrame?-(8+$DockOffset):skip()}},{{$TrayInFrame?6:skip()}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`<AcrylicBrush TintColor="#F0A66F" TintOpacity="0.9" FallbackColor="#F0A66F" />`:skip()}}
      - Margin={{$TrayInFrame?$DockOffset:skip()}},0,{{$TrayInFrame?max(TrayInFrameWidth-16-$DockOffset,0):skip()}},{{$TrayInFrame?6:skip()}}
      - CornerRadius={{$TrayInFrame?20:skip()}}
      - BorderThickness={{$TrayInFrame?`0,0,0,3`:skip()}}
      - BorderBrush={{$TrayInFrame?`#D97A34`:skip()}}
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
      - CornerRadius=10
      - Margin=2,2,2,2
      - Background@InactivePointerOver=#25D97A34
      - Background@ActiveNormal=#35D97A34
      - Background@ActivePointerOver=#458FC47E
      - Background@InactivePressed=#308FC47E
      - Background@ActivePressed=#50D97A34
      - Background@MultiWindowNormal=#18D97A34
      - Background@MultiWindowPointerOver=#30D97A34
      - Background@MultiWindowActive=#40D97A34
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=2
      - RadiusY=2
      - Height=4
      - Width=14
      - Fill=#D97A34
      - Fill@ActiveRunningIndicator=#8FC47E
      - Width@ActiveRunningIndicator=20
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#F0A66F" TintOpacity="0.9" FallbackColor="#F0A66F" />
      - Margin=-2,-4,-2,-4
      - CornerRadius=16
      - BorderThickness=0,0,0,3
      - BorderBrush=#D97A34
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=14
      - Background:=#20D97A34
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

## 09. Anime Dock Style - Spirit Blade

**Category**: Anime-Inspired Moods  
**Description**: Split monochrome dock with crisp coral accents  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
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
      - Margin={{$TrayInFrame?0:180}},0,{{$TrayInFrame?0:180}},{{$TrayInFrame?0:8}}
      - MinWidth={{$TrayInFrame?$DockOffset+DockRepeaterWidth-TrayInFrameWidth+16:skip()}}
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>DockContainerWidth
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:={{$TrayInFrame?skip():`<AcrylicBrush TintColor="#9AA3B5" TintOpacity="0.9" FallbackColor="#9AA3B5" />`}}
      - Padding={{$TrayInFrame?0:`8,0,8,0`}}
      - CornerRadius={{$TrayInFrame?0:0}}
      - BorderThickness={{$TrayInFrame?0:1}}
      - BorderBrush={{$TrayInFrame?skip():`#6B7488`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - ActualWidth=>DockRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton
    styles:
      - Margin={{$TrayInFrame?8+$DockOffset:skip()}},0,{{$TrayInFrame?-(8+$DockOffset):skip()}},{{$TrayInFrame?8:skip()}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`<AcrylicBrush TintColor="#9AA3B5" TintOpacity="0.9" FallbackColor="#9AA3B5" />`:skip()}}
      - Margin={{$TrayInFrame?$DockOffset:skip()}},0,{{$TrayInFrame?max(TrayInFrameWidth-16-$DockOffset,0):skip()}},{{$TrayInFrame?8:skip()}}
      - CornerRadius={{$TrayInFrame?0:skip()}}
      - BorderThickness={{$TrayInFrame?1:skip()}}
      - BorderBrush={{$TrayInFrame?`#6B7488`:skip()}}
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
      - CornerRadius=0
      - Margin=2,2,2,2
      - Background@InactivePointerOver=#256B7488
      - Background@ActiveNormal=#356B7488
      - Background@ActivePointerOver=#45FFA46B
      - Background@InactivePressed=#30FFA46B
      - Background@ActivePressed=#506B7488
      - Background@MultiWindowNormal=#186B7488
      - Background@MultiWindowPointerOver=#306B7488
      - Background@MultiWindowActive=#406B7488
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=0
      - RadiusY=0
      - Height=3
      - Width=16
      - Fill=#6B7488
      - Fill@ActiveRunningIndicator=#FFA46B
      - Width@ActiveRunningIndicator=22
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#9AA3B5" TintOpacity="0.9" FallbackColor="#9AA3B5" />
      - Margin=-2,-4,-2,-4
      - CornerRadius=0
      - BorderThickness=1
      - BorderBrush=#6B7488
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=0
      - Background:=#206B7488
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

## 10. Anime Dock Style - Ember Hunter

**Category**: Anime-Inspired Moods  
**Description**: Soft terracotta outlined bar with warm sand highlights  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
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
      - Margin=0,{{$TrayInFrame?0:2}},0,0
      - MinWidth={{$TrayInFrame?$DockOffset+DockRepeaterWidth-TrayInFrameWidth+16:skip()}}
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>DockContainerWidth
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:={{$TrayInFrame?skip():`<AcrylicBrush TintColor="#A8574A" TintOpacity="0.92" FallbackColor="#A8574A" />`}}
      - Padding={{$TrayInFrame?0:`8,0,8,0`}}
      - CornerRadius={{$TrayInFrame?0:4}}
      - BorderThickness={{$TrayInFrame?0:2}}
      - BorderBrush={{$TrayInFrame?skip():`#7D3A30`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - ActualWidth=>DockRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton
    styles:
      - Margin={{$TrayInFrame?8+$DockOffset:skip()}},{{$TrayInFrame?2:skip()}},{{$TrayInFrame?-(8+$DockOffset):skip()}},0
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`<AcrylicBrush TintColor="#A8574A" TintOpacity="0.92" FallbackColor="#A8574A" />`:skip()}}
      - Margin={{$TrayInFrame?$DockOffset:skip()}},{{$TrayInFrame?2:skip()}},{{$TrayInFrame?max(TrayInFrameWidth-16-$DockOffset,0):skip()}},0
      - CornerRadius={{$TrayInFrame?4:skip()}}
      - BorderThickness={{$TrayInFrame?2:skip()}}
      - BorderBrush={{$TrayInFrame?`#7D3A30`:skip()}}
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
      - CornerRadius=3
      - Margin=2,2,2,2
      - Background@InactivePointerOver=#257D3A30
      - Background@ActiveNormal=#357D3A30
      - Background@ActivePointerOver=#45E8D5C4
      - Background@InactivePressed=#30E8D5C4
      - Background@ActivePressed=#507D3A30
      - Background@MultiWindowNormal=#187D3A30
      - Background@MultiWindowPointerOver=#307D3A30
      - Background@MultiWindowActive=#407D3A30
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=1
      - RadiusY=1
      - Height=4
      - Width=14
      - Fill=#7D3A30
      - Fill@ActiveRunningIndicator=#E8D5C4
      - Width@ActiveRunningIndicator=20
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#A8574A" TintOpacity="0.92" FallbackColor="#A8574A" />
      - Margin=-2,-3,-2,-3
      - CornerRadius=4
      - BorderThickness=2
      - BorderBrush=#7D3A30
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=4
      - Background:=#207D3A30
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

## 11. Anime Dock Style - Neon Runner

**Category**: Cyberpunk and Sci-Fi  
**Description**: One-sided asymmetric bevel with soft electric border  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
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
      - Margin={{$TrayInFrame?0:80}},0,{{$TrayInFrame?0:80}},{{$TrayInFrame?0:6}}
      - MinWidth={{$TrayInFrame?$DockOffset+DockRepeaterWidth-TrayInFrameWidth+16:skip()}}
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>DockContainerWidth
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:={{$TrayInFrame?skip():`<AcrylicBrush TintColor="#6FD3E6" TintOpacity="0.9" FallbackColor="#6FD3E6" />`}}
      - Padding={{$TrayInFrame?0:`8,0,8,0`}}
      - CornerRadius={{$TrayInFrame?0:`16,0,16,0`}}
      - BorderThickness={{$TrayInFrame?0:1.5}}
      - BorderBrush={{$TrayInFrame?skip():`#E9D84A`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - ActualWidth=>DockRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton
    styles:
      - Margin={{$TrayInFrame?8+$DockOffset:skip()}},0,{{$TrayInFrame?-(8+$DockOffset):skip()}},{{$TrayInFrame?6:skip()}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`<AcrylicBrush TintColor="#6FD3E6" TintOpacity="0.9" FallbackColor="#6FD3E6" />`:skip()}}
      - Margin={{$TrayInFrame?$DockOffset:skip()}},0,{{$TrayInFrame?max(TrayInFrameWidth-16-$DockOffset,0):skip()}},{{$TrayInFrame?6:skip()}}
      - CornerRadius={{$TrayInFrame?`16,0,16,0`:skip()}}
      - BorderThickness={{$TrayInFrame?1.5:skip()}}
      - BorderBrush={{$TrayInFrame?`#E9D84A`:skip()}}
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
      - CornerRadius=8,0,8,0
      - Margin=2,2,2,2
      - Background@InactivePointerOver=#25E9D84A
      - Background@ActiveNormal=#35E9D84A
      - Background@ActivePointerOver=#45FF8CBF
      - Background@InactivePressed=#30FF8CBF
      - Background@ActivePressed=#50E9D84A
      - Background@MultiWindowNormal=#18E9D84A
      - Background@MultiWindowPointerOver=#30E9D84A
      - Background@MultiWindowActive=#40E9D84A
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=1
      - RadiusY=1
      - Height=3
      - Width=16
      - Fill=#E9D84A
      - Fill@ActiveRunningIndicator=#FF8CBF
      - Width@ActiveRunningIndicator=24
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#6FD3E6" TintOpacity="0.9" FallbackColor="#6FD3E6" />
      - Margin=-2,-4,-2,-4
      - CornerRadius=12,0,12,0
      - BorderThickness=1.5
      - BorderBrush=#E9D84A
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=8,0,8,0
      - Background:=#20E9D84A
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

## 12. Anime Dock Style - Letter Writer

**Category**: Seasons and Retro  
**Description**: Thin elegant bar with soft lavender radius and hairline gold border  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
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
      - Margin={{$TrayInFrame?0:110}},0,{{$TrayInFrame?0:110}},{{$TrayInFrame?0:6}}
      - MinWidth={{$TrayInFrame?$DockOffset+DockRepeaterWidth-TrayInFrameWidth+16:skip()}}
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>DockContainerWidth
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:={{$TrayInFrame?skip():`<AcrylicBrush TintColor="#CDB8EC" TintOpacity="0.9" FallbackColor="#CDB8EC" />`}}
      - Padding={{$TrayInFrame?0:`8,0,8,0`}}
      - CornerRadius={{$TrayInFrame?0:6}}
      - BorderThickness={{$TrayInFrame?0:1}}
      - BorderBrush={{$TrayInFrame?skip():`#F3E3BB`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - ActualWidth=>DockRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton
    styles:
      - Margin={{$TrayInFrame?8+$DockOffset:skip()}},0,{{$TrayInFrame?-(8+$DockOffset):skip()}},{{$TrayInFrame?6:skip()}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`<AcrylicBrush TintColor="#CDB8EC" TintOpacity="0.9" FallbackColor="#CDB8EC" />`:skip()}}
      - Margin={{$TrayInFrame?$DockOffset:skip()}},0,{{$TrayInFrame?max(TrayInFrameWidth-16-$DockOffset,0):skip()}},{{$TrayInFrame?6:skip()}}
      - CornerRadius={{$TrayInFrame?6:skip()}}
      - BorderThickness={{$TrayInFrame?1:skip()}}
      - BorderBrush={{$TrayInFrame?`#F3E3BB`:skip()}}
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
      - CornerRadius=4
      - Margin=3,2,3,2
      - Background@InactivePointerOver=#25A48ACF
      - Background@ActiveNormal=#35A48ACF
      - Background@ActivePointerOver=#45F3E3BB
      - Background@InactivePressed=#30F3E3BB
      - Background@ActivePressed=#50A48ACF
      - Background@MultiWindowNormal=#18A48ACF
      - Background@MultiWindowPointerOver=#30A48ACF
      - Background@MultiWindowActive=#40A48ACF
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=1
      - RadiusY=1
      - Height=3
      - Width=12
      - Fill=#A48ACF
      - Fill@ActiveRunningIndicator=#F3E3BB
      - Width@ActiveRunningIndicator=18
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#CDB8EC" TintOpacity="0.9" FallbackColor="#CDB8EC" />
      - Margin=-2,-4,-2,-4
      - CornerRadius=6
      - BorderThickness=1
      - BorderBrush=#F3E3BB
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=6
      - Background:=#20A48ACF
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

## 13. Anime Dock Style - Spirit Bathhouse

**Category**: Anime-Inspired Moods  
**Description**: Arch-topped dock with lantern-red trim  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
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
      - Margin={{$TrayInFrame?0:100}},0,{{$TrayInFrame?0:100}},{{$TrayInFrame?0:6}}
      - MinWidth={{$TrayInFrame?$DockOffset+DockRepeaterWidth-TrayInFrameWidth+16:skip()}}
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>DockContainerWidth
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:={{$TrayInFrame?skip():`<AcrylicBrush TintColor="#E58A82" TintOpacity="0.9" FallbackColor="#E58A82" />`}}
      - Padding={{$TrayInFrame?0:`8,0,8,0`}}
      - CornerRadius={{$TrayInFrame?0:`16,16,0,0`}}
      - BorderThickness={{$TrayInFrame?0:1.5}}
      - BorderBrush={{$TrayInFrame?skip():`#C25A55`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - ActualWidth=>DockRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton
    styles:
      - Margin={{$TrayInFrame?8+$DockOffset:skip()}},0,{{$TrayInFrame?-(8+$DockOffset):skip()}},{{$TrayInFrame?6:skip()}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`<AcrylicBrush TintColor="#E58A82" TintOpacity="0.9" FallbackColor="#E58A82" />`:skip()}}
      - Margin={{$TrayInFrame?$DockOffset:skip()}},0,{{$TrayInFrame?max(TrayInFrameWidth-16-$DockOffset,0):skip()}},{{$TrayInFrame?6:skip()}}
      - CornerRadius={{$TrayInFrame?`16,16,0,0`:skip()}}
      - BorderThickness={{$TrayInFrame?1.5:skip()}}
      - BorderBrush={{$TrayInFrame?`#C25A55`:skip()}}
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
      - CornerRadius=8,8,0,0
      - Margin=2,2,2,2
      - Background@InactivePointerOver=#25C25A55
      - Background@ActiveNormal=#35C25A55
      - Background@ActivePointerOver=#45FFD98F
      - Background@InactivePressed=#30FFD98F
      - Background@ActivePressed=#50C25A55
      - Background@MultiWindowNormal=#18C25A55
      - Background@MultiWindowPointerOver=#30C25A55
      - Background@MultiWindowActive=#40C25A55
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=1.5
      - RadiusY=1.5
      - Height=3
      - Width=14
      - Fill=#C25A55
      - Fill@ActiveRunningIndicator=#FFD98F
      - Width@ActiveRunningIndicator=20
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#E58A82" TintOpacity="0.9" FallbackColor="#E58A82" />
      - Margin=-2,-4,-2,-4
      - CornerRadius=12,12,0,0
      - BorderThickness=1.5
      - BorderBrush=#C25A55
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=10,10,0,0
      - Background:=#20C25A55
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

## 14. Anime Dock Style - Hero Campus

**Category**: Anime-Inspired Moods  
**Description**: Bold rounded rectangle with energetic emerald styling  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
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
      - Margin={{$TrayInFrame?0:70}},0,{{$TrayInFrame?0:70}},{{$TrayInFrame?0:6}}
      - MinWidth={{$TrayInFrame?$DockOffset+DockRepeaterWidth-TrayInFrameWidth+16:skip()}}
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>DockContainerWidth
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:={{$TrayInFrame?skip():`<AcrylicBrush TintColor="#78CF9A" TintOpacity="0.9" FallbackColor="#78CF9A" />`}}
      - Padding={{$TrayInFrame?0:`8,0,8,0`}}
      - CornerRadius={{$TrayInFrame?0:12}}
      - BorderThickness={{$TrayInFrame?0:2}}
      - BorderBrush={{$TrayInFrame?skip():`#48A874`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - ActualWidth=>DockRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton
    styles:
      - Margin={{$TrayInFrame?8+$DockOffset:skip()}},0,{{$TrayInFrame?-(8+$DockOffset):skip()}},{{$TrayInFrame?6:skip()}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`<AcrylicBrush TintColor="#78CF9A" TintOpacity="0.9" FallbackColor="#78CF9A" />`:skip()}}
      - Margin={{$TrayInFrame?$DockOffset:skip()}},0,{{$TrayInFrame?max(TrayInFrameWidth-16-$DockOffset,0):skip()}},{{$TrayInFrame?6:skip()}}
      - CornerRadius={{$TrayInFrame?12:skip()}}
      - BorderThickness={{$TrayInFrame?2:skip()}}
      - BorderBrush={{$TrayInFrame?`#48A874`:skip()}}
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
      - CornerRadius=8
      - Margin=3,2,3,2
      - Background@InactivePointerOver=#2548A874
      - Background@ActiveNormal=#3548A874
      - Background@ActivePointerOver=#45FF8D95
      - Background@InactivePressed=#30FF8D95
      - Background@ActivePressed=#5048A874
      - Background@MultiWindowNormal=#1848A874
      - Background@MultiWindowPointerOver=#3048A874
      - Background@MultiWindowActive=#4048A874
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=2
      - RadiusY=2
      - Height=4
      - Width=16
      - Fill=#48A874
      - Fill@ActiveRunningIndicator=#FF8D95
      - Width@ActiveRunningIndicator=22
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#78CF9A" TintOpacity="0.9" FallbackColor="#78CF9A" />
      - Margin=-2,-4,-2,-4
      - CornerRadius=10
      - BorderThickness=2
      - BorderBrush=#48A874
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=10
      - Background:=#2048A874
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

## 15. Anime Dock Style - Dungeon Feast

**Category**: Fantasy Worlds  
**Description**: Plank-style rounded rectangle with warm honey wood border  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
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
      - Margin={{$TrayInFrame?0:90}},0,{{$TrayInFrame?0:90}},{{$TrayInFrame?0:6}}
      - MinWidth={{$TrayInFrame?$DockOffset+DockRepeaterWidth-TrayInFrameWidth+16:skip()}}
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>DockContainerWidth
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:={{$TrayInFrame?skip():`<AcrylicBrush TintColor="#D9A66C" TintOpacity="0.9" FallbackColor="#D9A66C" />`}}
      - Padding={{$TrayInFrame?0:`8,0,8,0`}}
      - CornerRadius={{$TrayInFrame?0:8}}
      - BorderThickness={{$TrayInFrame?0:1.5}}
      - BorderBrush={{$TrayInFrame?skip():`#B87D42`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - ActualWidth=>DockRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton
    styles:
      - Margin={{$TrayInFrame?8+$DockOffset:skip()}},0,{{$TrayInFrame?-(8+$DockOffset):skip()}},{{$TrayInFrame?6:skip()}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`<AcrylicBrush TintColor="#D9A66C" TintOpacity="0.9" FallbackColor="#D9A66C" />`:skip()}}
      - Margin={{$TrayInFrame?$DockOffset:skip()}},0,{{$TrayInFrame?max(TrayInFrameWidth-16-$DockOffset,0):skip()}},{{$TrayInFrame?6:skip()}}
      - CornerRadius={{$TrayInFrame?8:skip()}}
      - BorderThickness={{$TrayInFrame?1.5:skip()}}
      - BorderBrush={{$TrayInFrame?`#B87D42`:skip()}}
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
      - CornerRadius=6
      - Margin=2,2,2,2
      - BorderThickness=1
      - BorderBrush=#F4E2C0
      - Background@InactivePointerOver=#25B87D42
      - Background@ActiveNormal=#35B87D42
      - Background@ActivePointerOver=#45F4E2C0
      - Background@InactivePressed=#30F4E2C0
      - Background@ActivePressed=#50B87D42
      - Background@MultiWindowNormal=#18B87D42
      - Background@MultiWindowPointerOver=#30B87D42
      - Background@MultiWindowActive=#40B87D42
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=1.5
      - RadiusY=1.5
      - Height=4
      - Width=14
      - Fill=#B87D42
      - Fill@ActiveRunningIndicator=#F4E2C0
      - Width@ActiveRunningIndicator=20
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#D9A66C" TintOpacity="0.9" FallbackColor="#D9A66C" />
      - Margin=-2,-4,-2,-4
      - CornerRadius=8
      - BorderThickness=1.5
      - BorderBrush=#B87D42
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=6
      - Background:=#20B87D42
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

## 16. Anime Dock Style - Wizard Academy

**Category**: Fantasy Worlds  
**Description**: Gothic pointed-arch ends with double gold border  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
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
      - Margin={{$TrayInFrame?0:130}},0,{{$TrayInFrame?0:130}},{{$TrayInFrame?0:8}}
      - MinWidth={{$TrayInFrame?$DockOffset+DockRepeaterWidth-TrayInFrameWidth+16:skip()}}
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>DockContainerWidth
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:={{$TrayInFrame?skip():`<AcrylicBrush TintColor="#A65A6B" TintOpacity="0.92" FallbackColor="#A65A6B" />`}}
      - Padding={{$TrayInFrame?0:`8,0,8,0`}}
      - CornerRadius={{$TrayInFrame?0:`20,4,20,4`}}
      - BorderThickness={{$TrayInFrame?0:1}}
      - BorderBrush={{$TrayInFrame?skip():`#E8C872`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - ActualWidth=>DockRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton
    styles:
      - Margin={{$TrayInFrame?8+$DockOffset:skip()}},0,{{$TrayInFrame?-(8+$DockOffset):skip()}},{{$TrayInFrame?8:skip()}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`<AcrylicBrush TintColor="#A65A6B" TintOpacity="0.92" FallbackColor="#A65A6B" />`:skip()}}
      - Margin={{$TrayInFrame?$DockOffset:skip()}},0,{{$TrayInFrame?max(TrayInFrameWidth-16-$DockOffset,0):skip()}},{{$TrayInFrame?8:skip()}}
      - CornerRadius={{$TrayInFrame?`20,4,20,4`:skip()}}
      - BorderThickness={{$TrayInFrame?1:skip()}}
      - BorderBrush={{$TrayInFrame?`#E8C872`:skip()}}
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
      - CornerRadius=10,2,10,2
      - Margin=2,2,2,2
      - Background@InactivePointerOver=#257A3348
      - Background@ActiveNormal=#357A3348
      - Background@ActivePointerOver=#45E8C872
      - Background@InactivePressed=#30E8C872
      - Background@ActivePressed=#507A3348
      - Background@MultiWindowNormal=#187A3348
      - Background@MultiWindowPointerOver=#307A3348
      - Background@MultiWindowActive=#407A3348
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=1
      - RadiusY=1
      - Height=3
      - Width=14
      - Fill=#7A3348
      - Fill@ActiveRunningIndicator=#E8C872
      - Width@ActiveRunningIndicator=20
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#A65A6B" TintOpacity="0.92" FallbackColor="#A65A6B" />
      - Margin=-2,-4,-2,-4
      - CornerRadius=14,3,14,3
      - BorderThickness=1
      - BorderBrush=#E8C872
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=10,2,10,2
      - Background:=#207A3348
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

## 17. Anime Dock Style - Green Hills

**Category**: Fantasy Worlds  
**Description**: Soft floating bar with wide gap and large organic radius  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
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
      - Margin={{$TrayInFrame?0:140}},0,{{$TrayInFrame?0:140}},{{$TrayInFrame?0:10}}
      - MinWidth={{$TrayInFrame?$DockOffset+DockRepeaterWidth-TrayInFrameWidth+16:skip()}}
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>DockContainerWidth
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:={{$TrayInFrame?skip():`<AcrylicBrush TintColor="#A9D688" TintOpacity="0.9" FallbackColor="#A9D688" />`}}
      - Padding={{$TrayInFrame?0:`8,0,8,0`}}
      - CornerRadius={{$TrayInFrame?0:28}}
      - BorderThickness={{$TrayInFrame?0:1}}
      - BorderBrush={{$TrayInFrame?skip():`#79B75A`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - ActualWidth=>DockRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton
    styles:
      - Margin={{$TrayInFrame?8+$DockOffset:skip()}},0,{{$TrayInFrame?-(8+$DockOffset):skip()}},{{$TrayInFrame?10:skip()}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`<AcrylicBrush TintColor="#A9D688" TintOpacity="0.9" FallbackColor="#A9D688" />`:skip()}}
      - Margin={{$TrayInFrame?$DockOffset:skip()}},0,{{$TrayInFrame?max(TrayInFrameWidth-16-$DockOffset,0):skip()}},{{$TrayInFrame?10:skip()}}
      - CornerRadius={{$TrayInFrame?28:skip()}}
      - BorderThickness={{$TrayInFrame?1:skip()}}
      - BorderBrush={{$TrayInFrame?`#79B75A`:skip()}}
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
      - CornerRadius=14
      - Margin=3,2,3,2
      - Background@InactivePointerOver=#2579B75A
      - Background@ActiveNormal=#3579B75A
      - Background@ActivePointerOver=#45F3E7A6
      - Background@InactivePressed=#30F3E7A6
      - Background@ActivePressed=#5079B75A
      - Background@MultiWindowNormal=#1879B75A
      - Background@MultiWindowPointerOver=#3079B75A
      - Background@MultiWindowActive=#4079B75A
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=2
      - RadiusY=2
      - Height=4
      - Width=14
      - Fill=#79B75A
      - Fill@ActiveRunningIndicator=#F3E7A6
      - Width@ActiveRunningIndicator=20
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#A9D688" TintOpacity="0.9" FallbackColor="#A9D688" />
      - Margin=-2,-4,-2,-4
      - CornerRadius=22
      - BorderThickness=1
      - BorderBrush=#79B75A
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=18
      - Background:=#2079B75A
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

## 18. Anime Dock Style - Ashlands

**Category**: Fantasy Worlds  
**Description**: Lifted volcanic tone with glowing ember bottom edge  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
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
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#B5604A" TintOpacity="0.92" FallbackColor="#B5604A" />
      - Padding=8,0,8,0
      - CornerRadius=0
      - BorderThickness=0,0,0,2.5
      - BorderBrush=#FFB067
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid > Rectangle#BackgroundFill
    styles:
      - Visibility=Collapsed
  - target: Rectangle#BackgroundStroke
    styles:
      - Visibility=Collapsed
  - target: Taskbar.TaskListButtonPanel@CommonStates > Grid > Border#BackgroundElement, Taskbar.TaskListButtonPanel@CommonStates > Border#BackgroundElement
    styles:
      - CornerRadius=2
      - Margin=2,2,2,2
      - Background@InactivePointerOver=#258A3A2A
      - Background@ActiveNormal=#358A3A2A
      - Background@ActivePointerOver=#45FFB067
      - Background@InactivePressed=#30FFB067
      - Background@ActivePressed=#508A3A2A
      - Background@MultiWindowNormal=#188A3A2A
      - Background@MultiWindowPointerOver=#308A3A2A
      - Background@MultiWindowActive=#408A3A2A
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=0
      - RadiusY=0
      - Height=3
      - Width=16
      - Fill=#8A3A2A
      - Fill@ActiveRunningIndicator=#FFB067
      - Width@ActiveRunningIndicator=22
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#B5604A" TintOpacity="0.92" FallbackColor="#B5604A" />
      - Margin=0
      - CornerRadius=0
      - BorderThickness=0,0,0,2.5
      - BorderBrush=#FFB067
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=2
      - Background:=#208A3A2A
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

## 19. Anime Dock Style - Sword Throne

**Category**: Fantasy Worlds  
**Description**: Heavy plate with thick brushed-metal borders  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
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
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#8C95A3" TintOpacity="0.92" FallbackColor="#8C95A3" />
      - Padding=8,0,8,0
      - CornerRadius=0
      - BorderThickness=2,0,2,0
      - BorderBrush=#5F6877
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid > Rectangle#BackgroundFill
    styles:
      - Visibility=Collapsed
  - target: Rectangle#BackgroundStroke
    styles:
      - Visibility=Collapsed
  - target: Taskbar.TaskListButtonPanel@CommonStates > Grid > Border#BackgroundElement, Taskbar.TaskListButtonPanel@CommonStates > Border#BackgroundElement
    styles:
      - CornerRadius=0
      - Margin=2,2,2,2
      - BorderThickness=1
      - BorderBrush=#F0946A
      - Background@InactivePointerOver=#255F6877
      - Background@ActiveNormal=#355F6877
      - Background@ActivePointerOver=#45F0946A
      - Background@InactivePressed=#30F0946A
      - Background@ActivePressed=#505F6877
      - Background@MultiWindowNormal=#185F6877
      - Background@MultiWindowPointerOver=#305F6877
      - Background@MultiWindowActive=#405F6877
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=0
      - RadiusY=0
      - Height=4
      - Width=18
      - Fill=#5F6877
      - Fill@ActiveRunningIndicator=#F0946A
      - Width@ActiveRunningIndicator=24
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#8C95A3" TintOpacity="0.92" FallbackColor="#8C95A3" />
      - Margin=0
      - CornerRadius=0
      - BorderThickness=2,0,2,0
      - BorderBrush=#5F6877
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=0
      - Background:=#205F6877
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

## 20. Anime Dock Style - Hunter's Road

**Category**: Fantasy Worlds  
**Description**: Compact beveled leather-strap bar with warm amber stitching  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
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
      - Margin={{$TrayInFrame?0:150}},0,{{$TrayInFrame?0:150}},{{$TrayInFrame?0:6}}
      - MinWidth={{$TrayInFrame?$DockOffset+DockRepeaterWidth-TrayInFrameWidth+16:skip()}}
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>DockContainerWidth
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:={{$TrayInFrame?skip():`<AcrylicBrush TintColor="#8FA39A" TintOpacity="0.9" FallbackColor="#8FA39A" />`}}
      - Padding={{$TrayInFrame?0:`8,0,8,0`}}
      - CornerRadius={{$TrayInFrame?0:10}}
      - BorderThickness={{$TrayInFrame?0:1}}
      - BorderBrush={{$TrayInFrame?skip():`#64796F`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - ActualWidth=>DockRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton
    styles:
      - Margin={{$TrayInFrame?8+$DockOffset:skip()}},0,{{$TrayInFrame?-(8+$DockOffset):skip()}},{{$TrayInFrame?6:skip()}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`<AcrylicBrush TintColor="#8FA39A" TintOpacity="0.9" FallbackColor="#8FA39A" />`:skip()}}
      - Margin={{$TrayInFrame?$DockOffset:skip()}},0,{{$TrayInFrame?max(TrayInFrameWidth-16-$DockOffset,0):skip()}},{{$TrayInFrame?6:skip()}}
      - CornerRadius={{$TrayInFrame?10:skip()}}
      - BorderThickness={{$TrayInFrame?1:skip()}}
      - BorderBrush={{$TrayInFrame?`#64796F`:skip()}}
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
      - CornerRadius=6
      - Margin=2,2,2,2
      - Background@InactivePointerOver=#2564796F
      - Background@ActiveNormal=#3564796F
      - Background@ActivePointerOver=#45E6C36A
      - Background@InactivePressed=#30E6C36A
      - Background@ActivePressed=#5064796F
      - Background@MultiWindowNormal=#1864796F
      - Background@MultiWindowPointerOver=#3064796F
      - Background@MultiWindowActive=#4064796F
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=1.5
      - RadiusY=1.5
      - Height=3
      - Width=12
      - Fill=#64796F
      - Fill@ActiveRunningIndicator=#E6C36A
      - Width@ActiveRunningIndicator=18
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#8FA39A" TintOpacity="0.9" FallbackColor="#8FA39A" />
      - Margin=-2,-4,-2,-4
      - CornerRadius=8
      - BorderThickness=1
      - BorderBrush=#64796F
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=8
      - Background:=#2064796F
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

## 21. Anime Dock Style - Elven Forest

**Category**: Fantasy Worlds  
**Description**: Leaf-like asymmetric radius with soft silver-green accents  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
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
      - Margin={{$TrayInFrame?0:120}},0,{{$TrayInFrame?0:120}},{{$TrayInFrame?0:8}}
      - MinWidth={{$TrayInFrame?$DockOffset+DockRepeaterWidth-TrayInFrameWidth+16:skip()}}
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>DockContainerWidth
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:={{$TrayInFrame?skip():`<AcrylicBrush TintColor="#7CC7A1" TintOpacity="0.9" FallbackColor="#7CC7A1" />`}}
      - Padding={{$TrayInFrame?0:`8,0,8,0`}}
      - CornerRadius={{$TrayInFrame?0:`24,0,24,0`}}
      - BorderThickness={{$TrayInFrame?0:1}}
      - BorderBrush={{$TrayInFrame?skip():`#4FA37C`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - ActualWidth=>DockRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton
    styles:
      - Margin={{$TrayInFrame?8+$DockOffset:skip()}},0,{{$TrayInFrame?-(8+$DockOffset):skip()}},{{$TrayInFrame?8:skip()}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`<AcrylicBrush TintColor="#7CC7A1" TintOpacity="0.9" FallbackColor="#7CC7A1" />`:skip()}}
      - Margin={{$TrayInFrame?$DockOffset:skip()}},0,{{$TrayInFrame?max(TrayInFrameWidth-16-$DockOffset,0):skip()}},{{$TrayInFrame?8:skip()}}
      - CornerRadius={{$TrayInFrame?`24,0,24,0`:skip()}}
      - BorderThickness={{$TrayInFrame?1:skip()}}
      - BorderBrush={{$TrayInFrame?`#4FA37C`:skip()}}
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
      - CornerRadius=12,0,12,0
      - Margin=2,2,2,2
      - Background@InactivePointerOver=#254FA37C
      - Background@ActiveNormal=#354FA37C
      - Background@ActivePointerOver=#45DCE9F0
      - Background@InactivePressed=#30DCE9F0
      - Background@ActivePressed=#504FA37C
      - Background@MultiWindowNormal=#184FA37C
      - Background@MultiWindowPointerOver=#304FA37C
      - Background@MultiWindowActive=#404FA37C
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=1.5
      - RadiusY=1.5
      - Height=3
      - Width=14
      - Fill=#4FA37C
      - Fill@ActiveRunningIndicator=#DCE9F0
      - Width@ActiveRunningIndicator=20
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#7CC7A1" TintOpacity="0.9" FallbackColor="#7CC7A1" />
      - Margin=-2,-4,-2,-4
      - CornerRadius=16,0,16,0
      - BorderThickness=1
      - BorderBrush=#4FA37C
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=12,0,12,0
      - Background:=#204FA37C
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

## 22. Anime Dock Style - Dwarven Forge

**Category**: Fantasy Worlds  
**Description**: Riveted plate bar with molten copper lower border  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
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
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#C9835A" TintOpacity="0.92" FallbackColor="#C9835A" />
      - Padding=8,0,8,0
      - CornerRadius=6
      - BorderThickness=0,0,0,2.5
      - BorderBrush=#9B5A36
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid > Rectangle#BackgroundFill
    styles:
      - Visibility=Collapsed
  - target: Rectangle#BackgroundStroke
    styles:
      - Visibility=Collapsed
  - target: Taskbar.TaskListButtonPanel@CommonStates > Grid > Border#BackgroundElement, Taskbar.TaskListButtonPanel@CommonStates > Border#BackgroundElement
    styles:
      - CornerRadius=4
      - Margin=2,2,2,2
      - Background@InactivePointerOver=#259B5A36
      - Background@ActiveNormal=#359B5A36
      - Background@ActivePointerOver=#45B8BEC6
      - Background@InactivePressed=#30B8BEC6
      - Background@ActivePressed=#509B5A36
      - Background@MultiWindowNormal=#189B5A36
      - Background@MultiWindowPointerOver=#309B5A36
      - Background@MultiWindowActive=#409B5A36
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=1
      - RadiusY=1
      - Height=4
      - Width=16
      - Fill=#9B5A36
      - Fill@ActiveRunningIndicator=#B8BEC6
      - Width@ActiveRunningIndicator=22
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#C9835A" TintOpacity="0.92" FallbackColor="#C9835A" />
      - Margin=0
      - CornerRadius=6
      - BorderThickness=0,0,0,2.5
      - BorderBrush=#9B5A36
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=4
      - Background:=#209B5A36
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

## 23. Anime Dock Style - Arcane Library

**Category**: Fantasy Worlds  
**Description**: Rune-style corner accents with antique gold outline  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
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
      - Margin={{$TrayInFrame?0:110}},0,{{$TrayInFrame?0:110}},{{$TrayInFrame?0:6}}
      - MinWidth={{$TrayInFrame?$DockOffset+DockRepeaterWidth-TrayInFrameWidth+16:skip()}}
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>DockContainerWidth
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:={{$TrayInFrame?skip():`<AcrylicBrush TintColor="#9F84D6" TintOpacity="0.9" FallbackColor="#9F84D6" />`}}
      - Padding={{$TrayInFrame?0:`8,0,8,0`}}
      - CornerRadius={{$TrayInFrame?0:10}}
      - BorderThickness={{$TrayInFrame?0:1}}
      - BorderBrush={{$TrayInFrame?skip():`#F0D890`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - ActualWidth=>DockRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton
    styles:
      - Margin={{$TrayInFrame?8+$DockOffset:skip()}},0,{{$TrayInFrame?-(8+$DockOffset):skip()}},{{$TrayInFrame?6:skip()}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`<AcrylicBrush TintColor="#9F84D6" TintOpacity="0.9" FallbackColor="#9F84D6" />`:skip()}}
      - Margin={{$TrayInFrame?$DockOffset:skip()}},0,{{$TrayInFrame?max(TrayInFrameWidth-16-$DockOffset,0):skip()}},{{$TrayInFrame?6:skip()}}
      - CornerRadius={{$TrayInFrame?10:skip()}}
      - BorderThickness={{$TrayInFrame?1:skip()}}
      - BorderBrush={{$TrayInFrame?`#F0D890`:skip()}}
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
      - CornerRadius=6
      - Margin=2,2,2,2
      - Background@InactivePointerOver=#257659B5
      - Background@ActiveNormal=#357659B5
      - Background@ActivePointerOver=#45F0D890
      - Background@InactivePressed=#30F0D890
      - Background@ActivePressed=#507659B5
      - Background@MultiWindowNormal=#187659B5
      - Background@MultiWindowPointerOver=#307659B5
      - Background@MultiWindowActive=#407659B5
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=1.5
      - RadiusY=1.5
      - Height=3
      - Width=14
      - Fill=#7659B5
      - Fill@ActiveRunningIndicator=#F0D890
      - Width@ActiveRunningIndicator=20
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#9F84D6" TintOpacity="0.9" FallbackColor="#9F84D6" />
      - Margin=-2,-4,-2,-4
      - CornerRadius=10
      - BorderThickness=1
      - BorderBrush=#F0D890
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=8
      - Background:=#207659B5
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

## 24. Anime Dock Style - Dragon's Hoard

**Category**: Fantasy Worlds  
**Description**: Wide bar with rounded bottom corners and gold trim  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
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
      - Margin={{$TrayInFrame?0:50}},0,{{$TrayInFrame?0:50}},{{$TrayInFrame?0:6}}
      - MinWidth={{$TrayInFrame?$DockOffset+DockRepeaterWidth-TrayInFrameWidth+16:skip()}}
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>DockContainerWidth
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:={{$TrayInFrame?skip():`<AcrylicBrush TintColor="#C9605C" TintOpacity="0.92" FallbackColor="#C9605C" />`}}
      - Padding={{$TrayInFrame?0:`8,0,8,0`}}
      - CornerRadius={{$TrayInFrame?0:`0,0,16,16`}}
      - BorderThickness={{$TrayInFrame?0:1.5}}
      - BorderBrush={{$TrayInFrame?skip():`#F0C868`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - ActualWidth=>DockRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton
    styles:
      - Margin={{$TrayInFrame?8+$DockOffset:skip()}},0,{{$TrayInFrame?-(8+$DockOffset):skip()}},{{$TrayInFrame?6:skip()}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`<AcrylicBrush TintColor="#C9605C" TintOpacity="0.92" FallbackColor="#C9605C" />`:skip()}}
      - Margin={{$TrayInFrame?$DockOffset:skip()}},0,{{$TrayInFrame?max(TrayInFrameWidth-16-$DockOffset,0):skip()}},{{$TrayInFrame?6:skip()}}
      - CornerRadius={{$TrayInFrame?`0,0,16,16`:skip()}}
      - BorderThickness={{$TrayInFrame?1.5:skip()}}
      - BorderBrush={{$TrayInFrame?`#F0C868`:skip()}}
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
      - CornerRadius=0,0,8,8
      - Margin=2,2,2,2
      - Background@InactivePointerOver=#25A03A3A
      - Background@ActiveNormal=#35A03A3A
      - Background@ActivePointerOver=#45F0C868
      - Background@InactivePressed=#30F0C868
      - Background@ActivePressed=#50A03A3A
      - Background@MultiWindowNormal=#18A03A3A
      - Background@MultiWindowPointerOver=#30A03A3A
      - Background@MultiWindowActive=#40A03A3A
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=1.5
      - RadiusY=1.5
      - Height=3
      - Width=16
      - Fill=#A03A3A
      - Fill@ActiveRunningIndicator=#F0C868
      - Width@ActiveRunningIndicator=22
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#C9605C" TintOpacity="0.92" FallbackColor="#C9605C" />
      - Margin=-2,-4,-2,-4
      - CornerRadius=0,0,12,12
      - BorderThickness=1.5
      - BorderBrush=#F0C868
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=0,0,10,10
      - Background:=#20A03A3A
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

## 25. Anime Dock Style - Necromancer's Crypt

**Category**: Fantasy Worlds  
**Description**: Narrow tall centered dock with soft moss glow  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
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
      - Margin={{$TrayInFrame?0:160}},0,{{$TrayInFrame?0:160}},{{$TrayInFrame?0:8}}
      - MinWidth={{$TrayInFrame?$DockOffset+DockRepeaterWidth-TrayInFrameWidth+16:skip()}}
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>DockContainerWidth
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:={{$TrayInFrame?skip():`<AcrylicBrush TintColor="#9CC48A" TintOpacity="0.9" FallbackColor="#9CC48A" />`}}
      - Padding={{$TrayInFrame?0:`8,0,8,0`}}
      - CornerRadius={{$TrayInFrame?0:`6,6,0,0`}}
      - BorderThickness={{$TrayInFrame?0:1}}
      - BorderBrush={{$TrayInFrame?skip():`#6E9C5C`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - ActualWidth=>DockRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton
    styles:
      - Margin={{$TrayInFrame?8+$DockOffset:skip()}},0,{{$TrayInFrame?-(8+$DockOffset):skip()}},{{$TrayInFrame?8:skip()}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`<AcrylicBrush TintColor="#9CC48A" TintOpacity="0.9" FallbackColor="#9CC48A" />`:skip()}}
      - Margin={{$TrayInFrame?$DockOffset:skip()}},0,{{$TrayInFrame?max(TrayInFrameWidth-16-$DockOffset,0):skip()}},{{$TrayInFrame?8:skip()}}
      - CornerRadius={{$TrayInFrame?`6,6,0,0`:skip()}}
      - BorderThickness={{$TrayInFrame?1:skip()}}
      - BorderBrush={{$TrayInFrame?`#6E9C5C`:skip()}}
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
      - CornerRadius=4,4,0,0
      - Margin=2,2,2,2
      - Background@InactivePointerOver=#256E9C5C
      - Background@ActiveNormal=#356E9C5C
      - Background@ActivePointerOver=#45E5E0CC
      - Background@InactivePressed=#30E5E0CC
      - Background@ActivePressed=#506E9C5C
      - Background@MultiWindowNormal=#186E9C5C
      - Background@MultiWindowPointerOver=#306E9C5C
      - Background@MultiWindowActive=#406E9C5C
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=1
      - RadiusY=1
      - Height=3
      - Width=12
      - Fill=#6E9C5C
      - Fill@ActiveRunningIndicator=#E5E0CC
      - Width@ActiveRunningIndicator=18
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#9CC48A" TintOpacity="0.9" FallbackColor="#9CC48A" />
      - Margin=-2,-4,-2,-4
      - CornerRadius=6,6,0,0
      - BorderThickness=1
      - BorderBrush=#6E9C5C
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=6,6,0,0
      - Background:=#206E9C5C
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

## 26. Anime Dock Style - Celestial Astral

**Category**: Fantasy Worlds  
**Description**: Floating glass capsule with star-dust border  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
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
      - Margin={{$TrayInFrame?0:130}},0,{{$TrayInFrame?0:130}},{{$TrayInFrame?0:8}}
      - MinWidth={{$TrayInFrame?$DockOffset+DockRepeaterWidth-TrayInFrameWidth+16:skip()}}
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>DockContainerWidth
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:={{$TrayInFrame?skip():`<AcrylicBrush TintColor="#7F90D8" TintOpacity="0.88" FallbackColor="#7F90D8" />`}}
      - Padding={{$TrayInFrame?0:`8,0,8,0`}}
      - CornerRadius={{$TrayInFrame?0:24}}
      - BorderThickness={{$TrayInFrame?0:1}}
      - BorderBrush={{$TrayInFrame?skip():`#F5E9A8`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - ActualWidth=>DockRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton
    styles:
      - Margin={{$TrayInFrame?8+$DockOffset:skip()}},0,{{$TrayInFrame?-(8+$DockOffset):skip()}},{{$TrayInFrame?8:skip()}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`<AcrylicBrush TintColor="#7F90D8" TintOpacity="0.88" FallbackColor="#7F90D8" />`:skip()}}
      - Margin={{$TrayInFrame?$DockOffset:skip()}},0,{{$TrayInFrame?max(TrayInFrameWidth-16-$DockOffset,0):skip()}},{{$TrayInFrame?8:skip()}}
      - CornerRadius={{$TrayInFrame?24:skip()}}
      - BorderThickness={{$TrayInFrame?1:skip()}}
      - BorderBrush={{$TrayInFrame?`#F5E9A8`:skip()}}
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
      - CornerRadius=14
      - Margin=2,2,2,2
      - Background@InactivePointerOver=#255666B8
      - Background@ActiveNormal=#355666B8
      - Background@ActivePointerOver=#45F5E9A8
      - Background@InactivePressed=#30F5E9A8
      - Background@ActivePressed=#505666B8
      - Background@MultiWindowNormal=#185666B8
      - Background@MultiWindowPointerOver=#305666B8
      - Background@MultiWindowActive=#405666B8
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=2
      - RadiusY=2
      - Height=3
      - Width=14
      - Fill=#5666B8
      - Fill@ActiveRunningIndicator=#F5E9A8
      - Width@ActiveRunningIndicator=22
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#7F90D8" TintOpacity="0.88" FallbackColor="#7F90D8" />
      - Margin=-2,-4,-2,-4
      - CornerRadius=18
      - BorderThickness=1
      - BorderBrush=#F5E9A8
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=16
      - Background:=#205666B8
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

## 27. Anime Dock Style - Fae Twilight

**Category**: Fantasy Worlds  
**Description**: Rounded bubble segments with luminous cyan highlights  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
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
      - Margin={{$TrayInFrame?0:100}},0,{{$TrayInFrame?0:100}},{{$TrayInFrame?0:8}}
      - MinWidth={{$TrayInFrame?$DockOffset+DockRepeaterWidth-TrayInFrameWidth+16:skip()}}
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>DockContainerWidth
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:={{$TrayInFrame?skip():`<AcrylicBrush TintColor="#E39BCB" TintOpacity="0.88" FallbackColor="#E39BCB" />`}}
      - Padding={{$TrayInFrame?0:`8,0,8,0`}}
      - CornerRadius={{$TrayInFrame?0:18}}
      - BorderThickness={{$TrayInFrame?0:1}}
      - BorderBrush={{$TrayInFrame?skip():`#7FDCD0`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - ActualWidth=>DockRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton
    styles:
      - Margin={{$TrayInFrame?8+$DockOffset:skip()}},0,{{$TrayInFrame?-(8+$DockOffset):skip()}},{{$TrayInFrame?8:skip()}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`<AcrylicBrush TintColor="#E39BCB" TintOpacity="0.88" FallbackColor="#E39BCB" />`:skip()}}
      - Margin={{$TrayInFrame?$DockOffset:skip()}},0,{{$TrayInFrame?max(TrayInFrameWidth-16-$DockOffset,0):skip()}},{{$TrayInFrame?8:skip()}}
      - CornerRadius={{$TrayInFrame?18:skip()}}
      - BorderThickness={{$TrayInFrame?1:skip()}}
      - BorderBrush={{$TrayInFrame?`#7FDCD0`:skip()}}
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
      - CornerRadius=12
      - Margin=3,2,3,2
      - BorderThickness=1
      - BorderBrush=#7FDCD0
      - Background@InactivePointerOver=#25C46FAA
      - Background@ActiveNormal=#35C46FAA
      - Background@ActivePointerOver=#457FDCD0
      - Background@InactivePressed=#307FDCD0
      - Background@ActivePressed=#50C46FAA
      - Background@MultiWindowNormal=#18C46FAA
      - Background@MultiWindowPointerOver=#30C46FAA
      - Background@MultiWindowActive=#40C46FAA
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=2
      - RadiusY=2
      - Height=4
      - Width=14
      - Fill=#C46FAA
      - Fill@ActiveRunningIndicator=#7FDCD0
      - Width@ActiveRunningIndicator=20
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#E39BCB" TintOpacity="0.88" FallbackColor="#E39BCB" />
      - Margin=-2,-4,-2,-4
      - CornerRadius=16
      - BorderThickness=1
      - BorderBrush=#7FDCD0
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=14
      - Background:=#20C46FAA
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

## 28. Anime Dock Style - Desert Oasis

**Category**: Fantasy Worlds  
**Description**: Soft warm sand bar with turquoise accents  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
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
      - Margin={{$TrayInFrame?0:60}},0,{{$TrayInFrame?0:60}},{{$TrayInFrame?0:6}}
      - MinWidth={{$TrayInFrame?$DockOffset+DockRepeaterWidth-TrayInFrameWidth+16:skip()}}
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>DockContainerWidth
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:={{$TrayInFrame?skip():`<AcrylicBrush TintColor="#EBC98E" TintOpacity="0.9" FallbackColor="#EBC98E" />`}}
      - Padding={{$TrayInFrame?0:`8,0,8,0`}}
      - CornerRadius={{$TrayInFrame?0:12}}
      - BorderThickness={{$TrayInFrame?0:`0,0,0,3`}}
      - BorderBrush={{$TrayInFrame?skip():`#D0A05C`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - ActualWidth=>DockRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton
    styles:
      - Margin={{$TrayInFrame?8+$DockOffset:skip()}},0,{{$TrayInFrame?-(8+$DockOffset):skip()}},{{$TrayInFrame?6:skip()}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`<AcrylicBrush TintColor="#EBC98E" TintOpacity="0.9" FallbackColor="#EBC98E" />`:skip()}}
      - Margin={{$TrayInFrame?$DockOffset:skip()}},0,{{$TrayInFrame?max(TrayInFrameWidth-16-$DockOffset,0):skip()}},{{$TrayInFrame?6:skip()}}
      - CornerRadius={{$TrayInFrame?12:skip()}}
      - BorderThickness={{$TrayInFrame?`0,0,0,3`:skip()}}
      - BorderBrush={{$TrayInFrame?`#D0A05C`:skip()}}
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
      - CornerRadius=8
      - Margin=2,2,2,2
      - Background@InactivePointerOver=#25D0A05C
      - Background@ActiveNormal=#35D0A05C
      - Background@ActivePointerOver=#4552C2B9
      - Background@InactivePressed=#3052C2B9
      - Background@ActivePressed=#50D0A05C
      - Background@MultiWindowNormal=#18D0A05C
      - Background@MultiWindowPointerOver=#30D0A05C
      - Background@MultiWindowActive=#40D0A05C
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=1.5
      - RadiusY=1.5
      - Height=4
      - Width=16
      - Fill=#D0A05C
      - Fill@ActiveRunningIndicator=#52C2B9
      - Width@ActiveRunningIndicator=22
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#EBC98E" TintOpacity="0.9" FallbackColor="#EBC98E" />
      - Margin=-2,-4,-2,-4
      - CornerRadius=10
      - BorderThickness=0,0,0,3
      - BorderBrush=#D0A05C
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=10
      - Background:=#20D0A05C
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

## 29. Anime Dock Style - Witch's Cottage

**Category**: Fantasy Worlds  
**Description**: Rounded rectangle with cozy botanical styling  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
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
      - Margin={{$TrayInFrame?0:80}},0,{{$TrayInFrame?0:80}},{{$TrayInFrame?0:6}}
      - MinWidth={{$TrayInFrame?$DockOffset+DockRepeaterWidth-TrayInFrameWidth+16:skip()}}
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>DockContainerWidth
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:={{$TrayInFrame?skip():`<AcrylicBrush TintColor="#9DB57A" TintOpacity="0.9" FallbackColor="#9DB57A" />`}}
      - Padding={{$TrayInFrame?0:`8,0,8,0`}}
      - CornerRadius={{$TrayInFrame?0:10}}
      - BorderThickness={{$TrayInFrame?0:1}}
      - BorderBrush={{$TrayInFrame?skip():`#7A9457`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - ActualWidth=>DockRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton
    styles:
      - Margin={{$TrayInFrame?8+$DockOffset:skip()}},0,{{$TrayInFrame?-(8+$DockOffset):skip()}},{{$TrayInFrame?6:skip()}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`<AcrylicBrush TintColor="#9DB57A" TintOpacity="0.9" FallbackColor="#9DB57A" />`:skip()}}
      - Margin={{$TrayInFrame?$DockOffset:skip()}},0,{{$TrayInFrame?max(TrayInFrameWidth-16-$DockOffset,0):skip()}},{{$TrayInFrame?6:skip()}}
      - CornerRadius={{$TrayInFrame?10:skip()}}
      - BorderThickness={{$TrayInFrame?1:skip()}}
      - BorderBrush={{$TrayInFrame?`#7A9457`:skip()}}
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
      - CornerRadius=6
      - Margin=3,2,3,2
      - Background@InactivePointerOver=#257A9457
      - Background@ActiveNormal=#357A9457
      - Background@ActivePointerOver=#45C78FB9
      - Background@InactivePressed=#30C78FB9
      - Background@ActivePressed=#507A9457
      - Background@MultiWindowNormal=#187A9457
      - Background@MultiWindowPointerOver=#307A9457
      - Background@MultiWindowActive=#407A9457
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=1.5
      - RadiusY=1.5
      - Height=3
      - Width=14
      - Fill=#7A9457
      - Fill@ActiveRunningIndicator=#C78FB9
      - Width@ActiveRunningIndicator=20
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#9DB57A" TintOpacity="0.9" FallbackColor="#9DB57A" />
      - Margin=-2,-4,-2,-4
      - CornerRadius=10
      - BorderThickness=1
      - BorderBrush=#7A9457
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=8
      - Background:=#207A9457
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

## 30. Anime Dock Style - Neon Grid

**Category**: Cyberpunk and Sci-Fi  
**Description**: Compact flat bar with dual neon outlines and subtle gradient  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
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
      - Margin={{$TrayInFrame?0:120}},0,{{$TrayInFrame?0:120}},{{$TrayInFrame?0:6}}
      - MinWidth={{$TrayInFrame?$DockOffset+DockRepeaterWidth-TrayInFrameWidth+16:skip()}}
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>DockContainerWidth
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:={{$TrayInFrame?skip():`<LinearGradientBrush StartPoint="0,0" EndPoint="1,1"><GradientStop Color="#E58AD6" Offset="0"/><GradientStop Color="#B65DB0" Offset="1"/></LinearGradientBrush>`}}
      - Padding={{$TrayInFrame?0:`8,0,8,0`}}
      - CornerRadius={{$TrayInFrame?0:4}}
      - BorderThickness={{$TrayInFrame?0:1.5}}
      - BorderBrush={{$TrayInFrame?skip():`#B65DB0`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - ActualWidth=>DockRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton
    styles:
      - Margin={{$TrayInFrame?8+$DockOffset:skip()}},0,{{$TrayInFrame?-(8+$DockOffset):skip()}},{{$TrayInFrame?6:skip()}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`<LinearGradientBrush StartPoint="0,0" EndPoint="1,1"><GradientStop Color="#E58AD6" Offset="0"/><GradientStop Color="#B65DB0" Offset="1"/></LinearGradientBrush>`:skip()}}
      - Margin={{$TrayInFrame?$DockOffset:skip()}},0,{{$TrayInFrame?max(TrayInFrameWidth-16-$DockOffset,0):skip()}},{{$TrayInFrame?6:skip()}}
      - CornerRadius={{$TrayInFrame?4:skip()}}
      - BorderThickness={{$TrayInFrame?1.5:skip()}}
      - BorderBrush={{$TrayInFrame?`#B65DB0`:skip()}}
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
      - CornerRadius=2
      - Margin=2,2,2,2
      - BorderThickness=1
      - BorderBrush=#7FE3F0
      - Background@InactivePointerOver=#25B65DB0
      - Background@ActiveNormal=#35B65DB0
      - Background@ActivePointerOver=#457FE3F0
      - Background@InactivePressed=#307FE3F0
      - Background@ActivePressed=#50B65DB0
      - Background@MultiWindowNormal=#18B65DB0
      - Background@MultiWindowPointerOver=#30B65DB0
      - Background@MultiWindowActive=#40B65DB0
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=1
      - RadiusY=1
      - Height=3
      - Width=16
      - Fill=#B65DB0
      - Fill@ActiveRunningIndicator=#7FE3F0
      - Width@ActiveRunningIndicator=24
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<LinearGradientBrush StartPoint="0,0" EndPoint="1,1"><GradientStop Color="#E58AD6" Offset="0"/><GradientStop Color="#B65DB0" Offset="1"/></LinearGradientBrush>
      - Margin=-2,-4,-2,-4
      - CornerRadius=4
      - BorderThickness=1.5
      - BorderBrush=#B65DB0
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=4
      - Background:=#20B65DB0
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

## 31. Anime Dock Style - Hacker Terminal

**Category**: Cyberpunk and Sci-Fi  
**Description**: Clean matrix-green bar with precision monospace dividers  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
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
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#6FD08A" TintOpacity="0.92" FallbackColor="#6FD08A" />
      - Padding=8,0,8,0
      - CornerRadius=0
      - BorderThickness=1,0,1,0
      - BorderBrush=#3FA85F
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid > Rectangle#BackgroundFill
    styles:
      - Visibility=Collapsed
  - target: Rectangle#BackgroundStroke
    styles:
      - Visibility=Collapsed
  - target: Taskbar.TaskListButtonPanel@CommonStates > Grid > Border#BackgroundElement, Taskbar.TaskListButtonPanel@CommonStates > Border#BackgroundElement
    styles:
      - CornerRadius=0
      - Margin=1,0,1,0
      - Background@InactivePointerOver=#253FA85F
      - Background@ActiveNormal=#353FA85F
      - Background@ActivePointerOver=#45D7F5DE
      - Background@InactivePressed=#30D7F5DE
      - Background@ActivePressed=#503FA85F
      - Background@MultiWindowNormal=#183FA85F
      - Background@MultiWindowPointerOver=#303FA85F
      - Background@MultiWindowActive=#403FA85F
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=0
      - RadiusY=0
      - Height=2
      - Width=16
      - Fill=#3FA85F
      - Fill@ActiveRunningIndicator=#D7F5DE
      - Width@ActiveRunningIndicator=24
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#6FD08A" TintOpacity="0.92" FallbackColor="#6FD08A" />
      - Margin=0
      - CornerRadius=0
      - BorderThickness=1,0,1,0
      - BorderBrush=#3FA85F
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=0
      - Background:=#203FA85F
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

## 32. Anime Dock Style - Corporate Dystopia

**Category**: Cyberpunk and Sci-Fi  
**Description**: Ultra-thin brushed steel bar with warning top stripe  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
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
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#8FA6BE" TintOpacity="0.92" FallbackColor="#8FA6BE" />
      - Padding=8,0,8,0
      - CornerRadius=0
      - BorderThickness=2,0,0,0
      - BorderBrush=#F0827D
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid > Rectangle#BackgroundFill
    styles:
      - Visibility=Collapsed
  - target: Rectangle#BackgroundStroke
    styles:
      - Visibility=Collapsed
  - target: Taskbar.TaskListButtonPanel@CommonStates > Grid > Border#BackgroundElement, Taskbar.TaskListButtonPanel@CommonStates > Border#BackgroundElement
    styles:
      - CornerRadius=0
      - Margin=1,0,1,0
      - Background@InactivePointerOver=#25667F99
      - Background@ActiveNormal=#35667F99
      - Background@ActivePointerOver=#45F0827D
      - Background@InactivePressed=#30F0827D
      - Background@ActivePressed=#50667F99
      - Background@MultiWindowNormal=#18667F99
      - Background@MultiWindowPointerOver=#30667F99
      - Background@MultiWindowActive=#40667F99
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=0
      - RadiusY=0
      - Height=2
      - Width=18
      - Fill=#667F99
      - Fill@ActiveRunningIndicator=#F0827D
      - Width@ActiveRunningIndicator=24
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#8FA6BE" TintOpacity="0.92" FallbackColor="#8FA6BE" />
      - Margin=0
      - CornerRadius=0
      - BorderThickness=2,0,0,0
      - BorderBrush=#F0827D
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=0
      - Background:=#20667F99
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

## 33. Anime Dock Style - Vaporwave Mall

**Category**: Seasons and Retro  
**Description**: Rounded rectangle with pastel sunset gradient fill  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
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
      - Margin={{$TrayInFrame?0:70}},0,{{$TrayInFrame?0:70}},{{$TrayInFrame?0:6}}
      - MinWidth={{$TrayInFrame?$DockOffset+DockRepeaterWidth-TrayInFrameWidth+16:skip()}}
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>DockContainerWidth
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:={{$TrayInFrame?skip():`<LinearGradientBrush StartPoint="0,0" EndPoint="1,1"><GradientStop Color="#F3A9D6" Offset="0"/><GradientStop Color="#C77FBF" Offset="1"/></LinearGradientBrush>`}}
      - Padding={{$TrayInFrame?0:`8,0,8,0`}}
      - CornerRadius={{$TrayInFrame?0:14}}
      - BorderThickness={{$TrayInFrame?0:1}}
      - BorderBrush={{$TrayInFrame?skip():`#8EE6DE`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - ActualWidth=>DockRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton
    styles:
      - Margin={{$TrayInFrame?8+$DockOffset:skip()}},0,{{$TrayInFrame?-(8+$DockOffset):skip()}},{{$TrayInFrame?6:skip()}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`<LinearGradientBrush StartPoint="0,0" EndPoint="1,1"><GradientStop Color="#F3A9D6" Offset="0"/><GradientStop Color="#C77FBF" Offset="1"/></LinearGradientBrush>`:skip()}}
      - Margin={{$TrayInFrame?$DockOffset:skip()}},0,{{$TrayInFrame?max(TrayInFrameWidth-16-$DockOffset,0):skip()}},{{$TrayInFrame?6:skip()}}
      - CornerRadius={{$TrayInFrame?14:skip()}}
      - BorderThickness={{$TrayInFrame?1:skip()}}
      - BorderBrush={{$TrayInFrame?`#8EE6DE`:skip()}}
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
      - CornerRadius=8
      - Margin=2,2,2,2
      - Background@InactivePointerOver=#25C77FBF
      - Background@ActiveNormal=#35C77FBF
      - Background@ActivePointerOver=#458EE6DE
      - Background@InactivePressed=#308EE6DE
      - Background@ActivePressed=#50C77FBF
      - Background@MultiWindowNormal=#18C77FBF
      - Background@MultiWindowPointerOver=#30C77FBF
      - Background@MultiWindowActive=#40C77FBF
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=2
      - RadiusY=2
      - Height=4
      - Width=14
      - Fill=#C77FBF
      - Fill@ActiveRunningIndicator=#8EE6DE
      - Width@ActiveRunningIndicator=20
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<LinearGradientBrush StartPoint="0,0" EndPoint="1,1"><GradientStop Color="#F3A9D6" Offset="0"/><GradientStop Color="#C77FBF" Offset="1"/></LinearGradientBrush>
      - Margin=-2,-4,-2,-4
      - CornerRadius=12
      - BorderThickness=1
      - BorderBrush=#8EE6DE
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=10
      - Background:=#20C77FBF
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

## 34. Anime Dock Style - Amber CRT

**Category**: Cyberpunk and Sci-Fi  
**Description**: Monitor-bezel styling with warm phosphor amber glow  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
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
      - Margin={{$TrayInFrame?0:60}},0,{{$TrayInFrame?0:60}},{{$TrayInFrame?0:6}}
      - MinWidth={{$TrayInFrame?$DockOffset+DockRepeaterWidth-TrayInFrameWidth+16:skip()}}
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>DockContainerWidth
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:={{$TrayInFrame?skip():`<AcrylicBrush TintColor="#B7823F" TintOpacity="0.9" FallbackColor="#B7823F" />`}}
      - Padding={{$TrayInFrame?0:`8,0,8,0`}}
      - CornerRadius={{$TrayInFrame?0:12}}
      - BorderThickness={{$TrayInFrame?0:1.5}}
      - BorderBrush={{$TrayInFrame?skip():`#8A5C22`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - ActualWidth=>DockRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton
    styles:
      - Margin={{$TrayInFrame?8+$DockOffset:skip()}},0,{{$TrayInFrame?-(8+$DockOffset):skip()}},{{$TrayInFrame?6:skip()}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`<AcrylicBrush TintColor="#B7823F" TintOpacity="0.9" FallbackColor="#B7823F" />`:skip()}}
      - Margin={{$TrayInFrame?$DockOffset:skip()}},0,{{$TrayInFrame?max(TrayInFrameWidth-16-$DockOffset,0):skip()}},{{$TrayInFrame?6:skip()}}
      - CornerRadius={{$TrayInFrame?12:skip()}}
      - BorderThickness={{$TrayInFrame?1.5:skip()}}
      - BorderBrush={{$TrayInFrame?`#8A5C22`:skip()}}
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
      - CornerRadius=6
      - Margin=2,2,2,2
      - BorderThickness=1
      - BorderBrush=#F3D28C
      - Background@InactivePointerOver=#258A5C22
      - Background@ActiveNormal=#358A5C22
      - Background@ActivePointerOver=#45F3D28C
      - Background@InactivePressed=#30F3D28C
      - Background@ActivePressed=#508A5C22
      - Background@MultiWindowNormal=#188A5C22
      - Background@MultiWindowPointerOver=#308A5C22
      - Background@MultiWindowActive=#408A5C22
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=1
      - RadiusY=1
      - Height=3
      - Width=14
      - Fill=#8A5C22
      - Fill@ActiveRunningIndicator=#F3D28C
      - Width@ActiveRunningIndicator=20
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#B7823F" TintOpacity="0.9" FallbackColor="#B7823F" />
      - Margin=-2,-4,-2,-4
      - CornerRadius=10
      - BorderThickness=1.5
      - BorderBrush=#8A5C22
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=8
      - Background:=#208A5C22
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

## 35. Anime Dock Style - Orbital Station

**Category**: Cyberpunk and Sci-Fi  
**Description**: Symmetric capsule dock with clean cyan accents  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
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
      - Margin={{$TrayInFrame?0:140}},0,{{$TrayInFrame?0:140}},{{$TrayInFrame?0:8}}
      - MinWidth={{$TrayInFrame?$DockOffset+DockRepeaterWidth-TrayInFrameWidth+16:skip()}}
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>DockContainerWidth
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:={{$TrayInFrame?skip():`<AcrylicBrush TintColor="#9EB8D0" TintOpacity="0.9" FallbackColor="#9EB8D0" />`}}
      - Padding={{$TrayInFrame?0:`8,0,8,0`}}
      - CornerRadius={{$TrayInFrame?0:22}}
      - BorderThickness={{$TrayInFrame?0:1}}
      - BorderBrush={{$TrayInFrame?skip():`#5CD0E8`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - ActualWidth=>DockRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton
    styles:
      - Margin={{$TrayInFrame?8+$DockOffset:skip()}},0,{{$TrayInFrame?-(8+$DockOffset):skip()}},{{$TrayInFrame?8:skip()}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`<AcrylicBrush TintColor="#9EB8D0" TintOpacity="0.9" FallbackColor="#9EB8D0" />`:skip()}}
      - Margin={{$TrayInFrame?$DockOffset:skip()}},0,{{$TrayInFrame?max(TrayInFrameWidth-16-$DockOffset,0):skip()}},{{$TrayInFrame?8:skip()}}
      - CornerRadius={{$TrayInFrame?22:skip()}}
      - BorderThickness={{$TrayInFrame?1:skip()}}
      - BorderBrush={{$TrayInFrame?`#5CD0E8`:skip()}}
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
      - CornerRadius=12
      - Margin=2,2,2,2
      - Background@InactivePointerOver=#257896B4
      - Background@ActiveNormal=#357896B4
      - Background@ActivePointerOver=#455CD0E8
      - Background@InactivePressed=#305CD0E8
      - Background@ActivePressed=#507896B4
      - Background@MultiWindowNormal=#187896B4
      - Background@MultiWindowPointerOver=#307896B4
      - Background@MultiWindowActive=#407896B4
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=2
      - RadiusY=2
      - Height=3
      - Width=14
      - Fill=#7896B4
      - Fill@ActiveRunningIndicator=#5CD0E8
      - Width@ActiveRunningIndicator=20
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#9EB8D0" TintOpacity="0.9" FallbackColor="#9EB8D0" />
      - Margin=-2,-4,-2,-4
      - CornerRadius=18
      - BorderThickness=1
      - BorderBrush=#5CD0E8
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=16
      - Background:=#207896B4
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

## 36. Anime Dock Style - Biopunk Lab

**Category**: Cyberpunk and Sci-Fi  
**Description**: Asymmetric organic radius with lime-glow segmented tray  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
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
      - Margin={{$TrayInFrame?0:90}},0,{{$TrayInFrame?0:90}},{{$TrayInFrame?0:6}}
      - MinWidth={{$TrayInFrame?$DockOffset+DockRepeaterWidth-TrayInFrameWidth+16:skip()}}
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>DockContainerWidth
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:={{$TrayInFrame?skip():`<AcrylicBrush TintColor="#A8D95F" TintOpacity="0.9" FallbackColor="#A8D95F" />`}}
      - Padding={{$TrayInFrame?0:`8,0,8,0`}}
      - CornerRadius={{$TrayInFrame?0:`20,10,24,8`}}
      - BorderThickness={{$TrayInFrame?0:1}}
      - BorderBrush={{$TrayInFrame?skip():`#79B033`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - ActualWidth=>DockRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton
    styles:
      - Margin={{$TrayInFrame?8+$DockOffset:skip()}},0,{{$TrayInFrame?-(8+$DockOffset):skip()}},{{$TrayInFrame?6:skip()}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`<AcrylicBrush TintColor="#A8D95F" TintOpacity="0.9" FallbackColor="#A8D95F" />`:skip()}}
      - Margin={{$TrayInFrame?$DockOffset:skip()}},0,{{$TrayInFrame?max(TrayInFrameWidth-16-$DockOffset,0):skip()}},{{$TrayInFrame?6:skip()}}
      - CornerRadius={{$TrayInFrame?`20,10,24,8`:skip()}}
      - BorderThickness={{$TrayInFrame?1:skip()}}
      - BorderBrush={{$TrayInFrame?`#79B033`:skip()}}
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
      - CornerRadius=10,4,12,4
      - Margin=2,2,2,2
      - Background@InactivePointerOver=#2579B033
      - Background@ActiveNormal=#3579B033
      - Background@ActivePointerOver=#454FCFC0
      - Background@InactivePressed=#304FCFC0
      - Background@ActivePressed=#5079B033
      - Background@MultiWindowNormal=#1879B033
      - Background@MultiWindowPointerOver=#3079B033
      - Background@MultiWindowActive=#4079B033
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=1.5
      - RadiusY=1.5
      - Height=4
      - Width=14
      - Fill=#79B033
      - Fill@ActiveRunningIndicator=#4FCFC0
      - Width@ActiveRunningIndicator=20
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#A8D95F" TintOpacity="0.9" FallbackColor="#A8D95F" />
      - Margin=-2,-4,-2,-4
      - CornerRadius=16,8,18,6
      - BorderThickness=1
      - BorderBrush=#79B033
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=12,6,14,4
      - Background:=#2079B033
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

## 37. Anime Dock Style - Sakura Season

**Category**: Seasons and Retro  
**Description**: Extra-round floating pastel pill with soft blush border  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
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
      - Margin={{$TrayInFrame?0:130}},0,{{$TrayInFrame?0:130}},{{$TrayInFrame?0:8}}
      - MinWidth={{$TrayInFrame?$DockOffset+DockRepeaterWidth-TrayInFrameWidth+16:skip()}}
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>DockContainerWidth
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:={{$TrayInFrame?skip():`<AcrylicBrush TintColor="#F5B5CB" TintOpacity="0.9" FallbackColor="#F5B5CB" />`}}
      - Padding={{$TrayInFrame?0:`8,0,8,0`}}
      - CornerRadius={{$TrayInFrame?0:26}}
      - BorderThickness={{$TrayInFrame?0:1}}
      - BorderBrush={{$TrayInFrame?skip():`#D98AA6`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - ActualWidth=>DockRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton
    styles:
      - Margin={{$TrayInFrame?8+$DockOffset:skip()}},0,{{$TrayInFrame?-(8+$DockOffset):skip()}},{{$TrayInFrame?8:skip()}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`<AcrylicBrush TintColor="#F5B5CB" TintOpacity="0.9" FallbackColor="#F5B5CB" />`:skip()}}
      - Margin={{$TrayInFrame?$DockOffset:skip()}},0,{{$TrayInFrame?max(TrayInFrameWidth-16-$DockOffset,0):skip()}},{{$TrayInFrame?8:skip()}}
      - CornerRadius={{$TrayInFrame?26:skip()}}
      - BorderThickness={{$TrayInFrame?1:skip()}}
      - BorderBrush={{$TrayInFrame?`#D98AA6`:skip()}}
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
      - CornerRadius=16
      - Margin=3,2,3,2
      - Background@InactivePointerOver=#25D98AA6
      - Background@ActiveNormal=#35D98AA6
      - Background@ActivePointerOver=#45FFEEF4
      - Background@InactivePressed=#30FFEEF4
      - Background@ActivePressed=#50D98AA6
      - Background@MultiWindowNormal=#18D98AA6
      - Background@MultiWindowPointerOver=#30D98AA6
      - Background@MultiWindowActive=#40D98AA6
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=2
      - RadiusY=2
      - Height=4
      - Width=12
      - Fill=#D98AA6
      - Fill@ActiveRunningIndicator=#FFEEF4
      - Width@ActiveRunningIndicator=18
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#F5B5CB" TintOpacity="0.9" FallbackColor="#F5B5CB" />
      - Margin=-2,-4,-2,-4
      - CornerRadius=20
      - BorderThickness=1
      - BorderBrush=#D98AA6
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=18
      - Background:=#20D98AA6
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

## 38. Anime Dock Style - Midnight Rain

**Category**: Cyberpunk and Sci-Fi  
**Description**: Slim dark-slate bar with reflective neon-pink highlight  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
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
      - Margin=0,{{$TrayInFrame?0:2}},0,0
      - MinWidth={{$TrayInFrame?$DockOffset+DockRepeaterWidth-TrayInFrameWidth+16:skip()}}
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>DockContainerWidth
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:={{$TrayInFrame?skip():`<AcrylicBrush TintColor="#6E82A6" TintOpacity="0.92" FallbackColor="#6E82A6" />`}}
      - Padding={{$TrayInFrame?0:`8,0,8,0`}}
      - CornerRadius={{$TrayInFrame?0:8}}
      - BorderThickness={{$TrayInFrame?0:`0,0,0,1.5`}}
      - BorderBrush={{$TrayInFrame?skip():`#FF7DA8`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - ActualWidth=>DockRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton
    styles:
      - Margin={{$TrayInFrame?8+$DockOffset:skip()}},{{$TrayInFrame?2:skip()}},{{$TrayInFrame?-(8+$DockOffset):skip()}},0
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`<AcrylicBrush TintColor="#6E82A6" TintOpacity="0.92" FallbackColor="#6E82A6" />`:skip()}}
      - Margin={{$TrayInFrame?$DockOffset:skip()}},{{$TrayInFrame?2:skip()}},{{$TrayInFrame?max(TrayInFrameWidth-16-$DockOffset,0):skip()}},0
      - CornerRadius={{$TrayInFrame?8:skip()}}
      - BorderThickness={{$TrayInFrame?`0,0,0,1.5`:skip()}}
      - BorderBrush={{$TrayInFrame?`#FF7DA8`:skip()}}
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
      - CornerRadius=4
      - Margin=2,2,2,2
      - Background@InactivePointerOver=#254B5F84
      - Background@ActiveNormal=#354B5F84
      - Background@ActivePointerOver=#45FF7DA8
      - Background@InactivePressed=#30FF7DA8
      - Background@ActivePressed=#504B5F84
      - Background@MultiWindowNormal=#184B5F84
      - Background@MultiWindowPointerOver=#304B5F84
      - Background@MultiWindowActive=#404B5F84
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=1
      - RadiusY=1
      - Height=3
      - Width=14
      - Fill=#4B5F84
      - Fill@ActiveRunningIndicator=#FF7DA8
      - Width@ActiveRunningIndicator=20
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#6E82A6" TintOpacity="0.92" FallbackColor="#6E82A6" />
      - Margin=-2,-3,-2,-3
      - CornerRadius=6
      - BorderThickness=0,0,0,1.5
      - BorderBrush=#FF7DA8
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=6
      - Background:=#204B5F84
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

## 39. Anime Dock Style - Pixel Arcade

**Category**: Cyberpunk and Sci-Fi  
**Description**: Stepped pixel corners with vibrant retro border  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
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
      - Margin={{$TrayInFrame?0:80}},0,{{$TrayInFrame?0:80}},{{$TrayInFrame?0:6}}
      - MinWidth={{$TrayInFrame?$DockOffset+DockRepeaterWidth-TrayInFrameWidth+16:skip()}}
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>DockContainerWidth
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:={{$TrayInFrame?skip():`<AcrylicBrush TintColor="#5B6FD6" TintOpacity="0.9" FallbackColor="#5B6FD6" />`}}
      - Padding={{$TrayInFrame?0:`8,0,8,0`}}
      - CornerRadius={{$TrayInFrame?0:2}}
      - BorderThickness={{$TrayInFrame?0:2.5}}
      - BorderBrush={{$TrayInFrame?skip():`#FFE066`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - ActualWidth=>DockRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton
    styles:
      - Margin={{$TrayInFrame?8+$DockOffset:skip()}},0,{{$TrayInFrame?-(8+$DockOffset):skip()}},{{$TrayInFrame?6:skip()}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`<AcrylicBrush TintColor="#5B6FD6" TintOpacity="0.9" FallbackColor="#5B6FD6" />`:skip()}}
      - Margin={{$TrayInFrame?$DockOffset:skip()}},0,{{$TrayInFrame?max(TrayInFrameWidth-16-$DockOffset,0):skip()}},{{$TrayInFrame?6:skip()}}
      - CornerRadius={{$TrayInFrame?2:skip()}}
      - BorderThickness={{$TrayInFrame?2.5:skip()}}
      - BorderBrush={{$TrayInFrame?`#FFE066`:skip()}}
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
      - CornerRadius=1
      - Margin=2,2,2,2
      - BorderThickness=1
      - BorderBrush=#FF6B8A
      - Background@InactivePointerOver=#25FF6B8A
      - Background@ActiveNormal=#35FF6B8A
      - Background@ActivePointerOver=#45FFE066
      - Background@InactivePressed=#30FFE066
      - Background@ActivePressed=#50FF6B8A
      - Background@MultiWindowNormal=#18FF6B8A
      - Background@MultiWindowPointerOver=#30FF6B8A
      - Background@MultiWindowActive=#40FF6B8A
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=0
      - RadiusY=0
      - Height=4
      - Width=16
      - Fill=#FF6B8A
      - Fill@ActiveRunningIndicator=#FFE066
      - Width@ActiveRunningIndicator=22
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#5B6FD6" TintOpacity="0.9" FallbackColor="#5B6FD6" />
      - Margin=-2,-4,-2,-4
      - CornerRadius=2
      - BorderThickness=2.5
      - BorderBrush=#FFE066
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=2
      - Background:=#20FF6B8A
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

## 40. Anime Dock Style - Powder Meadow

**Category**: Frieren-Inspired Blues  
**Description**: Floating cloud bar with soft white inner glow and circular icon plates  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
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
      - Margin={{$TrayInFrame?0:150}},0,{{$TrayInFrame?0:150}},{{$TrayInFrame?0:8}}
      - MinWidth={{$TrayInFrame?$DockOffset+DockRepeaterWidth-TrayInFrameWidth+16:skip()}}
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>DockContainerWidth
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:={{$TrayInFrame?skip():`<AcrylicBrush TintColor="#BFE6EE" TintOpacity="0.92" FallbackColor="#BFE6EE" />`}}
      - Padding={{$TrayInFrame?0:`8,0,8,0`}}
      - CornerRadius={{$TrayInFrame?0:22}}
      - BorderThickness={{$TrayInFrame?0:0}}
      - BorderBrush={{$TrayInFrame?skip():`Transparent`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - ActualWidth=>DockRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton
    styles:
      - Margin={{$TrayInFrame?8+$DockOffset:skip()}},0,{{$TrayInFrame?-(8+$DockOffset):skip()}},{{$TrayInFrame?8:skip()}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`<AcrylicBrush TintColor="#BFE6EE" TintOpacity="0.92" FallbackColor="#BFE6EE" />`:skip()}}
      - Margin={{$TrayInFrame?$DockOffset:skip()}},0,{{$TrayInFrame?max(TrayInFrameWidth-16-$DockOffset,0):skip()}},{{$TrayInFrame?8:skip()}}
      - CornerRadius={{$TrayInFrame?22:skip()}}
      - BorderThickness={{$TrayInFrame?0:skip()}}
      - BorderBrush={{$TrayInFrame?`Transparent`:skip()}}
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
      - CornerRadius=20
      - Margin=3,2,3,2
      - Background@InactivePointerOver=#258DCBD8
      - Background@ActiveNormal=#358DCBD8
      - Background@ActivePointerOver=#45F7D8E8
      - Background@InactivePressed=#30F7D8E8
      - Background@ActivePressed=#508DCBD8
      - Background@MultiWindowNormal=#188DCBD8
      - Background@MultiWindowPointerOver=#308DCBD8
      - Background@MultiWindowActive=#408DCBD8
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=3
      - RadiusY=3
      - Height=6
      - Width=6
      - Fill=#8DCBD8
      - Fill@ActiveRunningIndicator=#F7D8E8
      - Width@ActiveRunningIndicator=8
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#BFE6EE" TintOpacity="0.92" FallbackColor="#BFE6EE" />
      - Margin=-2,-4,-2,-4
      - CornerRadius=20
      - BorderThickness=0
      - BorderBrush=Transparent
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=18
      - Background:=#208DCBD8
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

## 41. Anime Dock Style - Powder Twilight

**Category**: Frieren-Inspired Blues  
**Description**: Reference shallow bowl dock (0,0,40,40) with matching floating pill tray and lilac accent  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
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
      - Margin={{$TrayInFrame?0:160}},0,{{$TrayInFrame?0:160}},{{$TrayInFrame?0:4}}
      - MinWidth={{$TrayInFrame?$DockOffset+DockRepeaterWidth-TrayInFrameWidth+16:skip()}}
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>DockContainerWidth
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:={{$TrayInFrame?skip():`<SolidColorBrush Color="#6DB9F2" />`}}
      - Padding={{$TrayInFrame?0:`8,0,8,0`}}
      - CornerRadius={{$TrayInFrame?0:`0,0,40,40`}}
      - BorderThickness={{$TrayInFrame?0:0}}
      - BorderBrush={{$TrayInFrame?skip():`Transparent`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - ActualWidth=>DockRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton
    styles:
      - Margin={{$TrayInFrame?8+$DockOffset:skip()}},0,{{$TrayInFrame?-(8+$DockOffset):skip()}},{{$TrayInFrame?4:skip()}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`<SolidColorBrush Color="#6DB9F2" />`:skip()}}
      - Margin={{$TrayInFrame?$DockOffset:skip()}},0,{{$TrayInFrame?max(TrayInFrameWidth-16-$DockOffset,0):skip()}},{{$TrayInFrame?4:skip()}}
      - CornerRadius={{$TrayInFrame?`0,0,40,40`:skip()}}
      - BorderThickness={{$TrayInFrame?0:skip()}}
      - BorderBrush={{$TrayInFrame?`Transparent`:skip()}}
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
      - CornerRadius=8
      - Margin=2,2,2,2
      - Background@InactivePointerOver=#25B7DDF7
      - Background@ActiveNormal=#35B7DDF7
      - Background@ActivePointerOver=#45E4D8FF
      - Background@InactivePressed=#30E4D8FF
      - Background@ActivePressed=#50B7DDF7
      - Background@MultiWindowNormal=#18B7DDF7
      - Background@MultiWindowPointerOver=#30B7DDF7
      - Background@MultiWindowActive=#40B7DDF7
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=2
      - RadiusY=2
      - Height=3
      - Width=14
      - Fill=#B7DDF7
      - Fill@ActiveRunningIndicator=#E4D8FF
      - Width@ActiveRunningIndicator=20
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<SolidColorBrush Color="#6DB9F2" />
      - Margin=0,4,12,4
      - CornerRadius=20
      - BorderThickness=0
      - BorderBrush=Transparent
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=10
      - Background:=#20B7DDF7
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

## 42. Anime Dock Style - Glacier Rift

**Category**: Frieren-Inspired Blues  
**Description**: Frosted glass bar with icy bevelled top highlight  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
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
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#7DB6CE" TintOpacity="0.88" FallbackColor="#7DB6CE" />
      - Padding=8,0,8,0
      - CornerRadius=0
      - BorderThickness=1.5,0,0,0
      - BorderBrush=#E8F6FB
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid > Rectangle#BackgroundFill
    styles:
      - Visibility=Collapsed
  - target: Rectangle#BackgroundStroke
    styles:
      - Visibility=Collapsed
  - target: Taskbar.TaskListButtonPanel@CommonStates > Grid > Border#BackgroundElement, Taskbar.TaskListButtonPanel@CommonStates > Border#BackgroundElement
    styles:
      - CornerRadius=6
      - Margin=2,2,2,2
      - Background@InactivePointerOver=#254F90B0
      - Background@ActiveNormal=#354F90B0
      - Background@ActivePointerOver=#45E8F6FB
      - Background@InactivePressed=#30E8F6FB
      - Background@ActivePressed=#504F90B0
      - Background@MultiWindowNormal=#184F90B0
      - Background@MultiWindowPointerOver=#304F90B0
      - Background@MultiWindowActive=#404F90B0
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=0
      - RadiusY=0
      - Height=2
      - Width=16
      - Fill=#4F90B0
      - Fill@ActiveRunningIndicator=#E8F6FB
      - Width@ActiveRunningIndicator=24
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#7DB6CE" TintOpacity="0.88" FallbackColor="#7DB6CE" />
      - Margin=0
      - CornerRadius=0
      - BorderThickness=1.5,0,0,0
      - BorderBrush=#E8F6FB
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=4
      - Background:=#204F90B0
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

## 43. Anime Dock Style - Glacier Dawn

**Category**: Frieren-Inspired Blues  
**Description**: Mid-height bar with warm peach bottom gradient glow  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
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
      - Margin={{$TrayInFrame?0:70}},0,{{$TrayInFrame?0:70}},{{$TrayInFrame?0:6}}
      - MinWidth={{$TrayInFrame?$DockOffset+DockRepeaterWidth-TrayInFrameWidth+16:skip()}}
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>DockContainerWidth
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:={{$TrayInFrame?skip():`<AcrylicBrush TintColor="#A9CFE0" TintOpacity="0.9" FallbackColor="#A9CFE0" />`}}
      - Padding={{$TrayInFrame?0:`8,0,8,0`}}
      - CornerRadius={{$TrayInFrame?0:6}}
      - BorderThickness={{$TrayInFrame?0:`0,0,0,2`}}
      - BorderBrush={{$TrayInFrame?skip():`#F7C9A0`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - ActualWidth=>DockRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton
    styles:
      - Margin={{$TrayInFrame?8+$DockOffset:skip()}},0,{{$TrayInFrame?-(8+$DockOffset):skip()}},{{$TrayInFrame?6:skip()}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`<AcrylicBrush TintColor="#A9CFE0" TintOpacity="0.9" FallbackColor="#A9CFE0" />`:skip()}}
      - Margin={{$TrayInFrame?$DockOffset:skip()}},0,{{$TrayInFrame?max(TrayInFrameWidth-16-$DockOffset,0):skip()}},{{$TrayInFrame?6:skip()}}
      - CornerRadius={{$TrayInFrame?6:skip()}}
      - BorderThickness={{$TrayInFrame?`0,0,0,2`:skip()}}
      - BorderBrush={{$TrayInFrame?`#F7C9A0`:skip()}}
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
      - CornerRadius=12
      - Margin=2,2,2,2
      - Background@InactivePointerOver=#256DA8C4
      - Background@ActiveNormal=#356DA8C4
      - Background@ActivePointerOver=#45F7C9A0
      - Background@InactivePressed=#30F7C9A0
      - Background@ActivePressed=#506DA8C4
      - Background@MultiWindowNormal=#186DA8C4
      - Background@MultiWindowPointerOver=#306DA8C4
      - Background@MultiWindowActive=#406DA8C4
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=2
      - RadiusY=2
      - Height=4
      - Width=8
      - Fill=#6DA8C4
      - Fill@ActiveRunningIndicator=#F7C9A0
      - Width@ActiveRunningIndicator=12
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#A9CFE0" TintOpacity="0.9" FallbackColor="#A9CFE0" />
      - Margin=-2,-4,-2,-4
      - CornerRadius=8
      - BorderThickness=0,0,0,2
      - BorderBrush=#F7C9A0
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=10
      - Background:=#206DA8C4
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

## 44. Anime Dock Style - Sky Meadow

**Category**: Frieren-Inspired Blues  
**Description**: Sky-blue bar with meadow-green accent line and leaf-dash indicators  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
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
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#8FD0F0" TintOpacity="0.9" FallbackColor="#8FD0F0" />
      - Padding=8,0,8,0
      - CornerRadius=0
      - BorderThickness=2,0,0,0
      - BorderBrush=#A5D18F
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid > Rectangle#BackgroundFill
    styles:
      - Visibility=Collapsed
  - target: Rectangle#BackgroundStroke
    styles:
      - Visibility=Collapsed
  - target: Taskbar.TaskListButtonPanel@CommonStates > Grid > Border#BackgroundElement, Taskbar.TaskListButtonPanel@CommonStates > Border#BackgroundElement
    styles:
      - CornerRadius=4
      - Margin=2,2,2,2
      - Background@InactivePointerOver=#256BB8DE
      - Background@ActiveNormal=#356BB8DE
      - Background@ActivePointerOver=#45A5D18F
      - Background@InactivePressed=#30A5D18F
      - Background@ActivePressed=#506BB8DE
      - Background@MultiWindowNormal=#186BB8DE
      - Background@MultiWindowPointerOver=#306BB8DE
      - Background@MultiWindowActive=#406BB8DE
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=1
      - RadiusY=1
      - Height=3
      - Width=12
      - Fill=#6BB8DE
      - Fill@ActiveRunningIndicator=#A5D18F
      - Width@ActiveRunningIndicator=18
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#8FD0F0" TintOpacity="0.9" FallbackColor="#8FD0F0" />
      - Margin=0
      - CornerRadius=8
      - BorderThickness=0
      - BorderBrush=#A5D18F
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=4
      - Background:=#206BB8DE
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

## 45. Anime Dock Style - Sky Starfall

**Category**: Frieren-Inspired Blues  
**Description**: Slim floating capsule with starlight gold border and circular plates  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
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
      - Margin={{$TrayInFrame?0:150}},0,{{$TrayInFrame?0:150}},{{$TrayInFrame?0:8}}
      - MinWidth={{$TrayInFrame?$DockOffset+DockRepeaterWidth-TrayInFrameWidth+16:skip()}}
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>DockContainerWidth
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:={{$TrayInFrame?skip():`<AcrylicBrush TintColor="#5A8FD6" TintOpacity="0.88" FallbackColor="#5A8FD6" />`}}
      - Padding={{$TrayInFrame?0:`8,0,8,0`}}
      - CornerRadius={{$TrayInFrame?0:24}}
      - BorderThickness={{$TrayInFrame?0:1}}
      - BorderBrush:={{$TrayInFrame?skip():`<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#3F6DB5" Offset="0"/><GradientStop Color="#F7E2A0" Offset="1"/></LinearGradientBrush>`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - ActualWidth=>DockRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton
    styles:
      - Margin={{$TrayInFrame?8+$DockOffset:skip()}},0,{{$TrayInFrame?-(8+$DockOffset):skip()}},{{$TrayInFrame?8:skip()}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`<AcrylicBrush TintColor="#5A8FD6" TintOpacity="0.88" FallbackColor="#5A8FD6" />`:skip()}}
      - Margin={{$TrayInFrame?$DockOffset:skip()}},0,{{$TrayInFrame?max(TrayInFrameWidth-16-$DockOffset,0):skip()}},{{$TrayInFrame?8:skip()}}
      - CornerRadius={{$TrayInFrame?24:skip()}}
      - BorderThickness={{$TrayInFrame?1:skip()}}
      - BorderBrush:={{$TrayInFrame?`<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#3F6DB5" Offset="0"/><GradientStop Color="#F7E2A0" Offset="1"/></LinearGradientBrush>`:skip()}}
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
      - CornerRadius=18
      - Margin=2,2,2,2
      - Background@InactivePointerOver=#253F6DB5
      - Background@ActiveNormal=#353F6DB5
      - Background@ActivePointerOver=#45F7E2A0
      - Background@InactivePressed=#30F7E2A0
      - Background@ActivePressed=#503F6DB5
      - Background@MultiWindowNormal=#183F6DB5
      - Background@MultiWindowPointerOver=#303F6DB5
      - Background@MultiWindowActive=#403F6DB5
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=3
      - RadiusY=3
      - Height=6
      - Width=6
      - Fill=#3F6DB5
      - Fill@ActiveRunningIndicator=#F7E2A0
      - Width@ActiveRunningIndicator=8
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#5A8FD6" TintOpacity="0.88" FallbackColor="#5A8FD6" />
      - Margin=-2,-4,-2,-4
      - CornerRadius=20
      - BorderThickness=1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#3F6DB5" Offset="0"/><GradientStop Color="#F7E2A0" Offset="1"/></LinearGradientBrush>
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=16
      - Background:=#203F6DB5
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

## 46. Anime Dock Style - Aurora Trail

**Category**: Seasons and Retro  
**Description**: Wide glass bar with soft aurora-gradient top border  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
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
      - Margin={{$TrayInFrame?0:30}},0,{{$TrayInFrame?0:30}},{{$TrayInFrame?0:6}}
      - MinWidth={{$TrayInFrame?$DockOffset+DockRepeaterWidth-TrayInFrameWidth+16:skip()}}
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>DockContainerWidth
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:={{$TrayInFrame?skip():`<AcrylicBrush TintColor="#63C3B8" TintOpacity="0.88" FallbackColor="#63C3B8" />`}}
      - Padding={{$TrayInFrame?0:`8,0,8,0`}}
      - CornerRadius={{$TrayInFrame?0:12}}
      - BorderThickness={{$TrayInFrame?0:`1,1.5,1,1`}}
      - BorderBrush:={{$TrayInFrame?skip():`<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#3E9C93" Offset="0"/><GradientStop Color="#D3DCF7" Offset="0.5"/><GradientStop Color="#3E9C93" Offset="1"/></LinearGradientBrush>`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - ActualWidth=>DockRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton
    styles:
      - Margin={{$TrayInFrame?8+$DockOffset:skip()}},0,{{$TrayInFrame?-(8+$DockOffset):skip()}},{{$TrayInFrame?6:skip()}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`<AcrylicBrush TintColor="#63C3B8" TintOpacity="0.88" FallbackColor="#63C3B8" />`:skip()}}
      - Margin={{$TrayInFrame?$DockOffset:skip()}},0,{{$TrayInFrame?max(TrayInFrameWidth-16-$DockOffset,0):skip()}},{{$TrayInFrame?6:skip()}}
      - CornerRadius={{$TrayInFrame?12:skip()}}
      - BorderThickness={{$TrayInFrame?`1,1.5,1,1`:skip()}}
      - BorderBrush:={{$TrayInFrame?`<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#3E9C93" Offset="0"/><GradientStop Color="#D3DCF7" Offset="0.5"/><GradientStop Color="#3E9C93" Offset="1"/></LinearGradientBrush>`:skip()}}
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
      - CornerRadius=8
      - Margin=2,2,2,2
      - Background@InactivePointerOver=#253E9C93
      - Background@ActiveNormal=#353E9C93
      - Background@ActivePointerOver=#45D3DCF7
      - Background@InactivePressed=#30D3DCF7
      - Background@ActivePressed=#503E9C93
      - Background@MultiWindowNormal=#183E9C93
      - Background@MultiWindowPointerOver=#303E9C93
      - Background@MultiWindowActive=#403E9C93
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=1.5
      - RadiusY=1.5
      - Height=3
      - Width=16
      - Fill=#3E9C93
      - Fill@ActiveRunningIndicator=#D3DCF7
      - Width@ActiveRunningIndicator=24
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#63C3B8" TintOpacity="0.88" FallbackColor="#63C3B8" />
      - Margin=-2,-4,-2,-4
      - CornerRadius=12
      - BorderThickness=1,1.5,1,1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#3E9C93" Offset="0"/><GradientStop Color="#D3DCF7" Offset="0.5"/><GradientStop Color="#3E9C93" Offset="1"/></LinearGradientBrush>
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=10
      - Background:=#203E9C93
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

## 47. Anime Dock Style - Heroic Dawn

**Category**: Anime-Inspired Moods  
**Description**: Chunky color-block segments with two-tone crimson and azure border  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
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
      - Margin={{$TrayInFrame?0:40}},0,{{$TrayInFrame?0:40}},{{$TrayInFrame?0:6}}
      - MinWidth={{$TrayInFrame?$DockOffset+DockRepeaterWidth-TrayInFrameWidth+16:skip()}}
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>DockContainerWidth
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:={{$TrayInFrame?skip():`<AcrylicBrush TintColor="#EE7B86" TintOpacity="0.9" FallbackColor="#EE7B86" />`}}
      - Padding={{$TrayInFrame?0:`8,0,8,0`}}
      - CornerRadius={{$TrayInFrame?0:10}}
      - BorderThickness={{$TrayInFrame?0:1.5}}
      - BorderBrush:={{$TrayInFrame?skip():`<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#C9505E" Offset="0"/><GradientStop Color="#C9505E" Offset="0.5"/><GradientStop Color="#7DB2F2" Offset="0.501"/><GradientStop Color="#7DB2F2" Offset="1"/></LinearGradientBrush>`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - ActualWidth=>DockRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton
    styles:
      - Margin={{$TrayInFrame?8+$DockOffset:skip()}},0,{{$TrayInFrame?-(8+$DockOffset):skip()}},{{$TrayInFrame?6:skip()}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`<AcrylicBrush TintColor="#EE7B86" TintOpacity="0.9" FallbackColor="#EE7B86" />`:skip()}}
      - Margin={{$TrayInFrame?$DockOffset:skip()}},0,{{$TrayInFrame?max(TrayInFrameWidth-16-$DockOffset,0):skip()}},{{$TrayInFrame?6:skip()}}
      - CornerRadius={{$TrayInFrame?10:skip()}}
      - BorderThickness={{$TrayInFrame?1.5:skip()}}
      - BorderBrush:={{$TrayInFrame?`<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#C9505E" Offset="0"/><GradientStop Color="#C9505E" Offset="0.5"/><GradientStop Color="#7DB2F2" Offset="0.501"/><GradientStop Color="#7DB2F2" Offset="1"/></LinearGradientBrush>`:skip()}}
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
      - CornerRadius=8
      - Margin=3,2,3,2
      - Background@InactivePointerOver=#25C9505E
      - Background@ActiveNormal=#35C9505E
      - Background@ActivePointerOver=#457DB2F2
      - Background@InactivePressed=#307DB2F2
      - Background@ActivePressed=#50C9505E
      - Background@MultiWindowNormal=#18C9505E
      - Background@MultiWindowPointerOver=#30C9505E
      - Background@MultiWindowActive=#40C9505E
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=2
      - RadiusY=2
      - Height=4
      - Width=14
      - Fill=#C9505E
      - Fill@ActiveRunningIndicator=#7DB2F2
      - Width@ActiveRunningIndicator=20
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#EE7B86" TintOpacity="0.9" FallbackColor="#EE7B86" />
      - Margin=-2,-4,-2,-4
      - CornerRadius=10
      - BorderThickness=1.5
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#C9505E" Offset="0"/><GradientStop Color="#C9505E" Offset="0.5"/><GradientStop Color="#7DB2F2" Offset="0.501"/><GradientStop Color="#7DB2F2" Offset="1"/></LinearGradientBrush>
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=8
      - Background:=#20C9505E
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

## 48. Anime Dock Style - Quiet Bloom

**Category**: Seasons and Retro  
**Description**: Floating dock with alternating petal-shaped radii  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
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
      - Margin={{$TrayInFrame?0:140}},0,{{$TrayInFrame?0:140}},{{$TrayInFrame?0:8}}
      - MinWidth={{$TrayInFrame?$DockOffset+DockRepeaterWidth-TrayInFrameWidth+16:skip()}}
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>DockContainerWidth
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:={{$TrayInFrame?skip():`<AcrylicBrush TintColor="#B8D8C8" TintOpacity="0.9" FallbackColor="#B8D8C8" />`}}
      - Padding={{$TrayInFrame?0:`8,0,8,0`}}
      - CornerRadius={{$TrayInFrame?0:`24,8,24,8`}}
      - BorderThickness={{$TrayInFrame?0:1}}
      - BorderBrush={{$TrayInFrame?skip():`#8FB8A8`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - ActualWidth=>DockRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton
    styles:
      - Margin={{$TrayInFrame?8+$DockOffset:skip()}},0,{{$TrayInFrame?-(8+$DockOffset):skip()}},{{$TrayInFrame?8:skip()}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`<AcrylicBrush TintColor="#B8D8C8" TintOpacity="0.9" FallbackColor="#B8D8C8" />`:skip()}}
      - Margin={{$TrayInFrame?$DockOffset:skip()}},0,{{$TrayInFrame?max(TrayInFrameWidth-16-$DockOffset,0):skip()}},{{$TrayInFrame?8:skip()}}
      - CornerRadius={{$TrayInFrame?`24,8,24,8`:skip()}}
      - BorderThickness={{$TrayInFrame?1:skip()}}
      - BorderBrush={{$TrayInFrame?`#8FB8A8`:skip()}}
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
      - CornerRadius=14,5,14,5
      - Margin=3,2,3,2
      - Background@InactivePointerOver=#258FB8A8
      - Background@ActiveNormal=#358FB8A8
      - Background@ActivePointerOver=#45F0B8C0
      - Background@InactivePressed=#30F0B8C0
      - Background@ActivePressed=#508FB8A8
      - Background@MultiWindowNormal=#188FB8A8
      - Background@MultiWindowPointerOver=#308FB8A8
      - Background@MultiWindowActive=#408FB8A8
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=2
      - RadiusY=2
      - Height=4
      - Width=12
      - Fill=#8FB8A8
      - Fill@ActiveRunningIndicator=#F0B8C0
      - Width@ActiveRunningIndicator=18
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#B8D8C8" TintOpacity="0.9" FallbackColor="#B8D8C8" />
      - Margin=-2,-4,-2,-4
      - CornerRadius=20,6,20,6
      - BorderThickness=1
      - BorderBrush=#8FB8A8
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=16,5,16,5
      - Background:=#208FB8A8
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

## 49. Anime Dock Style - April Melody

**Category**: Anime-Inspired Moods  
**Description**: Slim blush capsule with piano-key dividers  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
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
      - Margin={{$TrayInFrame?0:50}},0,{{$TrayInFrame?0:50}},{{$TrayInFrame?0:6}}
      - MinWidth={{$TrayInFrame?$DockOffset+DockRepeaterWidth-TrayInFrameWidth+16:skip()}}
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>DockContainerWidth
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:={{$TrayInFrame?skip():`<AcrylicBrush TintColor="#F0B6CD" TintOpacity="0.9" FallbackColor="#F0B6CD" />`}}
      - Padding={{$TrayInFrame?0:`8,0,8,0`}}
      - CornerRadius={{$TrayInFrame?0:22}}
      - BorderThickness={{$TrayInFrame?0:1}}
      - BorderBrush:={{$TrayInFrame?skip():`<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#A6CCF2" Offset="0"/><GradientStop Color="#C98BA8" Offset="0.5"/><GradientStop Color="#A6CCF2" Offset="1"/></LinearGradientBrush>`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - ActualWidth=>DockRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton
    styles:
      - Margin={{$TrayInFrame?8+$DockOffset:skip()}},0,{{$TrayInFrame?-(8+$DockOffset):skip()}},{{$TrayInFrame?6:skip()}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`<AcrylicBrush TintColor="#F0B6CD" TintOpacity="0.9" FallbackColor="#F0B6CD" />`:skip()}}
      - Margin={{$TrayInFrame?$DockOffset:skip()}},0,{{$TrayInFrame?max(TrayInFrameWidth-16-$DockOffset,0):skip()}},{{$TrayInFrame?6:skip()}}
      - CornerRadius={{$TrayInFrame?22:skip()}}
      - BorderThickness={{$TrayInFrame?1:skip()}}
      - BorderBrush:={{$TrayInFrame?`<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#A6CCF2" Offset="0"/><GradientStop Color="#C98BA8" Offset="0.5"/><GradientStop Color="#A6CCF2" Offset="1"/></LinearGradientBrush>`:skip()}}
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
      - CornerRadius=2
      - Margin=0,4,0,4
      - BorderThickness=1,0,1,0
      - BorderBrush=#A6CCF2
      - Background@InactivePointerOver=#25C98BA8
      - Background@ActiveNormal=#35C98BA8
      - Background@ActivePointerOver=#45A6CCF2
      - Background@InactivePressed=#30A6CCF2
      - Background@ActivePressed=#50C98BA8
      - Background@MultiWindowNormal=#18C98BA8
      - Background@MultiWindowPointerOver=#30C98BA8
      - Background@MultiWindowActive=#40C98BA8
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=1.5
      - RadiusY=1.5
      - Height=3
      - Width=14
      - Fill=#C98BA8
      - Fill@ActiveRunningIndicator=#A6CCF2
      - Width@ActiveRunningIndicator=20
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<AcrylicBrush TintColor="#F0B6CD" TintOpacity="0.9" FallbackColor="#F0B6CD" />
      - Margin=-2,-4,-2,-4
      - CornerRadius=20
      - BorderThickness=1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#A6CCF2" Offset="0"/><GradientStop Color="#C98BA8" Offset="0.5"/><GradientStop Color="#A6CCF2" Offset="1"/></LinearGradientBrush>
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=18
      - Background:=#20C98BA8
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

## 50. Anime Dock Style - Seaside Dusk

**Category**: Seasons and Retro  
**Description**: Gently curved floating dock with soft horizon gradient  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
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
      - Margin={{$TrayInFrame?0:160}},0,{{$TrayInFrame?0:160}},{{$TrayInFrame?0:8}}
      - MinWidth={{$TrayInFrame?$DockOffset+DockRepeaterWidth-TrayInFrameWidth+16:skip()}}
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>DockContainerWidth
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:={{$TrayInFrame?skip():`<LinearGradientBrush StartPoint="0.5,0" EndPoint="0.5,1"><GradientStop Color="#F1B9A6" Offset="0"/><GradientStop Color="#F08F9E" Offset="0.55"/><GradientStop Color="#6F8FC7" Offset="1"/></LinearGradientBrush>`}}
      - Padding={{$TrayInFrame?0:`8,0,8,0`}}
      - CornerRadius={{$TrayInFrame?0:`24,14,24,14`}}
      - BorderThickness={{$TrayInFrame?0:1}}
      - BorderBrush:={{$TrayInFrame?skip():`<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#F08F9E" Offset="0"/><GradientStop Color="#F1B9A6" Offset="0.5"/><GradientStop Color="#6F8FC7" Offset="1"/></LinearGradientBrush>`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - ActualWidth=>DockRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton
    styles:
      - Margin={{$TrayInFrame?8+$DockOffset:skip()}},0,{{$TrayInFrame?-(8+$DockOffset):skip()}},{{$TrayInFrame?8:skip()}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`<LinearGradientBrush StartPoint="0.5,0" EndPoint="0.5,1"><GradientStop Color="#F1B9A6" Offset="0"/><GradientStop Color="#F08F9E" Offset="0.55"/><GradientStop Color="#6F8FC7" Offset="1"/></LinearGradientBrush>`:skip()}}
      - Margin={{$TrayInFrame?$DockOffset:skip()}},0,{{$TrayInFrame?max(TrayInFrameWidth-16-$DockOffset,0):skip()}},{{$TrayInFrame?8:skip()}}
      - CornerRadius={{$TrayInFrame?`24,14,24,14`:skip()}}
      - BorderThickness={{$TrayInFrame?1:skip()}}
      - BorderBrush:={{$TrayInFrame?`<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#F08F9E" Offset="0"/><GradientStop Color="#F1B9A6" Offset="0.5"/><GradientStop Color="#6F8FC7" Offset="1"/></LinearGradientBrush>`:skip()}}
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
      - CornerRadius=10
      - Margin=3,2,3,2
      - Background@InactivePointerOver=#256F8FC7
      - Background@ActiveNormal=#356F8FC7
      - Background@ActivePointerOver=#45F08F9E
      - Background@InactivePressed=#30F08F9E
      - Background@ActivePressed=#506F8FC7
      - Background@MultiWindowNormal=#186F8FC7
      - Background@MultiWindowPointerOver=#306F8FC7
      - Background@MultiWindowActive=#406F8FC7
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=2
      - RadiusY=2
      - Height=4
      - Width=14
      - Fill=#6F8FC7
      - Fill@ActiveRunningIndicator=#F08F9E
      - Width@ActiveRunningIndicator=22
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<LinearGradientBrush StartPoint="0.5,0" EndPoint="0.5,1"><GradientStop Color="#F1B9A6" Offset="0"/><GradientStop Color="#F08F9E" Offset="0.55"/><GradientStop Color="#6F8FC7" Offset="1"/></LinearGradientBrush>
      - Margin=-2,-4,-2,-4
      - CornerRadius=18,18,8,8
      - BorderThickness=1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#F08F9E" Offset="0"/><GradientStop Color="#F1B9A6" Offset="0.5"/><GradientStop Color="#6F8FC7" Offset="1"/></LinearGradientBrush>
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=14
      - Background:=#206F8FC7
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

## 51. Anime Dock Style - MHA Plus Ultra

**Category**: Gradient Collection  
**Description**: Slanted dock with uneven corners and a soft red, gold and sky-blue gradient  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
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
      - Margin={{$TrayInFrame?0:140}},0,{{$TrayInFrame?0:140}},{{$TrayInFrame?0:8}}
      - MinWidth={{$TrayInFrame?$DockOffset+DockRepeaterWidth-TrayInFrameWidth+16:skip()}}
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>DockContainerWidth
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:={{$TrayInFrame?skip():`<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#FF8A80" Offset="0"/><GradientStop Color="#FFD36E" Offset="0.5"/><GradientStop Color="#8EC9FF" Offset="1"/></LinearGradientBrush>`}}
      - Padding={{$TrayInFrame?0:`8,0,8,0`}}
      - CornerRadius={{$TrayInFrame?0:`22,3,22,3`}}
      - BorderThickness={{$TrayInFrame?0:1.5}}
      - BorderBrush={{$TrayInFrame?skip():`#CCFFFFFF`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - ActualWidth=>DockRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton
    styles:
      - Margin={{$TrayInFrame?8+$DockOffset:skip()}},0,{{$TrayInFrame?-(8+$DockOffset):skip()}},{{$TrayInFrame?8:skip()}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#FF8A80" Offset="0"/><GradientStop Color="#FFD36E" Offset="0.5"/><GradientStop Color="#8EC9FF" Offset="1"/></LinearGradientBrush>`:skip()}}
      - Margin={{$TrayInFrame?$DockOffset:skip()}},0,{{$TrayInFrame?max(TrayInFrameWidth-16-$DockOffset,0):skip()}},{{$TrayInFrame?8:skip()}}
      - CornerRadius={{$TrayInFrame?`22,3,22,3`:skip()}}
      - BorderThickness={{$TrayInFrame?1.5:skip()}}
      - BorderBrush={{$TrayInFrame?`#CCFFFFFF`:skip()}}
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
      - CornerRadius=10
      - Margin=3,2,3,2
      - Background@InactivePointerOver=#258EC9FF
      - Background@ActiveNormal=#358EC9FF
      - Background@ActivePointerOver=#45FFFFFF
      - Background@InactivePressed=#30FFFFFF
      - Background@ActivePressed=#508EC9FF
      - Background@MultiWindowNormal=#188EC9FF
      - Background@MultiWindowPointerOver=#308EC9FF
      - Background@MultiWindowActive=#408EC9FF
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=2
      - RadiusY=2
      - Height=4
      - Width=14
      - Fill=#FF8A80
      - Fill@ActiveRunningIndicator=#FFFFFF
      - Width@ActiveRunningIndicator=22
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#FF8A80" Offset="0"/><GradientStop Color="#FFD36E" Offset="0.5"/><GradientStop Color="#8EC9FF" Offset="1"/></LinearGradientBrush>
      - Margin=-2,-4,-2,-4
      - CornerRadius=16,3,16,3
      - BorderThickness=1.5
      - BorderBrush=#CCFFFFFF
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=14
      - Background:=#208EC9FF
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

## 52. Anime Dock Style - Azure Reverie

**Category**: Gradient Collection  
**Description**: Long capsule with a thin white inner border and a sky-blue, periwinkle and mint gradient  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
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
      - Margin={{$TrayInFrame?0:120}},0,{{$TrayInFrame?0:120}},{{$TrayInFrame?0:8}}
      - MinWidth={{$TrayInFrame?$DockOffset+DockRepeaterWidth-TrayInFrameWidth+16:skip()}}
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>DockContainerWidth
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:={{$TrayInFrame?skip():`<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#6EC6FF" Offset="0"/><GradientStop Color="#9FA8FF" Offset="0.5"/><GradientStop Color="#A8F0E0" Offset="1"/></LinearGradientBrush>`}}
      - Padding={{$TrayInFrame?0:`8,0,8,0`}}
      - CornerRadius={{$TrayInFrame?0:25}}
      - BorderThickness={{$TrayInFrame?0:1}}
      - BorderBrush={{$TrayInFrame?skip():`#CCFFFFFF`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - ActualWidth=>DockRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton
    styles:
      - Margin={{$TrayInFrame?8+$DockOffset:skip()}},0,{{$TrayInFrame?-(8+$DockOffset):skip()}},{{$TrayInFrame?8:skip()}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#6EC6FF" Offset="0"/><GradientStop Color="#9FA8FF" Offset="0.5"/><GradientStop Color="#A8F0E0" Offset="1"/></LinearGradientBrush>`:skip()}}
      - Margin={{$TrayInFrame?$DockOffset:skip()}},0,{{$TrayInFrame?max(TrayInFrameWidth-16-$DockOffset,0):skip()}},{{$TrayInFrame?8:skip()}}
      - CornerRadius={{$TrayInFrame?25:skip()}}
      - BorderThickness={{$TrayInFrame?1:skip()}}
      - BorderBrush={{$TrayInFrame?`#CCFFFFFF`:skip()}}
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
      - CornerRadius=10
      - Margin=3,2,3,2
      - Background@InactivePointerOver=#256EC6FF
      - Background@ActiveNormal=#356EC6FF
      - Background@ActivePointerOver=#45FFFFFF
      - Background@InactivePressed=#30FFFFFF
      - Background@ActivePressed=#506EC6FF
      - Background@MultiWindowNormal=#186EC6FF
      - Background@MultiWindowPointerOver=#306EC6FF
      - Background@MultiWindowActive=#406EC6FF
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=2
      - RadiusY=2
      - Height=4
      - Width=14
      - Fill=#9FA8FF
      - Fill@ActiveRunningIndicator=#FFFFFF
      - Width@ActiveRunningIndicator=22
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#6EC6FF" Offset="0"/><GradientStop Color="#9FA8FF" Offset="0.5"/><GradientStop Color="#A8F0E0" Offset="1"/></LinearGradientBrush>
      - Margin=-2,-4,-2,-4
      - CornerRadius=18
      - BorderThickness=1
      - BorderBrush=#CCFFFFFF
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=14
      - Background:=#206EC6FF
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

## 53. Anime Dock Style - Your Name Comet Sunset

**Category**: Gradient Collection  
**Description**: Wide arch with a peach, magenta and twilight-blue gradient  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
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
      - Margin={{$TrayInFrame?0:130}},0,{{$TrayInFrame?0:130}},{{$TrayInFrame?0:8}}
      - MinWidth={{$TrayInFrame?$DockOffset+DockRepeaterWidth-TrayInFrameWidth+16:skip()}}
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>DockContainerWidth
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:={{$TrayInFrame?skip():`<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#FFB88C" Offset="0"/><GradientStop Color="#E86FA8" Offset="0.5"/><GradientStop Color="#6C7CE0" Offset="1"/></LinearGradientBrush>`}}
      - Padding={{$TrayInFrame?0:`8,0,8,0`}}
      - CornerRadius={{$TrayInFrame?0:`26,26,4,4`}}
      - BorderThickness={{$TrayInFrame?0:1}}
      - BorderBrush={{$TrayInFrame?skip():`#99FFFFFF`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - ActualWidth=>DockRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton
    styles:
      - Margin={{$TrayInFrame?8+$DockOffset:skip()}},0,{{$TrayInFrame?-(8+$DockOffset):skip()}},{{$TrayInFrame?8:skip()}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#FFB88C" Offset="0"/><GradientStop Color="#E86FA8" Offset="0.5"/><GradientStop Color="#6C7CE0" Offset="1"/></LinearGradientBrush>`:skip()}}
      - Margin={{$TrayInFrame?$DockOffset:skip()}},0,{{$TrayInFrame?max(TrayInFrameWidth-16-$DockOffset,0):skip()}},{{$TrayInFrame?8:skip()}}
      - CornerRadius={{$TrayInFrame?`26,26,4,4`:skip()}}
      - BorderThickness={{$TrayInFrame?1:skip()}}
      - BorderBrush={{$TrayInFrame?`#99FFFFFF`:skip()}}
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
      - CornerRadius=10
      - Margin=3,2,3,2
      - Background@InactivePointerOver=#256C7CE0
      - Background@ActiveNormal=#356C7CE0
      - Background@ActivePointerOver=#45FFD6EB
      - Background@InactivePressed=#30FFD6EB
      - Background@ActivePressed=#506C7CE0
      - Background@MultiWindowNormal=#186C7CE0
      - Background@MultiWindowPointerOver=#306C7CE0
      - Background@MultiWindowActive=#406C7CE0
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=2
      - RadiusY=2
      - Height=4
      - Width=14
      - Fill=#E86FA8
      - Fill@ActiveRunningIndicator=#FFD6EB
      - Width@ActiveRunningIndicator=22
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#FFB88C" Offset="0"/><GradientStop Color="#E86FA8" Offset="0.5"/><GradientStop Color="#6C7CE0" Offset="1"/></LinearGradientBrush>
      - Margin=-2,-4,-2,-4
      - CornerRadius=16,16,4,4
      - BorderThickness=1
      - BorderBrush=#99FFFFFF
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=14
      - Background:=#206C7CE0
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

## 54. Anime Dock Style - Violet Evergarden

**Category**: Gradient Collection  
**Description**: Slim pill with a gold border and a lavender, pink and gold gradient  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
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
      - Margin={{$TrayInFrame?0:170}},0,{{$TrayInFrame?0:170}},{{$TrayInFrame?0:6}}
      - MinWidth={{$TrayInFrame?$DockOffset+DockRepeaterWidth-TrayInFrameWidth+16:skip()}}
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>DockContainerWidth
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:={{$TrayInFrame?skip():`<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#C9B3FF" Offset="0"/><GradientStop Color="#FFC2E2" Offset="0.5"/><GradientStop Color="#FFE3A3" Offset="1"/></LinearGradientBrush>`}}
      - Padding={{$TrayInFrame?0:`8,0,8,0`}}
      - CornerRadius={{$TrayInFrame?0:19}}
      - BorderThickness={{$TrayInFrame?0:1}}
      - BorderBrush={{$TrayInFrame?skip():`#E8C46A`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - ActualWidth=>DockRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton
    styles:
      - Margin={{$TrayInFrame?8+$DockOffset:skip()}},0,{{$TrayInFrame?-(8+$DockOffset):skip()}},{{$TrayInFrame?6:skip()}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#C9B3FF" Offset="0"/><GradientStop Color="#FFC2E2" Offset="0.5"/><GradientStop Color="#FFE3A3" Offset="1"/></LinearGradientBrush>`:skip()}}
      - Margin={{$TrayInFrame?$DockOffset:skip()}},0,{{$TrayInFrame?max(TrayInFrameWidth-16-$DockOffset,0):skip()}},{{$TrayInFrame?6:skip()}}
      - CornerRadius={{$TrayInFrame?19:skip()}}
      - BorderThickness={{$TrayInFrame?1:skip()}}
      - BorderBrush={{$TrayInFrame?`#E8C46A`:skip()}}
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
      - CornerRadius=10
      - Margin=3,2,3,2
      - Background@InactivePointerOver=#25C9B3FF
      - Background@ActiveNormal=#35C9B3FF
      - Background@ActivePointerOver=#45FFFFFF
      - Background@InactivePressed=#30FFFFFF
      - Background@ActivePressed=#50C9B3FF
      - Background@MultiWindowNormal=#18C9B3FF
      - Background@MultiWindowPointerOver=#30C9B3FF
      - Background@MultiWindowActive=#40C9B3FF
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=2
      - RadiusY=2
      - Height=4
      - Width=14
      - Fill=#E8C46A
      - Fill@ActiveRunningIndicator=#FFFFFF
      - Width@ActiveRunningIndicator=22
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#C9B3FF" Offset="0"/><GradientStop Color="#FFC2E2" Offset="0.5"/><GradientStop Color="#FFE3A3" Offset="1"/></LinearGradientBrush>
      - Margin=-2,-4,-2,-4
      - CornerRadius=15
      - BorderThickness=1
      - BorderBrush=#E8C46A
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=14
      - Background:=#20C9B3FF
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

## 55. Anime Dock Style - Toradora Tiger Sky

**Category**: Gradient Collection  
**Description**: Rounded rectangle with an orange, cream and sky-blue gradient  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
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
      - Margin={{$TrayInFrame?0:130}},0,{{$TrayInFrame?0:130}},{{$TrayInFrame?0:8}}
      - MinWidth={{$TrayInFrame?$DockOffset+DockRepeaterWidth-TrayInFrameWidth+16:skip()}}
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>DockContainerWidth
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:={{$TrayInFrame?skip():`<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#FFB36B" Offset="0"/><GradientStop Color="#FFF1D6" Offset="0.5"/><GradientStop Color="#8FD3FF" Offset="1"/></LinearGradientBrush>`}}
      - Padding={{$TrayInFrame?0:`8,0,8,0`}}
      - CornerRadius={{$TrayInFrame?0:11}}
      - BorderThickness={{$TrayInFrame?0:1}}
      - BorderBrush={{$TrayInFrame?skip():`#FFFFFF`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - ActualWidth=>DockRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton
    styles:
      - Margin={{$TrayInFrame?8+$DockOffset:skip()}},0,{{$TrayInFrame?-(8+$DockOffset):skip()}},{{$TrayInFrame?8:skip()}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#FFB36B" Offset="0"/><GradientStop Color="#FFF1D6" Offset="0.5"/><GradientStop Color="#8FD3FF" Offset="1"/></LinearGradientBrush>`:skip()}}
      - Margin={{$TrayInFrame?$DockOffset:skip()}},0,{{$TrayInFrame?max(TrayInFrameWidth-16-$DockOffset,0):skip()}},{{$TrayInFrame?8:skip()}}
      - CornerRadius={{$TrayInFrame?11:skip()}}
      - BorderThickness={{$TrayInFrame?1:skip()}}
      - BorderBrush={{$TrayInFrame?`#FFFFFF`:skip()}}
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
      - CornerRadius=10
      - Margin=3,2,3,2
      - Background@InactivePointerOver=#258FD3FF
      - Background@ActiveNormal=#358FD3FF
      - Background@ActivePointerOver=#45FFFFFF
      - Background@InactivePressed=#30FFFFFF
      - Background@ActivePressed=#508FD3FF
      - Background@MultiWindowNormal=#188FD3FF
      - Background@MultiWindowPointerOver=#308FD3FF
      - Background@MultiWindowActive=#408FD3FF
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=2
      - RadiusY=2
      - Height=4
      - Width=14
      - Fill=#FFB36B
      - Fill@ActiveRunningIndicator=#FFFFFF
      - Width@ActiveRunningIndicator=22
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#FFB36B" Offset="0"/><GradientStop Color="#FFF1D6" Offset="0.5"/><GradientStop Color="#8FD3FF" Offset="1"/></LinearGradientBrush>
      - Margin=-2,-4,-2,-4
      - CornerRadius=9
      - BorderThickness=1
      - BorderBrush=#FFFFFF
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=14
      - Background:=#208FD3FF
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

## 56. Anime Dock Style - Kaguya Council Rose

**Category**: Gradient Collection  
**Description**: Sharp-cornered badge with a crisp gold border and a rose, white and gold gradient  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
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
      - Margin={{$TrayInFrame?0:140}},0,{{$TrayInFrame?0:140}},{{$TrayInFrame?0:8}}
      - MinWidth={{$TrayInFrame?$DockOffset+DockRepeaterWidth-TrayInFrameWidth+16:skip()}}
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>DockContainerWidth
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:={{$TrayInFrame?skip():`<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#FF7A8A" Offset="0"/><GradientStop Color="#FFF4F4" Offset="0.5"/><GradientStop Color="#FFD27A" Offset="1"/></LinearGradientBrush>`}}
      - Padding={{$TrayInFrame?0:`8,0,8,0`}}
      - CornerRadius={{$TrayInFrame?0:5}}
      - BorderThickness={{$TrayInFrame?0:2}}
      - BorderBrush={{$TrayInFrame?skip():`#FFD27A`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - ActualWidth=>DockRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton
    styles:
      - Margin={{$TrayInFrame?8+$DockOffset:skip()}},0,{{$TrayInFrame?-(8+$DockOffset):skip()}},{{$TrayInFrame?8:skip()}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#FF7A8A" Offset="0"/><GradientStop Color="#FFF4F4" Offset="0.5"/><GradientStop Color="#FFD27A" Offset="1"/></LinearGradientBrush>`:skip()}}
      - Margin={{$TrayInFrame?$DockOffset:skip()}},0,{{$TrayInFrame?max(TrayInFrameWidth-16-$DockOffset,0):skip()}},{{$TrayInFrame?8:skip()}}
      - CornerRadius={{$TrayInFrame?5:skip()}}
      - BorderThickness={{$TrayInFrame?2:skip()}}
      - BorderBrush={{$TrayInFrame?`#FFD27A`:skip()}}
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
      - CornerRadius=10
      - Margin=3,2,3,2
      - Background@InactivePointerOver=#25FF7A8A
      - Background@ActiveNormal=#35FF7A8A
      - Background@ActivePointerOver=#45FFD27A
      - Background@InactivePressed=#30FFD27A
      - Background@ActivePressed=#50FF7A8A
      - Background@MultiWindowNormal=#18FF7A8A
      - Background@MultiWindowPointerOver=#30FF7A8A
      - Background@MultiWindowActive=#40FF7A8A
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=2
      - RadiusY=2
      - Height=4
      - Width=14
      - Fill=#FF7A8A
      - Fill@ActiveRunningIndicator=#FFD27A
      - Width@ActiveRunningIndicator=22
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#FF7A8A" Offset="0"/><GradientStop Color="#FFF4F4" Offset="0.5"/><GradientStop Color="#FFD27A" Offset="1"/></LinearGradientBrush>
      - Margin=-2,-4,-2,-4
      - CornerRadius=5
      - BorderThickness=2
      - BorderBrush=#FFD27A
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=14
      - Background:=#20FF7A8A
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

## 57. Anime Dock Style - Edgerunners Neon Rain

**Category**: Gradient Collection  
**Description**: Slanted parallelogram-style dock with a cyan, magenta and yellow gradient  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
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
      - Margin={{$TrayInFrame?0:120}},0,{{$TrayInFrame?0:120}},{{$TrayInFrame?0:8}}
      - MinWidth={{$TrayInFrame?$DockOffset+DockRepeaterWidth-TrayInFrameWidth+16:skip()}}
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>DockContainerWidth
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:={{$TrayInFrame?skip():`<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#7DF3FF" Offset="0"/><GradientStop Color="#FF7AD9" Offset="0.5"/><GradientStop Color="#FFF27A" Offset="1"/></LinearGradientBrush>`}}
      - Padding={{$TrayInFrame?0:`8,0,8,0`}}
      - CornerRadius={{$TrayInFrame?0:`26,2,26,2`}}
      - BorderThickness={{$TrayInFrame?0:1.5}}
      - BorderBrush={{$TrayInFrame?skip():`#7DF3FF`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - ActualWidth=>DockRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton
    styles:
      - Margin={{$TrayInFrame?8+$DockOffset:skip()}},0,{{$TrayInFrame?-(8+$DockOffset):skip()}},{{$TrayInFrame?8:skip()}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#7DF3FF" Offset="0"/><GradientStop Color="#FF7AD9" Offset="0.5"/><GradientStop Color="#FFF27A" Offset="1"/></LinearGradientBrush>`:skip()}}
      - Margin={{$TrayInFrame?$DockOffset:skip()}},0,{{$TrayInFrame?max(TrayInFrameWidth-16-$DockOffset,0):skip()}},{{$TrayInFrame?8:skip()}}
      - CornerRadius={{$TrayInFrame?`26,2,26,2`:skip()}}
      - BorderThickness={{$TrayInFrame?1.5:skip()}}
      - BorderBrush={{$TrayInFrame?`#7DF3FF`:skip()}}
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
      - CornerRadius=10
      - Margin=3,2,3,2
      - Background@InactivePointerOver=#25FF7AD9
      - Background@ActiveNormal=#35FF7AD9
      - Background@ActivePointerOver=#45FFF27A
      - Background@InactivePressed=#30FFF27A
      - Background@ActivePressed=#50FF7AD9
      - Background@MultiWindowNormal=#18FF7AD9
      - Background@MultiWindowPointerOver=#30FF7AD9
      - Background@MultiWindowActive=#40FF7AD9
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=2
      - RadiusY=2
      - Height=4
      - Width=14
      - Fill=#7DF3FF
      - Fill@ActiveRunningIndicator=#FFF27A
      - Width@ActiveRunningIndicator=22
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#7DF3FF" Offset="0"/><GradientStop Color="#FF7AD9" Offset="0.5"/><GradientStop Color="#FFF27A" Offset="1"/></LinearGradientBrush>
      - Margin=-2,-4,-2,-4
      - CornerRadius=18,2,18,2
      - BorderThickness=1.5
      - BorderBrush=#7DF3FF
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=14
      - Background:=#20FF7AD9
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

## 58. Anime Dock Style - Natsume Moss Lantern

**Category**: Gradient Collection  
**Description**: Leaf-shaped dock with one pointed corner and a mint, moss and lantern-yellow gradient  
**Credit**: Theme created by Ahmed Shaikh ([Fusionforge19](https://github.com/Fusionforge19))

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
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
      - Margin={{$TrayInFrame?0:150}},0,{{$TrayInFrame?0:150}},{{$TrayInFrame?0:8}}
      - MinWidth={{$TrayInFrame?$DockOffset+DockRepeaterWidth-TrayInFrameWidth+16:skip()}}
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>DockContainerWidth
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Background:={{$TrayInFrame?skip():`<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#B8F0C8" Offset="0"/><GradientStop Color="#8CCB9B" Offset="0.5"/><GradientStop Color="#FFE9A0" Offset="1"/></LinearGradientBrush>`}}
      - Padding={{$TrayInFrame?0:`8,0,8,0`}}
      - CornerRadius={{$TrayInFrame?0:`2,22,22,22`}}
      - BorderThickness={{$TrayInFrame?0:1}}
      - BorderBrush={{$TrayInFrame?skip():`#8CCB9B`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - ActualWidth=>DockRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton
    styles:
      - Margin={{$TrayInFrame?8+$DockOffset:skip()}},0,{{$TrayInFrame?-(8+$DockOffset):skip()}},{{$TrayInFrame?8:skip()}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Background:={{$TrayInFrame?`<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#B8F0C8" Offset="0"/><GradientStop Color="#8CCB9B" Offset="0.5"/><GradientStop Color="#FFE9A0" Offset="1"/></LinearGradientBrush>`:skip()}}
      - Margin={{$TrayInFrame?$DockOffset:skip()}},0,{{$TrayInFrame?max(TrayInFrameWidth-16-$DockOffset,0):skip()}},{{$TrayInFrame?8:skip()}}
      - CornerRadius={{$TrayInFrame?`2,22,22,22`:skip()}}
      - BorderThickness={{$TrayInFrame?1:skip()}}
      - BorderBrush={{$TrayInFrame?`#8CCB9B`:skip()}}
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
      - CornerRadius=10
      - Margin=3,2,3,2
      - Background@InactivePointerOver=#258CCB9B
      - Background@ActiveNormal=#358CCB9B
      - Background@ActivePointerOver=#45FFFFFF
      - Background@InactivePressed=#30FFFFFF
      - Background@ActivePressed=#508CCB9B
      - Background@MultiWindowNormal=#188CCB9B
      - Background@MultiWindowPointerOver=#308CCB9B
      - Background@MultiWindowActive=#408CCB9B
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - RadiusX=2
      - RadiusY=2
      - Height=4
      - Width=14
      - Fill=#FFE9A0
      - Fill@ActiveRunningIndicator=#FFFFFF
      - Width@ActiveRunningIndicator=22
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#B8F0C8" Offset="0"/><GradientStop Color="#8CCB9B" Offset="0.5"/><GradientStop Color="#FFE9A0" Offset="1"/></LinearGradientBrush>
      - Margin=-2,-4,-2,-4
      - CornerRadius=2,16,16,16
      - BorderThickness=1
      - BorderBrush=#8CCB9B
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, SearchUx.SearchUI.SearchButtonControl > Grid > SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel
    styles:
      - CornerRadius=14
      - Background:=#208CCB9B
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

