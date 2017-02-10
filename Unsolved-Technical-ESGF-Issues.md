This page offers information about unsolved technical ESGF issues found by users and support staff. It is mainly addressed to ESGF developers but end users may also benefit and avoid useless tries.

## Personal certificate wrongly inquired and assigned to old OpenID under Firefox

From an IS-ENES reviewer: "I went through the description of the data browsing process step-by-step. All this was nicely explained on the webpage and worked as expected except for the final download. As I selected Cordex data for EUR44 with REMO for RCP8.5, I was asked to register for a group membership.  I selected “CORDEX_research” and pressed “Register”. Then I acknowledged the “Terms of use” for the data. Unfortunately, I received a lengthy Java error message entitled “HTTP Status 500 - java.lang.Exception: HTTP POST request failed: url=https://esg-dn1.nsc.liu.se/esgf-idp/secure/registrationService.htm error=HTTP/1.1 500 500”. This problem occurred with Mozilla Firefox, while Microsoft Edge worked as expected and the data download succeeded. This issue seems to be related to having had an old OpenID (2013) and a personal certificate. When I created a new OpenID and tried to download data, I was asked to show my certificate. When I clicked “no”, I was able to download data. When, in a new private session, I clicked “yes”, I again ran into the bug described above – I was asked to join the group followed by a java traceback."

## Files are usually not alphabetically ordered in portal's file lists

From an IS-ENES reviewer: "Also, it would be great if the files presented within ESGF data search would be alphabetically ordered. Note the order of the according time span of the files at the end of the filenames."

## Passwords containing " are not accepted with -H

The -H option usually enables users to run Wget scripts without user certificates. Nevertheless, a password containing a quotation mark """ is not accepted and causes unsuccessful retries. If the debug option -d is additionally used, the following error message is occurring:

    HTTP request sent, awaiting response... 401 Unauthorized

    Username/Password Authentication Failed.

ESGF developers are working on this problem. In the meantime, users should simply change their password.

## Broken link in the Help for the DODS Dataset Access Form

The link to the DODS home page seems to be broken in the page Help for the DODS Dataset Access Form, for example at https://esgf.extra.cea.fr/thredds/dodsC/work_cmip5/output1/IPSL/IPSL-CM5A-LR/rcp45/6hr/atmos/6hrLev/r1i1p1/v20130506/ta/ta_6hrLev_IPSL-CM5A-LR_rcp45_r1i1p1_229601010300-230012312100.nc.html

## No return from OPeNDAP to portal

The OPeNDAP Dataset Access Form does not contain a button or link for return to last search or portal home.

## No return from group registration to portal

Registration to a data access control group following a link on Home leads to a page with the message "Your request has been approved automatically​". This page does not contain a button or link for return to portal home. Example: https://pcmdi.llnl.gov/ac/subscribe/CMIP5%20Research/?approved=True

## Registration using Internet Explorer slowly

Later registration to a data access group (user group, e.g. CMIP5 Research) included in a download via HTTPServer link is very slowly with Internet Explorer 11. I had to wait several minutes for the OpenID prompt under "Please type in your OpenID URL at the OpenID prompt below or select your home OpenID Provider from one of the options provided in the drop-down list" on esgf1.dkrz.de

If you are a user, utilize one of the special links for group registration on the portal's home. Most ESGF portals have them. Or wait or use another browser for registration.

## Help page at PCMDI outdated

The page http://cmip-pcmdi.llnl.gov/cmip5/data_getting_started.html was already outdated before ESGF overhaul. Now it is completely misleading.