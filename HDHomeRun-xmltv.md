# hr_epg.pl

This is a simple script to create an xmltv file from the HDHomeRun internal EPG. It will generally provide 24 hours of EPG data with minimal program information.

Simply run `hr_epg.pl --help` to get a list of options.  Normal usage is: ./hr_epg.pl --output epg.xml

Create a schedule job (cron or otherwise) to run the command every x hours/minutes to update the xml file.