Links and descriptions for Kubernetes images to be used with `xcluster`

# NOTE

* K8s images >= v1.24.0 are build with Ubuntu 22.04 as base. Earlier with Ubuntu 20.04

# Usage

Download and uncompress an image. Example;
```
curl -L http://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s.img.xz | xz -d > /tmp/hd-k8s.img
```
Then set the `__image` variable to point to the image and start. Example;
```
export __image=/tmp/hd-k8s.img
xc mkcdrom; xc start
```

# Kubernetes images

There a two variations;

* hd-k8s-(ver).img.xz
* hd-k8s-xcluster-(ver).img.xz

The first include the xcluster-internal CNI-plugin. It works out-of-the-box but you can't specify another CNI-plugin.

The second used [ovl/k8s-xcluster](https://github.com/Nordix/xcluster/tree/master/ovl/k8s-xcluster) where the "master" is not a part of the cluster. Here the CNI-plugin is not included and must be specified.

### Snap-shot images

A snap-shot build from the K8s "master" branch possibly with assorted PRs applied. Will be updated in unspecified intervals and will probably only work with the latest `xcluster` version.

* [hd-k8s.img.xz](http://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s.img.xz)
* [hd-k8s-xcluster.img.xz](http://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-xcluster.img.xz)

For a more main-stream image choose an image for supported K8s versions below.

## Alpha/beta/rc images for the next K8s version

N/A

## Images for supported K8s versions

**NOTE**; Images for K8s >=v1.24.0 are based on Ubuntu 22.04

#### Latest

* [hd-k8s-v1.24.2.img.xz](https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-v1.24.2.img.xz)
* [hd-k8s-xcluster-v1.24.2.img.xz](https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-xcluster-v1.24.2.img.xz)
* [hd-k8s-v1.23.8.img.xz](https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-v1.23.8.img.xz)
* [hd-k8s-xcluster-v1.23.8.img.xz](https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-xcluster-v1.23.8.img.xz)
* [hd-k8s-v1.22.4.img.xz](https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-v1.22.4.img.xz)
* [hd-k8s-xcluster-v1.22.4.img.xz](https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-xcluster-v1.22.4.img.xz)


#### Older

* [hd-k8s-v1.23.6.img.xz](https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-v1.23.6.img.xz)
* [hd-k8s-xcluster-v1.23.6.img.xz](https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-xcluster-v1.23.6.img.xz)



