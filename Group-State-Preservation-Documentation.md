# Core Functionality
Simple initialization to get group expand/collapse state preservation entirely on the client.  Works regardless of the grid refresh method, and groups are properly preserved even as the grid data or page number changes because the group name is tracked without depending on row indices or other constantly-changing data/intersections.

# Important Notes
* RenderMode: This extension is designed to work with RenderMode="Lightweight".  If you want it to work with RenderMode="Classic", set the static Core.groupHeaderCellToggleElementName = "INPUT".  Telerik is preparing to stop supporting the Classic render mode, so it should not be used except for legacy projects that will not be updated.

# Dependencies
* JQuery
* Telerik.Web.UI.dll (if you're not already using Telerik controls, you can download a free trial, install, and then "convert" the project to a Telerik Web Application.
* Supports all modern browsers, plus IE 9 or above (unless you [add code](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/indexOf) to support Array.indexOf).

# Kendo UI Grid?
With minor tweaks (replace the MasterTableView reference; tweak the static variable class, selector, and element names), the extension should work very well with the Kendo UI Grid, which uses an HTML structure that's similar to the Telerik RadGrid.  Because this is written in TypeScript, it would be best to move the core functionality to a separate class, and then inherit that class from grid type-specific classes (one for ASP.Net AJAX and one for Kendo UI)--that's coming soon...

# Performance
This has been tested with over 500 groups (1000 records) on a single page, and the UX was not impacted thanks to the an asynchronous SaveGroupingAsync() processing method that runs whenever grouping changes are made, and a backup FinishSaveGrouping method in case the grid data is about to change before the Async method has finished.

For paged grids, the performance impact should be zero.  Larger non-paged grids (well over 500 groups in a single page) will result in a noticeable delay, so you may want to test if that applies to your use cases.  Such large grids should be rare, though, as it's generally inefficient and not very useful to show many rows on a single page.  Also, since this algorithm maintains group state across page changes, paging is improved with this extension.

# AJAX Setup (track page changes)
In order to trigger an AJAX request on page changes (so group state can be saved/restored automatically within the extension), you must add an AjaxSetting with the RadGrid as the control and itself as an updated control like this:

    <telerik:RadAjaxManager runat="server" ID="RadAjaxManager1">
    	<AjaxSettings>
    		<telerik:AjaxSetting AjaxControlID="RadGrid1">
    			<UpdatedControls>
    				<telerik:AjaxUpdatedControl ControlID="RadGrid1" />
    			</UpdatedControls>
    		</telerik:AjaxSetting>
    	</AjaxSettings>
    </telerik:RadAjaxManager>

That requirement does not apply when using client-side data.

# Initialization
Just set RadGrid.GroupLoadMode = Client, and then pass a grid's Client ID to the constructor.  You can then manually call methods to save/restore group state.

# Use (Save/Restore Group State)
* Call SaveGrouping method on AJAX Request Start/before Client Data Source refresh.
* Call RestoreGrouping method on AJAX Response End or after Client Data Source refresh.
* To minimize memory use, you can call the ResetGrouping method at appropriate times (e.g. when group structure changes).

        Note that the extension will automatically track top-level group column changes.  When the top-level group column changes, ResetGrouping method is called to prevent excessive memory consumption in case groups are rearranged frequently.  Otherwise, group states are maintained in arrays indefinitely.

Alternatively, you can set options during initialization that will automatically add the appropriate handlers (either AJAX or client data options are available).

# Extension Options - **ASP.Net Grid**

## gridClientID: string (Required)
* Simply specify the client ID of your RadGrid, which you can get on an ASPX/ASCX control markup using something like this: "<%= gridName.ClientID %>"

## public RefreshMode: RefreshModes = null (Required)
* Specifies how the grid is refreshed (client data source, AJAX, etc.).

### Current RefreshMode Options

    ClApps_Common.Extenders.TelerikCustom.RadGrid.GroupStatePreservation.RefreshModes.ClientDataSource

Automatically save group state when using a Client Data Source.

    ClApps_Common.Extenders.TelerikCustom.RadGrid.GroupStatePreservation.RefreshModes.AJAX

Automatically save group state when using AJAX.

## groupByExpressionAggregates_AutoStrip: boolean = false
* If you use group aggregates, which appends content after the group name and value, you can set this option to True to automatically strip that content from your group name.

### groupByExpressionAggregates_SecondDisplayName: string = null
* Must set groupByExpressionAggregates_AutoStrip to true to use this option.
* If you use a standardized expression in the GroupByExpression for all columns (second column summary is always the same for all groupable columns), then enter the second column's display name so the group preservation will work even if the secondary summary data changes.
* If you examine the code, you will see that minor adjustments could allow checking multiple second-column values (e.g. pass column names as Array<string>).

## saveGridScrollPosition: boolean = false
* Automatically maintain scroll position when grid.ClientSettings.Scrolling.AllowScroll = true
* Note: Telerik's built-in ClientSettings.Scrolling.SaveScrollPosition feature does not work in advanced scenarios (such as dynamic grid height).

## gridContainerSelector: string = null
* Must set saveGridScrollPosition = true to enable this option.
* Allows you to specify the grid container JQuery selector.  Specify only if grid.ClientSettings.Scrolling.AllowScroll = false.

# Known Issues:
* When data changes above the scroll position (e.g. rows/groups added/removed), the grid rows jump and may confuse the user.  One possible way to fix that would be to restore the scroll position according to the group that's at the top of the grid element when saving the group state.  It would probably be best to correlate the scroll position with each page number.