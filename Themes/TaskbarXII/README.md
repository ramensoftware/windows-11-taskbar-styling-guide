# ✦ TaskbarXII theme for Windows 11 Taskbar Styler :3

**Author**: [ryokr](https://github.com/ryokr)

![Demonstration](screenshot.png)

## Suggested Windows settings

- Use the default taskbar alignment (center).
- This theme is not compatible with the vertical taskbar and small taskbar size.

## Widget placement

By default, the widget, if enabled, is shown separately from the taskbar:

![Demonstration](screenshot_dark_with_widget.png)
![Demonstration](screenshot_light_with_widget.png)

To show the widget as part of the taskbar instead, set `separateWidget=0` in the
"Style constants" section of the mod's settings:

![Demonstration](screenshot_dark_no_widget.png)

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
  - separateWidget=1
  - // Builds where the tray is an item of the taskbar frame, with a horizontal taskbar. The frame stays at the taskbar's left edge and the repeater at the frame's top left corner there, since Explorer places the tray, its flyouts and the jump lists as if the repeater started there.
  - TrayInFrame=(TrayInFrameWidth==``?0:taskbarDock!=`vertical`)
  - // Where TrayInFrame is set, the dock's distance from the screen's left edge.
  - DockOffset=max((containerGridWidth-DockRepeaterWidth-3)/2,0)
controlStyles:
  - target: ScrollViewer > ScrollContentPresenter > Border > Grid
    styles:
      - Background:=<AcrylicBrush TintColor="{ThemeResource SystemListLowColor}" TintOpacity="0.1" FallbackColor="{ThemeResource SystemChromeHighColor}" />
      - ColumnDefinitions:=<ColumnDefinitionCollection><ColumnDefinition Width="*"/><ColumnDefinition Width="Auto"/><ColumnDefinition Width="4"/><ColumnDefinition Width="Auto"/><ColumnDefinition Width="*"/></ColumnDefinitionCollection>
  - target: Taskbar.TaskbarFrame > Grid#RootGrid@DockingStates
    styles:
      - Tag=horizontal
      - Tag@DockedLeft=vertical
      - Tag@DockedRight=vertical
      - Tag=>taskbarDock
  - target: Taskbar.TaskbarFrame
    styles:
      - Grid.Column=1
      - HorizontalAlignment={{$TrayInFrame?`Left`:`Right`}}
      - Width={{taskbarDock==`vertical`?skip():`Auto`}}
      - Height={{taskbarDock==`vertical`?skip():56}}
      - MaxWidth={{taskbarDock==`vertical`?skip():$TrayInFrame?skip():containerGridWidth>0?containerGridWidth:skip()}}
      - MinWidth={{$TrayInFrame?containerGridWidth:skip()}}
      - // Spans the taskbar, so that an auto-hidden taskbar comes back wherever the pointer reaches the screen edge.
      - Transitions:=<TransitionCollection><RepositionThemeTransition IsStaggeringEnabled="False"/></TransitionCollection>
      - // Moves the buttons together with the dock when its width changes. Explorer's slide animation would leave them outside of the resized dock for a moment.
  - target: Taskbar.TaskbarFrame > Grid
    styles:
      - Height={{$TrayInFrame?`Auto`:48}}
      - // Where TrayInFrame is set, the root grid fills the frame, since an auto-hidden taskbar doesn't come back on hover while it's shorter. The background keeps the height of 48, and the items take the vertical offset.
      - CornerRadius={{$TrayInFrame?0:4}}
  - target: Taskbar.TaskbarBackground#BackgroundControl
    styles:
      - Transform3D:=<CompositeTransform3D TranslateX="{{$separateWidget?(widgetWidth==``?skip():widgetWidth+4.5):skip()}}"/>
      - Opacity=0.7
      - Height=48
      - Margin={{$TrayInFrame?$DockOffset:skip()}},0,{{$TrayInFrame?max(containerGridWidth-$DockOffset-DockRepeaterWidth+TrayInFrameWidth+1,0)+($separateWidget?(widgetWidth==``?0:widgetWidth+4.5):0):skip()}},0
      - // The translation above moves the background past the dock's end, which the frame's rounded corners clip on other builds.
  - target: Taskbar.TaskbarBackground > Grid
    styles:
      - CornerRadius=4
      - Opacity=1
  - target: Windows.UI.Xaml.Shapes.Rectangle#BackgroundStroke
    styles:
      - Height=0
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater
    styles:
      - Margin={{$TrayInFrame?0:`3,0,3,0`}}
      - HorizontalAlignment={{$TrayInFrame?`Left`:skip()}}
      - MaxWidth={{$TrayInFrame?containerGridWidth-3:skip()}}
      - ActualWidth=>DockRepeaterWidth
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.ExperienceToggleButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskListButton, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.TaskbarExtensionElement, Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.OverflowToggleButton
    styles:
      - Margin={{$TrayInFrame?3+$DockOffset:skip()}},4,{{$TrayInFrame?-(3+$DockOffset):skip()}},4
      - // Moves each item by the dock offset. The negative right margin keeps the item's width, and so the repeater's, independent of the offset. Also replaces the gap Explorer adds before the tray.
  - target: Microsoft.UI.Xaml.Controls.ItemsRepeater#TaskbarFrameRepeater > Taskbar.AugmentedEntryPointButton
    styles:
      - Margin={{$TrayInFrame?$DockOffset:skip()}},4,{{$TrayInFrame?-$DockOffset:skip()}},4
      - // Like the other items, but 3 px earlier, and the panel's margins below give the 3 px back. This keeps the separate widget's background within its item, since with click-through enabled the taskbar shows only within the items and the dock background.
  - target: Taskbar.AugmentedEntryPointButton > Taskbar.TaskListButtonPanel
    styles:
      - Background:={{$separateWidget?`<SolidColorBrush Color="{ThemeResource SystemChromeAltHighColor}" Opacity="0.6" />`:skip()}}
      - CornerRadius={{$separateWidget?4:skip()}}
      - Padding={{$separateWidget?`6,0,6,0`:skip()}}
      - Margin={{($separateWidget?-3:-4)+($TrayInFrame?3:0)}},0,{{$TrayInFrame?5:8}},0
      - Width=>widgetBaseWidth
      - MinWidth={{$separateWidget?(widgetBaseWidth>0?widgetBaseWidth+8:skip()):skip()}}
      - ActualWidth=>widgetWidth
  - target: Border#LargeTicker1
    styles:
      - Margin=0,2,4,0
  - target: Border#LargeTicker1 > AdaptiveCards.Rendering.Uwp.WholeItemsPanel > Image
    styles:
      - MaxHeight=27
      - MaxWidth=27
  - target: Border#LargeTicker1 > AdaptiveCards.Rendering.Uwp.WholeItemsPanel > Microsoft.UI.Xaml.Controls.AnimatedVisualPlayer
    styles:
      - MaxHeight=27
      - MaxWidth=27
  - target: Taskbar.SearchBoxButton > Taskbar.TaskListButtonPanel, SearchUx.SearchUI.SearchButtonRootGrid#SearchBoxButtonRootPanel, ComposerTaskbarUX.SystemComposerEntryButton > Grid
    styles:
      - Margin=4,0,8,0
  - target: TextBlock#SearchBoxTextBlock, ComposerTaskbarUX.SystemComposerEntryButton > * > TextBlock#PlaceholderTextBlock
    styles:
      - Text=✦ Meow
  - target: SystemTray.SystemTrayFrame
    styles:
      - Grid.Column=3
      - HorizontalAlignment=Left
      - VerticalAlignment=Center
  - target: StackPanel#SystemTrayFrameGrid, Grid#SystemTrayFrameGrid
    styles:
      - Background:=<SolidColorBrush Color="{ThemeResource SystemChromeAltHighColor}" Opacity="0.6" />
      - CornerRadius=4
      - Padding=8,3,0,3
  - target: TextBlock#InnerTextBlock[Text=], TextBlock#InnerTextBlock[Text=]
    styles:
      - Text=
  - target: SystemTray.DateTimeIconContent > Grid > StackPanel
    styles:
      - Orientation=Horizontal
      - Spacing=12
  - target: TextBlock#TimeInnerTextBlock
    styles:
      - FontSize=15
      - FontWeight=Bold
  - target: TextBlock#DateInnerTextBlock
    styles:
      - FontSize=15
      - FontWeight=SemiBold
  - target: Taskbar.TaskbarExtensionElement > ContentPresenter > SystemTray.SystemTrayFrame
    styles:
      - ActualWidth=>TrayInFrameWidth
      - Margin={{$TrayInFrame?`7,-4,0,-4`:skip()}}
  - target: :root > ScrollViewer > ScrollContentPresenter > Border
    styles:
      - ActualWidth=>containerGridWidth
      - Background:={{TrayInFrameWidth==``?skip():`<AcrylicBrush TintColor="{ThemeResource SystemListLowColor}" TintOpacity="0.1" FallbackColor="{ThemeResource SystemChromeHighColor}" />`}}
```
</details>
