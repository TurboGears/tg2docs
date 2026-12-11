
.. _schuduling_tasks:

================
Scheduling Tasks
================

On Posix systems, using cron is a perfectly valid way to schedule
tasks for your application.

However, it sometimes happen that you need to interact intimately with
the runtime environment of your application, that you need to schedule
jobs dynamically, or that your hosting service does not provide access
to cron.  In those cases, you can schedule background tasks with the
`tgext.scheduler` package.

Installation
------------

`tgext.scheduler` is registered on PyPI and therefore can be installed
with `python -m pip install`:

.. code-block:: bash

    $ python -m pip install tgext.scheduler


Setup
-----

`tgext.scheduler` is not started by default.  To allow your tasks to run,
simply start the scheduler when your application is loaded configured.

You can do that in ``config/app_cfg.py``:

.. code-block:: python

    def start_scheduler():
        from tgext import scheduler
        scheduler.start_scheduler()

    from tg.configuration import milestones
    milestones.config_ready.register(start_scheduler)

Using a :ref:`config_milestones` ensures that our scheduler is not
started twice, it is also suggested to register tasks inside
the ``start_scheduler`` function so that they are not
scheduled twice.

.. note::

    When the code runs inside a ``gearbox tgshell`` session
    (which sets the ``TG_TGSHELL`` environment variable, see the
    TGShell section of the gearbox documentation), ``start_scheduler()`` does not start the
    scheduler automatically. If you need it inside the shell, start it
    manually with ``tgext.scheduler.scheduler._start_scheduler()``.

Scheduling Tasks
----------------

You have four ways to schedule tasks:

* `add_interval_task()`;
* `add_monthday_task()`;
* `add_single_task()`;
* `add_weekday_task()`.

Each of those receives a callable and a time specifier that defines
when to run a function.  As an example, if you want to update the
stock prices in your database every 15 minutes, you would do something
like the following:

.. code-block:: python

    def update_stocks():
        from urllib.request import urlopen
        from lxml import etree
        data = urlopen('http://example.com/stock_prices.xml').read()
        tree = etree.fromstring(data)
        for el in tree.xpath("//stock"):
            price = model.StockPrice(el.get("name"), int(el.get("price")))
            model.DBSession.add(price)

    def start_scheduler():
        from tgext import scheduler
        scheduler.start_scheduler()
        scheduler.add_interval_task(update_stocks, 60 * 15)

    from tg.configuration import milestones
    milestones.config_ready.register(start_scheduler)

.. note::

    Inside the scheduled tasks you won't have TurboGears automatically
    flushing and committing transactions for you, so remember to add
    a ``transaction.commit()`` call at the end of your tasks if your
    application is relying on the transaction manager.
