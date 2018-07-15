1. Install nemo

```sh
npm install --save-dev nemo
```

2. Use the scaffold feature to add a basic nemo test suite

```bash
$ ./node_modules/.bin/nemo -X test

  DONE!

  Next steps:
  1. Add a script to package.json. E.g. "nemo": "nemo -B test"
  2. Make sure you have latest chrome/chromedriver installed (https://sites.google.com/a/chromium.org/chromedriver/getting-started)
     - The binary should be in your PATH
  3. Run nemo! "npm run nemo"
  4. Explore the files under test/functional
  5. Learn more: http://nemo.js.org

```

3. Get the chromedriver if necessary, then run nemo!

```bash
$ ./bin/nemo -B test

  @firstTest@
    ✓ should load a website (1926ms)

  1 passing (3s)

┌────────────────────────────────────────────────────────────────┬──────┬──────┬───────┐
│ tags                                                           │ pass │ fail │ total │
├────────────────────────────────────────────────────────────────┼──────┼──────┼───────┤
│ profile: base                                                  │ 1    │ 0    │ 1     │
│ reportFile: /07-14-2018/11-11-34/profile!base/nemo-report.html │      │      │       │
│                                                                │      │      │       │
├────────────────────────────────────────────────────────────────┼──────┼──────┼───────┤
│ TOTALS                                                         │ 1    │ 0    │ 1     │
└────────────────────────────────────────────────────────────────┴──────┴──────┴───────┘
```

## Suite structure

TODO: screen capture of file structure

### tests

Tests are defined in the mochajs `describe` syntax:

```js
describe('@firstTest@', function () {
  it('should load a website', async function () {
    let nemo = this.nemo;
    await nemo.driver.get(this.nemo.data.baseUrl);
    await nemo.view._waitVisible('#searchForm');
    await nemo.view._find('#searchInput').sendKeys('Nemo.js Selenium');
    await nemo.view._find('#searchButton').click();
  });
});
```

The `nemo` instance is injected to the mocha context for `it`, `before`, `after`, `beforeEach`, `afterEach`.

The main points of interaction will be with:

