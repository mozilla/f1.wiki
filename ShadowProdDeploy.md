## Deploying to Staging

* git checkout stage
* git pull staging master
* git pull origin develop
* git push staging stage:master
* git checkout develop

## Deploying to Shadow Prod

* git checkout develop
* git pull origin develop
* git flow release start 0.0.0
* bump version number in Makefile
* make web
* git add web/0.0.0
* git commit -a -m "versioned resources for release" (to get changes in setup.py, Makefile and web/0.0.0)
* git tag -am "Release 0.0.0" 0.0.0
* git flow release finish '0.0.0'
* git checkout develop
* git push origin develop
* git checkout master
* git pull origin master
* git push origin master
* git checkout prod (a local branch pointing to "production", the shadow server)
* git pull production master
* git pull origin master
* git push production prod:master
* git checkout develop

Be sure to push the new tag:

* git push --tags

Now **test on shadow prod**

* In /etc/hosts point f1.mozillamessaging.com to shadow prod.
* Test. **Test the 3.6 extension and UI too.**
* **COMMENT OUT** the /etc/hosts change when done testing.

If it all looks good:

* Log into admin box, push production

Staging runs make web and make xpi, production does not. Now update the xpi in AMO.