**Mac/Linux:**

1. Install a test project that uses Iris as a PyPI library.
```
$ git clone https://github.com/mwobensmith/iristemp
$ cd iristemp
```
* Run next line only if you've never run Iris on this machine before
```
$ ./bootstrap/bootstrap.sh
```
* If you have ever attempted to run this test before, you should delete the virtualenv and cache.
```
$ pipenv --rm
$ pipenv lock --clear
```
* Install the virtualenv.
```
$ pipenv install
$ pipenv shell
```
* Set environment variables.

```
$ export PYTHONPATH=$PWD
$ export IRIS_CODE_ROOT=$PWD
```

2. Run a basic test that only accesses the Iris API and nothing else
```
$ api-test
# Watch your mouse move in a square formation
```
3. Run the sample tests
```
$ iris sample
```
4. Run a Firefox test
```
$ iris firefox -t basic_mouse_functions
```
5. Open the Control Center.
```
$ iris -k
```

**Windows:**

1. Install a test project that uses Iris as a PyPI library.
```
$ git clone https://github.com/mwobensmith/iristemp
$ cd iristemp
```
* Run next line only if you've never run Iris on this machine before
```
$ bootstrap\bootstrap.sh
```
* Set environment variables
```
$ setx PYTHONPATH %CD%
$ setx IRIS_CODE_ROOT %CD%
```
2. Close and reopen terminal for the above to take effect.

3. Continue with the run.
* If you have ever installed this test on your machine before, remove the virtualenv before continuing.
```
$ pipenv --rm
$ pipenv lock --clear
```
* Create the virtualenv.
```
$ pipenv install
$ pipenv shell
```

4. Run a basic test that only accesses the Iris API and nothing else
```
$ api-test
# Watch your mouse move in a square formation
```
5. Run the sample tests
```
$ iris sample
```
6. Run a Firefox test
```
$ iris firefox -t basic_mouse_functions
```
7. Open the Control Center.
```
$ iris -k
```
