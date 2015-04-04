# Core Functionality
Simple initialization to get group expand/collapse state preservation entirely on the client.  Works regardless of the grid refresh method, and groups are properly preserved even as the grid data changes because the group name is tracked without depending on row indices or other constantly-changing data.

# Initialization
Just set RadGrid.GroupLoadMode = Client, and then pass a grid's Client ID to the constructor.  You can then manually call methods to save/restore group state, or specify options during initialization to set up event handlers automatically.

* Call SaveGrouping method on AJAX Request Start/before Client Data Source refresh.
* Call RestoreGrouping method on AJAX Response End or after Client Data Source refresh.

# Extension Options

## groupByExpressionAggregates_AutoStrip
* Default = false
* If you use group aggregates, which appends content after the group name and value, you can set this option to True to automatically strip that content from your group name.

### groupByExpressionAggregates_SecondDisplayName
* Must set groupByExpressionAggregates_AutoStrip to true.
* If you use a standardized expression in the GroupByExpression for all columns (second column summary is always the same for all groupable columns), then enter the second column's display name so the group preservation will work even if the secondary summary data changes.
* If you examine the code, you will see that minor adjustments could allow checking multiple second-column values (e.g. pass column names as Array<string>).

## clientDataSource_AddEventHandlers
* Default = False
* Automatically save group state when using a Client Data Source.
* Refinement suggestion: only save/restore for specific grid actions.

## ajaxRefresh_AddEventHandlers
* Default = False
* Automatically save group state when using AJAX.
* Refinement suggestion: only save/restore if a specific grid is refreshed.

## masterTableView_GroupsExpandedDefault
* Specify for a performance boost with larger grids.  Instructs the extension to track only groups where the default state has changed.
* Do not specify this option if you manipulate group expand/collapse state manually.