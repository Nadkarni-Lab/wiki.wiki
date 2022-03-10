Please see Minerva Web Services [documentation](https://labs.icahn.mssm.edu/minervalab/documentation/services/web-services/).

In its most basic form, the user creates a `~/www` directory, and its contents are automatically made available at `<username>.u.hpc.mssm.edu/` by the Apache HTTP server. It may take an hour after the `~/www` directory is created for the first time for the content to start getting served. This likely happens because a majority of Minerva users don't try to host websites, and Minerva conserves resources by not running HTTP server processes for all of them and by only periodically checks users' home directories for the presence of a `www` directory.

Note that the any files and folders served by Apache need to be readable by non-owner, non-group users, that is have the `o+r` attribute. Generally `www` and its subfolders should have permissions `755` and files therein should have permissions `644`. The umask for a Minerva user can be `027` by default, causing problems. Use `chmod` to set permissions as described.

`.htaccess` is a file with per-directory settings for the Apache server. Including the line `Options +Indexes` allows browsing of the contents of the folder from the web.

### Flask app deployment
If you want to deploy a Flask app, please review the instructions in the Minerva Web Services [documentation](https://labs.icahn.mssm.edu/minervalab/documentation/services/web-services/) to get a basic `Hello World!` Flask app functioning on your account before attempting anything more ambitious.

The `mod_wsgl` module for the Apache server then runs the Python scripts as the Minerva user (not the Apache user). As a result, this code can access all Minerva resources/projects/data that the user has access to. Security vulnerabilities in these programs can expose confidential or protected health information from any projects that the user is part of.

If you need to use a Python virtual environment for the Flask deployment, please note it must use the same version of Python that the `mod_wsgl` module is linked against. Currently, this is `Python 3.8.2` which is available as an LSF module and can be installed with `module install python/3.8.2`. [Caution: as of the date of writing this article, the older `Python 3.7.3` will be installed if the version is not mentioned.] If necessary, one can then obtain the latest version of `virtualenv` for Python 3.8 with `wget https://bootstrap.pypa.io/virtualenv/3.8/virtualenv.pyz`. It can then be run (without installation) to create a virtual environment called `venv` with `python virtualenv.pyz venv`.

This virtual environment has to be activated each time the app is launched by including code similar to the following:

```
activate_this = '/hpc/users/username/www/myapp/venv/bin/activate_this.py'
with open(activate_this) as file_:
        exec(file_.read(), dict(__file__=activate_this))

# code below is pretty much boilerplate for Flask apps
import sys
sys.path.insert(0, "/hpc/users/username/www/myapp/")  # because the app typically isn't in the virtual env
from helloworldapp import app as application
```

(Updated 1/8/22)