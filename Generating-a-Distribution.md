A distribution can be created that includes both the "naturerec_model" and "naturerec_web" packages by running the following from a command prompt at the root of the project:

```bash
python setup.py bdist_wheel
```

Note that the project's virtual environment should **not** be activated when creating distributions.
