= Publishing to D.S.C
Joseph Cayouette
ifdef::env-github,backend-html5,backend-docbook5[]
:tip-caption: :bulb:
:note-caption: :information_source:
:important-caption: :heavy_exclamation_mark:
:caution-caption: :fire:
:warning-caption: :warning:
endif::[]
:toc:
:datetime:
:productname1: SUSE Manager
:productname2: Uyuni
:imagesdir: ./images/
:toclevels: 5
:sectanchors:
:sectlinks:

== Building SUMA HTML with the uyuni-docs-helper


=== Requirements

* You have *uyuni-docs-helper* container set up, see *https://github.com/uyuni-project/uyuni-docs-helper/blob/main/README.md[uyuni-docs-helper]*
* You have access to the SUSE internal gitlab.suse.de on your machine


=== Configuring parameters for D.S.C

==== Remote Build

For a remote build, you need to adjust the *parameters.yml* file for your target (Static HTML for D.S.C). 

If you are using the *uyuni-docs-helper* image to build from the remote source, make the following example changes to your local `uyuni-docs/` checkout and then push them to the remote repository on GitHub. 
Then follow the remote build commands below.


==== Local Build

If you are using the *uyuni-docs-helper* image to build from your local git checkout, modify the local *parameters.yml* file and then follow the local build commands below.

. Ensure you are on the correct branch, then open *parameters.yml* in your editor of choice. 
+

[WARNING]
====
While working on the parameters file make sure that you adjust the SUMA section and not the Uyuni section.
====
+

.*Example*
[source, yaml]
----
    site:
      - attribute: title
        value: "SUSE Manager Documentation"
      - attribute: start_page
        value: "suse-manager::index"
      - attribute: url
        value: /
----
+

. Check the following block in **parameters.yml** ensuring the version numbers are correct. The yaml or attributes themselves should not be adjusted. Only the version numbers should be adjusted:
+

.*Example*
[source, yaml]
----
  suma:
    asciidoc:
      - attribute: productnumber
        value: "4.3"
      - attribute: docversion
        value: "4.3"
      - attribute: minorversion
        value: "4.3.5"
      - attribute: saltversion
        value: 3004
      - attribute: sles-version
        value: 15
      - attribute:  sp-version
        value: SP4
      - attribute: smrproductnumber
        value: 4.2
      - attribute: opensuse-version
        value: 15.4
----
+

. Add the correct *supplemental_files* value for the SUMA **susecom** theme:
+

[source, yaml]
----
      supplemental_files: ./branding/supplemental-ui/suma/susecom-2023
----

. Push your changes to the remote repository release branch.

=== Build the HTML

There are two methods to build the packages from the *uyuni-docs-helper* directory. 
You can build either from a remote source or a local repository clone. 
Select one of the following two methods: 


Remote build:: 

The following command builds the docs from the **remote repository**.
+
.*Example*
----
./uyuni-docs-helper -r manager-x.y-MU-x.y.z -o ./tmp -c antora-suma -p suma
----


Local build:: 

The following command builds the docs from the *local* uyuni-docs checkout:
+
.*Example*
----
./uyuni-docs-helper -l ../uyuni-docs -r manager-x.y-MU-x.y.z -c antora-suma -p suma
----

