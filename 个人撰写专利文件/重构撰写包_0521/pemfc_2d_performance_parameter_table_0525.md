# 二维 PEMFC 性能模型常用参数表（首版，专利用）

说明：

- 这张表只整理 `性能模型参数`，不包含 Pt 老化子模型参数。
- 表中 `推荐值` 以英文文献自洽参数组优先，次选 COMSOL 帮助文档接口口径。
- 对明显依赖工况的参数，给出 `常见参考值 + 常见范围`，不替代后续标定。
- 缩写：
  - `H24`：Hao et al., Nano Energy, 2024
  - `Hu25`：Hu et al., Electrochimica Acta, 2025
  - `L20`：Liang et al., Chemical Engineering Journal, 2020
  - `COMSOL-FCE`：COMSOL Fuel Cell and Electrolyzer Module help
  - `COMSOL-CFD`：COMSOL CFD / Porous Media help

## 1. 电子/离子电导参数

| 参数名 | 推荐值 | 常见范围 | 单位 | 适用域 | COMSOL 中填写位置 | 备注/来源 |
|---|---:|---:|---|---|---|---|
| 膜/离聚物本征质子电导率 `kappa_ion_bulk` | 10 | 5-15 | S/m | 膜、CL 离聚物相 | `Hydrogen Fuel Cell > Electrolyte Phase` | 这里填 `bulk`，不是 effective；CL 中 effective 值由体积分数修正得到。H24 Table 3 给出 `sigma_p = 10 S/m`。 |
| CL 离聚物体积分数 `eps_ion_CL` | 0.20 | 0.15-0.30 | 1 | 阴/阳极 CL | `Gas Diffusion Electrode > Electrolyte volume fraction` | 推荐首版取 0.20，便于与 Bruggeman 修正配套。 |
| CL 离子传输修正模型 | Bruggeman，指数 1.5 | Bruggeman 1.5 或 Tortuosity | - | 阴/阳极 CL | `Gas Diffusion Electrode > Effective Electrolyte Charge Transport` | 若界面改用 Tortuosity，等效可取 `tau = eps_ion_CL^-0.5`，当 `eps_ion_CL=0.20` 时 `tau≈2.24`。`bulk` 与 `effective` 不要重复修正。COMSOL-FCE `Gas Diffusion Electrode`。 |
| GDL 有效电子电导率 `sigma_s_eff_GDL` | 1000 | 500-5000 | S/m | 阴/阳极 GDL | `Gas Diffusion Electrode > Effective electric conductivity` | 这里填 `effective`。首版取中等保守值，后续若考虑各向异性再分面内/厚度方向。 |
| CL 有效电子电导率 `sigma_s_eff_CL` | 5000 | 1000-10000 | S/m | 阴/阳极 CL | `Gas Diffusion Electrode > Effective electric conductivity` | 这里填 `effective`。H24 Table 3 给出 `sigma_e = 5000 S/m`。 |
| [可选 MPL] MPL 有效电子电导率 `sigma_s_eff_MPL` | 1000 | 500-5000 | S/m | 阴/阳极 MPL | `Gas Diffusion Electrode > Effective electric conductivity` | MPL 常作为过渡层，首版可与 GDL 取同量级。 |

## 2. GDL/MPL/CL 孔隙与扩散参数

