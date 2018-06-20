# Import all jobs

This task allows you to import a bunch of jobs a zip file from into Data Fabric.

The task can be launched with the command ```gradle importAllJobs```.

### Configuration

*Please note that during imports former jobs ids are lost.*

#### Configuration object

Once your ```saagie``` object is available on your project with the ```server``` correctly set up,
you need to fill the archive to be imported.
```
saagie {
    server {...}

    packaging {
        importFile = ''
        currentOnly = true
    }
}
```

The job import only works with the following job types:
* Java/Scala
* Spark
* Python
* R
* Talend
* SQOOP
* Docker

The following are not yet supported:
* Notebooks


#### Properties explanation
* **importFile**
    - The archive file to import. Full imports are not compatible with unitary exports.
    - type: **string**
    - default:

* **currentOnly**
    - By default only the current used version is imported. If all versions are to be
    created, set this flag to false.
    - type: **boolean**
    - default: true

### Examples
```
saagie {
    server {...}

    packaging {
        importFile = 'my-über-archive-fat.zip'
    }
}
```
