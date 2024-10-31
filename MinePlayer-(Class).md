# class MinePlayer()

- **Class**：mineplayer.MinePlayer
- **初始化**：MinePlayer(username: str)

## 初始化參數

```python
import mineplayer as mp

player = mp.MinePlayer("Sam510208")
```

### username: String

- **Class**：String（字串）

這個參數指定玩家的名稱，例如 `Sam510208`

## 屬性

### username: String

- **Class**：String（字串）
- **範例**：`Sam510208`

這個屬性包含玩家的名稱，例如 `Sam510208`

### uuid: String（字串）

- **Class**：String（字串）
- **範例**：`9ea020446a4c4e4686b8e5d0bde8ce56`

這個屬性包含了玩家的UUID，這個UUID不包含減號（連接號）

如果想要在不建立實例的情況下取得一個玩家的純文字格式UUID，請參考以下程式碼：

```python
from mineplayer.info.info import get_player_uuid

get_player_uuid("Sam510208")
```

### info: Dict（字典）

- **Class**：Dict（字典）
- **範例**：
```json
{
  "id": "9ea020446a4c4e4686b8e5d0bde8ce56",
  "name": "Sam510208",
  "properties":
  [
    {
      "name": "textures",
      "value": "ewogICJ0aW1lc3RhbXAiIDogMTczMDM1MTE4MDUzNCwKICAicHJvZmlsZUlkIiA6ICI5ZWEwMjA0NDZhNGM0ZTQ2ODZiOGU1ZDBiZGU4Y2U1NiIsCiAgInByb2ZpbGVOYW1lIiA6ICJTYW01MTAyMDgiLAogICJ0ZXh0dXJlcyIgOiB7CiAgICAiU0tJTiIgOiB7CiAgICAgICJ1cmwiIDogImh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvODljNGFkYWU2ODgwZTUyYmVjOGEwOWJjMTFkOWUwODJiOGU5ODJjYTE5MGQ1M2QzNWU2OWFkMjIyNzgwMmRhNCIsCiAgICAgICJtZXRhZGF0YSIgOiB7CiAgICAgICAgIm1vZGVsIiA6ICJzbGltIgogICAgICB9CiAgICB9LAogICAgIkNBUEUiIDogewogICAgICAidXJsIiA6ICJodHRwOi8vdGV4dHVyZXMubWluZWNyYWZ0Lm5ldC90ZXh0dXJlLzU2OWI3ZjJhMWQwMGQyNmYzMGVmZTNmOWFiOWFjODE3YjFlNmQzNWY0ZjNjZmIwMzI0ZWYyZDMyODIyM2QzNTAiCiAgICB9CiAgfQp9"
    }
  ],
  "profileActions": []
}
```

這個屬性包括了從 Mojang API 取得的一切資訊，如需詳細解釋請參考[取得玩家的外觀和披風](https://minecraft.fandom.com/zh/wiki/Mojang_API?variant=zh-tw#%E8%8E%B7%E5%8F%96%E7%8E%A9%E5%AE%B6%E7%9A%84%E7%9A%AE%E8%82%A4%E5%92%8C%E6%8A%AB%E9%A3%8E)的內容

> [!IMPORTANT]  
> MinePlayer 已經處理這個物件為字典格式，請不要再嘗試使用`json`模組解析！

### UserAvatar: useravatar

- **Class**：mineplayer.UserAvatar
- **範例**：`<mineplayer.useravatar.UserAvatar object at 0x0000027E70730AF0>`

這是一個 UserAvatar 物件，裡頭包含了玩家頭像的 URL 路徑，詳細說明請見下一章節`UserAvatar (Class)`

## 方法

本物件目前暫無方法

> [!WARNING]  
> MinePlayer 物件目前並不提供修改屬性的功能，如果嘗試修改特定屬性，可能會造成問題
> 如果需要更改 player 物件指向的玩家，請使用以下指令：
> ```python
> import mineplayer as mp
> 
> player = mp.MinePlayer("Sam510208")
> 
> del player                       # 移除原有的 player 物件
> player = mp.MinePlayer("Notch")  # 建立新的 player 物件
> ```