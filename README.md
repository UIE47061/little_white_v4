# Little White v4

開啟 `scene.xml` 可載入含平面的 MuJoCo 場景。`little_white_v4.xml` 是浮動基座機器人，`urdf/little_white_v4.urdf` 與其共用 `mesh/` 的 17 個 STL。請保留根目錄的 XML，以及 mesh/ 和 urdf/ 資料夾。

幾何依據 2026-12-07 的 little_white_v4_urdf.step。座標為 X 向前、Y 向左、Z 向上，距離單位為公尺。CAD 組裝姿勢為零位。髖部繞 X 軸轉動，大腿和小腿繞 Y 軸轉動；腳掌固定於小腿，腳掌 link 原點位於接觸球中心。

MJCF 的 ctrl 依 FL、FR、RL、RR 排序，每腿依 hip、thigh、calf 排序。廣義座標的腿順序沿用 v3 的 FR、FL、RL、RR。控制程式應以關節及 actuator 名稱建立對應。12 個 motor 的控制量為關節力矩，範圍 ±45 N·m。兩種格式的 hip 限位為 ±60°、thigh 為 −90° 至 +200°。calf 的正前方 45° 至 155° 對應繞 +Y 軸 −155° 至 −45°。以 STEP 為 0°，MJCF 載入時 calf 位於 −45°，其餘關節為 0°。42 個感測通道包括關節位置、速度、致動力矩及 IMU 與基座狀態。

機身 4.52 kg，各腿 hip 0.8 kg、thigh 1.0 kg、calf 0.07 kg、foot 0.01 kg，總計 12.04 kg。質心與慣性張量依 v4 零件實體均質估算，再按各 link 質量縮放。碰撞幾何為簡化形狀，機身依腰部與前後端外形分段，大腿保留膝端雙側板，小腿以斜向方塊貼合弧線。腳掌採橫向分層圓柱，最大半徑 21 mm、總寬 23.2 mm，另以球體近似上緣。馬達與限位參數、關節零位及 IMU 安裝位置仍需用 v4 實機校正。


馬達採 DM-J6216P-2EC，供電為 24 V。官方產品頁列出額定輸出力矩 10 N·m、峰值 45 N·m。本模型選用標稱峰值作為所有關節的瞬間控制上限，MJCF ctrlrange 為 ±45 N·m，URDF effort 為 45 N·m。10 N·m 為額定力矩。固定上限允許模擬持續輸出 45 N·m，訓練與實機控制仍需另行處理熱限制、峰值持續時間與電流限制。尚未建立 24 V 扭矩–轉速曲線及電池壓降模型，45 N·m 是標稱峰值上限假設，並非已驗證的 24 V 全速域可用力矩。

馬達規格來源 https://www.dmbot.cn/index.php?c=category&id=2
