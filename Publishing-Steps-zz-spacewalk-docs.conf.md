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