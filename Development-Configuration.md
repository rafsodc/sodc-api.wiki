Below are details on how to configure a development environment for this repository.

# Setting up API Platform as an origin.

This repository relies on API Platform ([api-platform/api-platform](https://github.com/api-platform/api-platform)) as its base code.  To ensure updates to API Platform can easily be pulled into this repository, a second remote needs to be established on a development server.  Establish a new remote called api-platform-master with a pull URL of "https://github.com/api-platform/api-platform" and a push URL of "PUSH DENIED" (this is to prevent push requests direct to api-platform.

The rafsodc/sodc-api api-platform branch should be kept up to date with the latest tagged version from the API Platform repository.
