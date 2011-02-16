## Deploying to Shadow Prod

* git flow release start 0.0.0
* bump version number in Makefile
* make web
* git add the versioned web dir
* git commit -a -m the changed setup.py, Makefile, and web/current symlink updates.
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

At this point got a conflict with the symlink. Manually update in master with:
    cd web
    ln -n -f -s 0.1.9 current
    cd ..

Then commit all the changes. but **do not push them to master**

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