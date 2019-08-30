**Mac/Linux:**

1. Install a test project that uses Iris as a PyPI library.
```
$ git clone https://github.com/mwobensmith/iristemp
$ cd iristemp
# Run next line only if you've never run Iris on this machine before
$ ./bootstrap/bootstrap.sh
$ pipenv install
$ pipenv shell
# Set environment variables
$ export PYTHONPATH=$PWD
$ export IRIS_CODE_ROOT=$PWD
```

2. Run a basic test to make sure everything is installed
```
$ hi
# outputs 'hello world'
```
3. Run a basic test that only accesses the Iris API and nothing else
```
$ api
# Watch your mouse move in a diagonal formation
```
4. Run the sample tests
```
$ iris sample
```
5. Run a Firefox test
```
$ iris firefox -t basic_mouse_functions
```
6. Open the Control Center.
```
$ iris -k
```

**Windows:**

1. Install a test project that uses Iris as a PyPI library.
```
$ git clone https://github.com/mwobensmith/iristemp
$ cd iristemp
# Run next line only if you've never run Iris on this machine before
$ bootstrap\bootstrap.sh
# Set environment variables
$ setx PYTHONPATH %CD%
$ setx IRIS_CODE_ROOT %CD%
```
2. Close and reopen terminal for the above to take effect.

3. Continue with the run.
```
$ pipenv install
$ pipenv shell
```

4. Run a basic test to make sure everything is installed
```
$ hi
# outputs 'hello world'
```
5. Run a basic test that only accesses the Iris API and nothing else
```
$ api
# Watch your mouse move in a Z formation
```
6. Run the sample tests
```
$ iris sample
```
7. Run a Firefox test
```
$ iris firefox -t basic_mouse_functions
```
8. Open the Control Center.
```
$ iris -k
```
