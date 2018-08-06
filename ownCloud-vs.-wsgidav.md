This is a quick and dirty performance comparison between the ownCloud WebDav server and wsgidav.

A few tests are run:
* a recursive copy of a directory that mostly includes source files
* large file copies (256M, 1G)
* deletion of the directory in the first step
* recursive listing
* evaluation of a jupyter notebook

Both ownCloud and wsgidav are run on plain HTTP and locally. Data is stored on an SSD. ownCloud is configured with Redis caching, with Redis running locally and the connection being through a UNIX socket. Redis is also used for 'memcache.locking'. These are recommended performance settings for ownCloud (see https://doc.owncloud.org/server/10.0/admin_manual/configuration/server/caching_configuration.html). Wsgidav is run with its own HTTP server.

The "many files" used in the tests consist of a structure with 50 sub-directories. There are a total of 680 files adding up to 5.1MB.

The results:

## Recursive copy

    cp -r ...

<img src="https://raw.githubusercontent.com/whole-tale/wt-design-docs/master/images/webdav-performance-plots/Recursive_Copy.png" width="400"/>

## Recursive Listing

    ls -lR

<img src="https://raw.githubusercontent.com/whole-tale/wt-design-docs/master/images/webdav-performance-plots/Recursive_Listing.png" width="400"/>


## Recursive delete

    rm -rf ...

<img src="https://raw.githubusercontent.com/whole-tale/wt-design-docs/master/images/webdav-performance-plots/Recursive_Delete.png" width="400"/>

## File copy (256M)

This is from local to webdav mount

<img src="https://raw.githubusercontent.com/whole-tale/wt-design-docs/master/images/webdav-performance-plots/256M_Copy.png" width="400"/>

## File copy (1G)

<img src="https://raw.githubusercontent.com/whole-tale/wt-design-docs/master/images/webdav-performance-plots/1G_Copy.png" width="400"/>

## Notebook Eval

    jupyter nbconvert --to notebook --execute ...

The notebook has some code that loads a bunch of data files that are stored in the same directory as the notebook (so webdav). Jupyter's configuration directory is set to the webdav mount.

<img src="https://raw.githubusercontent.com/whole-tale/wt-design-docs/master/images/webdav-performance-plots/Notebook_Eval.png" width="400"/>
