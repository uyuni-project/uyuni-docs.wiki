# Introduction

AsciiDoc is not supported by any translation tool: WebLate, Transifex, OmegaT, WorldTrans, etc. Translating documentation directly as AsciiDoc is hard to maintain.

[po4a](https://po4a.org/) to the rescue!

po4a can convert AsciiDoc to gettext (.po files) and back. [PR#325](https://github.com/uyuni-project/uyuni-docs/pull/325) added the [make_pot.sh](https://github.com/uyuni-project/uyuni-docs/blob/master/make_pot.sh) and [use_po.sh](https://github.com/uyuni-project/uyuni-docs/blob/master/use_po.sh) scripts and a few Antora tricks to generate translations.

# Installing po4a

po4a > 0.58 is required for the AsciiDoc to gettext and back to work.

If you are using openSUSE Tumbleweed, you are fine. As of this writing, po4a 0.57 is available.

If you are using openSUSE Leap 15.2 or earlier, you will need to use a package from OBS. The devel:languages:perl repository contains a good one:
https://software.opensuse.org/package/po4a

# Troubleshooting

If you try to `make antora-uyuni` and it fails with an error like any of these (or all of these), then either po4a is not installed, or it's too old of a version. Make sure po4a >= 0.54 is installed.

```
/home/user/uyuni-docs//use_po.sh: line 75: po4a-translate: command not found
```

or

```
/home/user/uyuni-docs//use_po.sh: line 68: po4a-gettextize: command not found
```

or

```
sed -E  -e 's/\*\*\*\*\*\ xref\:(.*)\.adoc\[(.*)\]/include\:\:modules\/quickstart-public-cloud\/pages\/\1\.adoc\[leveloffset\=\+4\]/' -e 's/\*\*\*\*\ xref\:(.*)\.adoc\[(.*)\]/include\:\:modules\/quickstart-public-cloud\/pages\/\1\.adoc\[leveloffset\=\+3\]/' -e 's/\*\*\*\ xref\:(.*)\.adoc\[(.*)\]/include\:\:modules\/quickstart-public-cloud\/pages\/\1\.adoc\[leveloffset\=\+2\]/' -e 's/\*\*\ xref\:(.*)\.adoc\[(.*)\]/include\:\:modules\/quickstart-public-cloud\/pages\/\1\.adoc\[leveloffset\=\+1\]/' -e 's/\*\ xref\:(.*)\.adoc\[(.*)\]/include\:\:modules\/quickstart-public-cloud\/pages\/\1\.adoc\[leveloffset\=\+0\]/' -e 's/\*\*\*\*\ (.*)/==== \1/' -e 's/\*\*\*\ (.*)/=== \1/' -e 's/\*\*\ (.*)/== \1/' -e 's/\*\ (.*)/= \1/' modules/quickstart-public-cloud/nav-quickstart-public-cloud-guide.adoc > translations/es/modules/quickstart-public-cloud/nav-quickstart-public-cloud-guide.pdf.es.adoc
bash: translations/es/modules/quickstart-public-cloud/nav-quickstart-public-cloud-guide.pdf.es.adoc: No such file or directory
make: *** [Makefile.es:135: modules/quickstart-public-cloud/nav-quickstart-public-cloud-guide.pdf.es.adoc] Error 1
```
