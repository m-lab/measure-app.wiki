# Installing the app

1. Open up Chrome Browser and go to the Chrome Web Store 
2. Search for “Measure App” or go to this link directly
3. Click “Add to Chrome” and confirm again when asked

# Running a test

1. Open the M-Lab Measure extension from the top right corner

![Open the extension](https://github.com/m-lab/measure-app/wiki/images/open_extension.png)

2. Click on “Start test” to run an NDT test with the closest available server

![Test running](https://github.com/m-lab/measure-app/wiki/images/test_running.png)

2. When completed the extension will show you your results. Your results will be logged to M-Lab’s public database. For more information, visit <https://www.measurementlab.net>.

![Test complete](https://github.com/m-lab/measure-app/wiki/images/test_complete.png)

# Scheduling tests

| ![Menu](https://github.com/m-lab/measure-app/wiki/images/menu.png) | ![Scheduling settings](https://github.com/m-lab/measure-app/wiki/images/scheduling.png) | ![Custom schedule settings](https://github.com/m-lab/measure-app/wiki/images/custom_schedule.png) |
|---|---|---|

1. Open the extension
2. Click on the menu icon in the top-left corner
3. Click on **Settings**
4. Click on **Schedule a test** to enable the scheduling feature
5. Choose how often you want the test to be scheduled: Daily, Weekly or Custom. Daily and Weekly options will run at a random time during the chosen interval. Custom scheduling will allow you to choose specific times.
6. If you’re setting up custom scheduling, click on Custom schedule to define the details. You can schedule periodic tests at any given time of the day and/or day of the week. M-Lab recommends not scheduling more than 4 tests per day.

# Configuring the Upload feature

The M-Lab Measure extension can be optionally set up to send test results to a remote service (named measure-saver), which will store them in a PostgreSQL database. 

![Upload settings](https://github.com/m-lab/measure-app/wiki/images/upload_settings.png)

To configure the extension to send data to a measure-saver instance:
1. First, set up on the publicly available  infrastructure of your choosing (e.g. Azure, AWS, Google Cloud etc or a server that you manage). You can access instructions on setting up the remote service in measure-saver’s readme. 
1. Once measure-saver is configured on your server, open the measure-app extension in the browser you would like to run tests from.
1. Click on the menu icon in the top-left corner
1. Click on Settings
1. Click on Upload Results
1. Click on Enable Uploading
1. Fill in the form the the required details
    * **Server URL**: the publicly accessible HTTP endpoint of the measure-saver instance you have previously set up. This is usually _https://<your-measure-saver-instance-url>:1323/v0/measurements_ if you are using HTTPS and the default port.
    * **API key**: a valid API key. A list of valid API keys can be provided when configuring measure-saver
    * **Device ID**: A _unique_ identifier for this device. We recommend choosing a name that helps identifying the device (e.g. something like “classroom-1a”)
    * **Device type**: This device’s type. This field is free-form, you can choose how to use it (e.g. valid values could be “laptop”/“desktop” or “wifi”/”wired”)
    * **Notes**: Free-form field for any notes you want to store together with measurements coming from this client. For example, it could explain where the device sending these results is physically located.

# Uploading test results

Once you have enabled this feature, test results will be uploaded after each test. If the test has been run manually, you’ll see a confirmation message at the end of a test.

It is also possible to retry uploading tests you have run previously that were not uploaded, either because the Upload feature wasn’t configured correctly or because there was an issue with the connection or measure-saver at the time of the last attempt.

You can do so from the **Explore Data** section in the extension’s menu, by clicking on the blue Upload button. Please note this is only available for results that have never been uploaded before, so you cannot upload the same result twice.

![Explore data](https://github.com/m-lab/measure-app/wiki/images/explore_data.png)
