# Background

The Ubuntu package [`disper` (1.3.1-2)](https://packages.ubuntu.com/bionic/disper) suffers from [Bug 1655275](https://bugs.launchpad.net/ubuntu/+source/disper/+bug/1655275), segfaulting in calls to `xlib.XOpenDisplay`{.python}. This even affects

~~~bash
disper -l
~~~

But **good news**!

This is easily fixed and this repository contains a patched version,

~~~bash
git clone https://github.com/yngman/disper.git
cd disper
make all
sudo make install
~~~

However, please *don't unconditionally trust random sources* (e.g. me). See below on a complete guide to doing this *yourself*, instead.

---

# Cherry Picking from AUR

The bug has been patched in the AUR version of [`disper` (0.3.1.1-1)](https://aur.archlinux.org/packages/disper/), which we'll integrate into this Debian upstream.

## Cloning and adding remote

Clone the Debian source (source [here](https://salsa.debian.org/python-team/applications/disper)),

~~~~bash
git clone https://salsa.debian.org/python-team/applications/disper.git
cd disper
~~~~

Add the [upstream](<https://github.com/apeyser/disper>) of AUR package `disper` as remote,

~~~bash
git remote add AUR https://github.com/apeyser/disper
git fetch --all
~~~

~~~bash
git remote -v
~~~

**[output]**

    AUR	https://github.com/apeyser/disper (fetch)
    AUR	https://github.com/apeyser/disper (push)
    origin	https://salsa.debian.org/python-team/applications/disper.git (fetch)
    origin	https://salsa.debian.org/python-team/applications/disper.git (push)

Yes, they're *different repositories* -- not merely different branches -- but for this cherry-picking patch it's surprisingly *convenient* to just pretend, for a while.

Just **don't merge** the "branches" unless you have a good reason, lest you cause an unecessary mess.

## Checking out the `master`'s

"Rename" (create new branches) their respective `master` (for your own record),

~~~bash
git checkout -b AUR-master AUR/master
git checkout -b debian-master debian/master
~~~

**[output]**

    Branch 'AUR-master' set up to track remote branch 'master' from 'AUR'.
    Switched to a new branch 'AUR-master'
    Switched to a new branch 'debian-master'

Sanity check on that,

~~~bash
git branch -vv
~~~

**[output]**

      AUR-master    4c36710 [AUR/master] Update README
    * debian-master e3ca840 d/control: Remove ancient X-Python-Version field
      debian/master e3ca840 [origin/debian/master] d/control: Remove ancient X-Python-Version field

**Seems good**!

You can explore and view the differences like so,

~~~bash
git log --graph --decorate --oneline debian-master
git log --graph --decorate --oneline AUR-master
git diff debian-master AUR-master
~~~

## Identifying New Commits

What we're interested in is that this,

~~~bash
git log debian-master -1
~~~

**[output]**

    commit e3ca840a48208a79a5c96da1bd9f6f1b845f5773 (HEAD -> debian-master, origin/debian/master, origin/HEAD, debian/master)
    Author: Ondřej Nový <onovy@debian.org>
    Date:   Mon May 14 08:10:02 2018 +0200

        d/control: Remove ancient X-Python-Version field

does **not include** the recent patch here,

~~~bash
git log AUR-master -4
~~~

**[output]**

    commit 4c367108b370d57ce178863fed7640bb846d3186 (AUR/master, AUR-master)
    Author: Alexander Peyser <apeyser@users.noreply.github.com>
    Date:   Thu Aug 23 17:16:42 2018 +0200

        Update README

    commit 4c635d65244bcb2a86a9da86d00007de96a23626 (tag: disper-0.3.1.1)
    Author: Alexander Peyser <a.peyser@fz-juelich.de>
    Date:   Thu Aug 23 16:02:23 2018 +0200

        apply XOpenDisplay return type patch

    commit 01132563030b9230e8f007794c3269dd913c3052
    Author: Alexander Peyser <a.peyser@fz-juelich.de>
    Date:   Thu Aug 23 16:17:07 2018 +0200

        Update INSTALL and README

    commit d0498b7892b36d183d09b3d905296ee7456ff24d (tag: disper-0.3.1)
    Author: dev-disper@willem.engen.nl <>
    Date:   Tue Apr 23 12:01:43 2013 +0200

        also update Debian version number

Three (3) new commits!

## The Fix

The second one above is the fix,

~~~bash
git show 4c635d65244bcb2a86a9da86d00007de96a23626
~~~

~~~diff
commit 4c635d65244bcb2a86a9da86d00007de96a23626 (tag: disper-0.3.1.1)
Author: Alexander Peyser <a.peyser@fz-juelich.de>
Date:   Thu Aug 23 16:02:23 2018 +0200

    apply XOpenDisplay return type patch

diff --git a/src/xrandr/__init__.py b/src/xrandr/__init__.py
index 5ffe937..152c2d7 100644
--- a/src/xrandr/__init__.py
+++ b/src/xrandr/__init__.py
@@ -83,10 +83,20 @@ RELATION_SAME_AS = 4
 
 from core import Screen, xlib, rr
 
+xopendisplay = None
+class Display(Structure): pass
+
+def get_display(name):
+    global xopendisplay
+    if xopendisplay is None:
+        xopendisplay = xlib.XOpenDisplay
+        xopendisplay.restype = POINTER(Display)
+    return xopendisplay(name)
+
 def get_current_display():
     """Returns the currently used display"""
     display_url = os.getenv("DISPLAY")
-    dpy = xlib.XOpenDisplay(display_url)
+    dpy = get_display(display_url)
     return dpy
 
 def get_current_screen():
@@ -98,7 +108,7 @@ def get_current_screen():
 
 def get_screen_of_display(display, count):
     """Returns the screen of the given display"""
-    dpy = xlib.XOpenDisplay(display)
+    dpy = get_display(display)
     return Screen(dpy, count)
 
 def get_version():
~~~

## Cherry-picking (what we want)

Switch to `debian-master` and branch a local version (to not confuse the merge with the upstreams),

~~~bash
git checkout debian-master
git checkout -b local
~~~

~~~bash
git cherry-pick 0113256..4c36710
~~~

**[output]**

    [local d05e2bd] apply XOpenDisplay return type patch
     Author: Alexander Peyser <a.peyser@fz-juelich.de>
     Date: Thu Aug 23 16:02:23 2018 +0200
     1 file changed, 12 insertions(+), 2 deletions(-)
    error: could not apply 4c36710... Update README
    hint: after resolving the conflicts, mark the corrected paths
    hint: with 'git add <paths>' or 'git rm <paths>'
    hint: and commit the result with 'git commit'

Of course we expected a merge conflict...

But did you really expect it to be *only* `README`? Let's fix it!

~~~bash
git mergetool  # or, vimdiff README (or whatever)
diff -NaurbB README* --color
git cherry-pick --continue
rm README.orig
~~~

I merged in the nice new section of `README` and sanity checked, then continued with an unchanged commit message.

## Bump the Version

Identify where the version is kept,

~~~bash
rg 0.3.1  # or, grep -rn 0.3.1 (or whatever)
git blame debian/changelog
~~~

So you can add a dummy release section to `debian/changelog` (for your own record), or not.

~~~bash
vim debian/changelog
git add debian/changelog
~~~

I copied `0.3.1-3` to a new `0.3.1-4` section and wrote a few words.

## Test Your Fix

Does it work?

~~~bash
make <Tab>
make all -n
make install -n
~~~

Seems good to me. Let's install,

~~~bash
make all
sudo make install
~~

Confirm that it works,

~~~bash
disper -l
~~~

Let's commit and tag it (for future reference),

~~~bash
git commit -v
git tag local/0.3.1-4 -a
~~~

I really recommend a tag or something and a version bump. Be nice to future you.

Happy hacking.