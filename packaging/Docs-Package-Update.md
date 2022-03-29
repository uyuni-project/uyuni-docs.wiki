##SUSE Manager Documentation Package Update (susemanager-docs_en)##

* The build repo is defined in DEF-susemanager_docs
* Perform these steps on both, Head and 3.0 (set the OBS_REPO variable accordingly)


```
OBS_USER=keichwa
OBS_USER=jcayouette

Add for Head:
OBS_REPO=Devel:Galaxy:Manager:Head

Add for 3.0
OBS_REPO=Devel:Galaxy:Manager:3.0

Add for 3.1
OBS_REPO=Devel:Galaxy:Manager:3.1

daps -d DC-create-all package-src --set-date=$(date --iso) \
     --def-file DEF-susemanager-docs

# save old checkout
old home:$OBS_USER:branches:$OBS_REPO/susemanager-docs_en

osc -A https://api.suse.de bco $OBS_REPO susemanager-docs_en
cd home:$OBS_USER:branches:$OBS_REPO/susemanager-docs_en
cp ../../build/create-all/package/create-all_en_src_set.tar.bz2 .
osc vc -m "Update text and image files."
osc ci -m "update"

# check results; e.g. with:
osc pr

osc sr -m 'update'

```

## zz-spacewalk-docs.conf

We have to make three simple changes to our apache config when publishing product WebUI documentation. This can be done directly on OBS(IBS)

File **zz-spacewalk-docs.conf** in Package **susemanager-docs_en**

```
RewriteEngine on
RewriteOptions inherit

<Directory "/srv/www/htdocs/docs">
  # Prepend "/product/version/" to the paths, if the original path is not available
  RewriteCond %{REQUEST_FILENAME} !-f
  RewriteCond %{REQUEST_FILENAME} !-d
  # Rewrite only if the prepended path is available
  RewriteCond %{DOCUMENT_ROOT}/docs/suse-manager/beta3/$1 -f [OR]
  RewriteCond %{DOCUMENT_ROOT}/docs/suse-manager/beta3/$1 -d
  RewriteRule ^(.*)$ /docs/suse-manager/beta3/$1 [R]
</Directory>
```

Adjust the branch name to match whatever release you are publishing for. In the above example code you would change **beta3**.

After 4.0 release we will look into automating this.