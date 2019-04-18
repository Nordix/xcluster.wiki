# Usage

Download and uncompress an image. Example;
```
curl -L http://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k3s.img.xz | xz -d > /tmp/hd-k3s.img
```
Then set the `__image` variable to point to the image and start. Example;
```
export __image=/tmp/hd-k3s.img
xc mkcdrom; xc start
```

# K3s images

## Basic image

* http://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k3s.img.xz

The "standard" setup with ipv4 and flannel CNI-plugin. The `k3s-private-reg` ovl can be used for a local private docker registry.
