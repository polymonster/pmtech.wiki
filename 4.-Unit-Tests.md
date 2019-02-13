All samples can be run as unit tests by running the test script, in the examples folder.

```shell
cd examples
python3 run_tests.py
```

Each test will run and store results in examples/bin/test_results

The test results consist of an image compare against a [reference image](https://github.com/polymonster/pmtech/tree/master/examples/test_reference), which is tested against a predefined difference tolerance.

To generate new reference images, the test script can invoked as follows.

```shell
cd examples
python3 run_tests.py -generate
```

Tests can be configured via a json config to specify the test exe to run as well as a threshold percentage of pixels to match from the reference image.

```json
    "tests": [
        { "name": "basic_triangle", "diff threshold": 1.0 },
	{ "name": "basic_texture", "diff threshold": 1.0 },
	{ "name": "render_target", "diff threshold": 1.0 }
    ]
```