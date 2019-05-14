Welcome to the CSE599Sp2019 wiki!

# Preparing Git Repo for Binder
I followed the directions [here](https://github.com/binder-examples/conda) to export my `environment.yml`:

```
source activate example-environment
conda env export --no-builds -f environment.yml
```

I then added the `environment.yml` file to the root of the CSE599 repo. When I tried this on mybinder.org, the Docker environment failed to build with:

```
Solving environment: ...working... failed

ResolvePackageNotFound:
  - wincertstore=0.2
  - icc_rt=2017.0.4
  - menuinst=1.4.11
  - win_unicode_console=0.5
  - pywinpty=0.5
  - win_inet_pton=1.1.0
  - winpty=0.4.3
  - comtypes=1.1.4
  - vc=14.1
  - xlwings=0.11.5
  - vs2015_runtime=14.15.26706
  - pywin32=222
```
So, I manually opened `environment.yml` and removed those dependencies. Note: a careful reading of [the instructions](https://github.com/binder-examples/conda) also suggests to remove OS-related packages.

# Upgrading Jupyter Notebook Problems
I had an old version of Jupyter Notebook installed. I experienced three problems upgrading

## Problem 1: "AttributeError: type object 'IOLoop' has no attribute 'initialized'"
```
(base) C:\Users\jonf>jupyter notebook
Traceback (most recent call last):
  File "C:\Users\jonf\AppData\Local\Continuum\anaconda3\Scripts\jupyter-notebook-script.py", line 6, in <module>
    from notebook.notebookapp import main
  File "C:\Users\jonf\AppData\Local\Continuum\anaconda3\lib\site-packages\notebook\notebookapp.py", line 45, in <module>
    ioloop.install()
  File "C:\Users\jonf\AppData\Local\Continuum\anaconda3\lib\site-packages\zmq\eventloop\ioloop.py", line 210, in install
    assert (not ioloop.IOLoop.initialized()) or \
AttributeError: type object 'IOLoop' has no attribute 'initialized'
```
### Solution
Solved this by following [this github thread](https://github.com/jupyter/notebook/issues/3595) and running:
```
(base) C:\Users\jonf>conda install -c anaconda pyzmq
```

## Problem 2: "Error loading server extension jupyterlab"
I tried to load jupyter notebook again and received:

```
(base) C:\Users\jonf>jupyter notebook
[I 11:15:44.934 NotebookApp] JupyterLab beta preview extension loaded from C:\Users\jonf\AppData\Local\Continuum\anaconda3\lib\site-packages\jupyterlab
[I 11:15:44.935 NotebookApp] JupyterLab application directory is C:\Users\jonf\AppData\Local\Continuum\anaconda3\share\jupyter\lab
[W 11:15:44.949 NotebookApp] Error loading server extension jupyterlab
    Traceback (most recent call last):
      File "C:\Users\jonf\AppData\Local\Continuum\anaconda3\lib\site-packages\jupyterlab\commands.py", line 321, in __init__
        self._run(['node', 'node-version-check.js'], cwd=HERE, quiet=True)
      File "C:\Users\jonf\AppData\Local\Continuum\anaconda3\lib\site-packages\jupyterlab\commands.py", line 1165, in _run
        proc = Process(cmd, **kwargs)
      File "C:\Users\jonf\AppData\Local\Continuum\anaconda3\lib\site-packages\jupyterlab\process.py", line 73, in __init__
        self.proc = self._create_process(cwd=cwd, env=env)
      File "C:\Users\jonf\AppData\Local\Continuum\anaconda3\lib\site-packages\jupyterlab\process.py", line 131, in _create_process
        cmd[0] = which(cmd[0], kwargs.get('env'))
      File "C:\Users\jonf\AppData\Local\Continuum\anaconda3\lib\site-packages\jupyterlab\jlpmapp.py", line 59, in which
        raise ValueError(msg)
    ValueError: Please install nodejs 5+ and npm before continuing installation. nodejs may be installed using conda or directly from the nodejs website.

    During handling of the above exception, another exception occurred:

    Traceback (most recent call last):
      File "C:\Users\jonf\AppData\Local\Continuum\anaconda3\lib\site-packages\notebook\notebookapp.py", line 1454, in init_server_extensions
        func(self)
      File "C:\Users\jonf\AppData\Local\Continuum\anaconda3\lib\site-packages\jupyterlab\extension.py", line 111, in load_jupyter_server_extension
        info = get_app_info(app_dir)
      File "C:\Users\jonf\AppData\Local\Continuum\anaconda3\lib\site-packages\jupyterlab\commands.py", line 244, in get_app_info
        handler = _AppHandler(app_dir, logger)
      File "C:\Users\jonf\AppData\Local\Continuum\anaconda3\lib\site-packages\jupyterlab\commands.py", line 324, in __init__
        raise ValueError(msg)
    ValueError: Please install nodejs 5+ and npm before continuing installation. nodejs may be installed using conda or directly from the nodejs website.
[I 11:15:45.325 NotebookApp] Serving notebooks from local directory: C:\Users\jonf
[I 11:15:45.326 NotebookApp] 0 active kernels
[I 11:15:45.328 NotebookApp] The Jupyter Notebook is running at:
[I 11:15:45.329 NotebookApp] http://localhost:8888/?token=d9a05de2ffc4d263dd046661a0ce8ca7b8157a8d7ed2c524
[I 11:15:45.330 NotebookApp] Use Control-C to stop this server and shut down all kernels (twice to skip confirmation).
[C 11:15:45.333 NotebookApp]
```
### Solution
I found the solution on [the Jupyter Lab github](https://github.com/jupyterlab/jupyterlab/issues/3984):

```
(base) C:\Users\jonf>conda update jupyterlab
```

## Problem 3: "AttributeError: module 'tornado.web' has no attribute 'asynchronous'"
I tried to run Jupyter Notebook again and received a new error:

```
(base) D:\Git\CSE599Sp2019\Assignments\A3-OfflineGestureRecognizer\GestureRecognizer>jupyter notebook
[I 11:19:08.127 NotebookApp] JupyterLab extension loaded from C:\Users\jonf\AppData\Local\Continuum\anaconda3\lib\site-packages\jupyterlab
[I 11:19:08.128 NotebookApp] JupyterLab application directory is C:\Users\jonf\AppData\Local\Continuum\anaconda3\share\jupyter\lab
[I 11:19:08.137 NotebookApp] Serving notebooks from local directory: D:\Git\CSE599Sp2019\Assignments\A3-OfflineGestureRecognizer\GestureRecognizer
[I 11:19:08.138 NotebookApp] The Jupyter Notebook is running at:
[I 11:19:08.139 NotebookApp] http://localhost:8888/?token=559f908c2d97419b09d962cbaea47b7c94600071d1ef7c22
[I 11:19:08.142 NotebookApp] Use Control-C to stop this server and shut down all kernels (twice to skip confirmation).
[C 11:19:08.202 NotebookApp]

    To access the notebook, open this file in a browser:
        file:///C:/Users/jonf/AppData/Roaming/jupyter/runtime/nbserver-25800-open.html
    Or copy and paste one of these URLs:
        http://localhost:8888/?token=559f908c2d97419b09d962cbaea47b7c94600071d1ef7c22
[E 11:19:12.045 NotebookApp] Uncaught exception GET /notebooks/A2%20Gesture%20Recognizer.ipynb (::1)
    HTTPServerRequest(protocol='http', host='localhost:8888', method='GET', uri='/notebooks/A2%20Gesture%20Recognizer.ipynb', version='HTTP/1.1', remote_ip='::1')
    Traceback (most recent call last):
      File "C:\Users\jonf\AppData\Local\Continuum\anaconda3\lib\site-packages\tornado\web.py", line 1697, in _execute
        result = method(*self.path_args, **self.path_kwargs)
      File "C:\Users\jonf\AppData\Local\Continuum\anaconda3\lib\site-packages\tornado\web.py", line 3174, in wrapper
        return method(self, *args, **kwargs)
      File "C:\Users\jonf\AppData\Local\Continuum\anaconda3\lib\site-packages\notebook\notebook\handlers.py", line 59, in get
        get_custom_frontend_exporters=get_custom_frontend_exporters
      File "C:\Users\jonf\AppData\Local\Continuum\anaconda3\lib\site-packages\notebook\base\handlers.py", line 519, in render_template
        return template.render(**ns)
      File "C:\Users\jonf\AppData\Local\Continuum\anaconda3\lib\site-packages\jinja2\asyncsupport.py", line 76, in render
        return original_render(self, *args, **kwargs)
      File "C:\Users\jonf\AppData\Local\Continuum\anaconda3\lib\site-packages\jinja2\environment.py", line 1008, in render
        return self.environment.handle_exception(exc_info, True)
      File "C:\Users\jonf\AppData\Local\Continuum\anaconda3\lib\site-packages\jinja2\environment.py", line 780, in handle_exception
        reraise(exc_type, exc_value, tb)
      File "C:\Users\jonf\AppData\Local\Continuum\anaconda3\lib\site-packages\jinja2\_compat.py", line 37, in reraise
        raise value.with_traceback(tb)
      File "C:\Users\jonf\AppData\Local\Continuum\anaconda3\lib\site-packages\notebook\templates\notebook.html", line 1, in top-level template code
        {% extends "page.html" %}
      File "C:\Users\jonf\AppData\Local\Continuum\anaconda3\lib\site-packages\notebook\templates\page.html", line 154, in top-level template code
        {% block header %}
      File "C:\Users\jonf\AppData\Local\Continuum\anaconda3\lib\site-packages\notebook\templates\notebook.html", line 120, in block "header"
        {% for exporter in get_custom_frontend_exporters() %}
      File "C:\Users\jonf\AppData\Local\Continuum\anaconda3\lib\site-packages\notebook\notebook\handlers.py", line 19, in get_custom_frontend_exporters
        from nbconvert.exporters.base import get_export_names, get_exporter
      File "C:\Users\jonf\AppData\Local\Continuum\anaconda3\lib\site-packages\nbconvert\__init__.py", line 7, in <module>
        from . import postprocessors
      File "C:\Users\jonf\AppData\Local\Continuum\anaconda3\lib\site-packages\nbconvert\postprocessors\__init__.py", line 5, in <module>
        from .serve import ServePostProcessor
      File "C:\Users\jonf\AppData\Local\Continuum\anaconda3\lib\site-packages\nbconvert\postprocessors\serve.py", line 19, in <module>
        class ProxyHandler(web.RequestHandler):
      File "C:\Users\jonf\AppData\Local\Continuum\anaconda3\lib\site-packages\nbconvert\postprocessors\serve.py", line 21, in ProxyHandler
        @web.asynchronous
    AttributeError: module 'tornado.web' has no attribute 'asynchronous'
```
### Solution
I found the solution on this [Github Issue for Jupyter Notebook](https://github.com/jupyter/notebook/issues/4450):

```
(base) D:\Git\CSE599Sp2019\Assignments\A3-OfflineGestureRecognizer\GestureRecognizer>pip uninstall tornado; pip install tornado==5.1.1
Uninstalling tornado-6.0.2:
  Would remove:
    c:\users\jonf\appdata\local\continuum\anaconda3\lib\site-packages\tornado-6.0.2.dist-info\*
    c:\users\jonf\appdata\local\continuum\anaconda3\lib\site-packages\tornado\*
Proceed (y/n)? y
  Successfully uninstalled tornado-6.0.2
```

```
(base) D:\Git\CSE599Sp2019\Assignments\A3-OfflineGestureRecognizer\GestureRecognizer>pip install tornado==5.1.1
Collecting tornado==5.1.1
  Downloading https://files.pythonhosted.org/packages/ab/0e/8ec7ed219cb35fffe2f2cddbfa02b47ba5d23dd9026a41b3f2bdd63cdec3/tornado-5.1.1-cp36-cp36m-win_amd64.whl (455kB)
```
# Ideas for Future Incarnations
- Record 7-10 sounds (5 samples each) and classify those sounds using techniques learned in class. Extends gesture rec assignments (but is less visual because higher sampling rate so harder to plot, etc.)

