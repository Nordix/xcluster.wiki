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

* hd-k8s-(ver).img.xz

This includes xcluster-internal CNI plugin (k8s-cni-bridge) and works out of the box. The default CNI plugin is suppressed if another CNI plugin is explicitly specified using the CNI_INFO environment variable.

### Deprecated hd-k8s-xcluster

* hd-k8s-xcluster-(ver).img.xz

This used the now retired [ovl/k8s-xcluster](https://github.com/Nordix/xcluster/tree/master/ovl/k8s-xcluster) where the "master" is not a part of the cluster. Here the CNI-plugin is not included and must be specified.

### Snap-shot images

A snap-shot build from the K8s "master" branch possibly with assorted PRs applied. Will be updated in unspecified intervals and will probably only work with the latest `xcluster` version.

* [hd-k8s.img.xz](http://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s.img.xz)
* [hd-k8s-xcluster.img.xz](http://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-xcluster.img.xz)

For a more main-stream image choose an image for supported K8s versions below.

## Alpha/beta/rc images for the next K8s version

N/A

## Images for supported K8s versions

* [hd-k8s-v1.28.2.img.xz](https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-v1.28.2.img.xz)
* [hd-k8s-v1.27.1.img.xz](https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-v1.27.1.img.xz)
* [hd-k8s-xcluster-v1.27.1.img.xz](https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-xcluster-v1.27.1.img.xz)
* [hd-k8s-v1.26.0.img.xz](https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-v1.26.0.img.xz)
* [hd-k8s-xcluster-v1.26.0.img.xz](https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-xcluster-v1.26.0.img.xz)
* [hd-k8s-v1.25.3.img.xz](https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-v1.25.3.img.xz)
* [hd-k8s-xcluster-v1.25.3.img.xz](https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-xcluster-v1.25.3.img.xz)





