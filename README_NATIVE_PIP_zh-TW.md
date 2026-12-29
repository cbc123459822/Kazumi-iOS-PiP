# Kazumi iOS 原生子母畫面版本

這個版本的功能目標，是在 Kazumi 播放器內手動啟動 iOS 原生子母畫面，沿用目前的播放器、播放進度和聲音。最低部署版本為 iOS 15。

## 已產生的 IPA

**iOS 編譯與 IPA 上傳步驟已完成。** 可查看[本次編譯紀錄](https://github.com/cbc123459822/Kazumi-iOS-PiP/actions/runs/52635156935)，或直接下載 [Kazumi-iOS-NativePiP 產物](https://github.com/cbc123459822/Kazumi-iOS-PiP/actions/runs/52635156935/artifacts/18194197143)。解壓縮後包含 IPA 與校驗檔。

| 項目 | 已核對內容 |
| --- | --- |
| IPA | `Kazumi_iOS_NativePiP_unsigned.ipa`，未簽名 |
| 檔案大小 | 31,531,668 bytes |
| App 名稱 | Kazumi PiP |
| 套件識別碼 | `com.weihsiang.kazumi.nativepip` |
| 版本 | 2.5.2（20502） |
| 平台／最低部署版本 | iPhoneOS arm64／iOS 15.0 |
| 背景模式 | `audio` 已啟用 |

IPA 的 SHA-256：

```text
600c986c3291b6c2cd82a7a9fa885b41b420ef7cc7062548d683d90e56511518
```

尚未在 iPhone 實機驗證。安裝後需確認子母畫面、切換背景、播放／暫停與返回播放器的實際表現。

## 本倉庫如何編譯

**`iOS Native PiP` 工作流程的編譯輸入，是根目錄的 `Kazumi_iOS_NativePiP_Source.zip`。** 完整的 PiP 修改、播放器相依套件、測試與編譯腳本都保存在這份原始碼封存檔內。根目錄其餘從上游 fork 的程式碼，不是此工作流程的編譯輸入。

工作流程會先核對以下 SHA-256，再用 macOS `ditto` 解壓縮至暫存目錄並保留符號連結。核對失敗時會停止，避免編譯與已審閱內容不同的檔案。

```text
07c7ace4528c0e8e4d5e2246fc2f2ab335bb69667a5648b8bddcedd197d0aa7c
```

編譯環境使用 GitHub Actions 的標準 `xcode-27` 執行器、Flutter 3.50.4、CMake 和 Ninja，並執行封存檔內的 `scripts/build_ios_native_pip.sh`。這個執行器標籤與 Kazumi 上游的 iOS 建置一致。不需要提供 Apple 簽名憑證，也不會發佈 Release 或推送任何程式碼。

## 重新編譯

1. 開啟本倉庫的 **Actions**，選擇 **iOS Native PiP**。
2. 按 **Run workflow**，選擇存放此工作流程與原始碼封存檔的分支後執行。
3. 等待執行成功，在該次執行頁面的 **Artifacts** 下載 **Kazumi-iOS-NativePiP**。
4. 解壓縮後可取得 `Kazumi_iOS_NativePiP_unsigned.ipa` 與 `.sha256` 校驗檔，再使用自己的 iOS 簽名及安裝流程。

工作流程會執行 Flutter PiP 測試及 Swift 渲染器測試。產生的 IPA 需使用自己的 iOS 簽名及安裝流程。

完整修改說明與授權資訊位於原始碼封存檔內的 `README_NATIVE_PIP_zh-TW.md`、`LICENSE` 及 `third_party/media-kit/README.KAZUMI-PIP.md`。若之後更新封存檔，需要一併更新工作流程中核對的 SHA-256。
