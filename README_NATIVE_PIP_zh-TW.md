# Kazumi iOS 原生子母畫面版本

這個版本的功能目標，是在 Kazumi 播放器內手動啟動 iOS 原生子母畫面，沿用目前的播放器、播放進度和聲音。最低部署版本為 iOS 15。

## 本倉庫如何編譯

**`iOS Native PiP` 工作流程的編譯輸入，是根目錄的 `Kazumi_iOS_NativePiP_Source.zip`。** 完整的 PiP 修改、播放器相依套件、測試與編譯腳本都保存在這份原始碼封存檔內。根目錄其餘從上游 fork 的程式碼，不是此工作流程的編譯輸入。

工作流程會先核對以下 SHA-256，再用 macOS `ditto` 解壓縮至暫存目錄並保留符號連結。核對失敗時會停止，避免編譯與已審閱內容不同的檔案。

```text
07c7ace4528c0e8e4d5e2246fc2f2ab335bb69667a5648b8bddcedd197d0aa7c
```

編譯環境使用 GitHub Actions 的標準 `xcode-27` 執行器、Flutter 3.50.4、CMake 和 Ninja，並執行封存檔內的 `scripts/build_ios_native_pip.sh`。這個執行器標籤與 Kazumi 上游的 iOS 建置一致。不需要提供 Apple 簽名憑證，也不會發佈 Release 或推送任何程式碼。

## 產生與下載 IPA

1. 開啟本倉庫的 **Actions**，選擇 **iOS Native PiP**。
2. 按 **Run workflow**，選擇存放此工作流程與原始碼封存檔的分支後執行。
3. 等待執行成功，在該次執行頁面的 **Artifacts** 下載 **Kazumi-iOS-NativePiP**。
4. 解壓縮後可取得 `Kazumi_iOS_NativePiP_unsigned.ipa` 與 `.sha256` 校驗檔，再使用自己的 iOS 簽名及安裝流程。

這是未簽名 IPA；成功編譯不代表已完成實機子母畫面驗證。工作流程會執行 Flutter PiP 測試及 Swift 渲染器測試，iPhone 上的切換背景、播放／暫停、返回播放器和長時間播放仍應實際確認。

完整修改說明與授權資訊位於原始碼封存檔內的 `README_NATIVE_PIP_zh-TW.md`、`LICENSE` 及 `third_party/media-kit/README.KAZUMI-PIP.md`。若之後更新封存檔，需要一併更新工作流程中核對的 SHA-256。