| 参数名 | 推荐值 | 常见范围 | 单位 | 适用域 | COMSOL 中填写位置 | 备注/来源 |
|---|---:|---:|---|---|---|---|
| 气相 O2 本征扩散系数 `D_O2_bulk` | 2.586e-5 | 1e-5-3e-5 | m2/s | 气相 | `Gas Phase / Gas Mixture` | 填 `bulk`。H24 Table 3。 |
| 气相 H2 本征扩散系数 `D_H2_bulk` | 9.75e-5 | 5e-5-1.2e-4 | m2/s | 气相 | `Gas Phase / Gas Mixture` | 填 `bulk`。H24 Table 3。 |
| 气相 H2O 蒸汽本征扩散系数 `D_H2O_bulk` | 3.197e-5 | 2e-5-4e-5 | m2/s | 气相 | `Gas Phase / Gas Mixture` | 填 `bulk`。H24 Table 3。 |
| GDL 气孔体积分数 `eps_g_GDL` | 0.60 | 0.50-0.80 | 1 | 阴/阳极 GDL | `Gas Diffusion Electrode > Gas pore volume fraction` | H24 Table 1。 |
| [可选 MPL] MPL 气孔体积分数 `eps_g_MPL` | 0.40 | 0.30-0.60 | 1 | 阴/阳极 MPL | `Gas Diffusion Electrode > Gas pore volume fraction` | H24 Table 1。 |
| CL 气孔体积分数 `eps_g_CL` | 0.30 | 0.20-0.40 | 1 | 阴/阳极 CL | `Gas Diffusion Electrode > Gas pore volume fraction` | H24 Table 1。 |
| GDL/MPL/CL 气体扩散修正模型 | Bruggeman，指数 1.5 | Bruggeman 1.5 或 Tortuosity | - | 阴极多孔域、阳极多孔域 | `Gas Diffusion Electrode > Gas Transport` | 推荐首版统一用 Bruggeman。COMSOL-FCE 说明 gas diffusivity 会由 `Gas pore volume fraction` 自动修正。 |
| 若改用 Tortuosity 的等效写法 | `tau = eps_g^-0.5` | 1.5-3.0 | 1 | GDL/MPL/CL | `Gas Diffusion Electrode > Gas Transport > Tortuosity` | 与 Bruggeman 指数 1.5 对应。`eps=0.60` 时 `tau≈1.29`，`eps=0.40` 时 `tau≈1.58`，`eps=0.30` 时 `tau≈1.83`。 |
| 两相多孔域中的有效扩散写法 | `D_eff = D_bulk * eps_g^1.5 * (1-s_w)^1.5` | - | m2/s | 阴极 GDL/CL/可选 MPL | `自定义变量` 或 `Phase Transport/Gas Phase` | 首版建议显式把液水饱和度衰减写进去，避免只修正干孔隙率。H24 Eq. (4)。 |
| [可选 CL/MPL 细化] 是否启用 Knudsen/孔壁相互作用 | 关闭 | 仅 CL/MPL 精细化时打开 | - | CL、MPL | `Gas Diffusion Electrode > Include pore-wall interaction` | 首版专利演示模型可不开；若后续做局部传氧精细化，再给孔径和 Knudsen 扩散。COMSOL-FCE。 |

## 3. Darcy 孔隙率与渗透率

| 参数名 | 推荐值 | 常见范围 | 单位 | 适用域 | COMSOL 中填写位置 | 备注/来源 |
|---|---:|---:|---|---|---|---|
| 等效流道孔隙率 `eps_ch_eq` | 0.95 | 0.90-0.99 | 1 | 阳极/阴极等效流道 | `Darcy's Law > Porous Medium` | 这是 `等效多孔流道` 的水力替代值，不建议直接拿来做毛细压力或相传递。首版用高孔隙率。 |
| 等效流道渗透率 `K_ch_eq` | 1e-8 | 1e-9-1e-7 | m2 | 阳极/阴极等效流道 | `Darcy's Law > Porous Medium` | 需优先匹配压降；没有压降标定时先取该默认值。 |
| GDL 孔隙率 `eps_Darcy_GDL` | 0.60 | 0.50-0.80 | 1 | 阴/阳极 GDL | `Darcy's Law > Porous Medium` 或 `Gas Diffusion Electrode > Gas permeability` | H24 Table 1。 |
| GDL 渗透率 `K_GDL` | 1e-9 | 1e-10-1e-8 | m2 | 阴/阳极 GDL | `Darcy's Law > Porous Medium` 或 `Gas Diffusion Electrode > Gas permeability` | H24 Table 3。 |
| [可选 MPL] MPL 孔隙率 `eps_Darcy_MPL` | 0.40 | 0.30-0.60 | 1 | 阴/阳极 MPL | `Darcy's Law > Porous Medium` 或 `Gas Diffusion Electrode > Gas permeability` | H24 Table 1。 |
| [可选 MPL] MPL 渗透率 `K_MPL` | 2e-13 | 1e-14-1e-12 | m2 | 阴/阳极 MPL | `Darcy's Law > Porous Medium` 或 `Gas Diffusion Electrode > Gas permeability` | H24 Table 3。 |
| CL 孔隙率 `eps_Darcy_CL` | 0.30 | 0.20-0.40 | 1 | 阴/阳极 CL | `Darcy's Law > Porous Medium` 或 `Gas Diffusion Electrode > Gas permeability` | H24 Table 1。 |
| CL 渗透率 `K_CL` | 2e-13 | 1e-14-5e-13 | m2 | 阴/阳极 CL | `Darcy's Law > Porous Medium` 或 `Gas Diffusion Electrode > Gas permeability` | H24 Table 3。 |

## 4. 电极动力学参数

