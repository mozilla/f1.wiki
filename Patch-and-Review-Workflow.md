## How to make changes

1. Every change or set of changes must correspond to a bug. If there isn't a bug yet, [file one in the appropriate component](https://bugzilla.mozilla.org/enter_bug.cgi?product=Mozilla%20Services&op_sys=All&rep_platform=All):
> * [Server: Share](https://bugzilla.mozilla.org/enter_bug.cgi?product=Mozilla%20Services&op_sys=All&rep_platform=All&component=Server%3A%20Share)
> * [Share: Firefox Client](https://bugzilla.mozilla.org/enter_bug.cgi?product=Mozilla%20Services&op_sys=All&rep_platform=All&component=Share%3A%20Firefox%20Client)
> * [Share: Web Client](https://bugzilla.mozilla.org/enter_bug.cgi?product=Mozilla%20Services&op_sys=All&rep_platform=All&component=Share%3A%20Web%20Client)
2. Create a branch for your bug called ``bug/123456`` where ``123456`` is the bug number. Commit your changes to that branch.

Changes to the ``develop`` branch that haven't been reviewed will be backed out (modulo trivial stuff like whitespace fixes or typos in documentation).

## How to submit changes for review

0. Before you submit your work for review, ensure your ``bug/123456`` branch merges without conflicts!
1. To ask for review, create a GitHub pull request from your ``bug/123456`` branch to the ``develop`` branch (*Warning*: the GitHub pull request interface has the base branch on the left).
2. Attach a dummy file to the bug that points to the GitHub pull request and request review. You can use Dietrich's [GitHub + Bugzilla JetPack](https://autonome.wordpress.com/2011/03/19/github-bugzilla-an-addon-for-firefox-4/) to do this at a button's push. Alternatively, Atul Varma's bzpatch tool from [philikon's pybugzilla repository](https://github.com/philikon/pybugzilla) also automates this nicely:
> ``bzpatch pullreq 123456 https://github.com/mozilla/client-share-web/pull/49 :philikon``
4. If the reviewer has follow-up comments, continue to work in the ``bug/123456`` branch, obsolete the previous pull request (incl. the corresponding file in bugzilla) and repeat these steps.

## How to review and land

1. The reviewer can comment on the pull request.
2. Once the work is accepted, the reviewer sets r+ in bugzilla.
3. Given r+, either the original author or the reviewer merges the ``bug/123456`` branch to ``develop`` *with these options*:
> * an explicit merge commit (no fast fowarding)
> * an explicit log message according to the Mozilla conventions (copy the bug number and bug title from Bugzilla and append r=reviewer)
Example: ``git merge --no-ff -m "Bug 123456 - Frobnicate the blerghmark into the pabblargh. r=somebody" bug/123456``
4. Paste a link to the merge changeset into the corresponding bug and mark the bug as RESOLVED FIXED.
5. Remove the ``bug/123456`` branch from GitHub with ``git push origin :bug/123456``

Be sure to delete the branch locally and on the server after it has been merged:

    git branch -d bug/123456
    git push origin :bug/123456

## Who can review?

* client-share-fx
> * mixedpuppy
> * philikon
* client-share-web
> * jrburke
> * mixedpuppy
* server-share-send
* server-share-receive
* ...

## Review guidelines

* Ensure code adheres to relevant coding style:
> * add-on: [Mozilla coding style](https://developer.mozilla.org/En/Mozilla_Coding_Style_Guide)
> * web: same as above plus modern cross-browser compliance and [JSLint](http://www.jslint.com) compliance
> * server: PEP8
* All changes need appropriate test coverage (you touch it, you own it!)