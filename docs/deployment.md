# 部署與開機啟動

以下腳本尚未在實機上驗證，專案也未經公開部署審查。`src/app.py` 是以 Flask 內建的開發伺服器啟動，不是為正式環境設計。

## deploy.sh

**執行前請先備份 `splitwise.db`。** 這個腳本會：

1. 執行 `apt update` 與 `apt upgrade -y`，升級整台主機的套件。
2. 安裝 Python、建立 `venv/` 並安裝相依套件。
3. **刪除 `splitwise.db`，所有帳務資料隨之消失。**

它只適合全新的主機。更新既有安裝時請手動執行：

```bash
source venv/bin/activate
pip install -r requirements.txt
```

## run.sh

啟用既有的 `venv/` 並執行 `src/app.py`。它不會建立虛擬環境，請先完成 README 的快速開始。

## Linux（systemd）

```bash
./boot/install_service.sh
sudo systemctl status splitwise
```

安裝腳本會把 `boot/splitwise.service` 複製到 `/etc/systemd/system/`，將路徑換成目前的專案位置，再啟用並啟動服務。需先建立 `venv/` 與 `ENV/.env`。查看日誌與移除：

```bash
sudo journalctl -u splitwise -f
./boot/uninstall_service.sh
```

## Windows

建立 `boot/start_windows.bat` 的捷徑，放進「啟動」資料夾（執行 `shell:startup` 可開啟）。批次檔會啟用 `venv\` 並執行應用程式。
