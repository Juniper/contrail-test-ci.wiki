contrail ci tests
=================

This repo contain contrail ci tests and other common tools and libraries to run contrail-test.

* [Use contrail-test-ci container](https://github.com/Juniper/contrail-test-ci/wiki/How-to-use-contrail-test-ci-container)
* [Build the container](https://github.com/Juniper/contrail-test-ci/wiki/Build-contrail-test-ci-container)
* [Install contrail-test-ci](https://github.com/Juniper/contrail-test-ci/wiki/Install-contrail-test-ci-on-a-machine)


### Assumptions/Requirements

* Test node must have connectivity to both openstack and contrail api endpoints
* Test node must have ssh access (either key or password based) to __all cluster nodes__ - contrail, openstack control nodes, and compute nodes.
* Test node should have connectivity to both management and control network in case of multi-interface cluster

### Known issues

__Contrail-test-ci version 3.0.0.0-2723:__ Need python-ncclient to be installed on all compute nodes in order to run certain test cases.