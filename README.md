# bemfa (巴法云) Home Assistant 集成修复指南

> 适用版本：Home Assistant **2025 / 2026**（实测 2026.7.4）
>
> 本仓库是**纯文档**，不含上游 [larry-wong/bemfa](https://github.com/larry-wong/bemfa) 的完整代码。
> 指南描述问题根因和逐处修改方法，供遇到同样问题的人自行修改。

## 背景

bemfa 是巴法云 (bemfa.com) 的 Home Assistant 自定义集成，用于把 HA 设备同步到巴法云
（对接天猫精灵等语音助手）。上游代码最后更新于 **2024-07**（v1.4.1），之后未再维护
（截至 2026-08 有 52 个未关闭 issue）。

HA 升级到 2025/2026 后，bemfa 会**无法加载**。本指南记录修复方法（已在 HA 2026.7.4 验证通过）。

## 问题现象

升级 HA 后出现以下报错（按出现顺序）：

```
Setup failed for custom integration 'bemfa':
  Requirements for bemfa not found: ['paho-mqtt==1.6.1']
```

修完依赖后继续报：

```
No module named 'homeassistant.backports.enum'
cannot import name 'area_entities' from 'homeassistant.helpers.template'
cannot import name 'ATTR_COLOR_TEMP' from 'homeassistant.components.light'
cannot import name 'STATE_IDLE' from 'homeassistant.components.camera'
cannot import name 'STATE_CLEANING' from 'homeassistant.components.vacuum'
```

## 根因与修复（共 5 处）

集成目录：`<config>/custom_components/bemfa/`

### 1. manifest.json — paho-mqtt 版本冲突

- **原因**：bemfa 锁定 `paho-mqtt==1.6.1`；新版 HA 的 MQTT 组件锁定 `paho-mqtt==2.1.0`。
  同一环境无法共存，HA 安装 1.6.1 失败 → 集成无法加载。
- **改法**：把 `requirements` 中的 `paho-mqtt==1.6.1` 改为 `paho-mqtt>=1.6.1`
  （环境已有 2.1.0，满足条件，HA 不再尝试安装旧版）。
- ⚠️ **不要降级 paho-mqtt 到 1.6.1**——那会破坏新版 HA 的 MQTT 集成。

### 2. const.py — StrEnum 导入

- **原因**：`homeassistant.backports.enum` 在新版 HA 已移除。
- **改法**：把 `from homeassistant.backports.enum import StrEnum`
  改为 `from enum import StrEnum`（Python 3.11+ 标准库自带）。

### 3. sync_sensor.py — area_entities 移除

- **原因**：`homeassistant.helpers.template.area_entities` 在新版 HA 已移除。
- **改法**：用 entity registry 实现等价功能。关键逻辑：

  ```python
  from homeassistant.helpers import entity_registry as er
  from homeassistant.helpers.entity_registry import async_entries_for_area

  def _area_entities(hass, area_id):
      reg = hass.data.get(er.ENTITY_REGISTRY)  # HA 启动后 registry 已缓存
      if reg is None:
          return []
      return [e.entity_id for e in async_entries_for_area(reg, area_id)]
  ```

  然后把原来的 `area_entities(self._hass, area_id)` 调用替换为 `_area_entities(...)`。

### 4. sync_light.py — 颜色温度常量改 Kelvin

- **原因**：light 组件改用 Kelvin 单位，旧常量被移除：
  `ATTR_COLOR_TEMP` / `ATTR_MIN_MIREDS` / `ATTR_MAX_MIREDS`。
- **改法**：全部替换为新常量（值本身就是开尔文，不再需要 `1000000 //` 换算）：
  - `ATTR_COLOR_TEMP` → `ATTR_COLOR_TEMP_KELVIN`
  - `ATTR_MIN_MIREDS` → `ATTR_MIN_COLOR_TEMP_KELVIN`
  - `ATTR_MAX_MIREDS` → `ATTR_MAX_COLOR_TEMP_KELVIN`
  - 读取处：`1000000 // attributes[ATTR_COLOR_TEMP]` → `attributes[ATTR_COLOR_TEMP_KELVIN]`
  - 写入处：`max(1000000 // msg[2], ...)` → `max(msg[2], ...)`

### 5. sync_switch.py — 组件状态常量移除

- **原因**：以下常量在新版 HA 被移除：camera 的 `STATE_IDLE`、
  vacuum 的 `STATE_CLEANING`、const 中的 `STATE_LOCKED` / `STATE_PLAYING`。
- **改法**：改用字符串字面量（值未变）：
  - `STATE_IDLE` → `"idle"`
  - `STATE_CLEANING` → `"cleaning"`
  - `STATE_LOCKED` → `"locked"`
  - `STATE_PLAYING` → `"playing"`
  - `STATE_ON` 仍在 `homeassistant.const`，无需改。

## 验证

修改后在 HA 容器内可先做导入自检：

```bash
cd <config>
python3 -c "import sys; sys.path.insert(0,'.'); import custom_components.bemfa.config_flow; print('OK')"
```

然后重启 HA（或 设置 → 设备与服务 → 重新加载 bemfa）。集成状态应为 `loaded`，
巴法云设备恢复在线。

## 备注

- 上游 [larry-wong/bemfa](https://github.com/larry-wong/bemfa) **未声明开源许可证**
  （无 LICENSE 文件），因此本仓库不直接分发修改后的完整代码，只提供修复指引。
  如需完整修复版，请自行按本文档修改，或联系上游作者确认授权。
- 已验证环境：Home Assistant 2026.7.4（Docker 官方镜像）。
