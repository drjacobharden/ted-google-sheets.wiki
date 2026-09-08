# How to upgrade your spreadsheet

Because TED wraps a Google Sheets backend, there will be times where an update requires you to update the Apps Script file attached to your spreadsheet. Follow the steps below to update your script.

> Download the TED_AppsScript.zip folder from the release version you are using before continuing.

1. Open your spreadsheet
2. Navigate to Extensions -> Apps Script
3. Unzip the TED_AppsScript folder
4. Copy the contents of Code.gs into the Code.gs file in your Apps Script
5. Copy the contents of Setup.gs into the Setup.gs file in your Apps Script
6. Click "Save to drive"
7. Click the blue "Deploy" button in the top right of your Apps Script page
8. Click "Manage Deployments"
9. Click the pencil icon to edit under the Configuration section of the modal that opens
10. Click the Version dropdown and select "New version"
11. Click "Deploy"
Go back to your spreadsheet and reload the page
In the toolbar, click the Track Every Dollar menu and run "Set up budget"
Once you get confirmation that the budget was initialized, you are good to go