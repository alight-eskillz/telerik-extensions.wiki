# Important Notes
* Please be sure to review the Group State Preservation (Common) page.

# Additional Dependencies
* Telerik Kendo UI Professional

# Initialization
Just set groupable: true, and then pass a grid's div element ID to the constructor.  See the Group State Preservation (Common) page for more initialization details.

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
* Kendo Grid cannot currently utilize the SaveGroupingAsync method because it does not have built-in event subscription options for group expand/collapse events.  Contacted Telerik to request that they make such event handlers available in the future.  Until then, adding custom event handlers (add click handlers to the expand/ collapse buttons on init and on grid data bound, remove handlers on data binding to prevent memory leak) might be the only option.  It would be very easy to add those events by getting all toggle elements via _commonGroupingState._get_$groupToggleElementsAll (would need to make that method public; probably make both Toggle and Text element retrieval functions public).