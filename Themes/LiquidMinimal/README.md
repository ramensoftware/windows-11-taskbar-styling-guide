# LiquidMinimal theme for Windows 11 Taskbar Styler

A floating obsidian liquid-glass dock theme that dynamically adapts to your Windows 11 accent color (SystemAccentColor -> Obsidian gradient). Designed as part of the unified **LiquidMinimal** suite alongside the companion [Start Menu](https://github.com/ramensoftware/windows-11-start-menu-styling-guide/blob/main/Themes/LiquidMinimal/README.md) and [Notification Center](https://github.com/ramensoftware/windows-11-notification-center-styling-guide/blob/main/Themes/LiquidMinimal/README.md) themes.

**Author**: [nyaa666](https://github.com/nyaa666)

![LiquidMinimal preview](screenshot-large.png)

![LiquidMinimal Suite Showcase](showcase.png)

> [!NOTE]
> - Designed for Windows 11 **Dark Mode**.
> - Accent highlights, glass rim reflections, active window contours, and the running indicator pill automatically adapt to your Windows accent color (**Settings -> Personalization -> Colors**).
> - Tested on Windows 11 24H2 / 25H2 (including Build 26300 TrayInFrame taskbar layout).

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
  - DockTopGap=2
  - DockBottomGap=4
  - 'LGMain=<WindhawkBlur BlurAmount="22" TintColor="#800B0C10" TintSaturation="1.60" TintLuminosityOpacity="0.65" FallbackColor="#FF0D0E12"/>'
  - 'LGRim=<LinearGradientBrush Opacity="0.52" StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#FFFFFFFF" Offset="0.0"/><GradientStop Color="{ThemeResource SystemAccentColor}" Offset="0.22"/><GradientStop Color="#22FFFFFF" Offset="0.52"/><GradientStop Color="#1C0A0B0E" Offset="0.78"/><GradientStop Color="{ThemeResource SystemAccentColorLight1}" Offset="1.0"/></LinearGradientBrush>'
  - 'LGRimSoft=<LinearGradientBrush Opacity="0.38" StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#FFFFFFFF" Offset="0.0"/><GradientStop Color="{ThemeResource SystemAccentColor}" Offset="0.34"/><GradientStop Color="#200A0B0E" Offset="0.70"/><GradientStop Color="{ThemeResource SystemAccentColorLight1}" Offset="1.0"/></LinearGradientBrush>'
  - 'LGHover=<SolidColorBrush Color="#24FFFFFF"/>'
  - 'LGPressed=<SolidColorBrush Color="#3DFFFFFF"/>'
  - 'LGActiveSurface=<LinearGradientBrush Opacity="0.32" StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource SystemAccentColor}" Offset="0.0"/><GradientStop Color="{ThemeResource SystemAccentColorDark2}" Offset="0.55"/><GradientStop Color="#FF0A0B0E" Offset="1.0"/></LinearGradientBrush>'
  - 'LGActiveHover=<LinearGradientBrush Opacity="0.42" StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource SystemAccentColorLight1}" Offset="0.0"/><GradientStop Color="{ThemeResource SystemAccentColorDark1}" Offset="0.55"/><GradientStop Color="#FF0D0E12" Offset="1.0"/></LinearGradientBrush>'
  - 'LGActiveRim=<LinearGradientBrush Opacity="0.65" StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource SystemAccentColorLight2}" Offset="0.0"/><GradientStop Color="{ThemeResource SystemAccentColor}" Offset="0.48"/><GradientStop Color="#880B0C10" Offset="1.0"/></LinearGradientBrush>'
  - 'LGAccent=<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="{ThemeResource SystemAccentColorDark2}" Offset="0.0"/><GradientStop Color="{ThemeResource SystemAccentColor}" Offset="0.5"/><GradientStop Color="{ThemeResource SystemAccentColorLight2}" Offset="1.0"/></LinearGradientBrush>'
  - 'LGInactiveDot=<SolidColorBrush Color="#FFFFFFFF" Opacity="0.55"/>'
  - 'TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)'
  - // Where TrayInFrame is set, the distance of the dock (the buttons and 6 on each side) from the screen's left edge.
  - 'DockOffset=(DockNativeAlignment==`Left`?0:max(min((DockContainerWidth-DockRepeaterWidth-12+TrayInFrameWidth)/2,DockContainerWidth-DockRepeaterWidth-12),0))'
  - 'TrayGap=max(DockNativeAlignment==`Left`?DockContainerWidth-DockRepeaterWidth-12:(DockContainerWidth-DockRepeaterWidth-12-TrayInFrameWidth)/2,0)'
  - 'LGStartDivider=<LinearGradientBrush Opacity="0.45" StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#00FFFFFF" Offset="0.22"/><GradientStop Color="#CCFFFFFF" Offset="0.28"/><GradientStop Color="{ThemeResource SystemAccentColorLight1}" Offset="0.50"/><GradientStop Color="#CCFFFFFF" Offset="0.72"/><GradientStop Color="#00FFFFFF" Offset="0.78"/></LinearGradientBrush>'
controlStyles:
  - target: 'Taskbar.TaskbarFrame > Grid#RootGrid@DockingStates'
    styles:
      - Tag=horizontal
      - 'Tag@DockedLeft=vertical'
      - 'Tag@DockedRight=vertical'
      - 'Tag=>taskbarDock'
  - target: Taskbar.TaskbarFrame
    styles:
      - 'Width={{taskbarDock==`vertical`?skip():`Auto`}}'
      - 'HorizontalAlignment={{taskbarDock==`vertical`?skip():$TrayInFrame?`Left`:DockNativeAlignment==`Left`?`Left`:`Center`}}'
      - 'Margin={{taskbarDock==`vertical`?skip():$TrayInFrame?0:DockNativeAlignment==`Left`?0:250}},0,{{$TrayInFrame?0:250}},0'
      - 'MinWidth={{$TrayInFrame?DockContainerWidth:skip()}}'
      - // Spans the taskbar, so that an auto-hidden taskbar comes back wherever the pointer reaches the screen edge.
      - 'ActualWidth=>DockFrameWidth'
      - 'Transitions:=<TransitionCollection><RepositionThemeTransition IsStaggeringEnabled="False"/></TransitionCollection>'
      - RequestedTheme=Dark
      - // The glass is dark in light mode too, so the taskbar, the tray and the tray overflow use the dark theme colors.
  - target: ':root > ScrollViewer > ScrollContentPresenter > Border'
    styles:
      - 'ActualWidth=>DockContainerWidth'
  - target: 'Taskbar.AugmentedEntryPointButton#AugmentedEntryPointButton'
    styles:
      - 'Margin={{DockNativeAlignment==`Left`?-DockWidgetsWidth:$TrayInFrame?6+$DockOffset:skip()}},{{$TrayInFrame?$DockTopGap:0}},{{DockNativeAlignment==`Left`?0:$TrayInFrame?-(6+$DockOffset):skip()}},{{$TrayInFrame?$DockBottomGap:0}}'
      - 'RenderTransform:=<TranslateTransform X="{{DockNativeAlignment==`Left`?DockContainerWidth-($TrayInFrame?DockRepeaterWidth+6:DockFrameWidth):skip()}}" />'
  - target: 'Taskbar.AugmentedEntryPointButton#AugmentedEntryPointButton > Taskbar.TaskListButtonPanel#ExperienceToggleButtonRootPanel'
    styles:
      - 'ActualWidth=>DockWidgetsWidth'
      - 'Margin={{DockNativeAlignment==`Left`?`0,2,0,4`:0}}'
      - 'Padding={{DockNativeAlignment==`Left`?`6,0,2,0`:skip()}}'
      - 'Background:={{DockNativeAlignment==`Left`?`$LGMain`:skip()}}'
      - 'BorderBrush:={{DockNativeAlignment==`Left`?`$LGRim`:skip()}}'
      - 'BorderThickness={{DockNativeAlignment==`Left`?1:skip()}}'
      - 'CornerRadius={{DockNativeAlignment==`Left`?18:skip()}}'
  - target: 'Taskbar.ExperienceToggleButton#LaunchListButton[AutomationProperties.AutomationId=StartButton] > Taskbar.TaskListButtonPanel#ExperienceToggleButtonRootPanel'
    styles:
      - 'Width=>DockStartWidth'
      - 'Tag={{taskbarDock==`vertical`?`Center`:DockStartWidth==``?`Center`:DockStartInnerWidth==``?`Center`:DockStartInnerWidth<=0?`Center`:DockStartWidth-DockStartInnerWidth>8?`Left`:`Center`}}'
      - 'Tag=>DockNativeAlignment'
      - 'BorderBrush:=$LGStartDivider'
      - 'BorderThickness={{taskbarDock==`vertical`?0:`0,0,1,0`}}'
      - 'Margin={{taskbarDock==`vertical`?0:`0,0,2,0`}}'
  - target: 'Taskbar.ExperienceToggleButton#LaunchListButton[AutomationProperties.AutomationId=StartButton] > Taskbar.TaskListButtonPanel#ExperienceToggleButtonRootPanel > Grid > Border#BackgroundElement, Taskbar.ExperienceToggleButton#LaunchListButton[AutomationProperties.AutomationId=StartButton] > Taskbar.TaskListButtonPanel#ExperienceToggleButtonRootPanel > Border#BackgroundElement'
    styles:
      - 'ActualWidth=>DockStartInnerWidth'
  - target: 'Taskbar.TaskbarFrame > Grid#RootGrid'
    styles:
      - 'Padding={{$TrayInFrame?0:`6,0,6,0`}}'
      - 'Margin={{$TrayInFrame?0:`0,$DockTopGap,0,$DockBottomGap`}}'
  - target: 'Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater'
    styles:
      - 'Margin={{$TrayInFrame?0:skip()}},0,0,0'
      - 'HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}'
      - 'MaxWidth={{$TrayInFrame?DockContainerWidth-6:skip()}}'
      - // Keeps room for the 6 before the tray, which isn't part of the repeater's width, so that the tray stays on the screen.
      - 'ActualWidth=>DockRepeaterWidth'
  - target: 'Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton'
    styles:
      - 'Margin={{$TrayInFrame?6+$DockOffset:skip()}},$DockTopGap,{{$TrayInFrame?-(6+$DockOffset):skip()}},$DockBottomGap'
  - target: 'Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid'
    styles:
      - 'Background:=$LGMain'
      - 'BorderBrush:=$LGRim'
      - BorderThickness=1
      - CornerRadius=18
      - BackgroundSizing=InnerBorderEdge
      - 'Margin={{$TrayInFrame?$DockOffset:-6}},{{$TrayInFrame?$DockTopGap:0}},{{$TrayInFrame?max(DockContainerWidth-$DockOffset-DockRepeaterWidth+TrayInFrameWidth-12,0):-6}},{{$TrayInFrame?$DockBottomGap:0}}'
  - target: 'Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid > Rectangle#BackgroundFill'
    styles:
      - Visibility=Collapsed
  - target: 'Rectangle#BackgroundStroke'
    styles:
      - Visibility=Collapsed
  - target: 'Taskbar.TaskbarExtensionElement > ContentPresenter > SystemTray.SystemTrayFrame'
    styles:
      - 'ActualWidth=>TrayInFrameWidth'
      - 'Margin={{taskbarDock==`vertical`?skip():6+$TrayGap}},0,{{taskbarDock==`vertical`?skip():-(6+$TrayGap)}},0'
      - // Moves the tray to the screen edge. The negative right margin keeps the move out of the space the taskbar uses to decide what fits.
  - target: Taskbar.TaskbarExtensionElement
    styles:
      - 'Margin={{$TrayInFrame?6+$DockOffset:skip()}},0,{{$TrayInFrame?-(6+$DockOffset):skip()}},0'
  - target: 'StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid'
    styles:
      - RequestedTheme=Dark
      - 'Background:=$LGMain'
      - 'BorderBrush:=$LGRim'
      - BorderThickness=1
      - CornerRadius=18
      - BackgroundSizing=InnerBorderEdge
      - 'Margin={{taskbarDock==`vertical`?`2,4,2,4`:`0,2,8,4`}}'
      - 'Padding={{taskbarDock==`vertical`?0:`6,0,4,0`}}'
  - target: SystemTray.ChevronIconView
    styles:
      - Padding=0
  - target: 'SystemTray.NotifyIconView#NotifyItemIcon'
    styles:
      - Padding=0
  - target: SystemTray.OmniButton
    styles:
      - Padding=0
  - target: 'SystemTray.NotificationAreaOverflow > Grid#OverflowRootGrid'
    styles:
      - RequestedTheme=Dark
  - target: 'Border#OverflowFlyoutBackgroundBorder'
    styles:
      - 'Background:=$LGMain'
      - 'BorderBrush:=$LGRim'
      - BorderThickness=1
      - CornerRadius=16
      - BackgroundSizing=InnerBorderEdge
  - target: 'Grid#IconPanel@CommonStates > Border#BackgroundElement, Taskbar.TaskListLabeledButtonPanel@CommonStates > Border#BackgroundElement'
    styles:
      - CornerRadius=12
      - 'Background@InactiveNormal=Transparent'
      - 'Background@InactivePointerOver:=$LGHover'
      - 'Background@InactivePressed:=$LGPressed'
      - 'Background@ActiveNormal:=$LGActiveSurface'
      - 'Background@ActivePointerOver:=$LGActiveHover'
      - 'Background@ActivePressed:=$LGPressed'
      - 'Background@MultiWindowActive:=$LGActiveSurface'
      - 'Background@MultiWindowPointerOver:=$LGHover'
      - 'Background@MultiWindowPressed:=$LGPressed'
      - 'BorderBrush@InactiveNormal=Transparent'
      - 'BorderBrush@InactivePointerOver:=$LGRimSoft'
      - 'BorderBrush@InactivePressed:=$LGRimSoft'
      - 'BorderBrush@ActiveNormal:=$LGActiveRim'
      - 'BorderBrush@ActivePointerOver:=$LGActiveRim'
      - 'BorderBrush@ActivePressed:=$LGActiveRim'
      - 'BorderBrush@MultiWindowActive:=$LGActiveRim'
      - 'BorderBrush@MultiWindowPointerOver:=$LGRimSoft'
      - BorderThickness=1
      - 'BorderThickness@InactiveNormal=0'
      - 'BorderThickness@MultiWindowNormal=0'
  - target: 'Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator'
    styles:
      - RadiusX=1.5
      - RadiusY=1.5
      - Height=3
      - 'Width@ActiveRunningIndicator=20'
      - 'Width@InactiveRunningIndicator=6'
      - 'Fill@ActiveRunningIndicator:=$LGAccent'
      - 'Fill@InactiveRunningIndicator:=$LGInactiveDot'
  - target: 'Taskbar.TaskListButtonPanel@CommonStates > Grid > Border#BackgroundElement, Taskbar.TaskListButtonPanel@CommonStates > Border#BackgroundElement'
    styles:
      - CornerRadius=12
      - 'Background@InactivePointerOver:=$LGHover'
      - 'Background@InactivePressed:=$LGPressed'
      - 'Background@ActiveNormal:=$LGActiveSurface'
      - 'Background@ActivePointerOver:=$LGActiveHover'
      - 'Background@ActivePressed:=$LGPressed'
      - 'BorderBrush@ActiveNormal:=$LGActiveRim'
      - 'BorderBrush@InactivePointerOver:=$LGRimSoft'
      - 'BorderThickness@ActiveNormal=1'
      - 'BorderThickness@InactivePointerOver=1'
      - 'BorderThickness@InactiveNormal=0'
  - target: 'Taskbar.Gripper#GripperControl'
    styles:
      - Width=Auto
      - MinWidth=24
```
</details>
