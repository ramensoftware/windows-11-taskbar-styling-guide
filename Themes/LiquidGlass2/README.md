# LiquidGlass theme for Windows 11 Taskbar Styler

**Author**: [mohsinhasanpc](https://github.com/mohsinhasanpc)

![Screenshot](screenshot.png)
![Screenshot](ScreenshotAltTabBar.png)
![Screenshot](screenshothoverflyout.png)
![Screenshot](screenshothoverflyoutwithmediabuttons.png)
![Screenshot](SnapbarFlyout.png)
![Screenshot](SnapLayout.png)
![Screenshot](ScreenshotBrightnessFlyout.png)
![Screenshot](VolumeFlyout.png)
![Screenshot](tooltips.png)
![Screenshot](ScreenshotDesktopPreview.png)

> [!NOTE]
> This theme is made for dark mode. As such it may not display correctly if used on light themes.
> This was made on screen resolution of 1920x1440 pixels & 15'6 screen size.

## Taskbar Clock Customization (Optional)

The get the clock to show up like it does in the screenshot, follow these steps:

* Open the Taskbar Clock Customization mod in Windhawk.
* Go to the "Settings" tab and select "Textual mode".
* Copy the content below to the text box and click "Save settings".

<details>
<summary>Content to import (click to expand)</summary>

```yaml
ShowSeconds: 1
TimeFormat: hh':'mm tt;hh':'mm':'ss tt
DateFormat: MM/dd;dddd - MMMM dd, yyyy
WeekdayFormat: dddd
WeekdayFormatCustom: Sun, Mon, Tue, Wed, Thu, Fri, Sat
TopLine: '%time%'
BottomLine: '%date%'
MiddleLine: '%weekday%'
TooltipLine: 📅 %date2%%n%🕒 %time2%%n%%n%🌐 %web1_full%%n%%n%📻 %media_info%
TooltipLineMode: replace
Width: 180
Height: 60
MaxWidth: 0
TextSpacing: 0
DataCollection:
  NetworkMetricsFormat: mbsDynamic
  NetworkMetricsFixedDecimals: -1
  PercentageFormat: spacePaddingAndSymbol
  UpdateInterval: 1
  NetworkAdapterName: ''
  GpuAdapterName: ''
MediaPlayer:
  IgnoredPlayers:
    - ''
  MaxLength: 28
  NoMediaText: No media
  RemoveBrackets: 1
WebContentWeatherLocation: ''
WebContentWeatherFormat: '%c 🌡️%t 🌬️%w'
WebContentWeatherUnits: autoDetect
WebContentsItems:
  - Url: https://rss.nytimes.com/services/xml/rss/nyt/World.xml
    BlockStart: <item>
    Start: <title>
    End: </title>
    ContentMode: xmlHtml
    SearchReplace:
      - Search: ''
        Replace: ''
    MaxLength: 28
WebContentsUpdateInterval: 10
TimeZones:
  - ''
TimeStyle:
  Hidden: 0
  TextColor: ''
  TextAlignment: Center
  FontSize: 0
  FontFamily: ''
  FontWeight: ''
  FontStyle: ''
  FontStretch: ''
  CharacterSpacing: 0
DateStyle:
  Hidden: 1
  TextColor: ''
  TextAlignment: Center
  FontSize: 0
  FontFamily: ''
  FontWeight: ''
  FontStyle: ''
  FontStretch: ''
  CharacterSpacing: 0
oldTaskbarOnWin11: 0
```
</details>

## Taskbar Height and Icon Size

> [!NOTE]
> This is required for the taskbar and icons to have the correct size since this theme attempts to mimic the sizing of the macOS Dock. Attempting to do this directly makes it far too blurry.

To get the taskbar and icons sizes to show up like they do in the screenshot, follow these steps:

* Open the Taskbar Height and Icon Size mod in Windhawk.
* Go to the "Settings" tab and select "Textual mode".
* Copy the content below to the text box and click "Save settings".

<details>
<summary>Content to import (click to expand)</summary>

```yaml
TaskbarHeight: 69
IconSize: 45
TaskbarButtonWidth: 57
IconSizeSmall: 16
TaskbarButtonWidthSmall: 32
```
</details>

## Taskbar Dock Animation

> [!NOTE]
> This is required to have macOS-like animations on taskbar.

To get the taskbar animation similar to macOS 

* Open the Taskbar Dock Animation mod in Windhawk.
* Go to the "Settings" tab and select "Textual mode".
* Copy the content below to the text box and click "Save settings".

<details>
<summary>Content to import (click to expand)</summary>

```yaml
AnimationType: 0
MaxScale: 120
EffectRadius: 180
SpacingFactor: 190
BounceDelay: 2147483647
FocusDuration: 200
MirrorForTopTaskbar: 0
DisableVerticalBounce: 1
TaskbarLabelsMode: 0
ExcludeSystemButtonsMode: 0
LerpSpeed: 60
DisableBounce: 0
```
</details>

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
  - PillPad=max(46,min(80,TaskHeight*0.67))
  - PillGap=max(46,min(80,TaskHeight*0.725))
  - HoverFlyRadius=max(34,min(45,HoverFlyHyt*0.22))
  - // Dynamic hover flyout media pill metrics anchored to HoverFlyHyt
  - ThumbBtnH=(HoverFlyHyt==``?34:max(30,min(42,HoverFlyHyt*0.16)))
  - // 28 is the native distance between the buttons, which fits the 7 buttons that a toolbar can have.
  - ThumbBtnW=(ManyThumbBtns!=``?28:HoverFlyHyt==``?38:max(34,min(48,HoverFlyHyt*0.18)))
  - ThumbPillR=($ThumbBtnH*0.55)
  - ThumbTopGap=max(2,min(4,$ThumbBtnH*0.08))
  - ThumbPillRim=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#60D3D3D3" Offset="0.0" /><GradientStop Color="#60505050" Offset="0.28" /><GradientStop Color="#60202020" Offset="0.4" /><GradientStop Color="#60202020" Offset="0.6" /><GradientStop Color="#60505050" Offset="0.72" /><GradientStop Color="#60D3D3D3" Offset="1" /></LinearGradientBrush>
  - // Builds where the tray is an item of the taskbar frame, with a horizontal taskbar. The frame stays at the taskbar's left edge and the repeater at the frame's top left corner there, since Explorer places the tray, its flyouts and the jump lists as if the repeater started there.
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - // The pills' height, which is the root grid's without the gap below it. Where TrayInFrame is set, the dock background and the repeater take the gap.
  - PillHeight=(TaskHeight2-($TrayInFrame?6:0))
  - // Where TrayInFrame is set, how far the dock's background, the widgets button and the tray frame reach past their pills on each side. The click-through region is made of these elements, so this keeps the pills' shadows in it.
  - ShadowPad=($TrayInFrame?24:0)
  - TrayShadowPad=($TrayInFrame?8:0)
  - WidgetW=(WidgetsWidth==``?0:max(WidgetsWidth-2*$ShadowPad,0))
  - TrayW=(TrayInFrameWidth==``?0:TrayInFrameWidth-2*$TrayShadowPad)
  - // Where TrayInFrame is set, the offset that centers the dock's items, which follow the widgets button. The tray moves by it too.
  - DockOffset=max((containerGridWidth-RepeaterWidth+$TrayW-$WidgetW)/2,0)
  - // 1 with Left taskbar alignment, see the Start button width captures below.
  - LeftAligned=(StartWidth==``?0:StartInnerWidth==``?0:StartInnerWidth<=0?0:StartWidth-StartInnerWidth>8)
  - // Where TrayInFrame is set, how far Start, Task View, the app buttons and the overflow button move. With Left alignment, the widgets button follows them, so they also move past it.
  - DockItemOffset=($DockOffset+($LeftAligned?$WidgetW:0))
  - // Where TrayInFrame is set, how far the widgets button moves, which keeps it before the dock with Left alignment too.
  - WidgetsOffset=(max($DockOffset-$PillPad-$PillGap,0)-($LeftAligned?RepeaterWidth-$TrayW-$WidgetW:0))
  - // The search box and the tray sit in the same kind of taskbar item. Each one tags itself, and its containers read the nearest tag.
  - IsSearch=(ExtKind==`search`)
  - SearchRadius=max(16,min(24,TaskHeight/4))
  - SearchFill=<WindhawkBlur BlurAmount="5" TintColor="#39101010" TintSaturation="1.5"/>
  - SearchRim=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#70D3D3D3" Offset="0.0" /><GradientStop Color="#50404040" Offset="0.1" /><GradientStop Color="#60404040" Offset="0.25" /><GradientStop Color="#70202020" Offset="0.5" /><GradientStop Color="#90404040" Offset="0.75" /><GradientStop Color="#90404040" Offset="0.9" /><GradientStop Color="#70D3D3D3" Offset="1" /></LinearGradientBrush>
  - OverflowRows=(OverflowGridHyt==``?1:OverflowRowHyt==``?1:OverflowRowHyt>0?OverflowGridHyt/OverflowRowHyt:1)
  - FlyoutRadius=(FlyoutHyt==``?35:FlyoutHyt>500?max(33,min(36,FlyoutHyt*0.058)):FlyoutHyt>300?max(36,min(39,FlyoutHyt*0.0925)):max(39,min(48,FlyoutHyt*0.31)))
controlStyles:
  - target: Grid#LayoutRoot
    styles:
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
  - target: Border#BackgroundBorder
    styles:
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground
    styles:
      - Margin={{taskbarDock==`vertical`?skip():$TrayInFrame?max($DockOffset+$WidgetW-$PillPad,0):-40}},0,{{$TrayInFrame?max(containerGridWidth-$DockOffset-RepeaterWidth-$PillPad-$PillGap,0)+max($TrayW+$PillGap,0):-40}},{{$TrayInFrame?6:0}}
      - Shadow:=<ThemeShadow />
      - Translation={{$TrayInFrame?`0,0,56`:`0,0,0`}}
      - CornerRadius={{$TrayInFrame?($PillHeight/4)*2:skip()}}
      - // Where TrayInFrame is set, this element has the dock's bounds and casts its shadow, since it clips the grid's shadow to its bounds.
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>containerGridWidth
      - ActualHeight=>TaskHeight
  - target: :root > ScrollViewer > ScrollContentPresenter > Border > Grid
    styles:
      - ColumnDefinitions:=<ColumnDefinitionCollection><ColumnDefinition Width="*"/><ColumnDefinition Width="Auto"/><ColumnDefinition Width="*"/><ColumnDefinition Width="Auto"/><ColumnDefinition Width="Auto"/></ColumnDefinitionCollection>
      - HorizontalAlignment=Stretch
  - target: Taskbar.TaskbarFrame > Grid#RootGrid@DockingStates
    styles:
      - Tag=horizontal
      - Tag@DockedLeft=vertical
      - Tag@DockedRight=vertical
      - Tag=>taskbarDock
  - target: Taskbar.TaskbarExtensionElement > ContentPresenter > SystemTray.SystemTrayFrame
    styles:
      - ActualWidth=>TrayInFrameWidth
      - Tag=tray
      - Tag=>ExtKind
  - target: Taskbar.TaskbarExtensionElement > ContentPresenter > ComposerTaskbarUX.SystemComposerEntryButton, Taskbar.TaskbarExtensionElement > ContentPresenter > SearchUx.SearchUI.SearchButtonControl
    styles:
      - Tag=search
      - Tag=>ExtKind
  - target: Taskbar.TaskbarFrame
    styles:
      - Width={{taskbarDock==`vertical`?skip():`Auto`}}
      - HorizontalAlignment={{$TrayInFrame?`Left`:`Center`}}
      - MinWidth={{$TrayInFrame?containerGridWidth:skip()}}
      - // Spans the taskbar, so that an auto-hidden taskbar comes back wherever the pointer reaches the screen edge.
      - MaxWidth={{$TrayInFrame?containerGridWidth:containerGridWidth>0?max(containerGridWidth-2*(trayWidth+50),100):`Infinity`}}
      - Grid.Column=1
      - Transitions:=<TransitionCollection><RepositionThemeTransition IsStaggeringEnabled="False"/></TransitionCollection>
      - // Moves the buttons together with the dock when its width changes. Explorer's slide animation would leave them outside of the resized dock for a moment.
  - target: Taskbar.TaskbarFrame > Grid#RootGrid
    styles:
      - Padding={{taskbarDock==`vertical`?skip():$TrayInFrame?0:`41,0,41,0`}}
      - Margin=0,0,0,{{$TrayInFrame?0:6}}
      - // Where TrayInFrame is set, the dock background and the repeater take the bottom margin instead, since an auto-hidden taskbar doesn't come back on hover while the root grid has vertical margins.
      - Background:=Transparent
      - HorizontalAlignment={{taskbarDock==`vertical`?skip():$TrayInFrame?`Stretch`:`Center`}}
      - // Where TrayInFrame is set, spans the frame, which leaves room for the dock background.
      - Width=Auto
      - ActualHeight=>TaskHeight2
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - Margin={{$TrayInFrame?`0,0,0,6`:skip()}}
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - MaxWidth={{$TrayInFrame?(containerGridWidth>0?max(containerGridWidth-2*(trayWidth+$PillPad+$PillGap),100)+$TrayW+$WidgetW:skip()):skip()}}
      - ActualWidth=>RepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton
    styles:
      - Margin={{$TrayInFrame?$DockItemOffset:skip()}},0,{{$TrayInFrame?-$DockItemOffset:skip()}},0
      - Transitions:=<TransitionCollection><RepositionThemeTransition IsStaggeringEnabled="False"/></TransitionCollection>
      - // Moves each item by its offset. The negative right margin keeps the item's width, and so the repeater's, independent of the offset.
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskbarExtensionElement
    styles:
      - Margin={{$TrayInFrame?($IsSearch?$DockItemOffset:$DockOffset):skip()}},0,{{$TrayInFrame?-($IsSearch?$DockItemOffset:$DockOffset):skip()}},0
      - // Also replaces the gap Explorer adds before the tray.
      - RenderTransform:={{$IsSearch?skip():`<TransformGroup><RotateTransform Angle="0"/><RotateTransform Angle="0"/><RotateTransform Angle="0"/><RotateTransform Angle="0"/></TransformGroup>`}}
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid
    styles:
      - Shadow:=<ThemeShadow />
      - Translation={{$TrayInFrame?`0,0,0`:`0,0,56`}}
      - Height={{taskbarDock==`vertical`?skip():TaskHeight2}}
      - CornerRadius={{taskbarDock==`vertical`?skip():($PillHeight/4)*2}}
      - Margin={{$TrayInFrame?-$ShadowPad:skip()}},0,{{-$ShadowPad}},-6
      - // Where TrayInFrame is set, the grid reaches ShadowPad past the dock and down to the taskbar's bottom edge, and the rectangles below draw the dock inside it.
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid > Rectangle#BackgroundFill, Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid > Rectangle#BackgroundStroke
    styles:
      - Margin={{$TrayInFrame?$ShadowPad:skip()}},0,{{$ShadowPad}},6
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid > Rectangle#BackgroundFill
    styles:
      - Fill:=<WindhawkBlur BlurAmount="3" TintColor="#14090909" TintSaturation="1.2"/>
      - RadiusX={{(TaskHeight/4)*2.1}}
      - RadiusY={{(TaskHeight/4)*2.1}}
      - StrokeThickness=1
      - Canvas.ZIndex=1
      - Stroke:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#69E0E0E0" Offset="0.0" /><GradientStop Color="#70707070" Offset="0.1" /><GradientStop Color="#50505050" Offset="0.25" /><GradientStop Color="#70292929" Offset="0.5" /><GradientStop Color="#50505050" Offset="0.75" /><GradientStop Color="#70707070" Offset="0.9" /><GradientStop Color="#65D0D0D0" Offset="1" /></LinearGradientBrush>
      - // Low blur top layer
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Taskbar.TaskbarBackground > Grid > Rectangle#BackgroundStroke
    styles:
      - Visibility=Visible
      - Stroke:=<WindhawkBlur BlurAmount="25" TintColor="#00000000"/>
      - StrokeThickness=6
      - RadiusX={{(TaskHeight/4.1)*2}}
      - RadiusY={{(TaskHeight/4.1)*2}}
      - Canvas.ZIndex=-1
      - VerticalAlignment=Stretch
      - HorizontalAlignment=Stretch
      - Height=NaN
      - Fill:=Transparent
      - // Control the liquid glass effect in main pill, because it's thick high blur border also sits beneath my low blur top layer, & also sits inside the boundaries of low blur top layer
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<WindhawkBlur BlurAmount="5" TintColor="#39101010" TintSaturation="1.5"/>
      - CornerRadius={{(TaskHeight/4)*1.78}}
      - BorderThickness=1.2,1,1.2,1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#70D3D3D3" Offset="0.0" /><GradientStop Color="#50404040" Offset="0.1" /><GradientStop Color="#60404040" Offset="0.25" /><GradientStop Color="#70202020" Offset="0.5" /><GradientStop Color="#90404040" Offset="0.75" /><GradientStop Color="#90404040" Offset="0.9" /><GradientStop Color="#70D3D3D3" Offset="1" /></LinearGradientBrush>
      - Padding={{taskbarDock==`vertical`?skip():`11,0,10,0`}}
      - Margin={{$TrayShadowPad}},{{$TrayInFrame?-2:1}},{{$TrayShadowPad}},{{$TrayInFrame?0.9:-2.1}}
      - // Where TrayInFrame is set, keeps the tray in place in the larger, lower tray frame, see below.
      - VerticalAlignment=Center
      - Height={{taskbarDock==`vertical`?skip():$PillHeight-3}}
      - ActualWidth=>trayWidth
  - target: SystemTray.SystemTrayFrame
    styles:
      - HorizontalAlignment=Left
      - Margin={{taskbarDock==`vertical`?skip():$TrayInFrame?-$TrayShadowPad:50}},0,{{-$TrayShadowPad}},{{$TrayInFrame?-6:-3}}
      - // Where TrayInFrame is set, the frame reaches TrayShadowPad past the tray, and moves down to the taskbar's bottom edge, since Explorer gives it the taskbar's height.
      - Grid.Column=2
  - target: Taskbar.TaskbarExtensionElement > ContentPresenter
    styles:
      - Shadow:=<ThemeShadow />
      - ActualWidth=>PresW
      - Translation={{$IsSearch?`0,0,0`:PresW>0?`0,0,16`:`0,0,0`}}
      - // Lower than the other pills' 56, which leaves an unshadowed strip under the tray. Zero for the empty item of the hidden search button, which matches this target too and would cast a ring behind the dock.
      - CornerRadius={{$IsSearch?skip():(TaskHeight/4)*1.78}}
      - Height={{taskbarDock==`vertical`?skip():$IsSearch?skip():$PillHeight-2.5}}
      - VerticalAlignment=Center
      - Background=Transparent
      - Margin={{$TrayInFrame?($IsSearch?skip():$PillPad+$PillGap):skip()}},0,{{$IsSearch?skip():-($PillPad+$PillGap)}},-3
      - // Controls shadow behind system tray & solves it's clicking issues.
  - target: Border#MultiWindowElement
    styles:
      - Visibility=Collapsed
  - target: Taskbar.AugmentedEntryPointButton#AugmentedEntryPointButton > Taskbar.TaskListButtonPanel#ExperienceToggleButtonRootPanel > Grid > Border#BackgroundElement, Taskbar.AugmentedEntryPointButton#AugmentedEntryPointButton > Taskbar.TaskListButtonPanel#ExperienceToggleButtonRootPanel > Border#BackgroundElement
    styles:
      - Margin=0
      - BorderThickness=0
  - target: Windows.UI.Xaml.Controls.Grid#AugmentedEntryPointContentGrid
    styles:
      - Margin=12,0,0,0
      - HorizontalAlignment=Left
  - target: Taskbar.AugmentedEntryPointButton#AugmentedEntryPointButton
    styles:
      - ActualWidth=>WidgetsWidth
      - Margin={{$TrayInFrame?-$ShadowPad:0}},0,{{$TrayInFrame?-$ShadowPad:0}},{{$TrayInFrame?-6:0}}
      - // Where TrayInFrame is set, the button reaches ShadowPad past its pill and down to the taskbar's bottom edge, and the pill is inset by as much below.
      - RenderTransform:=<TransformGroup><RotateTransform Angle="0"/><RotateTransform Angle="0"/><RotateTransform Angle="0"/><TranslateTransform X="{{$TrayInFrame?$WidgetsOffset:0}}"/></TransformGroup>
      - // Where TrayInFrame is set, moves the button by WidgetsOffset. The Taskbar Dock Animation mod only uses the first three transforms.
  - target: Taskbar.AugmentedEntryPointButton#AugmentedEntryPointButton > Taskbar.TaskListButtonPanel#ExperienceToggleButtonRootPanel
    styles:
      - Shadow:=<ThemeShadow />
      - Translation=0,0,56
      - Margin={{taskbarDock==`vertical`?skip():$TrayInFrame?$ShadowPad:-400}},0,{{$ShadowPad}},{{$TrayInFrame?6:0}}
      - Height={{taskbarDock==`vertical`?skip():$PillHeight}}
      - MinWidth={{taskbarDock==`vertical`?skip():80}}
      - MaxWidth=200
      - Width=Auto
      - Padding=0
      - Background:=<WindhawkBlur BlurAmount="5" TintColor="#39101010" TintSaturation="1.5"/>
      - CornerRadius={{(TaskHeight/4)*1.8}}
      - BorderThickness=1.2,1,1.2,1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#70D3D3D3" Offset="0.0" /><GradientStop Color="#50404040" Offset="0.1" /><GradientStop Color="#60404040" Offset="0.25" /><GradientStop Color="#70202020" Offset="0.5" /><GradientStop Color="#90404040" Offset="0.75" /><GradientStop Color="#90404040" Offset="0.9" /><GradientStop Color="#70C1C1C1" Offset="1" /></LinearGradientBrush>
  - target: Grid#IconPanel@RunningIndicatorStates > Rectangle#RunningIndicator, Taskbar.TaskListLabeledButtonPanel@RunningIndicatorStates > Rectangle#RunningIndicator
    styles:
      - Width={{ max(4.5, min(7, TaskHeight * 0.065)) }}
      - Width@ActiveRunningIndicator={{ max(10, min(14.5, TaskHeight * 0.145)) }}
      - Height={{ max(4.2, min(7, TaskHeight * 0.061)) }}
      - Fill@Inactive=#50ffffff
      - RenderTransform:=<TranslateTransform X="0" Y="1.2" />
  - target: Taskbar.Gripper#GripperControl
    styles:
      - MinWidth=24
  - target: MenuFlyoutPresenter
    styles:
      - CornerRadius={{$FlyoutRadius}}
      - ActualHeight=>FlyoutHyt
      - // Bottom Shadow layer for Win+X flyout
  - target: MenuFlyoutPresenter > Border
    styles:
      - Background:=<WindhawkBlur BlurAmount="5" TintColor="#2F131313"/>
      - BorderThickness=1,1,1,1
      - CornerRadius={{$FlyoutRadius}}
      - Padding=5,9,6,9
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#59D3D3D3" Offset="0.0" /><GradientStop Color="#45494949" Offset="0.1" /><GradientStop Color="#50202020" Offset="0.25" /><GradientStop Color="#50101010" Offset="0.5" /><GradientStop Color="#50202020" Offset="0.75" /><GradientStop Color="#45494949" Offset="0.9" /><GradientStop Color="#50D3D3D3" Offset="1" /></LinearGradientBrush>
      - // Win+X flyout + subflyouts
  - target: MenuFlyoutPresenter[1] > Border
    styles:
      - Transitions:=<TransitionCollection><EntranceThemeTransition FromHorizontalOffset="-30" FromVerticalOffset="100" /></TransitionCollection>
      - // Win+X main flyout animation (no subflyouts)
  - target: MenuFlyoutItem > Grid#LayoutRoot@CommonStates
    styles:
      - CornerRadius=14.5
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.15" />
      - Background:=<SolidColorBrush Color="#00808080" Opacity="0.65" />
      - Background@Normal:=<SolidColorBrush Color="#00808080" Opacity="0.65" />
      - Background@PointerOver:=<SolidColorBrush Color="{ThemeResource SystemAccentColorLight1}" Opacity="0.65" />
      - Background@Pressed:=<SolidColorBrush Color="{ThemeResource SystemAccentColorLight1}" Opacity="0.8" />
      - Background@Disabled:=<SolidColorBrush Color="#00808080" Opacity="0.65" />
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform:=<ScaleTransform ScaleX="1.0" ScaleY="1.0" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.015" ScaleY="1.015" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.98" ScaleY="0.98" />
      - // Hover highlight pill for normal taskbar / Win+X right-click options
  - target: MenuFlyoutSubItem > Grid#LayoutRoot@CommonStates
    styles:
      - CornerRadius=14.5
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.15" />
      - Background:=<SolidColorBrush Color="#00808080" Opacity="0.65" />
      - Background@Normal:=<SolidColorBrush Color="#00808080" Opacity="0.65" />
      - Background@PointerOver:=<SolidColorBrush Color="{ThemeResource SystemAccentColorLight1}" Opacity="0.65" />
      - Background@Pressed:=<SolidColorBrush Color="{ThemeResource SystemAccentColorLight1}" Opacity="0.8" />
      - Background@SubMenuOpened:=<SolidColorBrush Color="{ThemeResource SystemAccentColorLight1}" Opacity="0.65" />
      - Background@Disabled:=<SolidColorBrush Color="#00808080" Opacity="0.65" />
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform:=<ScaleTransform ScaleX="1.0" ScaleY="1.0" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.015" ScaleY="1.015" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.98" ScaleY="0.98" />
      - // Hover highlight pill for expandable submenu options (e.g. "Shut down or sign out")
  - target: ToggleMenuFlyoutItem > Grid#LayoutRoot@CommonStates
    styles:
      - CornerRadius=14.5
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.15" />
      - Background:=<SolidColorBrush Color="#00808080" Opacity="0.65" />
      - Background@Normal:=<SolidColorBrush Color="#00808080" Opacity="0.65" />
      - Background@PointerOver:=<SolidColorBrush Color="{ThemeResource SystemAccentColorLight1}" Opacity="0.65" />
      - Background@Pressed:=<SolidColorBrush Color="{ThemeResource SystemAccentColorLight1}" Opacity="0.8" />
      - Background@Disabled:=<SolidColorBrush Color="#00808080" Opacity="0.65" />
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform:=<ScaleTransform ScaleX="1.0" ScaleY="1.0" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.015" ScaleY="1.015" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.98" ScaleY="0.98" />
      - // Hover highlight pill for toggle right-click options
  - target: ScrollViewer#MenuFlyoutPresenterScrollViewer > Border > Grid > ScrollContentPresenter > ItemsPresenter > StackPanel
    styles:
      - ChildrenTransitions:=<TransitionCollection><EntranceThemeTransition IsStaggeringEnabled="False" FromHorizontalOffset="-30" FromVerticalOffset="20" /></TransitionCollection>
      - // Applies animation to some stuff, one I know is Win+X flyout & secondary flyout from win+x flyout
  - target: Grid#ConfirmatorMainGrid
    styles:
      - Background:=<WindhawkBlur BlurAmount="5" TintColor="#1C101010" TintSaturation="1.5"/>
      - CornerRadius=34
      - ActualWidth=>FlyWid
      - ActualHeight=>FlyHyt
      - BorderThickness=1,1,1,0.5
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#70D3D3D3" Offset="0.0" /><GradientStop Color="#50454545" Offset="0.16" /><GradientStop Color="#50404040" Offset="0.28" /><GradientStop Color="#70101010" Offset="0.5" /><GradientStop Color="#50404040" Offset="0.72" /><GradientStop Color="#50404040" Offset="0.84" /><GradientStop Color="#70D3D3D3" Offset="1" /></LinearGradientBrush>
      - RenderTransform:=<ScaleTransform ScaleX="1.12" ScaleY="1.15" />
      - RenderTransformOrigin=0.5,0
      - Margin=7,0,13,140
      - MinHeight=53
      - MinWidth=180
      - Padding={{ max(8, min(10, FlyWid * 0.035)) }},{{ max(0, min(2, FlyHyt * 0.02)) }},{{ max(8, min(10, FlyWid * 0.035)) }},{{ max(0, min(2, FlyHyt * 0.02)) }}
  - target: Windows.UI.Xaml.Shapes.Rectangle#HorizontalTrackRect
    styles:
      - Height=21
      - RadiusX=10.5
      - RadiusY=10.5
      - Fill:=<WindhawkBlur BlurAmount="18" TintColor="#35252525"/>
      - Stroke:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#809F9F9F" Offset="0.0" /><GradientStop Color="#10696969" Offset="0.5" /><GradientStop Color="#809F9F9F" Offset="1" /></LinearGradientBrush>
      - StrokeThickness=1
      - Margin=0.5
  - target: Windows.UI.Xaml.Shapes.Rectangle#HorizontalDecreaseRect
    styles:
      - Height=20
      - RadiusX=10
      - RadiusY=10
  - target: Grid#TextConfirmator
    styles:
      - MinHeight=63
      - VerticalAlignment=Center
      - HorizontalAlignment=Center
  - target: TextBlock#confirmatorText
    styles:
      - FontSize=16
      - FontWeight=Medium
      - VerticalAlignment=Center
      - HorizontalAlignment=Center
  - target: MenuFlyoutItem
    styles:
      - FontSize=14
      - FontWeight=Medium
  - target: MenuFlyoutSubItem
    styles:
      - FontSize=14
      - FontWeight=Medium
  - target: Taskbar.TaskbarFrame > Grid#RootGrid > Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton#OverflowButton
    styles:
      - Background:=Transparent
  - target: Border#OverflowFlyoutBackgroundBorder
    styles:
      - Background:=<WindhawkBlur BlurAmount="5" TintColor="#15101010" TintSaturation="1.5"/>
      - BorderThickness=1
      - CornerRadius={{ max(27, min(50, (OverflowHeight / 2) * 1)) }}
      - ActualHeight=>OverflowHeight
      - Margin={{ max(-8, min(-4, -4 - ($OverflowRows - 1) * 10)) }},{{ max(-8, min(-4, -4 - ($OverflowRows - 1) * 4.5)) }},{{ max(-8, min(-4, -4 - ($OverflowRows - 1) * 10)) }},{{ max(-9, min(-4, -4 - ($OverflowRows - 1) * 5)) }}
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#70D3D3D3" Offset="0.0" /><GradientStop Color="#50404040" Offset="0.15" /><GradientStop Color="#45404040" Offset="0.28" /><GradientStop Color="#55252525" Offset="0.5" /><GradientStop Color="#45404040" Offset="0.72" /><GradientStop Color="#50404040" Offset="0.85" /><GradientStop Color="#70C1C1C1" Offset="1" /></LinearGradientBrush>
  - target: SystemTray.NotificationAreaOverflow > Grid#OverflowRootGrid > ItemsControl#OverflowItemsControl > ItemsPresenter > WrapGrid > ContentPresenter
    styles:
      - ActualHeight=>OverflowRowHyt
      - RenderTransform:=<ScaleTransform ScaleX="1.2" ScaleY="1.2" />
      - RenderTransformOrigin=0.5,0.5
  - target: SystemTray.NotificationAreaOverflow > Grid#OverflowRootGrid > ItemsControl#OverflowItemsControl > ItemsPresenter > WrapGrid
    styles:
      - ActualHeight=>OverflowGridHyt
      - ChildrenTransitions:=<TransitionCollection><RepositionThemeTransition /></TransitionCollection>
  - target: WindowsInternal.ComposableShell.Experiences.TextInput.Common.InputSwitcher > ContentControl > ContentPresenter > Grid
    styles:
      - Background:=<WindhawkBlur BlurAmount="5" TintColor="#1C101010"/>
  - target: WindowsInternal.ComposableShell.Experiences.TextInput.Common.InputSwitcher > ContentControl > ContentPresenter > Grid > Grid
    styles:
      - Background=Transparent
  - target: Windows.UI.Xaml.Controls.ToolTip > Windows.UI.Xaml.Controls.ContentPresenter#LayoutRoot
    styles:
      - Background:=<WindhawkBlur BlurAmount="4" TintColor="#20000000" TintSaturation="1.5"/>
      - BorderThickness=1
      - CornerRadius={{ max(19, min(40, (TooltipHeight / 2) * 1)) }}
      - ActualHeight=>TooltipHeight
      - Padding={{ max(16, min(23, TooltipHeight * 0.35)) }},{{ max(9, min(11.5, TooltipHeight * 0.2)) }},{{ max(16, min(22, TooltipHeight * 0.35)) }},{{ max(9.5, min(12, TooltipHeight * 0.22)) }}
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#70D3D3D3" Offset="0.0" /><GradientStop Color="#59505050" Offset="0.15" /><GradientStop Color="#60404040" Offset="0.28" /><GradientStop Color="#60202020" Offset="0.5" /><GradientStop Color="#60404040" Offset="0.72" /><GradientStop Color="#50595959" Offset="0.85" /><GradientStop Color="#70C1C1C1" Offset="1" /></LinearGradientBrush>
      - FontSize=14
      - FontWeight=Medium
      - Transitions:=<TransitionCollection><EntranceThemeTransition FromHorizontalOffset="0" FromVerticalOffset="20" /></TransitionCollection>
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#IconsRepeater > Windows.UI.Xaml.Controls.Image
    styles:
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform:=<ScaleTransform ScaleX="1.35" ScaleY="1.35" />
      - Margin={{ max(3, min(5, HoverFlyHyt * 0.019)) }},{{ max(1, min(2, HoverFlyHyt * 0.0065)) }},0,0
  - target: Taskbar.TaskbarBackground#HoverFlyoutBackgroundControl > Grid > Rectangle#BackgroundFill
    styles:
      - Fill:=<WindhawkBlur BlurAmount="3.5" TintColor="#1D101010" TintSaturation="1.3"/>
      - RadiusX={{$HoverFlyRadius}}
      - RadiusY={{$HoverFlyRadius}}
      - StrokeThickness:=1
      - Stroke:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#70C0C0C0" Offset="0.0" /><GradientStop Color="#60696969" Offset="0.5" /><GradientStop Color="#50505050" Offset="1" /></LinearGradientBrush>
  - target: Taskbar.TaskbarBackground#HoverFlyoutBackgroundControl > Grid > Rectangle#BackgroundStroke
    styles:
      - Visibility=Visible
      - Stroke:=<WindhawkBlur BlurAmount="30" TintColor="#10303030"/>
      - StrokeThickness=6
      - RadiusX={{$HoverFlyRadius - 4}}
      - RadiusY={{$HoverFlyRadius - 4}}
      - Canvas.ZIndex=-1
      - VerticalAlignment=Stretch
      - HorizontalAlignment=Stretch
      - Height=NaN
      - Margin=0,1,0,0
      - Fill:=Transparent
  - target: Border#HoverFlyoutBackground
    styles:
      - ActualHeight=>HoverFlyHyt
      - Background:=Transparent
      - BorderThickness=0
      - CornerRadius={{$HoverFlyRadius}}
  - target: ContentPresenter#HoverFlyoutContent
    styles:
      - CornerRadius={{$HoverFlyRadius - 4}}
      - BorderThickness=0
      - Padding=5,2,5,7
      - Margin:=1
      - Background:=Transparent
  - target: Taskbar.ThumbBarButton#ThumbBarButton
    styles:
      - Margin=-2,{{$ThumbTopGap}},-2,0
      - MinWidth={{$ThumbBtnW}}
      - Height={{$ThumbBtnH}}
      - // -2 DIPs on each side cancels ThumbBarRepeater's native 4 DIP spacing across all DPI scales
  - target: Taskbar.ThumbBarButton#ThumbBarButton[6], Taskbar.ThumbBarButton#ThumbBarButton[7]
    styles:
      - ActualHeight=>ManyThumbBtns
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#ThumbBarRepeater
    styles:
      - ActualWidth=>ThumbBarW
  - target: Taskbar.TaskItemThumbnailView
    styles:
      - CharacterSpacing=>ThumbBarW
      - // Always 0. A thumbnail without a toolbar gets this value instead of the toolbar width of another thumbnail.
  - target: Taskbar.ThumbBarButton#ThumbBarButton > ContentPresenter#BorderElement@CommonStates
    styles:
      - CornerRadius={{$ThumbPillR}}
      - Margin=2
      - BorderThickness=0
      - Background:=Transparent
      - Background@PointerOver:=<WindhawkBlur BlurAmount="12" TintColor="#49B0B0B0" TintSaturation="1.5" />
      - Background@Pressed:=<WindhawkBlur BlurAmount="12" TintColor="#30505050" TintSaturation="1.5" />
  - target: Taskbar.ThumbBarButton#ThumbBarButton > ContentPresenter#BorderElement@CommonStates > Image
    styles:
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform:=<ScaleTransform ScaleX="1" ScaleY="1" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.3" ScaleY="1.3" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="1.0" ScaleY="1.0" />
  - target: WindowsInternal.ComposableShell.Experiences.Switcher.SwitchItemControl > Windows.UI.Xaml.Controls.Grid#Root
    styles:
      - ActualHeight=>AltCardHyt
  - target: WindowsInternal.ComposableShell.Experiences.Switcher.SwitchItemControl > Windows.UI.Xaml.Controls.Grid#Root > Windows.UI.Xaml.Controls.Image#IconImage
    styles:
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform:=<ScaleTransform ScaleX="1.35" ScaleY="1.35" />
      - Margin={{ max(12, min(18, AltCardHyt * 0.057)) }},{{ max(4, min(7, AltCardHyt * 0.019)) }},{{ max(9, min(14, AltCardHyt * 0.047)) }},{{ max(2, min(3.5, AltCardHyt * 0.0095)) }}
  - target: WindowsInternal.ComposableShell.Experiences.Switcher.AltTab > Grid#ModalRootGrid > Border#BackgroundElement
    styles:
      - CornerRadius={{ max(68, min(90, (AltTabHeight / 5) * 1.75)) }}
      - ActualHeight=>AltTabHeight
      - BorderThickness=0
      - Background=Transparent
      - Shadow:=<ThemeShadow />
      - Translation=0,0,64
      - Transitions:=<TransitionCollection><EntranceThemeTransition FromHorizontalOffset="0" FromVerticalOffset="30" /></TransitionCollection>
  - target: WindowsInternal.ComposableShell.Experiences.Switcher.AltTab > Grid#ModalRootGrid > Border#BackgroundElement > WindowsInternal.ComposableShell.Experiences.Switcher.SwitchItemList
    styles:
      - Background:=<WindhawkBlur BlurAmount="6" TintColor="#20000000" TintSaturation="1.5"/>
      - CornerRadius={{ max(68, min(90, (AltTabHeight / 5) * 1.75)) }}
      - BorderThickness=1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#69D3D3D3" Offset="0.0" /><GradientStop Color="#5F303030" Offset="0.1" /><GradientStop Color="#70303030" Offset="0.5" /><GradientStop Color="#5F303030" Offset="0.9" /><GradientStop Color="#69D3D3D3" Offset="1" /></LinearGradientBrush>
  - target: WindowsInternal.ComposableShell.Experiences.Switcher.SwitchItemListViewItem > Grid > Border
    styles:
      - CornerRadius=25,25,12,12
      - Background:=<WindhawkBlur BlurAmount="18" TintColor="#701F1F1F"/>
      - BorderThickness=1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#50C0C0C0" Offset="0.0" /><GradientStop Color="#509F9F9F" Offset="0.1" /><GradientStop Color="#50707070" Offset="0.5" /><GradientStop Color="#55505050" Offset="0.9" /><GradientStop Color="#69404040" Offset="1" /></LinearGradientBrush>
      - // Controls bg, border, etc of layer behind app windows in alt+tab flyout & win+tab page.
  - target: Microsoft.UI.Xaml.Controls.AnimatedIcon#VolumeIcon
    styles:
      - Width=20
      - Height=20
      - VerticalAlignment=Center
      - Margin=3,0,-1.2,0
  - target: Microsoft.UI.Xaml.Controls.AnimatedIcon#BrightnessIcon
    styles:
      - Width=21
      - Height=21
  - target: Windows.UI.Xaml.Controls.Border#SnapBarBorder
    styles:
      - Background:=<WindhawkBlur BlurAmount="5" TintColor="#1B242424" TintSaturation="1.5"/>
      - BorderThickness=1.2,1,1.2,1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#60D3D3D3" Offset="0.0" /><GradientStop Color="#4F494949" Offset="0.1" /><GradientStop Color="#60505050" Offset="0.5" /><GradientStop Color="#4F494949" Offset="0.9" /><GradientStop Color="#60D3D3D3" Offset="1" /></LinearGradientBrush>
      - CornerRadius=27
      - Margin=0
      - Padding=-30,0,-30,0
  - target: WindowsInternal.ComposableShell.Experiences.Switcher.SnapAssistList > Grid
    styles:
      - Margin=2
      - CornerRadius={{ max(19.5, min(34.5, SnapAssistHyt * 0.049)) }}
      - Shadow:=<ThemeShadow />
      - Translation=0,0,64
  - target: WindowsInternal.ComposableShell.Experiences.Switcher.SnapAssistList > Grid > Border#ListBackground
    styles:
      - ActualHeight=>SnapAssistHyt
      - Background:=<WindhawkBlur BlurAmount="7" TintColor="#30181818" TintSaturation="1.5"/>
      - BorderThickness=1.2,1,1.2,1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#70D3D3D3" Offset="0.0" /><GradientStop Color="#4F494949" Offset="0.15" /><GradientStop Color="#50505050" Offset="0.5" /><GradientStop Color="#4F494949" Offset="0.85" /><GradientStop Color="#70C1C1C1" Offset="1" /></LinearGradientBrush>
      - CornerRadius={{ max(20, min(35, SnapAssistHyt * 0.05)) }}
      - Margin=0,0,0,2
      - Padding=0
      - Shadow:=<ThemeShadow />
      - Translation=0,0,64
      - // Main Background of Snap Assist
  - target: Border#BackgroundDimmingLayer
    styles:
      - Background:=<WindhawkBlur BlurAmount="5" TintColor="#191F1F1F" TintSaturation="1.5"/>
      - //Desktop Switcher's main bg layer
  - target: Border#VirtualDesktopSwitcherBackground
    styles:
      - Background:=Transparent
      - CornerRadius=40.5
      - Margin=0
      - BorderThickness=7
      - BorderBrush:=<WindhawkBlur BlurAmount="35" TintColor="#2D101010" TintSaturation="1.5"/>
      - // Taskview flyout background
  - target: ScrollViewer > ScrollContentPresenter > Border > WindowsInternal.ComposableShell.Experiences.Switcher.VirtualDesktopBarElement > Grid#GridElement > ScrollViewer#DesktopsListScrollViewer
    styles:
      - // A layer containing all open desktops windows inside task view flyout
      - Background:=<WindhawkBlur BlurAmount="3.5" TintColor="#2D101010" TintSaturation="1.3"/>
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#69D3D3D3" Offset="0.0" /><GradientStop Color="#5F303030" Offset="0.1" /><GradientStop Color="#70202020" Offset="0.5" /><GradientStop Color="#5F303030" Offset="0.9" /><GradientStop Color="#69D3D3D3" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1
      - Margin=0
      - CornerRadius=40
      - Padding=5,2,5,2
  - target: WindowsInternal.ComposableShell.Experiences.Switcher.SwitchItemElement > Windows.UI.Xaml.Controls.Grid#RootGrid > Windows.UI.Xaml.Controls.Grid#TitleGrid
    styles:
      - ActualHeight=>WinTabTitleHyt
  - target: WindowsInternal.ComposableShell.Experiences.Switcher.SwitchItemElement > Windows.UI.Xaml.Controls.Grid#RootGrid > Windows.UI.Xaml.Controls.Grid#TitleGrid > Windows.UI.Xaml.Controls.Image#IconImage
    styles:
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform:=<ScaleTransform ScaleX="1.35" ScaleY="1.35" />
      - Margin={{ max(12, min(18, WinTabTitleHyt * 0.315)) }},{{ max(3, min(5, WinTabTitleHyt * 0.08)) }},{{ max(7, min(11, WinTabTitleHyt * 0.185)) }},{{ max(1, min(2, WinTabTitleHyt * 0.026)) }}
  - target: Border#VirtualDesktopBarBackground
    styles:
      - Background:=<WindhawkBlur BlurAmount="15" TintColor="#3B242424" TintSaturation="1.5" />
      - BorderThickness=1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#50DDDDDD" Offset="0.0" /><GradientStop Color="#0C696969" Offset="0.28" /><GradientStop Color="#50C1C1C1" Offset="1" /></LinearGradientBrush>
      - Margin=45,-5,45,-2
      - CornerRadius=45
      - Shadow:=<ThemeShadow />
      - Translation=0,0,64
      - // Desktop bar that appears at bottom showing all the different desktops opened
  - target: TextBlock#VirtualDesktopNameBlock
    styles:
      - Margin=15,8,0,5
      - FontSize=14
      - //Desktop 1,2 header text in desktop bar's opened desktop boxes
  - target: WindowsInternal.ComposableShell.Experiences.Switcher.NewVirtualDesktopElementThemed > Grid#MainGrid > TextBlock
    styles:
      - Margin=15,8,0,0
      - FontSize=14
      - //New Desktop header text in desktop bar's new desktop opener box
  - target: WindowsInternal.ComposableShell.Experiences.Switcher.VirtualDesktopListViewItem
    styles:
      - CornerRadius=23
  - target: Windows.UI.Xaml.Controls.Primitives.ListViewItemPresenter#Root > Border
    styles:
      - CornerRadius=23
  - target: WindowsInternal.ComposableShell.Experiences.Switcher.VirtualDesktopElementThemed > Grid#MainGrid@CommonStates > Border#MainBorder
    styles:
      - CornerRadius=23
      - Background=Transparent
  - target: WindowsInternal.ComposableShell.Experiences.Switcher.VirtualDesktopElementThemed > Grid#MainGrid > Border#MainBorder
    styles:
      - CornerRadius=23
      - Background=Transparent
  - target: WindowsInternal.ComposableShell.Experiences.Switcher.NewVirtualDesktopElementThemed > Grid#MainGrid > Border#MainBorder
    styles:
      - CornerRadius=23
  - target: WindowsInternal.ComposableShell.Experiences.Switcher.VirtualDesktopElementThemed > Grid#MainGrid > Border#BorderHighlight
    styles:
      - CornerRadius=23
      - Background:=<SolidColorBrush Color="#65252525"/>
      - BorderThickness=1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#50C1C1C1" Offset="0.0" /><GradientStop Color="#20696969" Offset="0.5" /><GradientStop Color="#50AFAFAF" Offset="1" /></LinearGradientBrush>
      - // Target for active "Desktop 1" "Desktop 2" background, etc
  - target: WindowsInternal.ComposableShell.Experiences.Switcher.VirtualDesktopElementThemed > Grid#MainGrid > Button#VirtualDesktopElementCloseButton > ContentPresenter#ContentPresenter@CommonStates
    styles:
      - BorderThickness:=1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#70D3D3D3" Offset="0.0" /><GradientStop Color="#70404040" Offset="0.15" /><GradientStop Color="#85404040" Offset="0.28" /><GradientStop Color="#85252525" Offset="0.5" /><GradientStop Color="#85404040" Offset="0.72" /><GradientStop Color="#70404040" Offset="0.85" /><GradientStop Color="#70C1C1C1" Offset="1" /></LinearGradientBrush>
      - CornerRadius=13
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.15" />
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform:=<ScaleTransform ScaleX="1" ScaleY="1" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.06" ScaleY="1.06" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.94" ScaleY="0.94" />
  - target: WindowsInternal.ComposableShell.Experiences.Switcher.VirtualDesktopElementThemed > Grid#MainGrid > Button#VirtualDesktopElementCloseButton
    styles:
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform:=<ScaleTransform ScaleX="1.1" ScaleY="1.1" />
      - Margin=0,6,15,0
      - CornerRadius=13
      - Padding=-2
      - Background:=<WindhawkBlur BlurAmount="15" TintColor="#2F101010"/>
      - // Virtual Desktop close button container (size, alignment, margin, corner radius; keeps default background)
  - target: WindowsInternal.ComposableShell.Experiences.Switcher.VirtualDesktopElementThemed > Grid#MainGrid > Button#VirtualDesktopElementCloseButton > ContentPresenter#ContentPresenter > TextBlock
    styles:
      - // Virtual Desktop (Desktop 1, desktop 2, etc) close button "x" glyph (icon color and size)
  - target: WindowsInternal.ComposableShell.Experiences.Switcher.NewVirtualDesktopElementThemed > Grid#MainGrid > Border#BorderHighlight
    styles:
      - CornerRadius=23
      - Background:=<SolidColorBrush Color="#65252525"/>
      - BorderThickness=1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#50C1C1C1" Offset="0.0" /><GradientStop Color="#20696969" Offset="0.5" /><GradientStop Color="#50AFAFAF" Offset="1" /></LinearGradientBrush>
      - // Target for "New Desktop" button's background etc
  - target: WindowsInternal.ComposableShell.Experiences.Switcher.VirtualDesktopElementThemed > Grid#MainGrid > Border#ActiveDesktopPill
    styles:
      - Margin=0,0,0,2.5
      - Width=60
  - target: Taskbar.OverflowToggleButton
    styles:
      - MinWidth={{$TrayInFrame?70:60}}
      - Margin={{$TrayInFrame?$DockItemOffset:5}},0,{{$TrayInFrame?-$DockItemOffset:5}},0
      - // Where TrayInFrame is set, also moves the button with the dock's items, see DockItemOffset, and the minimum width includes the 5 on each side.
  - target: Grid#IconPanel@CommonStates > Border#BackgroundElement, Taskbar.TaskListLabeledButtonPanel@CommonStates > Border#BackgroundElement
    styles:
      - Background=Transparent
      - BorderBrush=Transparent
  - target: Taskbar.TaskListButtonPanel@CommonStates > Grid > Border#BackgroundElement, Taskbar.TaskListButtonPanel@CommonStates > Border#BackgroundElement
    styles:
      - BorderBrush=Transparent
      - Background=Transparent
  - target: SystemTray.ChevronIconView
    styles:
      - RenderTransform:=<TranslateTransform X="0" Y="0" />
  - target: SystemTray.Stack#ShowDesktopStack
    styles:
      - Visibility=1
  - target: ContentPresenter#ContentPresenter > Grid#ContentGrid > Microsoft.UI.Xaml.Controls.AnimatedVisualPlayer#LottieIcon
    styles:
      - Visibility=1
  - target: SystemTray.OmniButton#ControlCenterButton > Grid > ContentPresenter > ItemsPresenter > StackPanel > ContentPresenter[2] > SystemTray.IconView > Grid > Grid
    styles:
      - Visibility=0
      - // Controls Volume icon in System Tray
  - target: SystemTray.OmniButton#NotificationCenterButton > Grid > ContentPresenter > ItemsPresenter > StackPanel > ContentPresenter > SystemTray.IconView#SystemTrayIcon > Grid > Grid > SystemTray.TextIconContent
    styles:
      - Visibility=1
  - target: SystemTray.NotificationAreaIcons#NotificationAreaIcons > ItemsPresenter
    styles:
      - RenderTransform:=<TranslateTransform X="0" Y="0" />
  - target: SystemTray.NotificationAreaIcons#NotificationAreaIcons > ItemsPresenter > StackPanel
    styles:
      - ChildrenTransitions:=<TransitionCollection><RepositionThemeTransition IsStaggeringEnabled="False"/></TransitionCollection>
  - target: SystemTray.OmniButton#ControlCenterButton
    styles:
      - RenderTransform:=<TranslateTransform X="0" Y="0" />
  - target: SystemTray.OmniButton#NotificationCenterButton
    styles:
      - RenderTransform:=<TranslateTransform X="0" Y="0" />
  - target: SystemTray.OmniButton#ControlCenterButton@CommonStates > Grid > Border#BackgroundBorder
    styles:
      - Background:=Transparent
      - BorderBrush:=Transparent
  - target: SystemTray.NotifyIconView > Grid@CommonStates
    styles:
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform:=<ScaleTransform ScaleX="1.2" ScaleY="1.2" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.3" ScaleY="1.3" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="1.0" ScaleY="1.0" />
  - target: SystemTray.OmniButton#ControlCenterButton > Grid > ContentPresenter#ContentPresenter > ItemsPresenter > StackPanel > ContentPresenter > SystemTray.IconView#SystemTrayIcon > Grid#ContainerGrid > Grid#ContentGrid > SystemTray.TextIconContent > Grid#ContainerGrid
    styles:
      - Background=Transparent
      - // Controls some layer behind wifi & volume icon in system tray
  - target: SystemTray.OmniButton#ControlCenterButton > Grid@CommonStates > ContentPresenter#ContentPresenter > ItemsPresenter > StackPanel > ContentPresenter[1]
    styles:
      - Background=Transparent
      - Margin=0
      - // Wi-Fi / Network icon background
  - target: SystemTray.OmniButton#ControlCenterButton > Grid@CommonStates > ContentPresenter#ContentPresenter > ItemsPresenter > StackPanel > ContentPresenter[2]
    styles:
      - Background=Transparent
      - Margin=-3,0,0,0
      - // Volume icon background
  - target: SystemTray.OmniButton#ControlCenterButton > Grid@CommonStates > ContentPresenter#ContentPresenter > ItemsPresenter > StackPanel > ContentPresenter[3]
    styles:
      - Background=Transparent
      - Margin=-3,0,0,0
      - // Battery icon background
  - target: SystemTray.OmniButton#ControlCenterButton > Grid@CommonStates
    styles:
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform:=<ScaleTransform ScaleX="1.17" ScaleY="1.2" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.3" ScaleY="1.3" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="1.0" ScaleY="1.0" />
  - target: SystemTray.OmniButton#NotificationCenterButton > Grid@CommonStates
    styles:
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform:=<ScaleTransform ScaleX="1.05" ScaleY="1.05" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.15" ScaleY="1.15" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.9" ScaleY="0.9" />
  - target: SystemTray.ChevronIconView > Grid#ContainerGrid@
    styles:
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform:=<ScaleTransform ScaleX="1.27" ScaleY="1.27" />
      - RenderTransform@Normal:=<ScaleTransform ScaleX="1.27" ScaleY="1.27" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.38" ScaleY="1.38" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="1.1" ScaleY="1.1" />
      - RenderTransform@CheckedNormal:=<ScaleTransform ScaleX="1.37" ScaleY="1.37" />
      - RenderTransform@CheckedPointerOver:=<ScaleTransform ScaleX="1.37" ScaleY="1.37" />
      - RenderTransform@CheckedPressed:=<ScaleTransform ScaleX="1.1" ScaleY="1.1" />
  - target: SystemTray.ChevronIconView > Grid#ContainerGrid > ContentPresenter#ContentPresenter > Grid#ContentGrid > SystemTray.TextIconContent > Grid#ContainerGrid > SystemTray.AdaptiveTextBlock#Base > TextBlock#InnerTextBlock
    styles:
      - Margin=0,0,4,0
      - Text:=&#xED14;
  - target: SystemTray.OmniButton#NotificationCenterButton@CommonStates > Grid > Border#BackgroundBorder
    styles:
      - Background:=Transparent
      - BorderBrush:=Transparent
  - target: SystemTray.ChevronIconView > Grid#ContainerGrid > Border#BackgroundBorder
    styles:
      - Background:=Transparent
      - BorderBrush:=Transparent
  - target: SystemTray.NotifyIconView@CommonStates > Grid#ContainerGrid > Border#BackgroundBorder
    styles:
      - Background:=<SolidColorBrush Color="Transparent"/>
      - BorderBrush:=<SolidColorBrush Color="Transparent"/>
  - target: SystemTray.NotifyIconView@CommonStates > Grid > Border#BackgroundBorder
    styles:
      - Background:=<SolidColorBrush Color="Transparent"/>
      - BorderBrush:=<SolidColorBrush Color="Transparent"/>
  - target: Windows.UI.Xaml.Controls.Button#CloseButton > ContentPresenter#ContentPresenter@CommonStates
    styles:
      - CornerRadius=15
      - Background:=<WindhawkBlur BlurAmount="15" TintColor="#2D101010"/>
      - BorderThickness=1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#70D3D3D3" Offset="0.0" /><GradientStop Color="#60404040" Offset="0.15" /><GradientStop Color="#55404040" Offset="0.28" /><GradientStop Color="#65252525" Offset="0.5" /><GradientStop Color="#55404040" Offset="0.72" /><GradientStop Color="#60404040" Offset="0.85" /><GradientStop Color="#70C1C1C1" Offset="1" /></LinearGradientBrush>
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.15" />
      - Background@PointerOver:=<SolidColorBrush Color="#99C42B1C" />
      - Background@Pressed:=<SolidColorBrush Color="#CCC42B1C" />
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform:=<ScaleTransform ScaleX="1" ScaleY="1" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.08" ScaleY="1.08" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.92" ScaleY="0.92" />
      - Shadow:=<ThemeShadow />
      - Translation=0,0,16
      - // Hover/press bounce and red glass tint for taskbar preview Close button
  - target: Taskbar.TaskItemThumbnailView > Grid
    styles:
      - Background=Transparent
      - // Keeps the whole thumbnail clickable, since its background element is only as large as the thumbnail toolbar.
  - target: Taskbar.TaskItemThumbnailView > Grid > Border#BackgroundBorder
    styles:
      - Visibility={{ThumbBarW==``?`Collapsed`:ThumbBarW>0?`Visible`:`Collapsed`}}
      - Width={{ThumbBarW==``?0:ThumbBarW+4}}
      - Height={{$ThumbBtnH}}
      - HorizontalAlignment=Center
      - VerticalAlignment=Bottom
      - Margin=0,0,0,8
      - CornerRadius={{$ThumbPillR}}
      - Background:=<WindhawkBlur BlurAmount="12" TintColor="#40909090" TintSaturation="1.5" />
      - BorderThickness=1.2,1,1.2,1
      - BorderBrush:=$ThumbPillRim
      - Shadow:=<ThemeShadow />
      - Translation:=0,0,8
      - // Shared pill glass & rim behind the thumbnail toolbar's buttons, matching Control Center MediaPillBg
  - target: Border#ThumbnailVisualHostWrapper
    styles:
      - HorizontalAlignment=Center
      - VerticalAlignment=Center
  - target: Border#ThumbnailVisualHost
    styles:
      - CornerRadius=14
      - Background:=<SolidColorBrush Color="Transparent"/>
      - BorderThickness=1
      - BorderBrush:=<SolidColorBrush Color="Transparent"/>
  - target: Windows.UI.Xaml.Controls.Button#SwitchItemElementCloseButton > ContentPresenter#ContentPresenter@CommonStates
    styles:
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.15" />
      - Background:=<SolidColorBrush Color="#5D101010"/>
      - Background@PointerOver:=<SolidColorBrush Color="#A0C42B1C" />
      - Background@Pressed:=<SolidColorBrush Color="#CCC42B1C" />
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform:=<ScaleTransform ScaleX="0.92" ScaleY="0.92" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="0.96" ScaleY="0.96" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.86" ScaleY="0.86" />
      - BorderThickness=1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#70D3D3D3" Offset="0.0" /><GradientStop Color="#60404040" Offset="0.15" /><GradientStop Color="#55404040" Offset="0.28" /><GradientStop Color="#65252525" Offset="0.5" /><GradientStop Color="#55404040" Offset="0.72" /><GradientStop Color="#60404040" Offset="0.85" /><GradientStop Color="#70C1C1C1" Offset="1" /></LinearGradientBrush>
      - // Hover/press bounce and red glass tint for Win+Tab window close button
  - target: Windows.UI.Xaml.Controls.Button#SwitchItemElementCloseButton
    styles:
      - CornerRadius=20
      - Margin=0,1,10,0
  - target: Windows.UI.Xaml.Controls.FlyoutPresenter
    styles:
      - CornerRadius=33
      - Shadow:=<ThemeShadow />
      - Translation=0,0,35
  - target: Windows.UI.Xaml.Controls.Border#SnapPickerBorder
    styles:
      - Background:=<WindhawkBlur BlurAmount="5" TintColor="#2D101010" TintSaturation="1.5"/>
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#69C1C1C1" Offset="0.0" /><GradientStop Color="#59505050" Offset="0.15" /><GradientStop Color="#60404040" Offset="0.28" /><GradientStop Color="#60202020" Offset="0.5" /><GradientStop Color="#60404040" Offset="0.72" /><GradientStop Color="#50595959" Offset="0.85" /><GradientStop Color="#69C1C1C1" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1
      - Padding=2,3,2,3
      - CornerRadius=33
      - Canvas.ZIndex=-5
      - Transitions:=<TransitionCollection><EntranceThemeTransition FromHorizontalOffset="25" FromVerticalOffset="-150" /></TransitionCollection>
  - target: Windows.UI.Xaml.Controls.Border#LayoutBorder
    styles:
      - Background:=<SolidColorBrush Color="#70505050"/>
      - BorderThickness=1
      - BorderBrush:=<SolidColorBrush Color="#50FFFFFF"/>
      - CornerRadius=12
  - target: Windows.UI.Xaml.Controls.Grid#LayoutGrid > Windows.UI.Xaml.Controls.Button
    styles:
      - BorderBrush:=<SolidColorBrush Color="#70BBBBBB"/>
      - BorderThickness=1
      - CornerRadius=9.2
      - Margin=1.5
  - target: Windows.UI.Xaml.Controls.Grid#LayoutGrid > Windows.UI.Xaml.Controls.Button@CommonStates > Windows.UI.Xaml.Controls.Grid#RootGrid
    styles:
      - Background@PointerOver:=<SolidColorBrush Color="#40FFFFFF"/>
      - Background@Pressed:=<SolidColorBrush Color="#20FFFFFF"/>
  - target: Windows.UI.Xaml.Controls.Button#WindowGroupSuggestionButton > Windows.UI.Xaml.Controls.ContentPresenter#ContentPresenter
    styles:
      - Background:=Transparent
  - target: Windows.UI.Xaml.Controls.Button#WindowGroupSuggestionButton@CommonStates > Windows.UI.Xaml.Controls.Grid#RootGrid
    styles:
      - Background@PointerOver:=<SolidColorBrush Color="{ThemeResource SystemAccentColorDark2}" Opacity="1" />
      - Background@Pressed:=<SolidColorBrush Color="{ThemeResource SystemAccentColorDark2}" Opacity="0.75" />
  - target: SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel > Grid > Border#BackgroundElement, SearchUx.SearchUI.SearchIconButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel > Border#BackgroundElement, SearchUx.SearchUI.SearchPillButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel > Grid > Border#BackgroundElement, SearchUx.SearchUI.SearchPillButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel > Border#BackgroundElement, SearchUx.SearchUI.SearchBoxButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel > Grid > Border#BackgroundElement, SearchUx.SearchUI.SearchBoxButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel > Border#BackgroundElement
    styles:
      - Visibility=1
  - target: ComposerTaskbarUX.SystemComposerEntryButton > Grid@IconChromeStates > * > Grid#RootPanel > Border#BackgroundElement
    styles:
      - Background:=Transparent
      - BorderBrush:=Transparent
      - // Search icon mode, no highlight, like the app buttons
  - target: ComposerTaskbarUX.SystemComposerEntryButton > Grid > * > Grid#RootPanel
    styles:
      - MinHeight=0
      - // The dock is lower than the taskbar, which would push the icon down.
  - target: ComposerTaskbarUX.SystemComposerEntryButton > Grid > * > Grid#RootPanel > Grid > ContentPresenter#IconElement
    styles:
      - Padding=-3,0,-3,0
      - // Prevents left-edge clipping of the Search icon in "Search icon only" mode on newer builds (IMPORTANT)
  - target: SearchUx.SearchUI.SearchPillButton
    styles:
      - ActualWidth=>SearchPillW
  - target: SearchUx.SearchUI.SearchPillButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel > Grid > Border#SearchPillBackgroundElement, SearchUx.SearchUI.SearchPillButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel > Border#SearchPillBackgroundElement
    styles:
      - Opacity=0
      - // Keeps the button's width. Hovering animates the gradient stops of its brushes, and Explorer crashes if they're replaced with other brushes.
  - target: SearchUx.SearchUI.SearchButtonControl > Grid
    styles:
      - Background:={{SearchPillW==``?skip():`$SearchFill`}}
      - BorderBrush:={{SearchPillW==``?skip():`$SearchRim`}}
      - BorderThickness={{SearchPillW==``?skip():`1.2,1,1.2,1`}}
      - CornerRadius={{SearchPillW==``?skip():$SearchRadius}}
      - MinHeight={{SearchPillW==``?skip():32}}
      - // Search icon and label mode on builds before 28120.3816
  - target: SearchUx.SearchUI.SearchBoxButton > SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel@ThemeColorStates
    styles:
      - Background:=$SearchFill
      - BorderBrush:=$SearchRim
      - BorderThickness=1.2,1,1.2,1
      - CornerRadius={{$SearchRadius}}
      - Height=32
      - Padding=0
      - Opacity@SearchActive_Transparent=0
      - // Search box mode on builds before 28120.3816. While search is open, the search app draws its own box in place of this one.
  - target: ComposerTaskbarUX.SystemComposerEntryButton > Grid#ContainerGrid@CommonStates > * > Grid#PillWidthDriver > Border#PillChrome
    styles:
      - Background:=<WindhawkBlur BlurAmount="12" TintColor="#30505050" TintSaturation="1.5"/>
      - Background@PointerOver:=<WindhawkBlur BlurAmount="12" TintColor="#49505050" TintSaturation="1.5"/>
      - CornerRadius={{$SearchRadius}}
      - Margin=0
      - BorderBrush:=$SearchRim
      - BorderThickness=1.2,1,1.2,1
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.15" />
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform:=<ScaleTransform ScaleX="1" ScaleY="1" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.02" ScaleY="1.02" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.98" ScaleY="0.98" />
      - // New search box
  - target: ComposerTaskbarUX.SystemComposerEntryButton > * > TextBlock#PlaceholderTextBlock
    styles:
      - FontSize=13
      - FontWeight=Medium
  - target: Taskbar.ExperienceToggleButton#LaunchListButton[AutomationProperties.AutomationId=StartButton] > Taskbar.TaskListButtonPanel#ExperienceToggleButtonRootPanel
    styles:
      - Width=>StartWidth
  - target: Taskbar.ExperienceToggleButton#LaunchListButton[AutomationProperties.AutomationId=StartButton] > Taskbar.TaskListButtonPanel#ExperienceToggleButtonRootPanel > Grid > Border#BackgroundElement, Taskbar.ExperienceToggleButton#LaunchListButton[AutomationProperties.AutomationId=StartButton] > Taskbar.TaskListButtonPanel#ExperienceToggleButtonRootPanel > Border#BackgroundElement
    styles:
      - ActualWidth=>StartInnerWidth
      - // Left alignment is detected from the Start button's native padding, which has extra space on the left.
```
</details>
