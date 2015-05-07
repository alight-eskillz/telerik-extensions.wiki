# Important Notes
* Please be sure to review [Group State Preservation (Common)](https://github.com/alight-eskillz/telerik-extensions/wiki/Group-State-Preservation-(Common)).

# Additional Dependencies
* Telerik Kendo UI Professional

# Initialization
Just set groupable: true, and then pass a grid's div element ID to the constructor.  You can then allow the extension to automatically save the state, or you can disable the default event handlers (by setting Options.addEventHandlers = false) and manually call methods to save/restore group state.  See the grid-specific extension code to see what events are currently monitored and get ideas of how to integrate the extension into your grid if the default handlers are not suitable.  See the Group State Preservation (Common) page for more initialization details.

# Extension Options

## gridClientID: string (Required)
* Simply specify the client ID of your Kendo Grid, which is simply the div element ID to which you attach the Kendo Grid (e.g. pass "grid" to the extension if you initialize the div as a Kendo Grid using $("#grid").kendoGrid(...);).

## saveGridScrollPosition: boolean = false
* Automatically maintain scroll position when grid.ClientSettings.Scrolling.AllowScroll = true
* Note: Telerik's built-in ClientSettings.Scrolling.SaveScrollPosition feature does not work in advanced scenarios (such as dynamic grid height), so this is a great alternative.

## gridContainerSelector: string = null
* Must set saveGridScrollPosition = true to enable this option.
* Allows you to specify the grid container JQuery selector.

? TODO: Determine whether the grid's built-in scrolling can be disabled.  If not, this sub-option can be removed.

# Known Issues
* Kendo Grid cannot currently automatically utilize the SaveGroupingAsync method because the grid does not have built-in event subscription options for group expand/collapse events.  I've contacted Telerik to request that they make such event handlers available in the future.  Until then, adding custom event handlers (add click handlers to the expand/ collapse buttons on init and on grid data bound, remove handlers on data binding to prevent memory leak) might be the only option.  It would be very easy to add those events by getting all toggle elements via _commonGroupingState._get_$groupToggleElementsAll (would need to make that method public; probably make both Toggle and Text element retrieval functions public).  You can also call the SaveGroupingAsync method manually if you have appropriate event handlers in place.