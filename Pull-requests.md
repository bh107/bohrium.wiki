### Thanks!

So you have or you want to make a pull-request for Bohrium? Thanks!

### Continuous Integration

We use a privately hosted [Jenkins](https://bohrium.erda.dk/jenkins/) instance as well as the free tier of [Travis](https://travis-ci.org/bh107/bohrium) as CI for the Bohrium project.

The setup is fairly simple.

#### Travis

Travis uses the [.travis.yml](https://github.com/bh107/bohrium/blob/master/.travis.yml)-file to setup its run matrix. With it we test OpenMP and OpenCL for both Python 2.7 and 3.5. We also test a monolithic version of the kernels for Python 2.7 and use the proxy backend to run OpenCL also for 2.7.

##### Reruning Travis tests

Sometimes we see a random error in some of the tests. Until these have been figured out, you can rerun the Travis tests by simply clicking the "Restart job"-button on the Travis page.


#### Jenkins

Our private Jenkins instance is set up in a pipeline manner. When a pull-request comes in, it starts two jobs: `bohrium-mac-build` and `bohrium-ubuntu-build`. The `bohrium-mac-build` is restricted to run on Apple hardware, thus we can test that Bohrium works on MacOS. The `bohrium-ubuntu-build` is likewise restricted to an Ubuntu machine. Both are only capable running on the machine at one at a time. That means, that if two pull-request are submitted, only the first gets to run until it is completely done.

Once the `bohrium-mac-build` is done, it saves the SHA from Github and fires of a new job: `bohrium-mac-openmp`. This will setup the environment for OpenMP and Python 2.7 and run the tests and benchmarks. If everything is okay, the `bohrium-mac-openmp` will be green on the pull-request.

The `bohrium-ubuntu-build` likewise fires of three new jobs: `bohrium-ubuntu-cuda`, `bohrium-ubuntu-opencl`, and `bohrium-ubuntu-openmp`. Each can run in parallel. These take the Bohrium built in the main job and setup the environment for each and run tests and benchmarks. If okay, it will cause the specific check in the pull-request to become green.

##### Rerunning Jenkins tests

As with Travis we sometimes see weird random errors. Should these occur, you cannot rerun a single test or job on Jenkins, because of the way it is pipelined. Instead you can either rerun all MacOS jobs (only one at the moment) or all Ubuntu jobs. This is done by commenting with either `rerun macos` or `rerun ubuntu` in the pull-request. Jenkins will then restart either `bohrium-mac-build` or `bohrium-ubuntu-build` and run all tests again.