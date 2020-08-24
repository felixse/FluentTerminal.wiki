Fluent Terminal is writing log files to `%LocalAppData%\Packages\53621FSApps.FluentTerminal_87x1pks76srcp\LocalCache\Logs\`

_The above path seems to vary with respect to the part after "FluentTerminal".  Mine right now says
`53621FSApps.FluentTerminal_zzw7cgfsy6dd6`.  So, it's probably best to navigate to `%LocalAppData%` (which expands to `C:\Users\your-user-name\AppData`) and go on from there.  (Sometimes what looks like random gibberish, really is!)  -Tom Hundt 2020-08-24_

## Activate debug logging
To troubleshoot issues it is helpful to set the log level to 'debug'. Open the config.json file in the above mentioned directory and set the logLevel to 'debug' to activate debug logging.

_Note that the above (both the location and the level) are irrespective of the log settings in Settings > General, which seems to be ignored (version 0.7.1.0, 2020-07-16)._