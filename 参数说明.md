# 深岩银河自定义难度配置参数说明

## 基础信息
- **Name**: 难度名称
- **Description**: 难度描述

## 敌人数量与生成
- **MaxActiveSwarmers**: 最大活跃小型敌人数量 [1人,2人,3人,4人]
- **MaxActiveEnemies**: 最大活跃敌人总数 [1人,2人,3人,4人]
- **EnemyCountModifier**: 敌人数量倍数 [1人,2人,3人,4人]
- **MinPoolSize**: 最小敌人池大小

## 敌人伤害与抗性
- **EnemyDamageModifier**: 敌人伤害倍数 [1人,2人,3人,4人]
- **EnemyDamageResistance**: 普通敌人伤害抗性 [1人,2人,3人,4人]
- **ExtraLargeEnemyDamageResistance**: 超大型敌人伤害抗性（A类）
- **ExtraLargeEnemyDamageResistanceB**: 超大型敌人伤害抗性（B类）
- **ExtraLargeEnemyDamageResistanceC**: 超大型敌人伤害抗性（C类）
- **ExtraLargeEnemyDamageResistanceD**: 超大型敌人伤害抗性（D类）

## 敌人行为
- **SpeedModifier**: 敌人移动速度倍数
- **AttackCooldownModifier**: 敌人攻击冷却时间倍数
- **ProjectileSpeedModifier**: 敌人投射物速度倍数

## 敌人波次
- **EnemyWaveInterval**: 敌人波次间隔时间（秒）
  - weight: 权重
  - range: 时间范围 {min, max}
- **EnemyNormalWaveInterval**: 普通波次间隔时间
- **WaveStartDelayScale**: 波次开始延迟缩放

## 难度设置
- **EncounterDifficulty**: 遭遇战难度
- **StationaryDifficulty**: 固定敌人难度
- **EnemyNormalWaveDifficulty**: 普通波次难度

## 敌人多样性
- **EnemyDiversity**: 敌人种类多样性
- **StationaryEnemyDiversity**: 固定敌人多样性
- **DisruptiveEnemyPoolCount**: 干扰型敌人池数量 {min, max}

## 精英敌人
- **VeteranNormal**: 普通精英敌人出现概率
- **VeteranLarge**: 大型精英敌人出现概率

## 游戏机制
- **ResupplyCost**: 补给舱硝石消耗
- **HazardBonus**: 经验值加成倍数（1.0 = 100%，3.0 = 300%）
- **EnvironmentalDamageModifier**: 环境伤害倍数
- **PointExtractionScalar**: 点数提取倍数
- **FriendlyFireModifier**: 友军伤害倍数
- **HealthRegenerationMax**: 最大生命恢复
- **ReviveHealthRatio**: 复活后生命值比例

## 护送骡子（EscortMule）
- **FriendlyFireModifier**: 友军伤害倍数
- **BigHitDamageModifier**: 大伤害倍数
- **BigHitDamageReductionThreshold**: 大伤害减免阈值
- **NeutralDamageModifier**: 中性伤害倍数

## 数组格式说明
大部分参数使用 [1人,2人,3人,4人] 格式，根据队伍人数自动调整难度。

## 权重范围格式
```json
[
  {"weight": 权重值, "range": {"min": 最小值, "max": 最大值}}
]
```
权重越高，该范围被选中的概率越大。
