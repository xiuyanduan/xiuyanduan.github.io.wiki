```
title: virtualenv of django-CMS and mezzanine
date: 2016-01-07
tags:
- Python
- django
- mezzanine
---
```
Tested in `Ubuntu 14.04 LTS `
1. [mezzanine](http://mezzanine.jupo.org/)
2. [djangoCMS](http://www.django-cms.org/en/)
3. [stackoverflow](http://stackoverflow.com/questions/31504606/error-starting-django-cms-project-in-ubuntu-14-04-lts)

# mezzanine
`source env/bin/active`
`pip list`
```bash
argparse (1.2.1)
beautifulsoup4 (4.4.1)
bleach (1.4.2)
chardet (2.3.0)
dj-database-url (0.3.0)
Django (1.8.8)
django-contrib-comments (1.6.2)
filebrowser-safe (0.4.0)
future (0.15.2)
grappelli-safe (0.4.1)
html5lib (0.9999999)
Mezzanine (4.0.1)
oauthlib (1.0.3)
Pillow (3.1.0)
pip (1.5.4)
pytz (2015.7)
requests (2.9.1)
requests-oauthlib (0.6.0)
setuptools (2.2)
six (1.10.0)
tzlocal (1.2)
wsgiref (0.1.2)

```

# djangoCMS
`pip list`
```bash
argparse (1.2.1)
beautifulsoup4 (4.4.1)
bleach (1.4.2)
chardet (2.3.0)
dj-database-url (0.3.0)
Django (1.8.7)
django-classy-tags (0.7.0)
django-cms (3.2.0)
django-contrib-comments (1.6.2)
django-formtools (1.0)
django-reversion (1.8.7)
django-sekizai (0.9.0)
Django-Select2 (4.3.2)
django-treebeard (3.0)
djangocms-admin-style (1.0.7)
djangocms-column (1.6.0)
djangocms-file (0.2.0)
djangocms-googlemap (0.4.0)
djangocms-inherit (0.1.1)
djangocms-installer (0.8.5)
djangocms-link (1.7.1)
djangocms-picture (0.2.0)
djangocms-style (1.6.0)
djangocms-teaser (0.2.0)
djangocms-text-ckeditor (2.8.0)
djangocms-video (0.2.0)
filebrowser-safe (0.4.0)
future (0.15.2)
grappelli-safe (0.4.1)
html5lib (0.9999999)
Mezzanine (4.0.1)
oauthlib (1.0.3)
Pillow (3.0.0)
pip (1.5.4)
pytz (2015.7)
requests (2.9.1)
requests-oauthlib (0.6.0)
setuptools (2.2)
six (1.10.0)
tzlocal (1.2)
wsgiref (0.1.2)

```

# Reference
Somebody has the similar question in [stackoverflow](http://stackoverflow.com/questions/31504606/error-starting-django-cms-project-in-ubuntu-14-04-lts)
`Install related libraries:`
```bash
sudo apt-get install -y libtiff5-dev libjpeg8-dev zlib1g-dev libfreetype6-dev
sudo apt-get install libjpeg8-dev liblcms2-dev libwebp-dev tcl8.6-dev tk8.6-dev python-tk
sudo apt-get install libqd-dev
sudo apt-get install libmysqlclient-dev
```