| 参数名 | 推荐值 | 常见范围 | 单位 | 适用域 | COMSOL 中填写位置 | 备注/来源 |
|---|---:|---:|---|---|---|---|
| 阳极参考交换电流密度 `i0_ref_an` | 1200 | 500-5000 | A/m2 | 阳极 CL / 阳极 GDE | `H2 Gas Diffusion Electrode Reaction > Reference exchange current density` | H24 Table 3。首版足够表达 HOR 很快。 |
| 阴极参考交换电流密度 `i0_ref_ca` | 1.2 | 0.5-5 | A/m2 | 阴极 CL / 阴极 GDE | `O2 Gas Diffusion Electrode Reaction > Reference exchange current density` | H24 Table 3。 |
| 阳极传递系数 `alpha_a_an / alpha_c_an` | 0.5 / 0.5 | 0.3-1.0 | 1 | 阳极 CL | `H2 Gas Diffusion Electrode Reaction > Butler-Volmer kinetics` | 首版取对称值。 |
| 阴极传递系数 `alpha_a_ca / alpha_c_ca` | 0.5 / 0.5 | 0.3-1.0 | 1 | 阴极 CL | `O2 Gas Diffusion Electrode Reaction > Butler-Volmer kinetics` | H24 Table 3。 |
| 参考分压 `p_ref` | 1 | 1 | atm | 阴/阳极反应 | `Gas Diffusion Electrode Reaction > Reference Pressures` | COMSOL-FCE 默认标准状态为 1 atm。 |
| Pt 电化学比表面积 `aECSA` | 70 | 50-100 | m2/gPt | 阴极 CL | `自定义参数` | H24 Table 3，常用于由 Pt 载量换算体积活性面积。 |
| 阴极 Pt 载量 `m_Pt_ca` | 0.4 | 0.2-0.4 | mg/cm2 | 阴极 CL | `自定义参数` | H24 Table 4。用于估算体积活性面积。 |
| CL 厚度 `l_CL` | 1.0e-5 | 6e-6-1e-5 | m | 阴/阳极 CL | `几何参数` | H24 Table 1 / Hu25 Table 1。 |
| 体积活性比表面积 `a_v0` | 2.8e7 | 1e7-1e8 | m2/m3 | 阴极 CL | `Gas Diffusion Electrode Reaction > Active Specific Surface Area` | 由 `a_v0 = aECSA * m_Pt_ca / l_CL` 估算；对 `70 m2/gPt, 0.4 mg/cm2, 10 um` 得 `2.8e7 m2/m3`。推荐用这个量级而不是随意填 `1e9`。 |
| 老化反馈时的活性面积更新 | `a_v = a_v0 * ECSA/ECSA0` | - | - | 阴极 CL | `自定义变量，反馈到 Active Specific Surface Area` | 与 Hu25 / Touil25 的 ECSA 反馈口径一致。 |

## 5. 两相相传递参数

