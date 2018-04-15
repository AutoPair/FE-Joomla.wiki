Backing-up the production or sandbox site and restoring those requires the use of several Akeeba products. The Akeeba documentation can be accessed [here](https://www.akeebabackup.com/documentation.html).

# Back-up & Restoration Process

## Back-up
1. Create backup using **Akeeba Backup** from the **Components** dropdown in the Joomla admin.
1. **SFTP** the downloaded file to **OneDrive**.<br>
 _Note: Ensure you use Binary during the FTP._

This completes the backup portion only.  
The backup file is now in a location that is not on a production server or development server. 

## Restoration of Production 

## Creating New Sandbox
Now that you have the latest Production backup completed, use this process to create a new Sandbox development environment.

1. SFTP the latest production backup file and the kickstart.php file to the root of the sandbox.
1. Go to the sandbox special URL that includes the kickstart.php file.






