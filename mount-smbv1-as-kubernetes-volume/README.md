# 透過 SMBv1 將網路磁碟掛載為 Kubernetes 的 Volume

<!-- markdownlint-disable MD028 -->
<!-- markdownlint-disable MD033 -->

本文件將會說明如何透過 SMBv1 將網路磁碟掛載為 Kubernetes 的 Volume

> [!TIP]
> 由於範例所使用的設備僅支援 SMBv1，若有機會，請務必使用 SMBv2 或更高的版本，以提升安全性

> [!WARNING]
> 本範例所實作的內容僅限於內部網路存取，若需要外部網路存取，請自行針對防火牆設定進行調整

## Table of Contents

- [事前準備](#事前準備)
- [安裝 Container Storage Interface (CSI)](#安裝-container-storage-interface-csi)
- [設定 SELinux](#設定-selinux)
- [測試 SMB 存取](#測試-smb-存取)
  - [由於參數 mount.cifs 不正確導致無法掛載](#由於參數-mountcifs-不正確導致無法掛載)
- [參考資料](#參考資料)

## 事前準備

在實作前，需先準備以下項目

- 一個單一或多節點的 Kubernetes 叢集
- 一個支援 SMB 協定的設備或儲存裝置

## 安裝 Container Storage Interface (CSI)

若要 Kubernetes 支援 SMB 協定，需額外安裝 CSI，目前 Kubernetes 官方有提供 [csi-driver-smb](https://github.com/kubernetes-csi/csi-driver-smb) 這個 CSI 驅動程式，可以直接透過 Helm 進行安裝

> [!NOTE]
> 如果使用的 Kubernetes 不是標準的 Kubernetes，例如: kind 這類版本，其安裝有額外的設定需要執行，參閱[官方文件](https://github.com/kubernetes-csi/csi-driver-smb/tree/master/charts)

> [!NOTE]
> 由於 CSI 算是 Kubernetes 所需的系統功能，因此範例會直接將這個 CSI 安裝到 `kube-system` 命名空間中

1. 執行以下指令新增 Helm Repo

    ```bash
    helm repo add csi-driver-smb https://raw.githubusercontent.com/kubernetes-csi/csi-driver-smb/master/charts
    ```

2. 執行以下指令安裝 csi-driver-smb

    > 請從[這邊](https://github.com/kubernetes-csi/csi-driver-smb/tree/master/charts)找到要安裝的版本，一般選擇最新的版本號碼即可

    ```bash
    # Export variables for command
    VERSION=v1.16.0

    # Issue command
    helm install csi-driver-smb csi-driver-smb/csi-driver-smb --namespace kube-system --version $VERSION
    ```

3. 待所有 Pod 都起來後就完成安裝了

## 設定 SELinux

SELinux 預設是不允許 Container 存取 Samba 協定的網路磁碟，因此需要開通 SELinux 的權限，透過以下指令允許 Container 對於 Samba 協定的存取

> [!TIP]
> 若你使用的系統並沒有安裝 SELinux，請跳過這個區塊的說明

```bash
sudo semanage boolean --modify --on virt_use_samba
```

指令執行完後會立即套用，不需要進行重開機

## 測試 SMB 存取

1. 首先先在 SMB 裝置上建立一個資料夾，並將此資料夾路徑與伺服器位址記下

2. 接下來透過 `kubernetes-yamls` 資料夾中的 `pv-and-pvc.yaml` 建立 PV 與 PVC，先針對部署檔內容進行修改，特別是 SMB 裝置的網路位址與資料夾路徑務必正確，完成修改後透過以下的指令進行部署

```bash
kubectl apply -f ./kubernetes-yamls/pv-and-pvc.yaml
```

最後再修改 `kubernetes-yamls/deployment.yaml` 檔，將命名空間與 PVC 名稱修改成正確的值，完成修改後透過以下指令將 nginx 服務部署到 Kubernetes 上

> 該服務單純為一個 nginx 服務每隔一秒向 SMB 裝置寫入日期到一份檔案中，實際並沒有任何其它作用

```bash
kubectl apply -f ./kubernetes-yamls/deployment.yaml
```

完成部署後，可以直接存取 SMB 網路磁碟，並切換到該資料夾中，確認該資料夾是否存在該檔案，若有，表示部署成功

## 常見問題

### 由於參數 mount.cifs 不正確導致無法掛載

若在 Log 中或 Event 中看到類似於以下的訊息，可能會是下面列出的兩種問題

```log
kubernetes mount error(22): Invalid argument Refer to the mount.cifs(8) manual page (e.g. man mount.cifs) and kernel log messages (dmesg)
```

- 指令順序錯誤

  `mount` 指令的順序應為如下，請確認 CSI 的 Container Log，找出其執行指令的參數順序是否正確

  > 一般順序不會錯，如果真的遇到順序有錯，請向原儲存庫作者提 Issue 或 PR

  ```bash
  # Export variables for command
  LOGIN_USERNAME=網路磁碟登入使用者名稱
  LOGIN_PASSWORD=網路磁碟登入密碼
  SAMBA_PATH=網路磁碟中的資料夾實際位址
  LOCAL_PATH=掛載到本機中的資料夾位址

  # Issue command
  mount -t cifs -o username=$LOGIN_USERNAME, password="$LOGIN_PASSWORD" $SAMBA_PATH $LOCAL_PATH
  ```

- 使用的ˊSamba 版本不正確

  通常遇到無法掛載硬碟，一般都是 Samba 的版本不正確，只要指定正確的版本就可以正常掛載磁碟

  可以先透過以下指令查閱 Log 中是否有以下文字

  ```log
  CIFS: No dialect specified on mount. Default has changed to a more secure dialect, SMB2.1 or later (e.g. SMB3.1.1), from CIFS (SMB1). To use the less secure SMB1 dialect to access old servers which do not support SMB3.1.1 (or even SMB3 or SMB2.1) specify vers=1.0 on mount.
  ```

  若有，表示 SMB 版本需降回指定的版本，以上面 Log 為例，要降回 SMBv1 的版本，降版方式也很簡單，只要在 PV 中的 `args` 區塊增加 `--vers=1.0` 參數就可以解決這個問題了

## 參考資料

- [kubernetes-csi/csi-driver-smb - GitHub](https://github.com/kubernetes-csi/csi-driver-smb)
- [持久卷 - Kubernetes 文檔](https://kubernetes.io/zh-cn/docs/concepts/storage/persistent-volumes/)
- [CSI - Volume - Kubernetes 文檔](https://kubernetes.io/zh-cn/docs/concepts/storage/volumes/#csi)
- [Cannot access to mounted volume from container (permssion denied) (selinux enabled) - kubernetes-csi/csi-driver-smb - GitHub](https://github.com/kubernetes-csi/csi-driver-smb/issues/132#issuecomment-709917748)
- [How to modify SELinux settings with booleans - RadHat](https://www.redhat.com/en/blog/change-selinux-settings-boolean)
