# Export all jobs

This task allows you to export all jobs from your Data Fabric platform into a zip file.

The task can be launched with the command ```gradle exportAllJobs```.

### Configuration

#### Configuration object

Once your ```saagie``` object is available on your project with the ```server``` correctly set up,
you need to set the export file.
```
saagie {
    server {...}

    packaging {
        exportFile = ''
        currentOnly = true
    }
}
```

The job export works with any job type.


#### Properties explanation
* **exportFile**
    - The name of the archive that will be created. The file name will be ```exportFile```-fat.zip.
    If the target property is set, the file will be created in this folder.
    - type: **string**
    - default:

* **currentOnly**
    - By default only the current used version is saved. If all versions are to be
    exported, set this flag to false.
    - type: **boolean**
    - default: true

### Examples
```
saagie {
    server {...}

    packaging {
        exportFile = 'my-cool-archive'
    }
}
```
