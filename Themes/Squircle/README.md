# Squircle theme for Windows 11 Taskbar Styler

This theme was originally [shared on
Reddit](https://www.reddit.com/r/desktops/comments/1dna90y/comment/la4vxw1/).

**Author**: [AsvnDG](https://github.com/AsvnDG)

![Screenshot](screenshot.png)

## Notes

* This theme is intended and has been designed to be used with the search box
  set to either "Icon only" or "Hidden". If you choose one of the other search
  box styles, you may need to adjust the margins slightly due to all search
  styles sharing the same IDs in Windows. This note will be edited should this
  change.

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
controlStyles:
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid > Rectangle#BackgroundFill
    styles:
      - Fill=Transparent
  - target: Taskbar.TaskbarBackground#HoverFlyoutBackgroundControl > Grid > Rectangle#BackgroundFill
    styles:
      - Fill=#CC222222
  - target: Taskbar.TaskListButtonPanel@CommonStates > Grid > Border#BackgroundElement, Taskbar.TaskListButtonPanel@CommonStates > Border#BackgroundElement, SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel@CommonStates > Grid > Border#BackgroundElement, SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel@CommonStates > Border#BackgroundElement, ComposerTaskbarUX.SystemComposerEntryButton > Grid@IconChromeStates > * > Grid#RootPanel > Border#BackgroundElement
    styles:
      - CornerRadius=5
      - Background:=<AcrylicBrush TintColor="Black" TintOpacity="0.8" FallbackColor="#BB222222" />
      - Background@InactivePointerOver:=<AcrylicBrush TintColor="Black" TintOpacity="0.8" FallbackColor="#CC222222" />
      - Background@ActivePointerOver:=<AcrylicBrush TintColor="Black" TintOpacity="0.9" FallbackColor="#CC222222" />
      - Background@ActiveNormal:=<AcrylicBrush TintColor="Black" TintOpacity="0.8" FallbackColor="#CC222222" />
      - Background@InactiveNormal:=<AcrylicBrush TintColor="Black" TintOpacity="0.7" FallbackColor="#BB222222" />
      - Background@InactivePressed:=<AcrylicBrush TintColor="Black" TintOpacity="0.8" FallbackColor="#CC222222" />
      - Background@ActivePressed:=<AcrylicBrush TintColor="Black" TintOpacity="0.8" FallbackColor="#CC222222" />
  - target: ComposerTaskbarUX.SystemComposerEntryButton > Grid#ContainerGrid@CommonStates > Grid#PillWidthDriver > Border#PillChrome
    styles:
      - CornerRadius=5
      - BorderThickness=0
      - Margin=0,-4,0,-4
      - Background:=<AcrylicBrush TintColor="Black" TintOpacity="0.8" FallbackColor="#BB222222" />
      - Background@PointerOver:=<AcrylicBrush TintColor="Black" TintOpacity="0.9" FallbackColor="#CC222222" />
      - Background@Pressed:=<AcrylicBrush TintColor="Black" TintOpacity="0.8" FallbackColor="#CC222222" />
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<AcrylicBrush TintColor="Black" TintOpacity="0.8" FallbackColor="#BB222222"/>
      - CornerRadius=5
      - Margin=0,5,14,5
      - Padding=10,0,0,0
  - target: Rectangle#RunningIndicator
    styles:
      - Fill=Transparent
      - RadiusX=5
      - RadiusY=5
      - Height=38
      - Width=40
  - target: Grid#IconPanel > TextBlock#LabelControl, Taskbar.TaskListLabeledButtonPanel > TextBlock#LabelControl
    styles:
      - Margin=4,0,0,0
      - Foreground=White
  - target: Taskbar.SearchBoxButton
    styles:
      - Foreground=White
      - Margin=-11,0,0,0
  - target: TextBlock#SearchBoxTextBlock, ComposerTaskbarUX.SystemComposerEntryButton > * > TextBlock#PlaceholderTextBlock
    styles:
      - FontSize=12
      - Foreground=White
  - target: Rectangle#BackgroundStroke
    styles:
      - Fill=Transparent
  - target: Grid
    styles:
      - RequestedTheme=2
  - target: Taskbar.TaskListButton#TaskListButton[AutomationProperties.Name=Copilot] > Grid#IconPanel > Border#BackgroundElement, Taskbar.TaskListButton#TaskListButton[AutomationProperties.Name=Copilot] > Taskbar.TaskListLabeledButtonPanel#IconPanel > Border#BackgroundElement
    styles:
      - Background:=<AcrylicBrush TintColor="Red" TintOpacity="0.8" />
  - target: Border#BackgroundBorder
    styles:
      - Margin=0,3,0,3
      - CornerRadius=5
  - target: Taskbar.AugmentedEntryPointButton#AugmentedEntryPointButton > Taskbar.TaskListButtonPanel#ExperienceToggleButtonRootPanel > Grid > Border#BackgroundElement@CommonStates, Taskbar.AugmentedEntryPointButton#AugmentedEntryPointButton > Taskbar.TaskListButtonPanel#ExperienceToggleButtonRootPanel > Border#BackgroundElement@CommonStates
    styles:
      - Background@InactivePointerOver:=<AcrylicBrush TintColor="Black" TintOpacity="0" />
      - Background:=<AcrylicBrush TintColor="Black" TintOpacity="0.8" FallbackColor="#BB222222" />
  - target: Border#MultiWindowElement
    styles:
      - Background:=<AcrylicBrush TintColor="Black" TintOpacity="0.8" FallbackColor="#CC222222" />
  - target: TextBlock#TimeInnerTextBlock
    styles:
      - Foreground=White
  - target: TextBlock#DateInnerTextBlock
    styles:
      - Foreground=White
  - target: SystemTray.TextIconContent > Grid > SystemTray.AdaptiveTextBlock#Base > TextBlock
    styles:
      - Foreground=White
  - target: Border#BackgroundElement
    styles:
      - BorderThickness=0
  - target: Taskbar.AugmentedEntryPointButton#AugmentedEntryPointButton
    styles:
      - Margin=-11,0,0,0
  - target: Taskbar.ExperienceToggleButton#LaunchListButton[AutomationProperties.Name=Task View]
    styles:
      - Margin=-12,0,0,0
  - target: Grid#IconPanel@RunningIndicatorStates > Border, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Border
    styles:
      - Background@ActiveRunningIndicator:=<AcrylicBrush TintOpacity="0.8" TintColor="Black" />
      - Background@InactiveRunningIndicator:=<AcrylicBrush TintOpacity="0.8" TintColor="Black" />
  - target: Grid#IconPanel@CommonStates > Border#BackgroundElement, Taskbar.TaskListLabeledButtonPanel@CommonStates > Border#BackgroundElement
    styles:
      - Background@InactivePointerOver:=<AcrylicBrush TintOpacity="0.8" TintColor="Black" FallbackColor="#DD222222"/>
      - Background@ActivePointerOver:=<AcrylicBrush TintOpacity="0.8" TintColor="Black" FallbackColor="#EE222222"/>
      - Background@InactiveNormal:=<AcrylicBrush TintOpacity="0.2" TintColor="Black" FallbackColor="#BB222222"/>
      - Background@ActiveNormal:=<AcrylicBrush TintOpacity="0.8" TintColor="Black" FallbackColor="#CC222222"/>
      - Background@ActivePressed:=<AcrylicBrush TintOpacity="0.8" TintColor="#333333" FallbackColor="#BB333333" />
      - Background@InactivePressed:=<AcrylicBrush TintOpacity="0.8" TintColor="#333333" FallbackColor="#BB333333" />
      - CornerRadius=5
      - Margin=1
```
</details>
