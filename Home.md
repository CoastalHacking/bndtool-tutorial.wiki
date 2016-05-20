Random notes on getting up to speed with [bndtools][bndtools].

Tutorials:

* [bndtools's][bndtut]
* OSGi [enRoute's][entut]

I'm starting with bndtools's tutorial first, using version 3.2 of the Eclipse plug-in.

## Goals

* Learn how bndtools works
* Use a Java jar in a bundle and call a class in the jar via the bundle's activator

## Repositories

This is the weird part. When I created the bnd workspace (`File` &rarr; `New` &rarr; `Other` &rarr; `Bndtools` &rarr; `Bnd OSGi Workspace`) I chose the `OSGi Standard Templates` &rarr; `Minimal Workspace 3.2.0...`. This truly is minimal :)

At this point, even OSGi dependencies don't resolve since there aren't any repositories. The other two options point to GitHub repos:

* [bndtools/workspace][bndwksp]
* [osgi/workspace][osgiwksp]

Looking at the former, specifically [cnf/build.bnd][buildbnd] shows some interesting hints. The config implies manually creating an artifact index from Maven Central and Felix links.

Flipping around, enRoute has a [Maven tutorial][enmvn]. That tutorial talks about editing a `cnf/ext/` file, which the minimal repository doesn't create. So I'm editing `cnf/build.bnd` directly:

      -plugin.1.Central: \
      aQute.bnd.repository.maven.provider.MavenBndRepository; \
        releaseUrl  = https://repo.maven.apache.org/maven2/; \
        name    = Central\

    -plugin.2.Local: \
      aQute.bnd.deployer.repository.LocalIndexedRepo; \
        name=Local; \
        local=${workspace}/cnf/localrepo; \
        pretty=true\

    -releaserepo: Release

Saving that refreshes the repository view automagically in bndtools. Then, following the directions, I navigated to search.maven.org, searched for the artifacts I cared about, and dragged their `pom` links to the newly created `Central` repository. I also had to manually add `osgi.core` to the initial project as a build dependency.

That got me to this error: `No such -releaserepo Release found`.

Looking above I can see I have no release repo :)

I then followed the [steps here][enmvn2] to redefine the `Local` repo and add a `-pom` directive. That, plus removing the `-releaseRepo` directive, cleaning, and re-building resulted in a successful build.

Very odd, but I think I get it.

* Each "project", made up of one to many bundles will have its own bndtools `cnf`
* Each of these are setup with whatever repository magic that's needed.
* Once the repositories are setup, then building can go ahead.

Works with commit [2944a337](https://github.com/CoastalHacking/bndtool-tutorial/tree/2944a3370ad95cfda75b7aedb6c8839d1e680027).

## Bundle ZAP

Now reading the [wrapping tutorial][enwrap]

* Updated the bnd workspace to use the OSGi enRoute templates
* Created a new bnd project using the OSGi enRoute template (since it does magic w/ `*.provider`)

Yeah ok, so the tutorial glosses over how to add a jar that's not in a known repository (like Central). This isn't helpful...

Now trying [bndtools's tutorial][bndwrap]. Yeah, much easier.

I got the basic premise now. It's really a lot of iteration on the `bnd.bnd`. Now, following the OSGi tutorial makes a lot more sense.

OK, the painz

### Private References


http://enroute.osgi.org/tutorial_wrap/270-private-references

### Test Cases

Test cases are included in the distributed jar. Maybe because of this [SO issue](http://stackoverflow.com/questions/5168038/osgi-bnd-how-to-exclude-classes-from-bundle-generation)?


[bndtools]: http://bndtools.org/
[bndtut]:  http://bndtools.org/tutorial.html#installing-bndtools
[entut]: http://enroute.osgi.org/book/150-tutorials.html
[bndwksp]: https://github.com/bndtools/workspace
[osgiwksp]: https://github.com/osgi/workspace
[buildbnd]: https://github.com/bndtools/workspace/blob/master/cnf/build.bnd
[enmvn]: http://enroute.osgi.org/tutorial_maven/310-central
[enmvn2]: http://enroute.osgi.org/tutorial_maven/320-local
[enwrap]: http://enroute.osgi.org/tutorial_wrap/050-start.html
[bndwrap]: https://github.com/bndtools/bndtools/wiki/How-to-Wrap-Bundles
