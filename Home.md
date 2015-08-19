without ``testdir`` fixture enabled (see https://github.com/mattbennett/pytester-coverage/commit/b34551#diff-fe762d7c1db40d7fbb3e8f471faf4a16R43)
```
$ make coverage
coverage run -p --source app -m pytest -s -v test && coverage combine && coverage report && rm .coverage
================================================== test session starts ===================================================
platform darwin -- Python 2.7.10 -- py-1.4.30 -- pytest-2.7.2 -- /Users/mattbennett/.virtualenvs/tmp-da360830fe6ecca7/bin/python2.7
rootdir: /private/tmp/proj, inifile:
plugins: cov
collected 2 items

test/test_app.py::test_baz PASSED
test/test_app.py::test_via_subproc ================================================== test session starts ===================================================
platform darwin -- Python 2.7.10 -- py-1.4.30 -- pytest-2.7.2 -- /Users/mattbennett/.virtualenvs/tmp-da360830fe6ecca7/bin/python2.7
rootdir: /private/var/folders/sp/8bn08_jx3xq2cgr20pl6m5th0000gn/T/pytest-252/test_via_subproc0, inifile:
plugins: cov
collected 2 items

../../var/folders/sp/8bn08_jx3xq2cgr20pl6m5th0000gn/T/pytest-252/test_via_subproc0/subproc_test_app.py::test_foo PASSED
../../var/folders/sp/8bn08_jx3xq2cgr20pl6m5th0000gn/T/pytest-252/test_via_subproc0/subproc_test_app.py::test_bar PASSED

================================================ 2 passed in 0.01 seconds ================================================
PASSED

================================================ 2 passed in 0.29 seconds ================================================
Name           Stmts   Miss Branch BrMiss  Cover   Missing
----------------------------------------------------------
app/__init__       0      0      0      0   100%
app/impl           6      0      0      0   100%
----------------------------------------------------------
TOTAL              6      0      0      0   100%
```

with ``testdir`` fixture enabled:
```
$ make coverage
coverage run -p --source app -m pytest -s -v test && coverage combine && coverage report && rm .coverage
================================================== test session starts ===================================================
platform darwin -- Python 2.7.10 -- py-1.4.30 -- pytest-2.7.2 -- /Users/mattbennett/.virtualenvs/tmp-da360830fe6ecca7/bin/python2.7
rootdir: /private/tmp/proj, inifile:
plugins: cov
collected 2 items

test/test_app.py::test_baz PASSED
test/test_app.py::test_via_subproc ================================================== test session starts ===================================================
platform darwin -- Python 2.7.10 -- py-1.4.30 -- pytest-2.7.2 -- /Users/mattbennett/.virtualenvs/tmp-da360830fe6ecca7/bin/python2.7
rootdir: /private/var/folders/sp/8bn08_jx3xq2cgr20pl6m5th0000gn/T/pytest-253/test_via_subproc0, inifile:
plugins: cov
collected 2 items

../../test_via_subproc0/subproc_test_app.py::test_foo PASSED
../../test_via_subproc0/subproc_test_app.py::test_bar PASSED

================================================ 2 passed in 0.01 seconds ================================================
PASSED

================================================ 2 passed in 0.30 seconds ================================================
Name           Stmts   Miss Branch BrMiss  Cover   Missing
----------------------------------------------------------
app/__init__       0      0      0      0   100%
app/impl           6      2      0      0    67%   2, 6
----------------------------------------------------------
TOTAL              6      2      0      0    67%
```