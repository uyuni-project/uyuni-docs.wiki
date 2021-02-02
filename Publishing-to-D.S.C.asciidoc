= Publishing to documentation.suse.com

The following document will help you publish to the SUSE enterprise endpoints.

== Introduction
We maintain our SUSE Manager enterprise documentation on our internal gitlab repository. 
There are two repositories we use to publish to D.S.C.

* https://gitlab.suse.de/susedoc/docserv-external-tree-suma 
 Repository containing sub directories with maintained versions of the docs. 

We configure which content is visible or accessible (alpha, beta, and major releases) by adjusting the xml-config for docserv here:

* https://gitlab.suse.de/susedoc/docserv-config

__Configuring the xml config for docserv is out of scope for this document. If you need to adjust the config for beta or new major versions to D.S.C see:__ link:wiki/Configuring-docserv-for-suma[Configuring Docserv for SUMA]

This repository is connected to the SUSE docserv toolchain which publishes content to our enterprise endpoint at: https://documentation.suse.com/en-us/suma/4.1/

link:wiki/Online-Documentation-Update[How to Update SUSE Manager Online Documentation]

link:wiki/Publishing-API-Documentation-Online[How to Update SUSE Manager API Documentation]

link:wiki/Publishing-Release-Notes[How to Publish Release Notes (Uyuni/SUMA)]
