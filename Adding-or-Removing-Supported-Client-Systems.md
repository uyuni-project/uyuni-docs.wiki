When adding or removing supported client system, make sure that relevant changes are reflected in all of the following places:

### Table of all supported clients, in two separate books (SUMA and Uyuni):

* modules/installation-and-upgrade/pages/client-requirements.adoc
* modules/client-configuration/pages/supported-features.adoc

### Individual files per client family of products:

* modules/client-configuration/pages/supported-features-XXXX.adoc
* client-configuration/pages/clients-XXX.html

### Final check

* grep for the client names in the rest of the documentation and remove all references you find 