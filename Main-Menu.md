[![](https://img.shields.io/badge/Project-Public-blue.svg)]() [![](https://img.shields.io/badge/Version-1.14.16-blue.svg)](https://opensource.org/licenses/MIT) ![GitHub Open Issues](https://img.shields.io/github/issues/ESUCC/ssp-demo-config.svg) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

#### Welcome to the NebraskaCloud SimpleSAMLphp Configuration Wiki

##### Requirements:  
-Some Linux instance (CentOS7 will be used in these docs, Windows untested.)  
-Git CLI https://git-scm.com/downloads  
-Docker Community Edition https://www.docker.com/community-edition#/download  
-Docker Compose (For Development) https://github.com/docker/compose/releases  
-systemd (For Production)  

##### Please select a section to get started:  
[Section 01] The Demo IdP Environment  
[Section 02] Automated 5 minute SimpleSAMLphp install via Docker  
[Section 03] Theming your IdP's color and logo  
[Section 04] Adding an LDAP based directory (AD, OD, OpenLDAP) as Authsource to your IdP  
[Section 05] Setup your IdP as a proxy to allow Google IdP as an Authsource  
[Section 06] Setup NebraskaCloud IdP as a proxy to allow your IdP as an Authsource  
[Section 07] Custom Schemas in Google Directory  
[Section 08] Setup a claims viewer SP  
[Section 09] Attributes and standardization notes  
[Section 10] Authproc Programming: Attribute manipulation  
[Section 11] Authproc Programming: Blocking logins from insufficient claims  
[Section 12] Authproc Programming: Connect to a secondary datasource (LDAP/MySQL)  
[Section 13] Authproc Programming: Injecting additional claims  
[Section 14] Authproc Programming: Needle/Haystack function  
[Section 15] Production Notes: systemd Targets, LDAPS Certificates   

[//]: # (These are reference links used in the body of this note and get stripped out when the markdown processor does its job. There is no need to format nicely because it shouldn't be seen. Thanks SO - http://stackoverflow.com/questions/4823468/store-comments-in-markdown-syntax)
   [Section 01]: <https://github.com/ESUCC/ssp-demo-config/wiki/Section-01>
   [Section 02]: <https://github.com/ESUCC/ssp-demo-config/wiki/Section-02>
   [Section 03]: <https://github.com/ESUCC/ssp-demo-config/wiki/Section-03>
   [Section 04]: <https://github.com/ESUCC/ssp-demo-config/wiki/Section-04>
   [Section 05]: <https://github.com/ESUCC/ssp-demo-config/wiki/Section-05>
   [Section 06]: <https://github.com/ESUCC/ssp-demo-config/wiki/Section-06>
   [Section 07]: <https://github.com/ESUCC/ssp-demo-config/wiki/Section-07>
   [Section 08]: <https://github.com/ESUCC/ssp-demo-config/wiki/Section-08>
   [Section 09]: <https://github.com/ESUCC/ssp-demo-config/wiki/Section-09>
   [Section 10]: <https://github.com/ESUCC/ssp-demo-config/wiki/Section-10>
   [Section 11]: <https://github.com/ESUCC/ssp-demo-config/wiki/Section-11>
   [Section 12]: <https://github.com/ESUCC/ssp-demo-config/wiki/Section-12>
   [Section 13]: <https://github.com/ESUCC/ssp-demo-config/wiki/Section-13>
   [Section 14]: <https://github.com/ESUCC/ssp-demo-config/wiki/Section-14>
   [Section 15]: <https://github.com/ESUCC/ssp-demo-config/wiki/Section-15>