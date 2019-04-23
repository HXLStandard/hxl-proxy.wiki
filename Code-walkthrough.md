**Audience:** software developers who wish to contribute code to the HXL Proxy.

The [HXL Proxy](https://proxy.hxlstandard.org) is a service-side web application following standard [MVC](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller) and [REST](https://en.m.wikipedia.org/wiki/Representational_state_transfer) design patterns. Its primary goal is to act as a **data proxy**, accepting HTTP requests for [HXL-hashtagged](http://hxlstandard.org) datasets, fetching the source data from elsewhere, transforming it according to a **recipe**, then returning the transformed data as the HTTP response. To clients, this process is transparent, and it appears that they are simply downloading static CSV or JSON data.

## 1. Dependencies
The Proxy is a [Python3](https://www.python.org) application using the lightweight [Flask](http://flask.pocoo.org/) Python web framework, which builds on the [Werkzeug](https://palletsprojects.com/p/werkzeug/) library. Flask and Werkzeug use the standard Python [Web Server Gateway Interface](https://en.wikipedia.org/wiki/Web_Server_Gateway_Interface) (WSGI), which allows the Proxy to work under any major HTTP server, including Apache or Nginx.

For reading, transforming, and validating HXL data, the Proxy relies on its sister package **[libhxl-python](https://github.com/HXLStandard/libhxl-python)** (downloadable from PyPi as simply [libhxl](https://pypi.org/project/libhxl/)). Unlike with its other dependencies, the Proxy is always tightly coupled to a _specific_ libhxl release (e.g. HXL Proxy release 1.10 required libhxl release 4.10). The Proxy exists primarily as a web wrapper around libhxl.

The HXL Proxy can function entirely as a stateless web application, taking all of its configuration from the request URL. However, for convenience, the Proxy can also store its recipe in a database, accessed by a short hash (this approach also allows users to change a recipe without changing the URL). The Proxy can store the saved recipes in either a [SQLite3](https://sqlite.org/index.html) database (useful for testing) or a [MySQL](https://mysql.com) database. (It would be simple to add others, such as PostgreSQL, if desired.)

For the HTML frontend, the Proxy relies on the [Jinja2](http://jinja.pocoo.org/) Python template engine and the [Bootstrap](https://getbootstrap.com/) HTML/CSS/Javascript toolkit, which makes heavy use of the [JQuery](https://jquery.com/) Javascript library.

For catching, the Proxy uses two libraries: [requests-cache](https://github.com/reclosedev/requests-cache) for caching _incoming_ data, and [flask-caching](https://pythonhosted.org/Flask-Caching/) for caching _outgoing_ data or web pages.

You can find all Python library dependencies in the [requirements.txt](https://github.com/HXLStandard/hxl-proxy/blob/master/requirements.txt) file.

## 2. Flows

### 2.1. Typical code flow
1. The HTTP server forwards a GET or POST request via WSGI, and Flask translates the request into a call to one of the controllers in the hxl\_proxy.controllers module.
2. The controller constructs a hxl\_proxy.recipes.Recipe object, which holds the information necessary to download and process the data. The _Recipe_ class may call out to the hxl\_proxy.dao class to load a saved recipe from the database.
3. The controller function processes any extra HTTP GET arguments for display, etc.
4. The controller sends the recipe to the _hxl\_proxy.filters.setup_filters_ function to create a libhxl source, (optional) tagger, and filter chain. (The filter chain is usually lazy, and won't do any processing until requested.)
5. The controller sends the filter chain and any other parameters to Jinja2 via a _flask.Response_ object, or else returns rendered JSON or CSV if the user has requested machine readable data.
6. The templates activate the filter chain and make callbacks to functions (mostly in hxl\_proxy.util) to render the data.

### 2.2. Atypical code flows
When there is an atypical situation like an error or missing information, the hxl\_proxy.controllers module will catch an exception at the top level and take appropriate action:

* A _hxl\_proxy.exceptions.RedirectException_ will trigger a redirect to a different page in the Proxy. Code can throw this exception to interrupt normal processing and jump immediately to somewhere else (e.g. if there are hashtags missing, and the user needs to go to the /data/tagger page)
* A _hxl.io.HXLAuthorizationException_ will trigger a redirect to the /data/save page, and prompt the user to enter an authorisation token (e.g. for CKAN) and save the recipe.
* A _werkzeug.exceptions.Unauthorized_ exception will trigger a redirect to /data/<recipe_id>/login and prompt for a password to edit a protected page for a saved dataset (e.g. the /data/<recipe_id>/edit, /data/<recipe_id>/tagger, /data/<recipe_id>/source, or /data/<recipe_id>/save page).
* A _requests.exceptions.SSLError_ will trigger a redirect to /data/source or /data/<recipe_id>/source to give the user an option to disable strict SSL certificate checking.
* Any other exception will result in an error message being displayed, _except_ that the /data/edit page will catch the exceptions itself so that users can still edit the form to fix a problem.

## 3. Modules
The most-important module to understand is [hxl\_proxy.controllers](#module-hxl_proxycontrollers). It contains _all_ of the Flask controller functions for each HTTP request, and acts as the beginning and end of every flow. Other high-priority modules include [hxl\_proxy.recipes](#module-hxl_proxyrecipes), which defines the class to hold a recipe object (the instructions for tagging and transformation); [hxl\_proxy.filters](#module-hxl_proxyfilters), which interprets the recipe to construct a tagger and HXL filter chain; and [hxl\_proxy.util](#module-hxl_proxyutil), which contains many helper functions for all stages of the Proxy.

### Module: hxl\_proxy
Source code: [hxl\_proxy/\_\_init\_\_.py](https://github.com/HXLStandard/hxl-proxy/blob/master/hxl_proxy/__init__.py)

The top-level module creates the Flask application, loads the site configuration, and sets up the output cache. It will rarely be necessary to edit this file.

### Module: hxl\_proxy.auth
Source code: [hxl\_proxy/auth.py](https://github.com/HXLStandard/hxl-proxy/blob/master/hxl_proxy/auth.py)

Support for OAuth2 remote authentication via Humanitarian.ID. H.ID support is currently inactive.

### Module: hxl_proxy.controllers
Source code: [hxl\_proxy/controllers.py](https://github.com/HXLStandard/hxl-proxy/blob/master/hxl_proxy/controllers.py)

The main starting point for making changes or tracing the code flow. This module defines the top level controller functions and error handlers that call all of the other code in the HXL Proxy. Controllers are marked with the Flask @app.route decorator.

### Module: hxl\_proxy.dao
Source code: [hxl\_proxy/dao.py](https://github.com/HXLStandard/hxl-proxy/blob/master/hxl_proxy/dao.py)

Database access. All code for accessing a SQLite3 or MySQL database is grouped in this module, for easy update. It contains [CRUD](https://en.wikipedia.org/wiki/Create%2C_read%2C_update_and_delete) functions for saved recipes and for user profiles (the user profiles are linked to Humanitarian.ID logins, and not currently in use).

Any future database-access functions should go in this module, and no other module should ever have direct database dependencies.

Note that the this module also uses the hxl\_proxy/schema-mysql.sql and hxl\_proxy/schema-sqlite3.sql files to set up new, blank databases.

### Module: hxl\_proxy.default_config
Source code: [hxl\_proxy/default\_config.py](https://github.com/HXLStandard/hxl-proxy/blob/master/hxl_proxy/default_config.py)

A generic configuration file that fills in default values, which the user can override with a custom config file. The top-level hxl\_proxy module loads this default config.

### Module: hxl\_proxy.exceptions
Source code: [hxl\_proxy/exceptions.py](https://github.com/HXLStandard/hxl-proxy/blob/master/hxl_proxy/exceptions.py)

HXL-Proxy-specific exceptions. Currently contains only hxl\_proxy.exceptions.RedirectException for forcing an HTTP redirect. Add other exceptions to this module.

### Module: hxl\_proxy.filters
Source code: [hxl\_proxy/filters.py](https://github.com/HXLStandard/hxl-proxy/blob/master/hxl_proxy/filters.py)

Functions for parsing recipes to create a libhxl-python tagger and filter chain. The main entry point is the _setup\_filters_ function, which returns a hxl.model.Source object for further processing. The [[filters]] do all of the transformation work, and most data-related controllers use this module after building a recipe.

### Module: hxl\_proxy.pcodes
Source code: [hxl\_proxy/pcodes.py](https://github.com/HXLStandard/hxl-proxy/blob/master/hxl_proxy/pcodes.py)

Functions for reading P-code (geocode) data from the iTOS web service and converting it to simple, HXL-hashtagged spreadsheets, via the /pcodes endpoint. Not part of the core HXL Proxy functionality. You can usually ignore this module.

### Module: hxl\_proxy.preview
Source code: [hxl\_proxy/preview.py](https://github.com/HXLStandard/hxl-proxy/blob/master/hxl_proxy/preview.py)

Holds a single class hxl\_proxy.preview.PreviewFilter that reads only a limited number of rows of data and then stops. Used in the /data/edit page, and also on the main /data page to avoid excessively-long datasets.

### Module: hxl\_proxy.recipes
Source code: [``hxl_proxy/preview.py``](https://github.com/HXLStandard/hxl-proxy/blob/master/hxl_proxy/recipes.py)

This module defines the hxl\_proxy.recipes.Recipe class. This new class does the work of figuring out a recipe from some combination of a recipe_id (a short hash) and GET parameters on the command line, and includes some business logic—the goal is to centralise input logic, instead of having it scattered around in different functions and modules. Future business logic around recipes should go here instead of into functions in the hxl\_proxy.util module

Most of the controllers in hxl\_proxy.controllers will construct a Recipe object near the beginning of their processing. A Recipe can serialise itself into a dict for saving via the hxl\_proxy.dao module, or deserialise itself from a dict for restoring a saved recipe.

### Module: hxl\_proxy.reverse_proxied
Source code: [hxl\_proxy/reverse\_proxied.py](https://github.com/HXLStandard/hxl-proxy/blob/master/hxl_proxy/reverse_proxied.py)

Special support for using the HXL Proxy in a subpath. Note that the Proxy is not fully designed for subpath deployment — the main backend functions will work, but some links will fail. You can usually ignore this module.

### Module: hxl_proxy.util
Source code: [hxl\_proxy/util.py](https://github.com/HXLStandard/hxl-proxy/blob/master/hxl_proxy/util.py)

This module is a bit of a dumping ground for different kinds of support functions, including (but not limited to) template-support rendering functions. Reorganisation is ongoing.

## 4. Templates

_TODO_

## 5. Caching

_TODO_

## 6. Logging

_TODO_

## 7. Testing

_TODO_

