# Using the iDigBio Media Appliance

For setup and installation, see the [Install docs](wiki/Installing).

This document assumes that the iDigBio Media Appliance is installed and running, that you are using a compatible browser, and that you have navigated to http://localhost:5000/ 

![screenshot of appliance first run](screenshot_appliance_first_run_uuid_api_key.png)

##Upload Via CSV

The **Upload** button is used when a .csv file has already been prepared with a list of filenames suitable for the appliance to consume.

![screenshot of appliance upload via csv](screenshot_appliance_upload_via_csv.png)

## Generate CSV

The **Generate CSV** button is used to scan the filesystem for media and create a .csv containing a list of filenames suitable for the appliance to consume.

The **Generate CSV & Upload Files** button will additionally proceed with trying to upload the media after creating a .csv.

![screenshot of appliance generate csv](screenshot_appliance_generate_csv.png)

## Upload History

After the appliance has uploaded media, the upload history will include the list of files that were sent to iDigBio.

To generate a .csv with a list of the original filename and the new public Internet URL of the image in iDigBio, click
**Download Media as CSV**.

![screenshot of appliance upload history](screenshot_appliance_upload_history.png)