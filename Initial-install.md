1. Download the latest release [here](https://github.com/philroberts/FPDB-for-OSX/releases/download/0.41.0-rc1/fpdb-0.41.0-rc1.zip).
1. Extract the zip file wherever you like.
1. Run FPDB.
1. You should see this:

![FPDB startup](images/firstrun1.png)

Followed by this:

![FPDB site settings](images/firstrun2.png)

Fill in the details for any sites you play on and save.  FPDB will prompt you to restart.  Congratulations!  FPDB is installed.

By default, FPDB creates a folder "~/.fpdb/" where it stores your [[config file|HUD_config.xml]], log files, and the sqlite database file.  If you ever want to edit your config by hand (which you will need to for some things) you can type this in a terminal window:

```open -e ~/.fpdb/HUD_config.xml```

What do you want to do next? [[Import old hands|Bulk Import]] / [[Play with the HUD!|HUD]]