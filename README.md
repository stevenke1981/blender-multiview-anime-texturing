# Blender 多視角動漫場景貼圖

用 Blender 建立可運鏡的室內場景，從重疊鏡位使用 GPT Image、Nano Banana 或其他能編輯參考圖的模型補繪，再把畫面投影到同一套 UV 貼圖。

在專案根目錄安裝技能，並從該專案開啟 Codex。

```sh
git clone https://github.com/stevenke1981/blender-multiview-anime-texturing.git .agents/skills/blender-multiview-anime-texturing
```

```text
$blender-multiview-anime-texturing
用 Codex 內建 GPT Image，先完成我的 room.blend 中書桌與窗邊的兩個重疊視角。
```

- [技能入口](SKILL.md)
- [影片操作範例與提示詞](references/favi-room-example.md)
- [訂閱模型與對齊檢查](references/image-editing.md)
- [相機投影與 UV 烘焙](references/uv-projection.md)
- [360° 房間、寫實版與角色](references/room-360.md)
