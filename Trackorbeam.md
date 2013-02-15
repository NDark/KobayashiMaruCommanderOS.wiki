[[部件|Component]]

h1. 牽引光束

h2. 說明

# 本頁面說明牽引光束的運作
# 牽引光束目前是以武器的方式存在
## 部件名稱為 Weapon_TrackorBeam01
樣板名稱為　Template_Unit_Weapon_TrackorBeam01
## 特效物件樣板名稱為
Template_Effect_Weapon_TrackorBeam01
## 特效物件名稱為
MainCharacter:Weapon_TrackorBeam01_Effect
## 有著部件的資訊 ( ComponentParamTable.xml ) 
## 有著武器的所有資訊 ( WeaponParamTable.xml )

h2. 參考資料

[[攻擊與被擊中|AttackAndDamage]]
WeaponTrackorBeamEffect
PullForce

h2. 創造

# 由於被歸類為武器，所以由武器系統呼叫單位資料來創造。
# 與武器創造無異，類型上選擇牽引光束
WeaponType.WeaponType_TrakorBeam


h2. 發動

# 牽引光束的發動是以鍵盤3為發動，檢查方式與其他武器相同，按下時檢查。( CheckTrackorBeam3() )
# 嘗試發動 ActiveTrackorBeam3()
## 檢查是否已經有牽引光束正在發動中
weaponSys.WeaponIsFiring()
## 如果有就關閉此武器
## 取得選擇框
## 依照關鍵字 "TrackorBeam" 檢查武器部件中是否有可以發射到目標的牽引光束
weaponSys.FindAbleWeaponComponent()
## 發射牽引光束
weaponSys.ActiveWeapon()
## 若是發射失敗發出音效

h2. 檢查武器發動中

# UnitWeaponSystem::WeaponIsFiring()
# 依照傳入關鍵字找出目標部件檢查是否屬於可發射狀態 WeaponFireState.WeaponFireState_Ready
# 目前只假設檢查一個部件

h2. 找尋可發射的武器

# 與其他武器運作方式相同

h2. 武器發射

# 與其他武器運作方式相同
# 重新計算傷害(沒有隨機及miss)
# 創造武器特效時
## 呼叫 武器特效上的 WeaponTrackorBeamEffect
## 傳入 武器資料 WeaponDataSet
## 牽引光束的發動時間是無限(999) 直到關閉為止
# 牽引光束的更新
## 與其他武器運作方式相同
## 由於發動時間是無限所以音效是輪撥(不是播放一次)
## 牽引光束的音效 TractorBeam

h2. 牽引光束的關閉

# 被牽引單位死亡
# 發動牽引單位死亡 武器特效消滅 武器特效物件消滅
# 牽引特效物件檢查超過牽引最大維持距離主動關閉
# 牽引單位主動關閉

h2. 牽引光束特效物件

# 使用 WeaponTrackorBeamEffect
# 設定時傳入武器資料
Setup( WeaponDataSet _WeaponData )
# 其中會把 PullForce 加到目標物件上
# 設定
## 來源物件(發射的武器3D物件)
## 初始距離(最小維持距離)
## 依照武器的效用計算的最大維持距離
## 依照武器的效用及目標物件的重量計算的最大牽引速度
# 運作
## 存在 WeaponDataSet 時進行運作
## 更新武器特效的位置 維持從武器到目標的牽引效果
## 檢查武器到目標的距離，如果超過牽引最大維持距離就隱藏特效物件（主動結束特效）
# 關閉
## 呼叫 Deactive()
## 移除目標物件上的 PullForce 
## 移除 WeaponDataSet 不再運作
## 關閉的時機是
### WeaponTrackorBeamEffect 被摧毀時
### WeaponTrackorBeamEffect 被隱藏時