| 参数名 | 推荐值 | 常见范围 | 单位 | 适用域 | COMSOL 中填写位置 | 备注/来源 |
|---|---:|---:|---|---|---|---|
| 两相域选择 | 阴极 GDL + 阴极 CL | 可扩展到阴极 MPL | - | 阴极多孔域 | `Phase Transport in Porous Media` | 首版不默认加到等效流道。原因是等效流道只做水力学替代，不适合直接套毛细模型。 |
| [可选 MPL] 扩展两相域 | 阴极 MPL | - | - | 阴极 MPL | `Phase Transport in Porous Media` | 如果几何里有 MPL，建议一并纳入。 |
| 主求解饱和度变量 | `s_w` | - | 1 | 阴极两相域 | `Phase Transport in Porous Media` | 建议把液态水当 wetting phase，主变量解 `s_w`，气相饱和度由 `s_g = 1 - s_w` 给出。 |
| 毛细压力模型 | `User defined + Leverett-J` | 可改 van Genuchten / Brooks-Corey | - | 阴极两相域 | `Phase Transport in Porous Media > Capillary pressure` | 首版优先 PEMFC 文献口径，不优先土壤/地层模型。 |
| 毛细压力表达式 | `p_c = sigma*cos(theta)*(eps/K)^0.5*J(s_eff)` | - | Pa | 阴极两相域 | `自定义表达式` | 这里 `J(s_eff)` 用 Leverett-J 函数；`s_eff = (s_w-s_rw)/(1-s_rw-s_rg)`。H24 Eq. (8) 同类写法。 |
| 表面张力 `sigma` | 0.072 | 0.06-0.075 | N/m | 阴极两相域 | `自定义参数` | 水/气常用值；工况变化时可再修正。 |
| GDL 接触角 `theta_GDL` | 120 | 100-130 | deg | 阴极 GDL | `自定义参数` | H24 Table 1。 |
| [可选 MPL] MPL 接触角 `theta_MPL` | 130 | 110-140 | deg | 阴极 MPL | `自定义参数` | H24 Table 1。 |
| CL 接触角 `theta_CL` | 100 | 80-120 | deg | 阴极 CL | `自定义参数` | H24 Table 1。 |
| GDL/MPL 残余液态水饱和度 `s_rw` | 0.05 | 0.01-0.10 | 1 | 阴极 GDL / 阴极 MPL | `Phase Transport in Porous Media > Residual saturation` | 首版给小残余值，防止过早锁水。 |
| CL 残余液态水饱和度 `s_rw_CL` | 0.10 | 0.05-0.20 | 1 | 阴极 CL | `Phase Transport in Porous Media > Residual saturation` | CL 保液倾向更强，可略高于 GDL。 |
| 气相残余饱和度 `s_rg` | 0 | 0-0.05 | 1 | 阴极两相域 | `Phase Transport in Porous Media > Residual saturation` | 首版默认 0。 |
| 初始液态水饱和度 `s_w0` | 0.01 | 0-0.05 | 1 | 阴极两相域 | `Initial Values` | 保持接近干态，便于首版收敛。 |
| 若改用 van Genuchten：入口毛细压 `p_ec` | 1e4 | 1e3-1e5 | Pa | 阴极两相域 | `Capillary pressure > van Genuchten` | 仅作初始猜值，不是首选模型。COMSOL-CFD。 |
| 若改用 van Genuchten：`m_vG` / `l_vG` | 0.5 / 0.5 | 0.4-0.8 / 0.5-2.0 | 1 | 阴极两相域 | `Capillary pressure > van Genuchten` | 仅作初值。 |
| 若改用 Brooks-Corey：`p_ec` | 1e4 | 1e3-1e5 | Pa | 阴极两相域 | `Capillary pressure > Brooks-Corey` | 仅作初始猜值。COMSOL-CFD。 |
| 若改用 Brooks-Corey：孔径分布指数 `lambda_p` | 2.0 | 1.0-3.0 | 1 | 阴极两相域 | `Capillary pressure > Brooks-Corey` | 仅作初值。 |

## 6. 相变与质量源项

| 参数名 | 推荐值 | 常见范围 | 单位 | 适用域 | COMSOL 中填写位置 | 备注/来源 |
|---|---:|---:|---|---|---|---|
| 冷凝蒸发节点选项 | `From vapor pressure` | 可改 `User defined` | - | 阴极 GDL/CL/可选 MPL | `Gas Phase > Water Condensation-Evaporation` | COMSOL-FCE 直接支持，并自动把源项加到气相扩散/Darcy 方程。 |
| 冷凝/蒸发速率常数 `k_ce` | 100 | 10-1000 | s-1 | 阴极 GDL/CL/可选 MPL | `Water Condensation-Evaporation > Rate constant` | H24 Table 3 给出同量级常数；首版足够。 |
| 冷凝蒸发参考压 `p_ref_ce` | 1 | 1 | atm | 阴极 GDL/CL/可选 MPL | `Water Condensation-Evaporation > Reference pressure` | 与 COMSOL-FCE 默认口径一致。 |
| 显式体积相变速率写法 | `r_ce = if(p_H2O>=p_sat, k_ce*eps*(1-s_w)*(p_H2O-p_sat)/(R*T), k_ce*eps*s_w*(p_H2O-p_sat)/(R*T))` | - | mol/(m3*s) | 阴极 GDL/CL/可选 MPL | `User defined source` | 若不用内置节点，可用这类对称写法；蒸发分支要乘 `s_w`，避免无液相时蒸发。 |
| 阴极 CL 氧气体积源 | `S_O2 = -j_c/(4*F)` | - | mol/(m3*s) | 阴极 CL | `Porous Electrode Coupling / O2 Gas Diffusion Electrode Reaction` | 阴极反应耗氧。 |
| 阴极 CL 液态水体积源 | `S_H2O = +j_c/(2*F)` | - | mol/(m3*s) | 阴极 CL | `Porous Electrode Coupling` 或 `Include H2O(l) in reaction stoichiometry` | 若你把产水设为液相，直接用此式。 |
| 阳极 CL 氢气体积源 | `S_H2 = -j_a/(2*F)` | - | mol/(m3*s) | 阳极 CL | `Porous Electrode Coupling / H2 Gas Diffusion Electrode Reaction` | 阳极反应耗氢。 |
| 反应引起的总质量源 | 同步加入 Darcy/Fluid Flow | - | kg/(m3*s) | 有反应的多孔电极域 | `Darcy's Law > Mass source`（若需要） | COMSOL 帮助明确指出：物种反应源若导致显著总质量源/汇，流动方程侧也要加对应质量源。 |
| 内部界面边界质量源 | 0 | 0 | mol/(m2*s) | GDL-CL、CL-MEM 等内部界面 | 不单独加 | 首版默认不用内部边界质量源；内部耦合靠域源项与连续性处理。 |
| 入口/出口边界质量源 | 不用单独加，直接设入口组分/流量和出口压力 | - | - | 外边界 | `Inlet / Outlet / Pressure` | 只有在你显式建局部相变边界或外界通量时才加边界源。默认不需要。 |

