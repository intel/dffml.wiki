This page is for various useful commands. We should put these in the docs eventually once we know where in the docs they should go.

> Organized by CLI command

# Config

## Convert

```console
$ dffml config convert examples/shouldi/shouldi/deploy/override/shouldi.json -config-out yaml
```

# Service

Commands for various dffml services `dffml service service_name ...`

## Dev

Commands for hacking on DFFML itself or creating your own stuff leveraging DFFML.

### Export

Export a dataflow.

```console
$ dffml service dev export -config json shouldi.cli:DATAFLOW
{
    "definitions": {
        "bandit_output": {
            "name": "bandit_output",
            "primitive": "Dict[str, Any]"
        },
        "get_single_output": {
            "name": "get_single_output",
            "primitive": "Dict[str, Any]"
        },
        "get_single_spec": {
            "name": "get_single_spec",
            "primitive": "List[str]"
        },
        "package": {
            "name": "package",
            "primitive": "str"
        },
        "package_json": {
            "name": "package_json",
            "primitive": "Dict[str, Any]"
        },
        "package_src_dir": {
            "name": "package_src_dir",
            "primitive": "str"
        },
        "package_url": {
            "name": "package_url",
            "primitive": "str"
        },
        "package_version": {
            "name": "package_version",
            "primitive": "str"
        },
        "safety_check_number_of_issues": {
            "name": "safety_check_number_of_issues",
            "primitive": "int"
        }
    },
    "flow": {
        "bandit": {
            "pkg": [
                "pkg.contents.directory"
            ]
        },
        "pkg.cleanup": {
            "directory": [
                "pkg.contents.directory"
            ]
        },
        "pkg.contents": {
            "url": [
                "pkg.url.url"
            ]
        },
        "pkg.json": {
            "package": [
                "seed"
            ]
        },
        "pkg.url": {
            "response_json": [
                "pkg.json.response_json"
            ]
        },
        "pkg.version": {
            "response_json": [
                "pkg.json.response_json"
            ]
        },
        "safety": {
            "package": [
                "seed"
            ],
            "version": [
                "pkg.version.version"
            ]
        }
    },
    "operations": {
        "bandit": {
            "inputs": {
                "pkg": {
                    "name": "package_src_dir",
                    "primitive": "str"
                }
            },
            "name": "run_bandit",
            "outputs": {
                "report": {
                    "name": "bandit_output",
                    "primitive": "Dict[str, Any]"
                }
            },
            "stage": "processing"
        },
        "output": {
            "inputs": {
                "spec": {
                    "name": "get_single_spec",
                    "primitive": "List[str]"
                }
            },
            "name": "get_single",
            "outputs": {
                "output": {
                    "name": "get_single_output",
                    "primitive": "Dict[str, Any]"
                }
            },
            "stage": "output"
        },
        "pkg.cleanup": {
            "inputs": {
                "directory": {
                    "name": "package_src_dir",
                    "primitive": "str"
                }
            },
            "name": "cleanup_pypi_package",
            "outputs": {},
            "stage": "cleanup"
        },
        "pkg.contents": {
            "inputs": {
                "url": {
                    "name": "package_url",
                    "primitive": "str"
                }
            },
            "name": "pypi_package_contents",
            "outputs": {
                "directory": {
                    "name": "package_src_dir",
                    "primitive": "str"
                }
            },
            "stage": "processing"
        },
        "pkg.json": {
            "inputs": {
                "package": {
                    "name": "package",
                    "primitive": "str"
                }
            },
            "name": "pypi_package_json",
            "outputs": {
                "response_json": {
                    "name": "package_json",
                    "primitive": "Dict[str, Any]"
                }
            },
            "stage": "processing"
        },
        "pkg.url": {
            "inputs": {
                "response_json": {
                    "name": "package_json",
                    "primitive": "Dict[str, Any]"
                }
            },
            "name": "pypi_package_url",
            "outputs": {
                "url": {
                    "name": "package_url",
                    "primitive": "str"
                }
            },
            "stage": "processing"
        },
        "pkg.version": {
            "inputs": {
                "response_json": {
                    "name": "package_json",
                    "primitive": "Dict[str, Any]"
                }
            },
            "name": "pypi_latest_package_version",
            "outputs": {
                "version": {
                    "name": "package_version",
                    "primitive": "str"
                }
            },
            "stage": "processing"
        },
        "safety": {
            "inputs": {
                "package": {
                    "name": "package",
                    "primitive": "str"
                },
                "version": {
                    "name": "package_version",
                    "primitive": "str"
                }
            },
            "name": "safety_check",
            "outputs": {
                "issues": {
                    "name": "safety_check_number_of_issues",
                    "primitive": "int"
                }
            },
            "stage": "processing"
        }
    }
}
```