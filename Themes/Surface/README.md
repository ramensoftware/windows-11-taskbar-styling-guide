# Surface theme for Windows 11 Taskbar Styler

**Author**: [Jimmy](https://github.com/JimmyLlancaMelo)

![Screenshot](screenshot.png) \
![Screenshot](screenshot2.png) \
![Screenshot](screenshot3.png) \
![Screenshot](screenshot_with_status.png) \
![Screenshot](screenshot_with_status2.png)

## Notes

* This theme is intended to be used with a status bar program such as "MyDockFinder", but it can also be used without it.
* "MyDockFinder" has a dock built in, but it has certain limitations. This theme acts as an alternative to its dock.

## Removing system tray

If you are using "MyDockFinder", you can hide the system tray with this style:

Target: `StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid`
Style: `MaxWidth=0`

## Customization

To apply the customizations below, set the corresponding style constants in the mod settings under "Style constants".

### Task item background

The background and border of pinned and running task items. Set `TaskItemBackground` and `TaskItemBorder` to change them. Example values:
* `TaskItemBackground=#E6202020` → Dark gray, mostly opaque
* `TaskItemBackground=#B31A1A2E` → Dark navy, 70% opacity
* `TaskItemBorder=#33000000`    → Subtle dark border
* `TaskItemBorder=#40FFFFFF`    → Subtle light border

### System item background

The background and border of system items such as the Start button and Task View button. Set `SystemItemBackground` and `SystemItemBorder` to change them. Example values:
* `SystemItemBackground=#CC202020` → Dark gray, 80% opacity
* `SystemItemBackground=#B31A1A2E` → Dark navy, 70% opacity
* `SystemItemBorder=#33000000`     → Subtle dark border
* `SystemItemBorder=#40FFFFFF`     → Subtle light border

## Aligning the search box

This only applies when the taskbar search is set to "Search box", on Windows versions where the opened search box is drawn over the taskbar. Some newer versions open search in a separate panel above the taskbar, and don't need it.

When the search box is opened, the search app draws its own text box at the position of an unmodified taskbar. With this theme, that's lower than the search box in the dock. The taskbar styler can't move it, but it can be aligned with the [Windows 11 Start Menu Styler](https://windhawk.net/mods/windows-11-start-menu-styler) mod, using these styles:

```yaml
controlStyles:
  - target: Cortana.UI.Views.TaskbarSearchPage > Grid#RootGrid@SearchBoxLocationStates
    styles:
      - RenderTransform@SearchBoxOnBottomWithoutQFMargin:=<TranslateTransform Y="-15" />
      - // Only while the search box is on the taskbar. Typing in the Start menu shows the same page, which has to stay in place there.
  - target: Border#TaskbarSearchBackground
    styles:
      - CornerRadius=12
```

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
  - TaskItemBackground=<AcrylicBrush TintColor="{ThemeResource SystemChromeAltHighColor}" TintOpacity="0.9" FallbackColor="{ThemeResource SystemChromeMediumColor}" />
  - TaskItemBorder=<LinearGradientBrush StartPoint="0,0" EndPoint="0.5,1"><GradientStop Color="#00000000" Offset="0" /><GradientStop Color="#33000000" Offset="1.5" /></LinearGradientBrush>
  - SystemItemBackground=<AcrylicBrush TintColor="{ThemeResource SystemChromeAltHighColor}" TintOpacity="0.8" FallbackColor="{ThemeResource SystemChromeLowColor}" />
  - SystemItemBorder=<LinearGradientBrush StartPoint="0,0" EndPoint="0.5,1"><GradientStop Color="#00000000" Offset="0" /><GradientStop Color="#33000000" Offset="1.5" /></LinearGradientBrush>
  - // Builds where the tray is an item of the taskbar frame, with a horizontal taskbar. The frame stays at the taskbar's left edge and the repeater at the frame's top left corner there, since Explorer places the tray, its flyouts and the jump lists as if the repeater started there.
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - // Where TrayInFrame is set, the dock's distance from the screen's left edge.
  - DockOffset=max((containerGridWidth-SurfaceRepeaterWidth+TrayInFrameWidth-40)/2,0)
controlStyles:
  - target: Grid#RootGrid > Taskbar.TaskbarBackground
    styles:
      - Margin={{$TrayInFrame?$DockOffset:-20}},0,{{$TrayInFrame?max(containerGridWidth-$DockOffset-(SurfaceRepeaterWidth-TrayInFrameWidth+40),0):-20}},{{$TrayInFrame?10:0}}
  - target: Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - CornerRadius=20
      - BorderThickness=1
      - BorderBrush=#40FFFFFF
      - Padding=-1
  - target: Rectangle#BackgroundStroke
    styles:
      - Fill=Transparent
  - target: Taskbar.TaskbarFrame > Grid#RootGrid@DockingStates
    styles:
      - Tag=horizontal
      - Tag@DockedLeft=vertical
      - Tag@DockedRight=vertical
      - Tag=>taskbarDock
  - target: Taskbar.TaskbarFrame
    styles:
      - Width={{taskbarDock==`vertical`?skip():`Auto`}}
      - Height={{taskbarDock==`vertical`?skip():70}}
      - HorizontalAlignment={{$TrayInFrame?`Left`:`Center`}}
      - MinWidth={{$TrayInFrame?containerGridWidth:skip()}}
      - // Spans the taskbar, so that an auto-hidden taskbar comes back wherever the pointer reaches the screen edge.
      - Transitions:=<TransitionCollection><RepositionThemeTransition IsStaggeringEnabled="False"/></TransitionCollection>
      - // Moves the buttons together with the dock when its width changes. Explorer's slide animation would leave them outside of the resized dock for a moment.
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Visibility=Visible
      - Margin=0,0,0,{{$TrayInFrame?0:10}}
      - // Where TrayInFrame is set, the dock background and the repeater take the bottom margin instead, since an auto-hidden taskbar doesn't come back on hover while the root grid has vertical margins.
      - Padding={{$TrayInFrame?0:`20,0,20,0`}}
  - target: SystemTray.SystemTrayFrame
    styles:
      - Height={{taskbarDock==`vertical`?skip():70}}
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Margin=0,0,0,10
      - CornerRadius=20,0,0,20
      - BorderThickness=1,1,0,1
      - BorderBrush=#66FFFFFF
      - Padding=10,5,0,5
      - Background:=<WindhawkBlur BlurAmount="5" TintColor="{ThemeResource SystemChromeAltHighColor}" TintOpacity="0.5" />
      - Visibility=Visible
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid > Rectangle#BackgroundFill
    styles:
      - Fill:=<WindhawkBlur BlurAmount="5" TintColor="#12FFFFFF"/>
  - target: Grid#IconPanel@RunningIndicatorStates > Border#BackgroundElement, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Border#BackgroundElement
    styles:
      - Background:=$TaskItemBackground
      - Margin=-1,5.5,1,4
      - CornerRadius=12
      - BorderThickness=2,1,0.5,2
      - BorderBrush:=$TaskItemBorder
  - target: Taskbar.TaskListButtonPanel#ExperienceToggleButtonRootPanel > Grid > Border#BackgroundElement, Taskbar.TaskListButtonPanel#ExperienceToggleButtonRootPanel > Border#BackgroundElement, SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel > Grid > Border#BackgroundElement, SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel > Border#BackgroundElement, ComposerTaskbarUX.SystemComposerEntryButton > Grid > * > Grid#RootPanel > Border#BackgroundElement
    styles:
      - Background:=$SystemItemBackground
      - CornerRadius=12
      - Margin=-1,5.5,2.5,4
      - BorderThickness=2,1,0.5,2
      - BorderBrush:=$SystemItemBorder
  - target: SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel@ThemeColorStates > Grid > Border#BackgroundElement, SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel@ThemeColorStates > Border#BackgroundElement
    styles:
      - Opacity@SearchActive_Transparent=0
      - // While search is open, the search app draws its own box in place of this one.
  - target: ComposerTaskbarUX.SystemComposerEntryButton > Grid#ContainerGrid > Grid#PillWidthDriver > Border#PillChrome
    styles:
      - Background:=$SystemItemBackground
      - CornerRadius=12
      - Margin=-1,1.5,2.5,0
      - BorderThickness=2,1,0.5,2
      - BorderBrush:=$SystemItemBorder
  - target: Grid#IconPanel@CommonStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@CommonStates > Rectangle#RunningIndicator
    styles:
      - Margin=0,0,0,8
  - target: Border#MultiWindowElement
    styles:
      - Height=0
  - target: Taskbar.TaskbarExtensionElement > ContentPresenter > SystemTray.SystemTrayFrame
    styles:
      - ActualWidth=>TrayInFrameWidth
      - Margin={{$TrayInFrame?(containerGridWidth-$DockOffset-SurfaceRepeaterWidth-20):skip()}},0,{{$TrayInFrame?-(containerGridWidth-$DockOffset-SurfaceRepeaterWidth-20):skip()}},-10
      - // Moves the tray to the screen edge. The negative right margin keeps the tray item's width, and so the repeater's, independent of the move.
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - Margin={{$TrayInFrame?`0,0,0,10`:skip()}}
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - MaxWidth={{$TrayInFrame?containerGridWidth-TrayInFrameWidth-40:skip()}}
      - // Keeps room for the 20 before the tray, which isn't part of the repeater's width.
      - ActualWidth=>SurfaceRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskbarExtensionElement, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton
    styles:
      - Margin={{$TrayInFrame?20+$DockOffset:skip()}},0,{{$TrayInFrame?-(20+$DockOffset):skip()}},0
      - // Moves each item by the dock offset. The negative right margin keeps the item's width, and so the repeater's, independent of the offset. Also replaces the gap Explorer adds before the tray.
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>containerGridWidth
```
</details>
