To test DocManager, do the following:

1. Clone or fork this repository if you haven't done so.
1. Create a Python virtual environment:

        $ pyvenv env

1. Activate the Python virtual environment:

        $ . env/bin/activate

1. Upgrade `pip` and `setuptools`:

        $ pip install -U pip setuptools

1. Install all requirements (you need the `python3-devel` package and probably more. Watch for error messages):

        $ pip install -r requirements.txt

1. Run the test suite:

        $ py.test test

1. To make the environment inactive, run `deactivate`.