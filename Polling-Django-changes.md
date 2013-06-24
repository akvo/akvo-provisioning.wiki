One requirement of using Vagrant boxes for development is that they match the live system. This means using [Gunicorn](http://gunicorn.org/) as the WSGI server instead of the Django development server. This, in turn, means that the really useful auto-reloading feature is gone.

Autoreloading is planned for Gunicorn release 18: https://github.com/benoitc/gunicorn/issues/526#issuecomment-18484669

For now, I implemented [watchdog](https://github.com/gorakhargosh/watchdog), which observes a directory using various methods to notify of changes.

Unfortunately, synced folders in VirtualBox, and therefore shared folders in Vagrant, [don't propagate change events](https://www.virtualbox.org/ticket/10660), so using inotify doesn't work.

As a result, the `watchmedo` script forces use of filesystem polling using `[--debug-force-polling](https://code.google.com/p/python-watchdog/source/browse/src/watchdog/watchmedo.py?r=c484d89a15e7b3e8c7eabd4e7ebec859db723489#331)`, an argument which isn't listed when using `--help` and whose name makes me a bit suspicious in case it goes away.

Should this cause problems in the future, it's [easy to write a custom watchdog script](https://github.com/gorakhargosh/watchdog#watchdog), or possibly, using the built in Gunicorn reloading might be sufficient (unless that also relies on inotify).