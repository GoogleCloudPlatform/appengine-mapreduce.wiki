The Python MapReduce library can be used for complete map-shuffle-reduce pipelines only. It does not have the ability to run a map-only job.

## Features and capabilities

The App Engine adaptation of Google's MapReduce model is optimized for the needs of the App Engine environment, where resource quota management is a key consideration. This release of the MapReduce API provides the following features and capabilities:

- Automatic sharding for faster execution, allowing you to use as many workers as you need to get your results faster
- Standard data input readers for iterating over blob and datastore data.
- Standard output writers
- Status pages to let you see how your jobs are running
- Processing rate limiting to slow down your mapper functions and space out the work, helping you avoid exceeding your resource quotas


The python MapReduce code uses Pypi for dependency management. To build the library you will need to run pip as follows:
`pip install -r src/requirements.txt -t src/`
From within the python directory of the source tree.

***

1. [Creating and Running a Job](https://github.com/GoogleCloudPlatform/appengine-mapreduce/wiki/3.1-Creating-and-Running-a-Job)
1. [Example Code](https://github.com/GoogleCloudPlatform/appengine-mapreduce/wiki/3.2-Example-Code)
1. [The MapreducePipeline Class](https://github.com/GoogleCloudPlatform/appengine-mapreduce/wiki/3.3--The-MapreducePipeline-Class)
1. [Readers and Writers](https://github.com/GoogleCloudPlatform/appengine-mapreduce/wiki/3.4-Readers-and-Writers)