# ⚙️ Руководство по конфигурации

Все параметры мода сохраняются в файле:
`config/life_xp_challenge.json`

Файл генерируется автоматически при первом запуске игры. Настройки можно менять тремя способами:
1. Через графический интерфейс в игре (GUI).
2. Через команды `/lifexp set` прямо на сервере или в одиночной игре.
3. Вручную через текстовый редактор с последующей командой `/lifexp reload`.

---

## 🖥️ Графическое меню настроек (YACL)

Благодаря интеграции с **YetAnotherConfigLib (YACL)**, мод предоставляет удобное меню с вкладками, ползунками и описанием каждого параметра:

* **Fabric**: Нажмите на шестерёнку мода в списке **Mod Menu**.
* **NeoForge**: Выберите мод в списке **Mods** и нажмите кнопку **Config**.

### Вкладки GUI:
1. **Готовые пресеты (Presets)** — кнопки применения одного из 4 профилей сложности в один клик.
2. **Общие настройки (General)** — кап уровней, налог на смерть, параметры тумана и настройки Energy Shield.
3. **Атрибуты (Attributes)** — детальная настройка контрольных точек (`startValue`, `midValue`, `endValue`) для каждого из 15 параметров.

---

## 📄 Пример структуры `config/life_xp_challenge.json`

```json
{
  "maxLevel": 1000,
  "deathXpTax": 1.0,
  "showDeathCoordinates": true,
  "enableCustomFog": true,
  "fogStartDistance": 20.0,
  "fogMidDistance": 128.0,
  "fogEndDistance": 256.0,
  "enableXpShield": true,
  "xpShieldPointsPerDamage": 10,
  "xpShieldAbsorptionPercent": 0.5,
  "xpShieldPerfectBlockChance": 0.1,
  "xpShieldPerfectBlockCost": 0.1,
  "nodes": {
    "max_health": {
      "startValue": 1.0,
      "midValue": 20.0,
      "endValue": 40.0,
      "direction": "DIRECT"
    },
    "movement_speed": {
      "startValue": 0.05,
      "midValue": 0.1,
      "endValue": 0.15,
      "direction": "DIRECT"
    },
    "attack_damage": {
      "startValue": 0.5,
      "midValue": 1.0,
      "endValue": 3.0,
      "direction": "DIRECT"
    },
    "burning_time": {
      "startValue": 3.0,
      "midValue": 1.0,
      "endValue": 0.2,
      "direction": "INVERSE"
    }
  }
}
```

---

## 🌐 Локализация конфига

Все описания, заголовки и подсказки в графическом интерфейсе переведены на 3 языка:
* 🇷🇺 Русский (`ru_ru`)
* 🇬🇧 Английский (`en_us`)
* 🇹🇷 Турецкий (`tr_tr`)

Язык интерфейса автоматически переключается в соответствии с языком вашего клиента Minecraft.
