> 工欲善其事，必先利其器

在開始使用MinePlayer前，你需要先安裝好MinePlayer！

# 安裝 MinePlayer

在開始使用 MinePlayer 之前，您需要將其安裝到您的環境中。您可以選擇全局安裝或使用虛擬環境進行安裝。以下是兩種安裝方法的詳細步驟：

## 1. 全局安裝

全局安裝將 MinePlayer 安裝到您的系統 Python 環境中，這樣在任何地方都可以訪問它。請按照以下步驟進行全局安裝：

1. 打開您的命令行界面（例如 Terminal 或 CMD）。
2. 使用以下命令安裝 MinePlayer：

```bash
$ pip install mineplayer
```

3. 完成後，您可以通過以下命令檢查安裝是否成功：

```bash
pip show mineplayer
```

如果安裝成功，您將看到 MinePlayer 的詳細信息，包括版本號和安裝位置。

## 2. 虛擬環境安裝

虛擬環境允許您在隔離的環境中安裝和管理 Python 包，避免與全局包產生衝突。以下是創建虛擬環境並安裝 MinePlayer 的步驟：

1. 首先，確保您已安裝 `virtualenv`（如果尚未安裝）：

```bash
$ pip install virtualenv
```

2. 創建一個新的虛擬環境（例如名為 `mineplayer_env`）：

```bash
$ virtualenv mineplayer_env
```

3. 啟用虛擬環境：
- 在 Windows 上：

```bash
$ mineplayer_env\Scripts\activate
```

- 在 macOS 或 Linux 上：

```bash
$ source mineplayer_env/bin/activate
```

4. 使用以下命令安裝 MinePlayer：

```bash
$ pip install mineplayer
```

5. 完成安裝後，你將可以使用以下命令檢查安裝是否成功：

```bash
$ pip show mineplayer
```

6. 當你完成使用虛擬環境後，可以通過以下命令停用它：

```bash
$ deactivate
```

## 小提示

- **虛擬環境的好處**：使用虛擬環境可以幫助您管理項目的依賴性，避免版本衝突，並且使項目更具可移植性。
- **升級 MinePlayer**：如需升級已安裝的 MinePlayer，可以使用以下命令：

```bash
pip install --upgrade mineplayer
```

太棒了！你已成功安裝 MinePlayer，接下來可以根據您的需求開始使用它了！

# 匯入 MinePlayer 並初始化 MinePlayer 物件

如果要匯入 MinePlayer，建議可以使用以下方式匯入：

```python
import mineplayer

player = mineplayer.MinePlayer("Sam510208")

# ... 或 ...

from mineplayer import MinePlayer

player = MinePlayer("Sam510208")
```

很好，現在你已經初始化一個 `player` 物件，該物件的內容是一個名為 `Sam510208` 的玩家的資訊！