## 推荐表达式（首版直接可用）

### 1. Butler-Volmer 反应表达式

阳极 HOR：

```text
j_a = i0_ref_an*(C_H2/C_H2_ref)^0.5
      * (exp(alpha_a_an*F*eta_a/(R*T)) - exp(-alpha_c_an*F*eta_a/(R*T)))
```

阴极 ORR：

```text
j_c = a_v*i0_ref_ca*(C_O2/C_O2_ref)
      * (exp(alpha_a_ca*F*eta_c/(R*T)) - exp(-alpha_c_ca*F*eta_c/(R*T)))
```

说明：

- 如果使用 `Gas Diffusion Electrode Reaction`，其中 `a_v` 建议填到 `Active Specific Surface Area` 字段，不要再在 `i0_ref_ca` 里重复乘一次。
- 若引入老化反馈，推荐用：

```text
a_v = a_v0 * ECSA / ECSA0
```

### 2. 两相扩散修正表达式

```text
D_eff = D_bulk * eps_g^1.5 * (1 - s_w)^1.5
```

说明：

- 首版用这个形式即可。
- 若后续显式考虑 Knudsen 扩散，再把 `D_bulk` 改成分层组合扩散系数。

### 3. Leverett-J 毛细压力与相对渗透率

```text
s_eff = (s_w - s_rw) / (1 - s_rw - s_rg)
pc    = sigma*cos(theta)*(eps/K)^0.5*J(s_eff)
k_rw  = s_eff^3
k_rg  = (1 - s_eff)^3
```

说明：

- `J(s_eff)` 用分段 Leverett-J 函数即可，首版不必追求特别复杂的拟合。
- CL、GDL、MPL 可分别用各自的 `theta/eps/K/s_rw`。

### 4. 质量源选择规则

- `阴极 CL`：放 `O2 消耗 + 产水 + 电流耦合物种源`
- `阳极 CL`：放 `H2 消耗`
- `阴极 GDL/CL/MPL`：放 `冷凝/蒸发体积源`
- `内部界面`：默认不加边界质量源
- `外边界`：用入口组分/流量和出口压力，不单独加边界质量源

## 主要依据

1. `H24`：给出一套完整自洽的二维两相 PEMFC + Pt 老化耦合参数组，包含 `GDL/MPL/CL/PEM 厚度`、`GDL/MPL/CL 孔隙率`、`K_GDL/K_MPL/K_CL`、`i0,a/i0,c`、`aECSA`、`sigma_e/sigma_p`、`kc/ke`。
2. `Hu25`：给出 `二维 CCL 平面老化离散`、`Pt 扩散到膜侧` 和 `ECSA 反馈` 口径，适合你后面把这张表接到老化模型。
3. `L20`：给出 `1-2D 传氧模型` 里对 `有效导电率`、`相变常数`、`多孔扩散与表征符号` 的常见写法。
4. `COMSOL-FCE`：
   - `Gas Diffusion Electrode` 明确区分 `effective electric conductivity` 和 `bulk electrolyte conductivity + correction`
   - `Gas Diffusion Electrode Reaction` 明确 `Reference exchange current density`、`Reference pressure`、`Active Specific Surface Area`
   - `Water Condensation-Evaporation` 明确支持 `From vapor pressure`
5. `COMSOL-CFD`：
   - `Phase Transport in Porous Media` 支持 `Bruggeman/Tortuosity`
   - `Capillary pressure` 支持 `User defined / van Genuchten / Brooks-Corey`
   - `Residual saturation` 在 built-in capillary model 下直接可填

