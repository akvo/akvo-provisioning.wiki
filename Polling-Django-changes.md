One requirement of using Vagrant boxes for development is that they match the live system. This means using [Gunicorn](http://gunicorn.org/) as the WSGI server instead of the Django development server. This, in turn, means that the really useful auto-reloading feature is gone.

Autoreloading is planned for Gunicorn release 18: https://github.com/benoitc/gunicorn/issues/526#issuecomment-18484669

For now, I implemented [watchdog](https://github.com/gorakhargosh/watchdog), which observes a directory using various methods to notify of changes.

Unfortunately, synced folders in VirtualBox, and therefore shared folders in Vagrant, [don't propagate change events](https://www.virtualbox.org/ticket/10660), so using inotify doesn't work.

This means that the `watchmedo` script won't suffice as it uses whatever `watchdog` chooses as the method of watching for file changes. There is a flag, `--debug-force-polling` which [forces use of filesystem polling](https://code.google.com/p/python-watchdog/source/browse/src/watchdog/watchmedo.py?r=c484d89a15e7b3e8c7eabd4e7ebec859db723489#331) however that only works with the `log` command.

As a result I have written a small custom watchdog script to force use of filesystem polling. In the future, using the built in Gunicorn reloading might be sufficient (unless that also relies on inotify).