- `nemo.driver`: an instance of the [`selenium-webdriver` Driver](https://seleniumhq.github.io/selenium/docs/api/javascript/module/selenium-webdriver/index_exports_WebDriver.html)
- `nemo.view`: nemo's built-in webdriver abstraction:
  - eases the finding of elements and simplifies the most common interactions with [WebElements](https://seleniumhq.github.io/selenium/docs/api/javascript/module/selenium-webdriver/index_exports_WebElement.html)
  - provides facility for grouping locators and building convenience methods around them
- `nemo.data`: This is data you provide via your configuration to be used in your tests
  - you can data-drive your tests and define parallel behavior with `nemo.data` as well

### config directory

The main configuration will be in `<suite base directory>/config/config.json`

Environment-specific override files may be added to the same directory, if desired. Please read more about configuration below.

### reports

The example suite generated from `nemo -X` uses the [mochawesome reporter](https://www.npmjs.com/package/mochawesome) by default. Nemo generates reports into folders based on `<date>/<time>/<tag-based-directory>/nemo-report.html`. This allows you to easily drill into reports over time, and see what run configuration generated them (critical for making sense of parallel runs).

![](https://raw.githubusercontent.com/krakenjs/nemo/static/images/report-output.png)

Below is a mochawesome report:
![](https://raw.githubusercontent.com/krakenjs/nemo/static/images/mochawesome.png)


Below is a mochawesome report with screen capture image:
![](https://raw.githubusercontent.com/krakenjs/nemo/static/images/mochawesome-snap.png)

You can take a screen capture any time with `nemo.snap()` and it will be automatically added to the report.

## Configuration

Nemo's configuration is read by [confit](https://www.npmjs.com/package/confit). Confit allows you to add comments to your JSON files. It uses [shortstop](https://www.npmjs.com/package/shortstop), which allows you to configure special processing within your JSON.

Simple example:

```js
{
    "plugins": {
        "view": {
            "module": "nemo-view"
        }
    },
    "output": {
//                  using "path" shortstop handler
//                  resolves to nemo base directory
        "reports": "path:report"
    },
    "profiles": {
        "base": {
            "data": {
                "baseUrl": "https://www.google.com"
            },
            "tests": "path:./tests/*",
            "mocha": {
                "timeout": 180000,
                "reporter": "mochawesome",
                "reporterOptions": {
                    "quiet": true
                }
            }
        },
        "firefox": {
            "driver": {
                "browser": "firefox"
            }
        }
    }
}
```

### Profiles

A "profile" configuration  has all information necessary to run `nemo` for a particular environment or scenario.

`profiles.base` in `config.json` is required, and is the default and parent configuration. All other profiles will inherit from and merge with the base profile.

For example, with the `profiles` configuration from above:

```js
    "profiles": {
        "base": {
            "data": {
                "baseUrl": "https://www.google.com"
            },
            "tests": "path:./tests/*",
            "mocha": {
                "timeout": 180000,
                "reporter": "mochawesome",
                "reporterOptions": {
                    "quiet": true
                }
            }
        },
        "firefox": {
            "driver": {
                "browser": "firefox"
            }
        }
    }
```

Running the firefox profile will merge the `base` profile object with `firefox` profile object. In this case the only difference is using "firefox" instead of "chrome" as the browser. But you could likewise override any other base profile setting with the `firefox` profile object.

You would run with the `base` profile this way:

```bash
$ nemo -B test
```

And with the `firefox` profile this way:

```bash
$ nemo -B test -P firefox
```

You can also choose to run the two in parallel this way:

```bash
$ nemo -B test -P base,firefox
```

Here are all the available profile configuration attributes

|Name|Type|Required|Default|Description|
|---|---|---|---|---|
|driver|`Object`|yes|none|Configure browser/server capabilities. [Full details](https://github.com/paypal/nemo-core#driver)|
|tests|`Glob`|yes|none|`Glob` to select desired test file(s)|
|mocha|`Object`|yes|none|mocha options. [Full details](https://github.com/krakenjs/nemo#mocha-options)|
|parallel|`String`|no|none|can specify `file` or `data`. [More details on parallel functionality](https://github.com/krakenjs/nemo#parallel-functionality)|
|driverPerTest|`Boolean`|no|`false`|by default a `driver` is created per-suite|
|data|`Object`|no|none|pass in a data object for use as `nemo.data`. Can also be used to data-drive tests in parallel|
|maxConcurrent|`Number`|no|none|limit the number of parallel instances nemo will launch|

### Output

The output section is where you configure:
- placement of reports
- custom event listeners
- an InfluxDB server

|Name|Type|Required|Default|Description|
|---|---|---|---|---|
|reports|`String`|yes|none|`path:reports` will put reports into a "reports" directory under your suite base directory|
|listeners|`String`|no|none|`require:./config/listeners` will require a module names `listeners.js` under the suite config directory. Export individual listeners from `listeners.js`. [Full details](https://github.com/krakenjs/nemo#outputlisteners-optional)|
|storage|`Object`|no|none|provide InfluxDB server/database/credentials to have test results pushed to that database. [Full details](https://github.com/krakenjs/nemo#outputstorage-optional)|

## CLI arguments

To view all CLI arguments, use `nemo --help`

```sh
$ ./bin/nemo --help

  Usage: _nemo [options]

  Options:

    -V, --version                output the version number
    -B, --base-directory <path>  parent directory for config/ and spec/ (or other test file) directories. relative to cwd
    -P, --profile [profile]      which profile(s) to run, out of the configuration
    -G, --grep <pattern>         only run tests matching <pattern>
    -F, --file                   run parallel by file
    -D, --data                   run parallel by data
    -S, --server                 run the nemo web server
    -L, --logging                info level logging (errors log by default)
    -X, --scaffold <path>        inject an example nemo suite under <path>
    -U, --allow-unknown-args     allow command line arguments not specified by Nemo
    --debug-brk                  enable node's debugger breaking on the first line
    --inspect                    activate devtools in chrome
    --no-timeouts                remove timeouts in debug/inspect use case
    -h, --help                   output usage information
```

### Plugins

Plugins help you add custom functionality to your nemo tests. Nemo comes by default with [nemo-view](). [You can read further about plugins here](https://github.com/paypal/nemo-core#nemo-core-and-plugins-in-60-seconds).