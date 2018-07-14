1. Install nemo

```sh
npm install --save-dev nemo@^4
```

2. Use the scaffold feature

```bash
$ ./node_modules/.bin/nemo -X test/functional

  DONE!

  Next steps:
  1. Add a script to package.json. E.g. "nemo": "nemo -B test/functional -P pay,search,form"
  2. Make sure you have latest chrome/chromedriver installed (https://sites.google.com/a/chromium.org/chromedriver/getting-started)
     - The binary should be in your PATH
  3. Run nemo! "npm run nemo"
  4. Explore the files under test/functional
  5. Learn more: http://nemo.js.org

```

3. Get the chromedriver if necessary, then run nemo!

```bash
$ npm run nemo
```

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

## Configuration

Nemo's configuration is read by [confit](https://www.npmjs.com/package/confit). Confit allows you to add comments to your JSON files. It uses [shortstop](https://www.npmjs.com/package/shortstop), which allows you to configure special processing within your JSON.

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
            "driver": {
                "browser": "chrome"
            },
            "data": {
                "baseUrl": "http://localhost:8000"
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
        "chrome": {
            "parallel": "data",
            "data": "require:./config/scenarios",
            "driver": {
                "browser": "chrome"
            }
        }
    }
}
```
