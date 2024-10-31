# class UserAvatar()

- **Class**：mineplayer.UserAvatar
- **初始化**：UserAvatar(user_uuid: str, api_path: str = "https://crafatar.com")

## 初始化參數

```python
import mineplayer as mp

player = mp.UserAvatar("9ea020446a4c4e4686b8e5d0bde8ce56")
```

### user_uuid: String

- **Class**：String（字串）

這個參數指定玩家的 UUID

### api_path: String(URL)

- **Class**：String

這個參數指定取得頭像用的API端點，預設為[https://crafatar.com](https://crafatar.com)，相容於所有自託管版的 CraftAvatar，或是網址結構與 CraftAvatar 相容的平台，目前可保證支持的有以下託管：

- [IceHost Crafatar](https://crafatar.icehost.xyz/)
- 如果你的平台也支持，歡迎在 [Issues](https://github.com/510208/minePlayer/issues) 告訴我！

## 屬性

### user_uuid: String

- **Class**：String（字串）
- **範例**：`9ea020446a4c4e4686b8e5d0bde8ce56`

這個屬性包含玩家的UUID，例如 `9ea020446a4c4e4686b8e5d0bde8ce56`

### avatar: String

- **Class**：String（字串）
- **範例**：https://crafatar.com/avatars/9ea020446a4c4e4686b8e5d0bde8ce56

這是一個玩家的頭像 URL，範例如下：

![avatar](https://crafatar.com/avatars/9ea020446a4c4e4686b8e5d0bde8ce56)

### avatar_overlay: String

- **Class**：String（字串）
- **範例**：https://crafatar.com/avatars/9ea020446a4c4e4686b8e5d0bde8ce56?overlay

這是玩家頭像 URL，並且有疊加層，範例如下：

![avatar_overlay](https://crafatar.com/avatars/9ea020446a4c4e4686b8e5d0bde8ce56?overlay)

### head_render: String

- **Class**：String（字串）
- **範例**：https://crafatar.com/renders/head/9ea020446a4c4e4686b8e5d0bde8ce56

這是玩家頭部 3D 渲染 URL，範例如下：

![avatar_overlay](https://crafatar.com/renders/head/9ea020446a4c4e4686b8e5d0bde8ce56)

### head_render_overlay: String

- **Class**：String（字串）
- **範例**：https://crafatar.com/renders/head/9ea020446a4c4e4686b8e5d0bde8ce56?overlay

這是玩家頭部 3D 渲染 URL，並且有疊加層，範例如下：

![avatar_overlay](https://crafatar.com/renders/head/9ea020446a4c4e4686b8e5d0bde8ce56?overlay)

### body_render: String

- **Class**：String（字串）
- **範例**：https://crafatar.com/renders/body/9ea020446a4c4e4686b8e5d0bde8ce56

這是玩家身體 3D 渲染 URL，範例如下：

![avatar_overlay](https://crafatar.com/renders/body/9ea020446a4c4e4686b8e5d0bde8ce56)

### body_render_overlay: String

- **Class**：String（字串）
- **範例**：https://crafatar.com/renders/body/9ea020446a4c4e4686b8e5d0bde8ce56?overlay

這是玩家身體 3D 渲染 URL，並且有疊加層，範例如下：

![avatar_overlay](https://crafatar.com/renders/body/9ea020446a4c4e4686b8e5d0bde8ce56?overlay)

### skin: String

- **Class**：String（字串）
- **範例**：https://crafatar.com/skins/9ea020446a4c4e4686b8e5d0bde8ce56

這是玩家 Skin 的 URL，範例如下：

![avatar_overlay](https://crafatar.com/skins/9ea020446a4c4e4686b8e5d0bde8ce56)

### cape: String

- **Class**：String（字串）
- **範例**：https://crafatar.com/capes/9ea020446a4c4e4686b8e5d0bde8ce56

這是玩家的披風 URL，範例如下：

![avatar_overlay](https://crafatar.com/capes/9ea020446a4c4e4686b8e5d0bde8ce56)