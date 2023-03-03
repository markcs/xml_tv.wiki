# yourtv.pl

This is the most complete data source and includes all channels.

Standard usage is 
`yourtv.pl --region=<REGION-NUMBER> --output=<output xmltv filename>`

To get a complete list of regions, use `yourtv.pl --help`

Example:
`yourtv.pl --region=94 --days=3 --output=out.xml --fvicons`
* Get EPG data for region 94 (Melbourne)
* Get EPG data for 3 days
* save the EPG data to out.xml
* Use icons from Freeview.com.au where possible

## The following Perl modules will have to be installed (if not already)
* IO::Socket::SSL;
* FURL (optional)
* JSON;
* DateTime;
* XML::Writer;
* URI;
* Config::Tiny

## The following modules maybe installed automatically with the above, but if not you will also need to install them
* LWP::UserAgent;
* JSON::Parse;
* XML::Simple;
* HTML::TableExtract;
