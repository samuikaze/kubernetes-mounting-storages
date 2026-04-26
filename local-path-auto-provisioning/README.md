# 本地儲存空間自動製備

<!-- markdownlint-disable MD028 -->
<!-- markdownlint-disable MD033 -->

本專案會說明如何讓本地 (hostPath 與 local) 的 PV 自動製備。

## Table of Contents

- [事前準備](#事前準備)
- [安裝套件](#安裝套件)
  - [透過 Helm Chart 安裝 (推薦)](#透過-helm-chart-安裝-推薦)
  - [透過 kubectl 安裝](#透過-kubectl-安裝)
- [測試 PV 自動製備](#測試-pv-自動製備)
- [參考資料](#參考資料)

## 事前準備

在實作前，需先準備以下項目

- 一個單一或多節點的 Kubernetes 叢集
- 一個可以作為儲存空間的節點內儲存裝置
- 透過 Git Clone [rancher/local-path-provisioner](https://github.com/rancher/local-path-provisioner.git)

## 安裝套件

### 透過 Helm Chart 安裝 (推薦)

透過 Helm Chart 安裝是最推薦的方式，目前官方的 Chart 並沒有上傳到任何的 Host 中，因此需要先將 Chart Clone 下來後直接透過 Helm 安裝，請依據以下步驟進行:

1. 編輯 `values.yaml` 檔案內容
    1. `helperImage.tag` 建議固定一個版本，而不是使用 `latest`，可以到 [官方 BusyBox Image](https://hub.docker.com/_/busybox) 找到穩定版本的 Tag
    2. 如果希望這些 Image 是透過私有的 Registry 來拉取的話，請提供 `privateRegistry`  下面三項的資訊，一旦提供這些資訊，部署後會自動產生拉取的 Secret，並且所有的 Image 都會加上你的私有 Registry 伺服器位址作為 Image 的前綴
    3. 如果目前在儲存空間上沒有其它選擇，可以考慮將 `defaultClass` 設為 `true`
    4. Kubernetes [官方文件指出](https://kubernetes.io/zh-cn/docs/concepts/storage/volumes/#hostpath)若使用 `hostPath` 當作 VolumeType 可能會有許多安全性問題產生，因此建議將 `defaultVolumeType` 改為 `local`
    5. `storageClass.name` 可以設定一個名字，安裝後該名稱就會成為 StorageClass 的名稱
    6. `nodePathMap.paths` 可以指定當 PVC 建立時，StorageClass 可以在哪些路徑下自動製備 PV

2. 先透過以下指令找出目前的最新版本為何
3. 執行以下指令部署套件

    ```bash
    NAMESPACE=local-path-storage

    helm install local-path-storage \
      --create-namespace \
      --namespace $NAMESPACE \
      ./deploy/chart/local-path-provisioner/ \
      -f values.yaml
    ```

4. 透過指令 `kubectl get pods -n local-path-storage` 來確認部署結果，等到所有 Pod 都是 Up 就表示部署成功

### 透過 kubectl 安裝

若要透過 kubectl 安裝，透過[官方提供的指令](https://github.com/rancher/local-path-provisioner#installation)安裝即可

> [!TIP]
> 建議直接到官方文件上複製連結，或到[官方的 Release](https://github.com/rancher/local-path-provisioner/releases) 查看目前最新版本為何，建議安裝最新版本

依據以下步驟安裝:

1. 更新 Repository

    ```bash
    git pull
    ```

2. 列出所有版本

    ```bash
    git tag -l
    ```

3. 切換到指定版本

    ```bash
    TAG_NAME=v0.0.35
    git checkout $TAG_NAME
    ```

4. 安裝套件

    ```bash
    kubectl apply -f ./deploy/local-path-storage.yaml
    ```

## 測試 PV 自動製備

官方本身就有提供一系列範例可以部署，透過以下部署方式可以測試自動製備的功能:

1. 透過指令 `kubectl create -f ./examples/pvc/pvc.yaml` 將測試的 PVC 部上 K8s
    > 此時透過指令 `kubectl get pvc -n default -o yaml` 應該會發現 PVC 狀態為正在等待消費者 (Consumer)，且透過指令 `kubectl get pv` 會發現還沒有任何 PV 被製備
2. 透過指定 `kubectl create -f ./examples/pod/pod.yaml` 將 Pod 部上 K8s
3. 此時透過指令 `kubectl get pv` 應該會發現有 PV 被自動製備了，且狀態為 Bound，`kubectl get pvc -n default` 也發現 PVC 狀態為 Bound
4. 接著檢查 PV 指定的自動製備路徑中是否有目錄被製備，若有表示部署成功
5. 透過 `kubectl attach` 指令連進 Pod 中，測試 `/data` 可不可以 `mkdir` 與 `touch test.txt`，若可以，表示權限也正常
    > 如果不行的話請檢查 Pod 的執行權限、SELinux 是否允許 Pod 與 Container 讀寫目錄

    > `kubectl attach` 相關參數請參考[這篇文章](https://kubernetes.io/zh-cn/docs/reference/kubectl/generated/kubectl_attach/)的說明

## 參考資料

- [rancher/local-path-provisioner -  GitHub](https://github.com/rancher/local-path-provisioner)
- [Volume - Kubernetes 文檔](https://kubernetes.io/zh-cn/docs/concepts/storage/volumes/)
- [kubectl attach - Kubernetes 文檔](https://kubernetes.io/zh-cn/docs/reference/kubectl/generated/kubectl_attach/)
