The Python MapReduce library can be used for complete map-shuffle-reduce pipelines only. It does not have the ability to run a map-only job.

## Features and capabilities

The App Engine adaptation of Google's MapReduce model is optimized for the needs of the App Engine environment, where resource quota management is a key consideration. This release of the MapReduce API provides the following features and capabilities:

- Automatic sharding for faster execution, allowing you to use as many workers as you need to get your results faster
- Standard data input readers for iterating over blob and datastore data.
- Standard output writers
- Status pages to let you see how your jobs are running
- Processing rate limiting to slow down your mapper functions and space out the work, helping you avoid exceeding your resource quotas


To build the library and the demo application, run the provided build script as follows from within the python sub-directory of the source tree:

`./build.sh build_demo`

To run the demo from your local computer:
* `./build.sh run_demo`. . 
* then go to:  [http://localhost:8080/_ah/login](http://localhost:8080/_ah/login)
* check the box that says "Sign in as Administrator" and click login.
* Then if you go to: [http://localhost:8080](http://localhost:8080)  you can interact with the demo application to run 3 different MapReduce jobs over a zip of text files.

The python MapReduce code uses Pypi for dependency management. The build script runs the pip commands for you. If you prefer, you may run pip directly using the following command:

`pip install -r src/requirements.txt -t src/`

***

1. [Creating and Running a Job](https://github.com/GoogleCloudPlatform/appengine-mapreduce/wiki/3.1-Creating-and-Running-a-Job)
1. [Example Code](https://github.com/GoogleCloudPlatform/appengine-mapreduce/wiki/3.2-Example-Code)
1. [The MapreducePipeline Class](https://github.com/GoogleCloudPlatform/appengine-mapreduce/wiki/3.3--The-MapreducePipeline-Class)
1. [Readers and Writers](https://github.com/GoogleCloudPlatform/appengine-mapreduce/wiki/3.4-Readers-and-Writers)

# Tutorial
[A short guide in using the library](http://wisestamp.com/blog/mapreduce-on-app-engine-made-easy/)

[A longer tutorial walking through how to use the library](http://sookocheff.com/series/mapreduce-api/)
