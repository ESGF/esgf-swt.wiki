This page offers information about unsolved technical ESGF issues found by users and support staff. It is mainly addressed to ESGF developers but end users may also benefit and avoid useless tries.


## Issues with hydra OpenIDs

OpenIDs issued by hydra.fsl.noaa.gov cannot be used with Wget scripts. Their use causes premature end of script run and the following error message:

    Retrieving Credentials...Unrecognized SSL message, plaintext connection?
    Use --help to display help.
    Certificate could not be retrieved

Using the browser for download (HTTPServer link) is possible. If you are a user, create a new OpenID with another ESGF portal.
* The HYDRA IdP is likely using a cert signed by the previous federation CA prior to the overhaul and upgrade to OpenSSL v1.01.  The solution would be an updated CSR and/or node upgrade.


## -H is often causing "party" error under Mac OS X

The -H option usually enables users to run Wget scripts without user certificates. Under Mac OS X this is not always a solution. Sometimes, script run is prematurely ending with the error message

    ERROR : http request to OpenID Relying Party service failed

The reason is unknown, especially we don't know why option -H is sometimes working and sometimes not.


## Registration using Internet Explorer slowly

Later registration to a data access group (user group, e.g. CMIP5 Research) included in a download via HTTPServer link is very slowly with Internet Explorer 11. I had to wait several minutes for the OpenID prompt under "Please type in your OpenID URL at the OpenID prompt below or select your home OpenID Provider from one of the options provided in the drop-down list" on esgf1.dkrz.de

If you are a user, utilize one of the special links for group registration on the portal's home. Most ESGF portals have them. Or wait or use another browser for registration.


## Download from esgf-data1.ceda.ac.uk not possible

Data node esgf-data1.ceda.ac.uk is not properly working at the moment. Download attempts via HTTPServer link or Wget script are ending with "Service Temporarily Unavailable".


