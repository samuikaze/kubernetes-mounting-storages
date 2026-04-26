# Kubernetes 掛載儲存空間

<!-- markdownlint-disable MD028 -->
<!-- markdownlint-disable MD033 -->

本 Repository 提供幾個可以掛載 Volume 與 CSI 安裝的方式，請依自己的需求選擇

> [!TIP]
> 建議使用前可以先[了解 Kubernetes 的 Volume](https://kubernetes.io/docs/concepts/storage/volumes/) 原理

- [本地儲存空間自動製備](./local-path-auto-provisioning/README.md)
- [透過 SMBv1 將網路磁碟掛載為 Kubernetes 的 Volume](./mount-smbv1-as-kubernetes-volume/README.md)
- [透過 NFSv3 將網路磁碟掛載為 Kubernetes 的 Volume](./mount-nfsv3-as-kubernetes-volume/README.md)
