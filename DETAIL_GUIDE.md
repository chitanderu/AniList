# Character Details Integration (FastAPI + Vue)

## Backend

### Schemas (`app/schemas/character.py`)
- `AniListCharacter`
  - `id`, `name (full/native/alternative)`, `image (large/medium)`, `description`
  - `gender`, `age`, `bloodType`, `favourites`, `siteUrl`, `dateOfBirth`
  - `media: List[CharacterMedia]`
- `CharacterMedia`
  - `id`, `title`, `type`, `format`, `coverImage`, `description`, `averageScore`, `siteUrl`
- `CharacterDetailResponse`
  - `data: {"character": AniListCharacter}`

### Save & Merge Logic (`app/services/character.py`)
- 保存时：`save_character` → `_refresh_media_details` 调用 AniList，按 media title 补全封面/评分/链接等，写入 `record.media`。
- 读取时：`_record_to_schema` 合并库内数据：
  - `_merge_name`：`name_full/name_native` 补全
  - `_merge_image`：`image_url` 补全
  - `_merge_media`：优先 `record.media`（落库作品详情），缺失才回退 AniList 原始 media
  - 其他字段优先库值（gender/age/bloodType/description/siteUrl/favourites）

### Detail API
- Service:
  ```python
  async def get_character_detail(user, anilist_id):
      record = await Character.get_or_none(user=user, anilist_id=anilist_id)
      if not record: raise ValueError("角色不存在")
      return CharacterService._record_to_schema(record)
  ```
- Router (`app/api/rest/character.py`):
  ```python
  @router.get("/character/{anilist_id}/detail", response_model=CharacterDetailResponse)
  async def get_character_detail(anilist_id: int, current_user=Depends(get_current_user)):
      character = await CharacterService.get_character_detail(current_user, anilist_id)
      return CharacterDetailResponse(data={"character": character})
  ```

### Data Fields (quick ref)
- 名字：`character.name.full/native/alternative`
- 图：`character.image.large/medium` 或 `image_url`
- 描述：`character.description`
- 作品：`character.media[*].title/coverImage/averageScore/siteUrl/type/format`
- 链接：`character.siteUrl`
- 收藏：`character.favourites`

## Frontend

### Service (`frontend/src/services/character.js`)
```js
export function fetchCharacterDetail(anilistId) {
  return request.get(`/api/character/${anilistId}/detail`)
}
```

### Detail Section (all characters)
Template (`CharacterShowcase.vue`):
```vue
<section id="detail" class="detail-board" v-if="characters.length">
  <div v-for="character in characters" :key="character.id" class="detail-card">
    <div class="detail-left">
      <img class="detail-cover"
           :src="getProxyImageUrl(character.image_url || character.image?.large || character.image?.medium)"
           :alt="character.name.full" @error="handleImageError" />
      <div class="detail-favs" v-if="character.favourites">♥ {{ formatNumber(character.favourites) }}</div>
    </div>
    <div class="detail-right">
      <h2 class="detail-name">{{ character.name.full }}</h2>
      <p class="detail-alt">{{ [character.name.native, ...(character.name.alternative || [])].filter(Boolean).join(', ') }}</p>
      <div class="detail-tags">
        <span v-if="character.gender">Gender: {{ character.gender }}</span>
        <span v-if="character.age">Age: {{ character.age }}</span>
        <span v-if="character.bloodType">Blood: {{ character.bloodType }}</span>
        <a v-if="character.siteUrl" class="work-link" :href="character.siteUrl" target="_blank" rel="noreferrer">Profile</a>
      </div>
      <p class="detail-desc" v-if="character.description">{{ truncate(character.description, 600) }}</p>
    </div>
  </div>
</section>
```

Styles (gist):
```css
.detail-board { max-width: 1200px; margin: 32px auto 0; display: flex; flex-direction: column; gap: 16px; }
.detail-card { display: grid; grid-template-columns: 280px 1fr; gap: 24px; background: #f7f9fb; border: 1px solid #e5e7eb; border-radius: 20px; padding: 18px; box-shadow: 0 16px 40px rgba(0,0,0,0.08); }
.detail-cover { width: 100%; border-radius: 16px; object-fit: cover; aspect-ratio: 3/4; box-shadow: 0 10px 30px rgba(0,0,0,0.12); }
.detail-favs { position: absolute; right: 10px; top: 10px; background: #e11d48; color: #fff; padding: 6px 10px; border-radius: 12px; font-weight: 700; }
.detail-tags { display: flex; gap: 10px; flex-wrap: wrap; font-weight: 600; margin-bottom: 6px; color: #111827; }
.detail-tags span { background: #eef2f7; padding: 6px 10px; border-radius: 10px; font-size: 13px; }
.detail-desc { margin: 0; color: #4b5563; line-height: 1.7; }
```

### Works Aggregation (no extra API)
```js
refreshWorks() {
  const map = new Map()
  this.characters.forEach(c => {
    const owner = c.name?.full || 'Unknown'
    ;(c.media || []).forEach(m => {
      const key = m.id || `${m.title}-${owner}`
      if (m.title && !map.has(key)) {
        map.set(key, { id: key, title: m.title, type: m.type, format: m.format,
                       averageScore: m.averageScore, coverImage: m.coverImage, siteUrl: m.siteUrl, owner })
      }
    })
  })
  this.works = Array.from(map.values())
}
```

### Flow Summary
- Add/Save: 前端提交 → 后端 `save_character` 落库角色+作品详情 → 返回 `character`（含 media）。
- Read: 前端获取收藏列表/单条 detail 时，后端优先返回库内完整字段（media/cover/score/link）。
- Render: Detail 区遍历 `characters` 展示大图+描述；Works 区聚合 `media` 去重显示作品封面/评分/链接。
- 删除角色：前端移除 `characters` 中该项并 `refreshWorks()`，详情/作品随之更新。
