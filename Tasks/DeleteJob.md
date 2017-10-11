# Delete job

This task allows you to delete jobs from Data Fabric.

The task can be launched with the command ```gradle deleteJob```.

### Configuration

The configuration job allows to delete multiple jobs at the same time.

#### Configuration object

Once your ```saagie``` object is available on your project with the ```server``` correctly set up,
you need to fill the jobs list which will be exported.
```
saagie {
    server {...}

    jobs {[
            {
                id = <job_id>
                idFile = <file_name>
            }
        ]}
}
```

The job export works with any job type.


#### Properties explanation
* **id** *(mandatory)*
    - The job id on Data Fabric to delete. If provided, will override idFile's id.
    - type: **int**
    - default: 0

* **idFile** *(mandatory)*
    - This property allow you to the job which id is into the provided file.
    The complete path has to be provided and write rights on file and directory must be granted.
    If ```id``` property is set it will override this value.
    - type: **string**
    - default:

### Examples

#### Delete one job
```
saagie {
    server {...}

    jobs {[
            {
                id = 666
            }
        ]}
}
```

#### Delete multiple jobs
```
saagie {
    server {...}

    jobs {[
            {
                id = 666
            },
            {
                idFile = './my-id-file.id'
            }
        ]}
}
```
