## Building
1. Open site.xml in the Update Site project (e.g. Emacs+Update):
![Update Site View] (images/building/UpdateSiteMap.png)
1. Click Synchronize
1. Click Build All

This will build the necessary jars and deposit them in the project which can then be used to load/update Emacs+ in an Eclipse installation. 

For more information then you will ever need, see the Plug-in Development sections in the [Eclipse documentation](http://help.eclipse.org/kepler/index.jsp).

## Rebuilding after making changes

1. For each module there is a corresponding Feature project (e.g. Emacs+ and Emacs+Project).  After making changes to the module, increment their version numbers (during development you can use a number after the service number [e.g. 4.0.0.xx] until ready to release when the appropriate minor or service number should be incremented using the [Eclipse version numbering guidelines](http://wiki.eclipse.org/Version_Numbering)).
1. In the Update Site remove the old version of the feature, and add the new.
1. Proceed as in the previous section.

NB: Remove all the jars in the Update Site project to completely rebuild from scratch.

### Maven

There are maven tools for doing this as well, but I never converted the plug-in over to use them.  See [this tutorial](http://www.vogella.com/tutorials/EclipseTycho/article.html).