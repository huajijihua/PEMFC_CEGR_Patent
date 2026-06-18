# COMSOL 模型本体识别 0618

> 生成方式：通过 COMSOL Server `127.0.0.1:2036` 只读访问当前内存模型的 Java 对象；未运行求解，未保存 `.mph`。

## 1. 模型身份

- 模型名：`20260603-专利模型-薄电极-一维老化`
- 文件：`E:\agentwork_Patent_0521\模型仿真\20260603-专利模型-薄电极-一维老化.mph`
- COMSOL 版本：`6.3`
- 组件：`['组件 1']`
- 几何：`['几何 1']`
- 网格：`['网格 1']`
- 研究：`['稳态研究 1', '瞬态研究 2']`
- 解对象：`['解 1', '解 5', '解存储 3', '解存储 2', '解存储 1', '解存储 6', '解存储 5', '解存储 4']`

## 2. 方程接口总览

| Java标签 | COMSOL接口 | 接口类型 | 方程/物理含义 |
|---|---|---|---|
| `fc` | 氢燃料电池 | `HydrogenFuelCell` | 燃料电池专用接口；负责 H2/O2 气相组分、电荷传导、膜水、GDL/电极反应等内置方程。 |
| `spf` | 层流 | `LaminarFlow` | 自由流道层流动量与连续性方程。 |
| `dl` | 达西定律 | `PorousMediaFlowDarcy` | 多孔介质达西压力/速度方程。 |
| `phtr` | 自由和多孔介质流动中的相传递 | `PhaseTransportFreePorous` | 自由流和多孔介质中的气/液相体积分数或饱和度传递方程。 |

## 3. 多物理场耦合

| Java标签 | 标签 | 类型 | 选择集 | 关键作用 |
|---|---|---|---|---|
| `mfpm1` | 多孔介质多相流 1 | `MultiphaseFlowInPorousMedia` | `2, 4` | 将相传递与达西流在多孔区耦合。 |
| `nsd1` | 自由和多孔介质流动耦合 1 | `NavierStokesDarcyCoupling` | `4, 10` | 自由流层流与达西多孔介质交界耦合。 |
| `mfmm1` | 混合物模型 1 | `MultiphaseFlowMixtureModel` | `1, 5` | 自由流区域的混合物模型与相传递耦合。 |

## 4. 物理场特征节点

### 4.1 `fc` 氢燃料电池

| 特征标签 | 特征名 | 类型 | 选择集 | 关键属性 |
|---|---|---|---|---|
| `icph1` | 电解质相 1 | `ElectrolytePhase` | `3` | `minput_temperature_src`=fromCommonDef; `minput_temperature`=293.15[K]; `minput_relativehumidity_src`=fromCommonDef; `minput_relativehumidity`=0; `minput_concentration_src`=fromCommonDef; `minput_concentration`=0 |
| `ecph1` | 电子导电相 1 | `ElectronicConductingPhase` | `2, 4` |  |
| `h2gasph1` | 氢气相 1 | `H2GasPhase` | `1, 2` | `minput_pressure_src`=userdef; `minput_pressure`=pA; `MixtureSpecification`=MoleFractions; `rho_src`=IdealGas; `rho`=1[kg/m^3]; `mu_mat`=builtin; `mu`=1e-5[Pa*s]; `mu_aux`=1e-5[Pa*s]; `minput_temperature_src`=fromCommonDef; `minput_temperature`=293.15[K]; ... |
| `o2gasph1` | 氧气相 1 | `O2GasPhase` | `4, 5` | `minput_pressure_src`=userdef; `minput_pressure`=pA; `MixtureSpecification`=MoleFractions; `rho_src`=IdealGas; `rho`=1[kg/m^3]; `mu_mat`=builtin; `mu`=1e-5[Pa*s]; `mu_aux`=1e-5[Pa*s]; `minput_temperature_src`=fromCommonDef; `minput_temperature`=293.15[K]; ... |
| `dcont1` | 连续性 1 | `Continuity` | `` |  |
| `o2fch1` | 氧气流道 1 | `O2FlowChannel` | `5` | `kappag`=5e-10[m^2] |
| `h2fch1` | 氢气流道 1 | `H2FlowChannel` | `1` | `kappag`=5e-10[m^2] |
| `o2gdl1` | 氧气扩散层 1 | `O2GasDiffusionLayer` | `4` | `minput_temperature_src`=fromCommonDef; `minput_temperature`=293.15[K]; `epsg`=epsg_GDL; `taug`=1.5; `kappag`=1e-10[m^2] |
| `h2gdl1` | 氢气扩散层 1 | `H2GasDiffusionLayer` | `2` | `minput_temperature_src`=fromCommonDef; `minput_temperature`=293.15[K]; `epsg`=epsg_GDL; `taug`=1.5; `kappag`=1e-10[m^2] |
| `mem1` | 膜 1 | `Membrane` | `3` | `WaterTransportModel`=VaporEquilibrated; `minput_temperature_src`=fromCommonDef; `minput_temperature`=293.15[K]; `minput_relativehumidity_src`=fromCommonDef; `minput_relativehumidity`=0; `minput_concentration_src`=fromCommonDef; `minput_concentration`=0 |
| `th2gde1` | 薄氢气扩散电极 1 | `ThinH2GasDiffusionElectrode` | `6` | `d_gde`=L_CL; `minput_temperature_src`=fromCommonDef; `minput_temperature`=293.15[K] |
| `to2gde1` | 薄氧气扩散电极 1 | `ThinO2GasDiffusionElectrode` | `8` | `d_gde`=L_CL; `minput_temperature_src`=fromCommonDef; `minput_temperature`=293.15[K] |

### 4.2 `spf` 层流

| 特征标签 | 特征名 | 类型 | 选择集 | 关键属性 |
|---|---|---|---|---|
| `fp1` | 流体属性 1 | `FluidProperties` | `1, 5` | `rho_mat`=from_mat; `rho`=1000[kg/m^3]; `minput_temperature_src`=fromCommonDef; `minput_temperature`=293.15[K]; `mu_mat`=from_mat; `mu`=1e-3[Pa*s]; `mu_init_app`=spf.mu0e; `tau_y0`=0[N/m^2]; `tau_yt`=0[N/m^2]; `mu0_mat`=from_mat; ... |
| `init1` | 阴极流道-初始值 1 | `init` | `5` | `CompensateForHydrostaticPressureApproximation`=1; `CompensateForHydrostaticPressure`=1 |
| `wallbc1` | 壁 1 | `WallBC` | `2, 11` | `mueo`=7e-8[m^2/(V*s)]; `epsilonr`=80; `tau_ref`=1[N/m^2]; `tau_y`=1[N/m^2] |
| `grav1` | 重力 1 | `Gravity` | `` |  |
| `dcont1` | 流动连续性 1 | `Continuity` | `` | `pressureLossModel`=userDef |
| `init2` | 阳极流道-初始值 2 | `init` | `1` | `CompensateForHydrostaticPressureApproximation`=1; `CompensateForHydrostaticPressure`=1 |
| `inl1` | 入口 1 | `InletBoundary` | `1` | `multipleInlets`=0; `p0`=0; `AverageTotalPressure`=0; `PressureType`=StaticPressure; `CompensateForHydrostaticPressureApproximation`=1; `CompensateForHydrostaticPressure`=1; `p0_entr`=0; `CompensateForHydrostaticPressureApproximationIO`=1; `CompensateForHydrostaticPressureIO`=1; `p0avfdf`=0; ... |
| `inl2` | 入口 2 | `InletBoundary` | `16` | `multipleInlets`=0; `p0`=0; `AverageTotalPressure`=0; `PressureType`=StaticPressure; `CompensateForHydrostaticPressureApproximation`=1; `CompensateForHydrostaticPressure`=1; `p0_entr`=0; `CompensateForHydrostaticPressureApproximationIO`=1; `CompensateForHydrostaticPressureIO`=1; `p0avfdf`=0; ... |
| `out1` | 出口 1 | `OutletBoundary` | `12` | `multipleInlets`=1; `p0`=p_a_out-1[atm]; `AverageTotalPressure`=1; `PressureType`=StaticPressure; `CompensateForHydrostaticPressureApproximation`=1; `CompensateForHydrostaticPressure`=1; `p0_exit`=0; `CompensateForHydrostaticPressureApproximationIO`=1; `CompensateForHydrostaticPressureIO`=1; `p0avfdf`=0; ... |
| `out2` | 出口 2 | `OutletBoundary` | `9` | `multipleInlets`=1; `p0`=p_c_out-1[atm]; `AverageTotalPressure`=1; `PressureType`=StaticPressure; `CompensateForHydrostaticPressureApproximation`=1; `CompensateForHydrostaticPressure`=1; `p0_exit`=0; `CompensateForHydrostaticPressureApproximationIO`=1; `CompensateForHydrostaticPressureIO`=1; `p0avfdf`=0; ... |

### 4.3 `dl` 达西定律

| 特征标签 | 特征名 | 类型 | 选择集 | 关键属性 |
|---|---|---|---|---|
| `porous1` | 多孔介质 1 | `PorousMedium` | `2, 4` |  |
| `nf1` | 无流动 1 | `NoFlow` | `3, 6, 7, 8, 13, 15` |  |
| `gr1` | 重力 1 | `Gravity` | `` | `GravitySource`=FromInterface |
| `init1` | 初始值 1 | `init` | `4` |  |
| `dcont1` | 连续性 1 | `Continuity` | `` |  |
| `init2` | 初始值 2 | `init` | `2` |  |

### 4.4 `phtr` 自由和多孔介质流动中的相传递

| 特征标签 | 特征名 | 类型 | 选择集 | 关键属性 |
|---|---|---|---|---|
| `fluid1` | 流体 1 | `Fluid` | `1, 5` | `minput_temperature_src`=fromCommonDef; `minput_temperature`=293.15[K]; `minput_pressure_src`=userdef; `minput_pressure`=1[atm]; `minput_electricfield_src`=userdef; `minput_electricfield`=0; `minput_magneticfield_src`=userdef; `minput_magneticfield`=0; `minput_magneticfluxdensity_src`=userdef; `minput_magneticfluxdensity`=0; ... |
| `porous1` | 多孔介质 1 | `PorousMedium` | `2, 4` | `capillarypressuremodelPM`=BrooksCorey |
| `init1` | 初始值 1 | `InitialValues` | `1, 2, 4, 5` | `s0`=0 |
| `fpi1` | 自由-多孔界面 1 | `FreePorousInterface` | `4, 10` | `s0thresh_s_g`=0; `s0thresh_s_w`=0 |
| `nf1` | 无通量 1 | `NoFlux` | `2, 3, 7, 11, 13, 15` |  |
| `gr1` | 重力 1 | `Gravity` | `` |  |
| `dcont1` | 连续性 1 | `Continuity` | `` |  |
| `sa1` | 体积分数 1 | `VolumeFraction` | `1, 16` | `s0`=0 |
| `of1` | 流出 1 | `Outflow` | `9, 12` |  |
| `ms1` | 质量源 1 | `MassSource` | `2, 4` |  |
| `bms1` | 边界质量源 1 | `BoundaryMassSource` | `6, 8` |  |

## 5. 用户参数

| 参数 | 表达式/值 | 描述 |
|---|---|---|
| `L_CL` | `10[um]` | 催化层厚度 |
| `L_GDL` | `230[um]` | 气体扩散层厚度 |
| `L_MPL` | `30[um]` |  |
| `L_CH` | `350[um]` | 流道高度 |
| `L_PEM` | `20[um]` | 质子膜厚度 |
| `L_cell` | `10[mm]` | 电池长度-总28.5[cm]-缩小至1cm |
| `W_cell` | `5[mm]` | 电池宽度-总13.3[cm] |
| `A_cell` | `L_cell*W_cell` | 电池膜有效面积 |
| `N_cell` | `1` | 单电池片数 |
| `epsg_GDL` | `0.6` | 气体扩散层孔隙率 |
| `epsg_MPL` | `0.45` | 气体扩散层孔隙率 |
| `epsg_CL` | `0.3` | 催化层孔隙率 |
| `T_a_in` | `T_fc_init` |  |
| `T_c_in` | `T_fc_init` |  |
| `T_fc_init` | `343.15[K]` |  |
| `p_a_v_in` | `RH_a_in*p_sat_an(T_a_in)` |  |
| `p_a_H2_in` | `p_a_in-p_a_v_in` |  |
| `x_a_v_in` | `p_a_v_in/p_a_in` |  |
| `x_a_H2_in` | `p_a_H2_in/p_a_in` |  |
| `Y_a_v_in` | `x_a_v_in*M_H2O/(x_a_H2_in*M_H2+x_a_v_in*M_H2O)` |  |
| `Y_a_H2_in` | `x_a_H2_in*M_H2/(x_a_H2_in*M_H2+x_a_v_in*M_H2O)` |  |
| `p_c_v_in` | `p_sat_an(T_c_in)*RH_c_in` | 分压 |
| `p_c_air_in` | `p_c_in-p_c_v_in` |  |
| `x_c_N2_in` | `0.79*p_c_air_in/p_c_in` |  |
| `x_c_O2_in` | `0.21*p_c_air_in/p_c_in` |  |
| `x_c_v_in` | `1-x_c_N2_in-x_c_O2_in` |  |
| `p_c_O2_in` | `x_c_O2_in*p_c_in` |  |
| `p_c_N2_in` | `x_c_N2_in*p_c_in` |  |
| `Y_c_v_in` | `x_c_v_in*M_H2O/(x_c_N2_in*M_N2+x_c_O2_in*M_O2+x_c_v_in*M_H2O)` |  |
| `Y_c_N2_in` | `x_c_N2_in*M_N2/(x_c_N2_in*M_N2+x_c_O2_in*M_O2+x_c_v_in*M_H2O)` | 质量分数 |
| `W_a_H2_reacted` | `M_H2*I_fc*A_cell/2/F_const` |  |
| `W_a_H2_in` | `lam_a*W_a_H2_reacted` |  |
| `W_a_in` | `W_a_H2_in/Y_a_H2_in` |  |
| `W_a_v_in` | `Y_a_v_in*W_a_in` |  |
| `I_fc` | `0.6[A/cm^2]` | 电流密度 |
| `lam_a` | `1.5` | 阳极计量比 |
| `lam_c` | `2` | 阴极初始计量比 |
| `p_a_in` | `151[kPa]` | 阳极入口压力 |
| `p_c_in` | `141[kPa]` | 阴极入口压力 |
| `RH_a_in` | `0.5` | 阳极加湿湿度 |
| `RH_c_in` | `0.5` | 阴极加湿湿度(加湿器出口湿度) |
| `T_ref` | `25[degC]` |  |
| `M_O2` | `32[g/mol]` |  |
| `rho_l` | `1[g/cm^3]` |  |
| `M_N2` | `28[g/mol]` |  |
| `EW` | `1.1[kg/mol]` | 干膜等效质量 |
| `Cp_air` | `1000[J/(kg*K)]` | 空气比热容 |
| `rho_PEM` | `1980[kg/m^3]` | 干膜密度 |
| `M_H2` | `2[g/mol]` |  |
| `Cp_H2O` | `4.2[kJ/(kg*K)]` | 水比热容 |
| `M_H2O` | `18[g/mol]` |  |
| `p_a_out` | `150[kPa]` | 阳极出口压力 |
| `p_c_out` | `140[kPa]` | 阴极出口压力 |
| `alpha_cyc` | `0` |  |
| `M_a_in` | `x_a_v_in*M_H2O+x_a_H2_in*M_H2` |  |
| `rho_a_in` | `p_a_in*M_a_in/R_const/T_fc_init` |  |
| `V_a_in` | `W_a_in/rho_a_in` |  |
| `U_a_in` | `V_a_in/L_CH/W_cell` |  |
| `K_CH_c` | `1e-10[m^2]` |  |
| `K_CH_a` | `1e-10[m^2]` |  |
| `K_GDL` | `5e-13[m^2]` |  |
| `epsg_CH_a` | `0.55` |  |
| `RH_atm` | `0.5` | 环境湿度 |
| `T_atm` | `25[degC]` |  |
| `p_atm` | `1[atm]` |  |
| `p_H2O_atm` | `RH_atm*p_sat_an(T_atm)` |  |
| `p_c_H2O_in_atm` | `p_H2O_atm*(p_c_in/p_atm)` |  |
| `RH_c_in_atm` | `p_c_H2O_in_atm/p_sat_an(T_c_in)` |  |
| `epsg_CH_c` | `0.55` |  |
| `epss_ion` | `0.2` | 阴极离聚物体积分数 |
| `K_MPL` | `5e-13[m^2]` |  |
| `K_CL` | `1e-13[m^2]` |  |
| `sigmal_GDL` | `1000[S/m]` |  |
| `sigmal_MPL` | `1000[S/m]` |  |
| `sigmal_CL` | `1000[S/m]` |  |
| `Y_c_O2_in` | `x_c_O2_in*M_O2/(x_c_N2_in*M_N2+x_c_O2_in*M_O2+x_c_v_in*M_H2O)` | 氧气初始质量分数 |
| `M_c_in` | `x_c_v_in*M_H2O+x_c_O2_in*M_O2+x_c_N2_in*M_N2` |  |
| `rho_c_in` | `p_c_in*M_c_in/R_const/T_fc_init` |  |
| `W_c_O2_reacted` | `M_O2*I_fc*A_cell/4/F_const` | 阴极氧气消耗流量 |
| `W_c_O2_in` | `lam_c*W_c_O2_reacted` | 阴极入口氧气初始流量 |
| `W_c_in` | `W_c_O2_in/Y_c_O2_in` | 阴极入口气体流量（恒定） |
| `W_c_N2_in` | `Y_c_N2_in*W_c_in` | 阴极入口氮气流量 |
| `W_c_v_in` | `W_c_in-W_c_N2_in-W_c_O2_in` | 阴极入口水蒸气流量 |
| `W_c_v_gen` | `M_H2O*I_fc*A_cell/2/F_const` | 电堆-阴极水蒸气产生流量 |
| `V_c_in` | `W_c_in/rho_c_in` |  |
| `U_c_in` | `V_c_in/L_CH/W_cell` |  |
| `s_w_evap_min` | `1e-2` | 阴极蒸发液水门控下限 |
| `k_cond` | `1e4[mol/(m^3*s)]` |  |
| `k_evap` | `1e2[mol/(m^3*s)]` |  |
| `sw_gate` | `1e-2` |  |
| `omega_H2O` | `1.8e-5[m^3/mol]` |  |
| `omega_ion` | `5.56e-4[m^3/mol]` |  |
| `vb_dis` | `6e6[Hz]` | 逆向溶解速率 |
| `U0_dis` | `1.188[V]` | 标准溶解平衡电压 |
| `Ha_dis_100RH` | `4.5e4[J/mol]` | 100%RH下铂溶解活化焓 |
| `vf_dis` | `1e4[Hz]` | 正向溶解速率 |
| `D_pt_ref` | `1e-9[m^2/s]` | Pt2+扩散系数 |
| `vb_ox` | `4.5e-2[Hz]` | 逆向氧化速率 |
| `lamda_pt` | `3e4[J/mol]` | 氧化动力学屏障参数 |
| `vf_ox` | `4e4[Hz]` | 正向氧化速率 |
| `U0_ox` | `0.98[V]` | 标准氧化平衡电压 |
| `Ha_ox` | `1.8e4[J/mol]` | 氧化反应活化焓 |
| `y_pto` | `1[N/m]` | 氧化铂表面张力 |
| `y_pt` | `2.37[N/m]` | 铂表面张力 |
| `omega_pto_pto` | `1e5[J/mol]` | PtO间相互作用能 |
| `Omega_pt` | `9.26e-6[m^3/mol]` | 铂摩尔体积 |
| `Cpt_ref` | `1[mol/L]` | 参考pt2+浓度 |
| `m_pt` | `0.4[mg/cm^2]` |  |
| `Omega_pto` | `14.97e-6[m^3/mol]` | 氧化铂摩尔体积 |
| `epss_ion2` | `0.2` | 阴极离聚物体积分数 |
| `gamma_pt` | `2.2e-5[mol/m^2]` | 铂表面位点密度 |
| `rho_pt` | `21.09[g/cm^3]` |  |
| `d_pt_min` | `1[nm]` |  |
| `M_pt` | `195.1[g/mol]` |  |
| `n_pt` | `2` | 转移电子 |
| `Xi_pt` | `0.7` | 参与催化的铂面积比例 |
| `alpha_pt` | `0.5` | 传递系数 |
| `K_H2_ref` | `3.3e-13[mol/(cm*s*kPa)]` | 100%RH和80℃下H2渗透率 |
| `K_O2_ref` | `1.6e-13[mol/(cm*s*kPa)]` | 100%RH和80℃下O2渗透率 |
| `d0_pt1` | `1.5[nm]` |  |
| `d0_pt2` | `1.8[nm]` |  |
| `d0_pt3` | `2.1[nm]` |  |
| `d0_pt4` | `2.4[nm]` |  |
| `d0_pt5` | `2.7[nm]` |  |
| `d0_pt6` | `3[nm]` |  |
| `d0_pt7` | `3.3[nm]` |  |
| `d0_pt8` | `3.6[nm]` |  |
| `d0_pt9` | `3.9[nm]` |  |
| `d0_pt10` | `4.2[nm]` |  |
| `d0_pt11` | `4.5[nm]` |  |
| `sigmal_d` | `sqrt(0.3)[nm]` |  |
| `d_interval` | `0.15[nm]` |  |
| `u_d` | `3[nm]` |  |
| `PH` | `0` |  |
| `p_ec` | `15[kPa]` |  |
| `lambda_bc` | `2` |  |
| `s_rs_g` | `0.05` |  |
| `s_rs_w` | `0.05` |  |

## 6. 用户变量节点

说明：下表列出非 `iexpr*` 派生变量节点；`iexpr*` 多为材料/坐标系内部派生变量，不作为当前建模控制入口。

### 6.var75 `var75` 全局变量

- 作用域：`root.comp1`

| 变量 | 表达式 | 描述 |
|---|---|---|
| `T_fc` | `T_fc_init` |  |

### 6.var74 `var74` 膜

- 作用域：`root.comp1`

| 变量 | 表达式 | 描述 |
|---|---|---|
| `lamda_H2O_mem` | `lamda_H2O_eq(fc.aw)` |  |
| `sigmal_mem` | `(0.5139*lamda_H2O_mem-0.326)[S/m]*exp(1268*(1/303.15-1[K]/T_fc_init))` |  |

### 6.var76 `var76` MPLGDL

- 作用域：`root.comp1`

| 变量 | 表达式 | 描述 |
|---|---|---|
| `pA` | `dl.pA` |  |
| `U` | `dl.u` |  |
| `V` | `dl.v` |  |
| `W` | `dl.w` |  |

### 6.var77 `var77` 流道

- 作用域：`root.comp1`

| 变量 | 表达式 | 描述 |
|---|---|---|
| `pA` | `spf.pA` |  |
| `U` | `u` |  |
| `V` | `v` |  |
| `W` | `w` |  |

### 6.var64 `var64` 循环气体

- 作用域：`root.comp1`

| 变量 | 表达式 | 描述 |
|---|---|---|
| `W_c_out` | `(W_c_O2_out+W_c_N2_out+W_c_H2O_out)*L_CH*W_cell` |  |
| `W_c_cyc` | `alpha_cyc*W_c_out` | 循环流量 |
| `W_c_O2_cyc` | `W_c_cyc*YO2_out` | 循环中的氧气流量 |
| `W_c_N2_cyc` | `W_c_cyc*YN2_out` | 循环中的氮气流量 |
| `W_c_v_cyc` | `W_c_cyc*YH2O_out` | 循环中的水蒸气流量 |
| `W_c_in_amb` | `W_c_in-W_c_cyc` | 进入电堆的流量不变，加湿空气进入的流量减少 |
| `W_c_O2_in_amb` | `W_c_in_amb*Y_c_O2_in` | 进入的加湿空气中氧气流量 |
| `W_c_N2_in_amb` | `W_c_in_amb*Y_c_N2_in` | 进入的加湿空气中氮气流量 |
| `W_c_v_in_amb` | `W_c_in_amb*Y_c_v_in` | 进入的加湿空气中水蒸气流量 |
| `Y_c_O2_in_total` | `(W_c_O2_cyc+W_c_O2_in_amb)/W_c_in` | 带循环的电堆入口氧气质量分数 |
| `Y_c_N2_in_total` | `(W_c_N2_cyc+W_c_N2_in_amb)/W_c_in` | 带循环的电堆入口氮气质量分数 |
| `Y_c_v_in_total` | `(W_c_v_cyc+W_c_v_in_amb)/W_c_in` | 带循环的电堆入口水蒸气质量分数 |
| `W_c_O2_in_total` | `W_c_in*Y_c_O2_in_total` | 带循环的电堆入口氧气流量 |
| `W_c_N2_in_total` | `W_c_in*Y_c_N2_in_total` | 带循环的电堆入口氮气流量 |
| `W_c_v_in_total` | `W_c_in*Y_c_v_in_total` | 带循环的电堆入口水蒸气流量 |
| `x_c_O2_in_total` | `Y_c_O2_in_total/M_O2/(Y_c_O2_in_total/M_O2+Y_c_N2_in_total/M_N2+Y_c_v_in_total/M_H2O)` | 带循环的电堆入口氧气摩尔分数 |
| `x_c_N2_in_total` | `Y_c_N2_in_total/M_N2/(Y_c_O2_in_total/M_O2+Y_c_N2_in_total/M_N2+Y_c_v_in_total/M_H2O)` | 带循环的电堆入口氮气摩尔分数 |
| `x_c_v_in_total` | `Y_c_v_in_total/M_H2O/(Y_c_O2_in_total/M_O2+Y_c_N2_in_total/M_N2+Y_c_v_in_total/M_H2O)` | 带循环的电堆入口水蒸气摩尔分数 |

### 6.var5 `var5` 1.扩散和（铂带）

- 作用域：`root.comp1`

| 变量 | 表达式 | 描述 |
|---|---|---|
| `D_pt` | `D_pt_ref*x_H2O_pt*(T_fc/T_ref)^2*RH_cl^2` |  |
| `Spt` | `pi/2*(d_pt1^2*Num_pt1*r_dis1+d_pt2^2*Num_pt2*r_dis2+d_pt3^2*Num_pt3*r_dis3+d_pt4^2*Num_pt4*r_dis4+d_pt5^2*Num_pt5*r_dis5+d_pt6^2*Num_pt6*r_dis6+d_pt7^2*Num_pt7*r_dis7+d_pt8^2*Num_pt8*r_dis8+d_pt9^2*Num_pt9*r_dis9+d_pt10^2*Num_pt10*r_dis10+d_pt11^2*Num_pt11*r_dis11)` |  |
| `L_pt` | `2*K_O2_ref*P_O2_cl*L_PEM/(K_H2*P_H2_cl+2*K_O2*P_O2_cl)` |  |
| `K_H2` | `(0.29+2.2*x_H2O_pt)*1e-14*exp(28000/8.314*(1/303-1[K]/T_fc))*1[s*mol/kg]` |  |
| `K_O2` | `(0.11+1.9*x_H2O_pt)*1e-14*exp(28000/8.314*(1/303-1[K]/T_fc))*1[s*mol/kg]` |  |
| `x_H2O_pt` | `lamda_H2O_cl*omega_H2O/(omega_H2O+omega_ion)` | 水在离聚物中的体积分数 |

### 6.var3 `var3` 1.活性面积

- 作用域：`root.comp1`

| 变量 | 表达式 | 描述 |
|---|---|---|
| `ECSA0_pt` | `Xi_pt*GSA0_pt` |  |
| `ECSA_pt` | `Xi_pt*GSA_pt` |  |
| `GSA0_pt` | `2*pi*(Num0_pt1*(d0_pt1/2)^2+Num0_pt2*(d0_pt2/2)^2+Num0_pt3*(d0_pt3/2)^2+Num0_pt4*(d0_pt4/2)^2+Num0_pt5*(d0_pt5/2)^2+Num0_pt6*(d0_pt6/2)^2+Num0_pt7*(d0_pt7/2)^2+Num0_pt8*(d0_pt8/2)^2+Num0_pt9*(d0_pt9/2)^2+Num0_pt10*(d0_pt10/2)^2+Num0_pt11*(d0_pt11/2)^2)` |  |
| `GSA_pt` | `2*pi*(Num_pt1*(d_pt1/2)^2+Num_pt2*(d_pt2/2)^2+Num_pt3*(d_pt3/2)^2+Num_pt4*(d_pt4/2)^2+Num_pt5*(d_pt5/2)^2+Num_pt6*(d_pt6/2)^2+Num_pt7*(d_pt7/2)^2+Num_pt8*(d_pt8/2)^2+Num_pt9*(d_pt9/2)^2+Num_pt10*(d_pt10/2)^2+Num_pt11*(d_pt11/2)^2)` |  |
| `m_pt_t` | `4/3*1/2*pi*rho_pt*L_CL*(Num_pt1*(d_pt1/2)^3+Num_pt2*(d_pt2/2)^3+Num_pt3*(d_pt3/2)^3+Num_pt4*(d_pt4/2)^3+Num_pt5*(d_pt5/2)^3+Num_pt6*(d_pt6/2)^3+Num_pt7*(d_pt7/2)^3+Num_pt8*(d_pt8/2)^3+Num_pt9*(d_pt9/2)^3+Num_pt10*(d_pt10/2)^3+Num_pt11*(d_pt11/2)^3)` |  |

### 6.var6 `var6` 2.粒径离散

- 作用域：`root.comp1`

| 变量 | 表达式 | 描述 |
|---|---|---|
| `N_1.5` | `integrate(an1(d),d,d0_pt1-d_interval,d0_pt1+d_interval)` |  |
| `N_1.8` | `integrate(an1(d),d,d0_pt2-d_interval,d0_pt2+d_interval)` |  |
| `N_2.1` | `integrate(an1(d),d,d0_pt3-d_interval,d0_pt3+d_interval)` |  |
| `N_2.4` | `integrate(an1(d),d,d0_pt4-d_interval,d0_pt4+d_interval)` |  |
| `N_2.7` | `integrate(an1(d),d,d0_pt5-d_interval,d0_pt5+d_interval)` |  |
| `N_3` | `integrate(an1(d),d,d0_pt6-d_interval,d0_pt6+d_interval)` |  |
| `N_3.3` | `integrate(an1(d),d,d0_pt7-d_interval,d0_pt7+d_interval)` |  |
| `N_3.6` | `integrate(an1(d),d,d0_pt8-d_interval,d0_pt8+d_interval)` |  |
| `N_3.9` | `integrate(an1(d),d,d0_pt9-d_interval,d0_pt9+d_interval)` |  |
| `N_4.2` | `integrate(an1(d),d,d0_pt10-d_interval,d0_pt10+d_interval)` |  |
| `N_4.5` | `integrate(an1(d),d,d0_pt11-d_interval,d0_pt11+d_interval)` |  |
| `N_normal` | `N_1.5+N_1.8+N_2.1+N_2.4+N_2.7+N_3+N_3.3+N_3.6+N_3.9+N_4.2+N_4.5` |  |
| `N_normal1` | `N_1.5/N_normal` | 离散粒径的归一化比例 |
| `N_normal2` | `N_1.8/N_normal` |  |
| `N_normal3` | `N_2.1/N_normal` |  |
| `N_normal4` | `N_2.4/N_normal` |  |
| `N_normal5` | `N_2.7/N_normal` |  |
| `N_normal6` | `N_3/N_normal` |  |
| `N_normal7` | `N_3.3/N_normal` |  |
| `N_normal8` | `N_3.6/N_normal` |  |
| `N_normal9` | `N_3.9/N_normal` |  |
| `N_normal10` | `N_4.2/N_normal` |  |
| `N_normal11` | `N_4.5/N_normal` |  |
| `V_act_pt1` | `pi/12*d0_pt1^3` |  |
| `V_act_pt2` | `pi/12*d0_pt2^3` |  |
| `V_act_pt3` | `pi/12*d0_pt3^3` |  |
| `V_act_pt4` | `pi/12*d0_pt4^3` |  |
| `V_act_pt5` | `pi/12*d0_pt5^3` |  |
| `V_act_pt6` | `pi/12*d0_pt6^3` |  |
| `V_act_pt7` | `pi/12*d0_pt7^3` |  |
| `V_act_pt8` | `pi/12*d0_pt8^3` |  |
| `V_act_pt9` | `pi/12*d0_pt9^3` |  |
| `V_act_pt10` | `pi/12*d0_pt10^3` |  |
| `V_act_pt11` | `pi/12*d0_pt11^3` |  |

### 6.var8 `var8` 2.粒径分布

- 作用域：`root.comp1`

| 变量 | 表达式 | 描述 |
|---|---|---|
| `N_total` | `m_pt/L_CL/rho_pt/(N_normal1*V_act_pt1+N_normal2*V_act_pt2+N_normal3*V_act_pt3+N_normal4*V_act_pt4+N_normal5*V_act_pt5+N_normal6*V_act_pt6+N_normal7*V_act_pt7+N_normal8*V_act_pt8+N_normal9*V_act_pt9+N_normal10*V_act_pt10+N_normal11*V_act_pt11)` | 铂颗粒的体密度（颗粒数量） |
| `Num_pt1` | `if(d_pt1>=d_pt_min,N_total*N_normal1,0)` |  |
| `Num_pt2` | `if(d_pt2>=d_pt_min,N_total*N_normal2,0)` |  |
| `Num_pt3` | `if(d_pt3>=d_pt_min,N_total*N_normal3,0)` |  |
| `Num_pt4` | `if(d_pt4>=d_pt_min,N_total*N_normal4,0)` |  |
| `Num_pt5` | `if(d_pt5>=d_pt_min,N_total*N_normal5,0)` |  |
| `Num_pt6` | `if(d_pt6>=d_pt_min,N_total*N_normal6,0)` |  |
| `Num_pt7` | `if(d_pt7>=d_pt_min,N_total*N_normal7,0)` |  |
| `Num_pt8` | `if(d_pt8>=d_pt_min,N_total*N_normal8,0)` |  |
| `Num_pt9` | `if(d_pt9>=d_pt_min,N_total*N_normal9,0)` |  |
| `Num_pt10` | `if(d_pt10>=d_pt_min,N_total*N_normal10,0)` |  |
| `Num_pt11` | `if(d_pt11>=d_pt_min,N_total*N_normal11,0)` |  |
| `Num0_pt1` | `N_total*N_normal1` |  |
| `Num0_pt2` | `N_total*N_normal2` |  |
| `Num0_pt3` | `N_total*N_normal3` |  |
| `Num0_pt4` | `N_total*N_normal4` |  |
| `Num0_pt5` | `N_total*N_normal5` |  |
| `Num0_pt6` | `N_total*N_normal6` |  |
| `Num0_pt7` | `N_total*N_normal7` |  |
| `Num0_pt8` | `N_total*N_normal8` |  |
| `Num0_pt9` | `N_total*N_normal9` |  |
| `Num0_pt10` | `N_total*N_normal10` |  |
| `Num0_pt11` | `N_total*N_normal11` |  |

### 6.var1 `var1` 3.铂降解-溶解变量1-3

- 作用域：`root.comp1`

| 变量 | 表达式 | 描述 |
|---|---|---|
| `r_dis1_1` | `vf_dis*gamma_pt*exp(-Ha_dis_100RH/R_const/T_fc)*(1-min(1,theta1))` |  |
| `r_dis2_1` | `exp(-n_pt*F_const*(1-alpha_pt)/R_const/T_fc*(U_dis1-phis_ca_cl))` |  |
| `r_dis3_1` | `vb_dis/vf_dis*Cpt/Cpt_ref*exp(n_pt*F_const*alpha_pt/R_const/T_fc*(U_dis1-phis_ca_cl))` |  |
| `r_dis1` | `if(d_pt1>=d_pt_min,r_dis1_1*(r_dis2_1-r_dis3_1),0)` |  |
| `r_dis_RH1` | `r_dis1*RH_cl^1.7` |  |
| `U_dis1` | `U0_dis-4*Omega_pt*y_total1/d_pt1/n_pt/F_const` |  |
| `r_dis1_2` | `vf_dis*gamma_pt*exp(-Ha_dis_100RH/R_const/T_fc)*(1-min(1,theta2))` |  |
| `r_dis2_2` | `exp(-n_pt*F_const*(1-alpha_pt)/R_const/T_fc*(U_dis2-phis_ca_cl))` |  |
| `r_dis3_2` | `vb_dis/vf_dis*Cpt/Cpt_ref*exp(n_pt*F_const*alpha_pt/R_const/T_fc*(U_dis2-phis_ca_cl))` |  |
| `r_dis2` | `if(d_pt2>=d_pt_min,r_dis1_2*(r_dis2_2-r_dis3_2),0)` |  |
| `r_dis_RH2` | `r_dis2*RH_cl^1.7` |  |
| `U_dis2` | `U0_dis-4*Omega_pt*y_total2/d_pt2/n_pt/F_const` |  |
| `r_dis1_3` | `vf_dis*gamma_pt*exp(-Ha_dis_100RH/R_const/T_fc)*(1-min(1,theta3))` |  |
| `r_dis2_3` | `exp(-n_pt*F_const*(1-alpha_pt)/R_const/T_fc*(U_dis3-phis_ca_cl))` |  |
| `r_dis3_3` | `vb_dis/vf_dis*Cpt/Cpt_ref*exp(n_pt*F_const*alpha_pt/R_const/T_fc*(U_dis3-phis_ca_cl))` |  |
| `r_dis3` | `if(d_pt3>=d_pt_min,r_dis1_3*(r_dis2_3-r_dis3_3),0)` |  |
| `r_dis_RH3` | `r_dis3*RH_cl^1.7` |  |
| `U_dis3` | `U0_dis-4*Omega_pt*y_total3/d_pt3/n_pt/F_const` |  |

### 6.var9 `var9` 3.铂降解-溶解变量4-6

- 作用域：`root.comp1`

| 变量 | 表达式 | 描述 |
|---|---|---|
| `r_dis1_4` | `vf_dis*gamma_pt*exp(-Ha_dis_100RH/R_const/T_fc)*(1-min(1,theta4))` |  |
| `r_dis2_4` | `exp(-n_pt*F_const*(1-alpha_pt)/R_const/T_fc*(U_dis4-phis_ca_cl))` |  |
| `r_dis3_4` | `vb_dis/vf_dis*Cpt/Cpt_ref*exp(n_pt*F_const*alpha_pt/R_const/T_fc*(U_dis4-phis_ca_cl))` |  |
| `r_dis4` | `if(d_pt4>=d_pt_min,r_dis1_4*(r_dis2_4-r_dis3_4),0)` |  |
| `r_dis_RH4` | `r_dis4*RH_cl^1.7` |  |
| `U_dis4` | `U0_dis-4*Omega_pt*y_total4/d_pt4/n_pt/F_const` |  |
| `r_dis1_5` | `vf_dis*gamma_pt*exp(-Ha_dis_100RH/R_const/T_fc)*(1-min(1,theta5))` |  |
| `r_dis2_5` | `exp(-n_pt*F_const*(1-alpha_pt)/R_const/T_fc*(U_dis5-phis_ca_cl))` |  |
| `r_dis3_5` | `vb_dis/vf_dis*Cpt/Cpt_ref*exp(n_pt*F_const*alpha_pt/R_const/T_fc*(U_dis5-phis_ca_cl))` |  |
| `r_dis5` | `if(d_pt5>=d_pt_min,r_dis1_5*(r_dis2_5-r_dis3_5),0)` |  |
| `r_dis_RH5` | `r_dis5*RH_cl^1.7` |  |
| `U_dis5` | `U0_dis-4*Omega_pt*y_total5/d_pt5/n_pt/F_const` |  |
| `r_dis1_6` | `vf_dis*gamma_pt*exp(-Ha_dis_100RH/R_const/T_fc)*(1-min(1,theta6))` |  |
| `r_dis2_6` | `exp(-n_pt*F_const*(1-alpha_pt)/R_const/T_fc*(U_dis6-phis_ca_cl))` |  |
| `r_dis3_6` | `vb_dis/vf_dis*Cpt/Cpt_ref*exp(n_pt*F_const*alpha_pt/R_const/T_fc*(U_dis6-phis_ca_cl))` |  |
| `r_dis6` | `if(d_pt6>=d_pt_min,r_dis1_6*(r_dis2_6-r_dis3_6),0)` |  |
| `r_dis_RH6` | `r_dis6*RH_cl^1.7` |  |
| `U_dis6` | `U0_dis-4*Omega_pt*y_total6/d_pt6/n_pt/F_const` |  |

### 6.var10 `var10` 3.铂降解-溶解变量7-9

- 作用域：`root.comp1`

| 变量 | 表达式 | 描述 |
|---|---|---|
| `r_dis1_7` | `vf_dis*gamma_pt*exp(-Ha_dis_100RH/R_const/T_fc)*(1-min(1,theta7))` |  |
| `r_dis2_7` | `exp(-n_pt*F_const*(1-alpha_pt)/R_const/T_fc*(U_dis7-phis_ca_cl))` |  |
| `r_dis3_7` | `vb_dis/vf_dis*Cpt/Cpt_ref*exp(n_pt*F_const*alpha_pt/R_const/T_fc*(U_dis7-phis_ca_cl))` |  |
| `r_dis7` | `if(d_pt1>=d_pt_min,r_dis1_7*(r_dis2_7-r_dis3_7),0)` |  |
| `r_dis_RH7` | `r_dis7*RH_cl^1.7` |  |
| `U_dis7` | `U0_dis-4*Omega_pt*y_total7/d_pt7/n_pt/F_const` |  |
| `r_dis1_8` | `vf_dis*gamma_pt*exp(-Ha_dis_100RH/R_const/T_fc)*(1-min(1,theta8))` |  |
| `r_dis2_8` | `exp(-n_pt*F_const*(1-alpha_pt)/R_const/T_fc*(U_dis8-phis_ca_cl))` |  |
| `r_dis3_8` | `vb_dis/vf_dis*Cpt/Cpt_ref*exp(n_pt*F_const*alpha_pt/R_const/T_fc*(U_dis8-phis_ca_cl))` |  |
| `r_dis8` | `if(d_pt8>=d_pt_min,r_dis1_8*(r_dis2_8-r_dis3_8),0)` |  |
| `r_dis_RH8` | `r_dis8*RH_cl^1.7` |  |
| `U_dis8` | `U0_dis-4*Omega_pt*y_total8/d_pt8/n_pt/F_const` |  |
| `r_dis1_9` | `vf_dis*gamma_pt*exp(-Ha_dis_100RH/R_const/T_fc)*(1-min(1,theta9))` |  |
| `r_dis2_9` | `exp(-n_pt*F_const*(1-alpha_pt)/R_const/T_fc*(U_dis9-phis_ca_cl))` |  |
| `r_dis3_9` | `vb_dis/vf_dis*Cpt/Cpt_ref*exp(n_pt*F_const*alpha_pt/R_const/T_fc*(U_dis9-phis_ca_cl))` |  |
| `r_dis9` | `if(d_pt9>=d_pt_min,r_dis1_9*(r_dis2_9-r_dis3_9),0)` |  |
| `r_dis_RH9` | `r_dis9*RH_cl^1.7` |  |
| `U_dis9` | `U0_dis-4*Omega_pt*y_total9/d_pt9/n_pt/F_const` |  |

### 6.var11 `var11` 3.铂降解-溶解变量10-11

- 作用域：`root.comp1`

| 变量 | 表达式 | 描述 |
|---|---|---|
| `r_dis1_10` | `vf_dis*gamma_pt*exp(-Ha_dis_100RH/R_const/T_fc)*(1-min(1,theta10))` |  |
| `r_dis2_10` | `exp(-n_pt*F_const*(1-alpha_pt)/R_const/T_fc*(U_dis10-phis_ca_cl))` |  |
| `r_dis3_10` | `vb_dis/vf_dis*Cpt/Cpt_ref*exp(n_pt*F_const*alpha_pt/R_const/T_fc*(U_dis10-phis_ca_cl))` |  |
| `r_dis10` | `if(d_pt10>=d_pt_min,r_dis1_10*(r_dis2_10-r_dis3_10),0)` |  |
| `r_dis_RH10` | `r_dis10*RH_cl^1.7` |  |
| `U_dis10` | `U0_dis-4*Omega_pt*y_total10/d_pt10/n_pt/F_const` |  |
| `r_dis1_11` | `vf_dis*gamma_pt*exp(-Ha_dis_100RH/R_const/T_fc)*(1-min(1,theta11))` |  |
| `r_dis2_11` | `exp(-n_pt*F_const*(1-alpha_pt)/R_const/T_fc*(U_dis11-phis_ca_cl))` |  |
| `r_dis3_11` | `vb_dis/vf_dis*Cpt/Cpt_ref*exp(n_pt*F_const*alpha_pt/R_const/T_fc*(U_dis11-phis_ca_cl))` |  |
| `r_dis11` | `if(d_pt11>=d_pt_min,r_dis1_11*(r_dis2_11-r_dis3_11),0)` |  |
| `r_dis_RH11` | `r_dis11*RH_cl^1.7` |  |
| `U_dis11` | `U0_dis-4*Omega_pt*y_total11/d_pt11/n_pt/F_const` |  |

### 6.var15 `var15` 3.考虑下限后的铂离子

- 作用域：`root.comp1`

| 变量 | 表达式 | 描述 |
|---|---|---|
| `r_dis1_rmin` | `(r_dis1_1*(r_dis2_1-r_dis3_1)-r_dis1)/(r_dis1_1*(r_dis2_1-r_dis3_1))` | d_pt1>=d_pt_min,0,1 |
| `Cpt1_rmin` | `rho_pt*(1/6*pi*d_pt_min^3*Num0_pt1)/M_pt` | 第1粒径组溶解下限时的剩余铂离子浓度 |
| `Spt1_rmin` | `r_dis1_rmin*Cpt1_rmin/10[s]` | 1【s】下第1粒径组溶解下限时的剩余铂离子浓度源项 |
| `Cpt1_rmin_1s` | `integrate(Spt1_rmin,t,0[s],t)` | 对溶解下限后的源项进行时间积分 |
| `Spt1_rmin_1s` | `if(Cpt1_rmin_1s>Cpt1_rmin,0[mol/(m^3*s)],Spt1_rmin)` | 增加1【s】源项 |

### 6.var2 `var2` 4.铂降解-氧化变量1-3

- 作用域：`root.comp1`

| 变量 | 表达式 | 描述 |
|---|---|---|
| `r_ox1_1` | `vf_ox*gamma_pt*exp(-(Ha_ox+lamda_pt*theta1)/R_const/T_fc)` |  |
| `r_ox2_1` | `(1-theta1/2)*exp(-n_pt*F_const*(1-alpha_pt)/R_const/T_fc*(U_ox_1+omega_pto_pto*theta1/n_pt/F_const-phis_ca_cl))` |  |
| `r_ox3_1` | `vb_ox/vf_ox*10^(-2*PH)*(theta1/2)*exp(n_pt*F_const*alpha_pt/R_const/T_fc*(U_ox_1+omega_pto_pto*theta1/n_pt/F_const-phis_ca_cl))` |  |
| `r_ox1` | `r_ox1_1*(r_ox2_1-r_ox3_1)` |  |
| `U_ox_1` | `U0_ox+1/F_const*(y_pto*Omega_pto/d_pt1-y_pt*Omega_pt/d_pt1)` |  |
| `r_ox1_2` | `vf_ox*gamma_pt*exp(-(Ha_ox+lamda_pt*theta2)/R_const/T_fc)` |  |
| `r_ox2_2` | `(1-theta2/2)*exp(-n_pt*F_const*(1-alpha_pt)/R_const/T_fc*(U_ox_2+omega_pto_pto*theta2/n_pt/F_const-phis_ca_cl))` |  |
| `r_ox3_2` | `vb_ox/vf_ox*10^(-2*PH)*(theta2/2)*exp(n_pt*F_const*alpha_pt/R_const/T_fc*(U_ox_2+omega_pto_pto*theta2/n_pt/F_const-phis_ca_cl))` |  |
| `r_ox2` | `r_ox1_2*(r_ox2_2-r_ox3_2)` |  |
| `U_ox_2` | `U0_ox+1/F_const*(y_pto*Omega_pto/d_pt2-y_pt*Omega_pt/d_pt2)` |  |
| `r_ox1_3` | `vf_ox*gamma_pt*exp(-(Ha_ox+lamda_pt*theta3)/R_const/T_fc)` |  |
| `r_ox2_3` | `(1-theta3/2)*exp(-n_pt*F_const*(1-alpha_pt)/R_const/T_fc*(U_ox_3+omega_pto_pto*theta3/n_pt/F_const-phis_ca_cl))` |  |
| `r_ox3_3` | `vb_ox/vf_ox*10^(-2*PH)*(theta3/2)*exp(n_pt*F_const*alpha_pt/R_const/T_fc*(U_ox_3+omega_pto_pto*theta3/n_pt/F_const-phis_ca_cl))` |  |
| `r_ox3` | `r_ox1_3*(r_ox2_3-r_ox3_3)` |  |
| `U_ox_3` | `U0_ox+1/F_const*(y_pto*Omega_pto/d_pt3-y_pt*Omega_pt/d_pt3)` |  |

### 6.var12 `var12` 4.铂降解-氧化变量4-6

- 作用域：`root.comp1`

| 变量 | 表达式 | 描述 |
|---|---|---|
| `r_ox1_4` | `vf_ox*gamma_pt*exp(-(Ha_ox+lamda_pt*theta4)/R_const/T_fc)` |  |
| `r_ox2_4` | `(1-theta4/2)*exp(-n_pt*F_const*(1-alpha_pt)/R_const/T_fc*(U_ox_4+omega_pto_pto*theta4/n_pt/F_const-phis_ca_cl))` |  |
| `r_ox3_4` | `vb_ox/vf_ox*10^(-2*PH)*(theta4/2)*exp(n_pt*F_const*alpha_pt/R_const/T_fc*(U_ox_4+omega_pto_pto*theta4/n_pt/F_const-phis_ca_cl))` |  |
| `r_ox4` | `r_ox1_4*(r_ox2_4-r_ox3_4)` |  |
| `U_ox_4` | `U0_ox+1/F_const*(y_pto*Omega_pto/d_pt4-y_pt*Omega_pt/d_pt4)` |  |
| `r_ox1_5` | `vf_ox*gamma_pt*exp(-(Ha_ox+lamda_pt*theta5)/R_const/T_fc)` |  |
| `r_ox2_5` | `(1-theta5/2)*exp(-n_pt*F_const*(1-alpha_pt)/R_const/T_fc*(U_ox_5+omega_pto_pto*theta5/n_pt/F_const-phis_ca_cl))` |  |
| `r_ox3_5` | `vb_ox/vf_ox*10^(-2*PH)*(theta5/2)*exp(n_pt*F_const*alpha_pt/R_const/T_fc*(U_ox_5+omega_pto_pto*theta5/n_pt/F_const-phis_ca_cl))` |  |
| `r_ox5` | `r_ox1_5*(r_ox2_5-r_ox3_5)` |  |
| `U_ox_5` | `U0_ox+1/F_const*(y_pto*Omega_pto/d_pt5-y_pt*Omega_pt/d_pt5)` |  |
| `r_ox1_6` | `vf_ox*gamma_pt*exp(-(Ha_ox+lamda_pt*theta6)/R_const/T_fc)` |  |
| `r_ox2_6` | `(1-theta6/2)*exp(-n_pt*F_const*(1-alpha_pt)/R_const/T_fc*(U_ox_6+omega_pto_pto*theta6/n_pt/F_const-phis_ca_cl))` |  |
| `r_ox3_6` | `vb_ox/vf_ox*10^(-2*PH)*(theta6/2)*exp(n_pt*F_const*alpha_pt/R_const/T_fc*(U_ox_6+omega_pto_pto*theta6/n_pt/F_const-phis_ca_cl))` |  |
| `r_ox6` | `r_ox1_6*(r_ox2_6-r_ox3_6)` |  |
| `U_ox_6` | `U0_ox+1/F_const*(y_pto*Omega_pto/d_pt6-y_pt*Omega_pt/d_pt6)` |  |

### 6.var13 `var13` 4.铂降解-氧化变量7-9

- 作用域：`root.comp1`

| 变量 | 表达式 | 描述 |
|---|---|---|
| `r_ox1_7` | `vf_ox*gamma_pt*exp(-(Ha_ox+lamda_pt*theta7)/R_const/T_fc)` |  |
| `r_ox2_7` | `(1-theta7/2)*exp(-n_pt*F_const*(1-alpha_pt)/R_const/T_fc*(U_ox_7+omega_pto_pto*theta7/n_pt/F_const-phis_ca_cl))` |  |
| `r_ox3_7` | `vb_ox/vf_ox*10^(-2*PH)*(theta7/2)*exp(n_pt*F_const*alpha_pt/R_const/T_fc*(U_ox_7+omega_pto_pto*theta7/n_pt/F_const-phis_ca_cl))` |  |
| `r_ox7` | `r_ox1_7*(r_ox2_7-r_ox3_7)` |  |
| `U_ox_7` | `U0_ox+1/F_const*(y_pto*Omega_pto/d_pt7-y_pt*Omega_pt/d_pt7)` |  |
| `r_ox1_8` | `vf_ox*gamma_pt*exp(-(Ha_ox+lamda_pt*theta8)/R_const/T_fc)` |  |
| `r_ox2_8` | `(1-theta8/2)*exp(-n_pt*F_const*(1-alpha_pt)/R_const/T_fc*(U_ox_8+omega_pto_pto*theta8/n_pt/F_const-phis_ca_cl))` |  |
| `r_ox3_8` | `vb_ox/vf_ox*10^(-2*PH)*(theta8/2)*exp(n_pt*F_const*alpha_pt/R_const/T_fc*(U_ox_8+omega_pto_pto*theta8/n_pt/F_const-phis_ca_cl))` |  |
| `r_ox8` | `r_ox1_8*(r_ox2_8-r_ox3_8)` |  |
| `U_ox_8` | `U0_ox+1/F_const*(y_pto*Omega_pto/d_pt8-y_pt*Omega_pt/d_pt8)` |  |
| `r_ox1_9` | `vf_ox*gamma_pt*exp(-(Ha_ox+lamda_pt*theta9)/R_const/T_fc)` |  |
| `r_ox2_9` | `(1-theta9/2)*exp(-n_pt*F_const*(1-alpha_pt)/R_const/T_fc*(U_ox_9+omega_pto_pto*theta3/n_pt/F_const-phis_ca_cl))` |  |
| `r_ox3_9` | `vb_ox/vf_ox*10^(-2*PH)*(theta9/2)*exp(n_pt*F_const*alpha_pt/R_const/T_fc*(U_ox_9+omega_pto_pto*theta9/n_pt/F_const-phis_ca_cl))` |  |
| `r_ox9` | `r_ox1_9*(r_ox2_9-r_ox3_9)` |  |
| `U_ox_9` | `U0_ox+1/F_const*(y_pto*Omega_pto/d_pt9-y_pt*Omega_pt/d_pt9)` |  |

### 6.var14 `var14` 4.铂降解-氧化变量10-11

- 作用域：`root.comp1`

| 变量 | 表达式 | 描述 |
|---|---|---|
| `r_ox1_10` | `vf_ox*gamma_pt*exp(-(Ha_ox+lamda_pt*theta10)/R_const/T_fc)` |  |
| `r_ox2_10` | `(1-theta10/2)*exp(-n_pt*F_const*(1-alpha_pt)/R_const/T_fc*(U_ox_10+omega_pto_pto*theta10/n_pt/F_const-phis_ca_cl))` |  |
| `r_ox3_10` | `vb_ox/vf_ox*10^(-2*PH)*(theta10/2)*exp(n_pt*F_const*alpha_pt/R_const/T_fc*(U_ox_10+omega_pto_pto*theta10/n_pt/F_const-phis_ca_cl))` |  |
| `r_ox10` | `r_ox1_10*(r_ox2_10-r_ox3_10)` |  |
| `U_ox_10` | `U0_ox+1/F_const*(y_pto*Omega_pto/d_pt10-y_pt*Omega_pt/d_pt10)` |  |
| `r_ox1_11` | `vf_ox*gamma_pt*exp(-(Ha_ox+lamda_pt*theta11)/R_const/T_fc)` |  |
| `r_ox2_11` | `(1-theta11/2)*exp(-n_pt*F_const*(1-alpha_pt)/R_const/T_fc*(U_ox_11+omega_pto_pto*theta11/n_pt/F_const-phis_ca_cl))` |  |
| `r_ox3_11` | `vb_ox/vf_ox*10^(-2*PH)*(theta11/2)*exp(n_pt*F_const*alpha_pt/R_const/T_fc*(U_ox_11+omega_pto_pto*theta11/n_pt/F_const-phis_ca_cl))` |  |
| `r_ox11` | `r_ox1_11*(r_ox2_11-r_ox3_11)` |  |
| `U_ox_11` | `U0_ox+1/F_const*(y_pto*Omega_pto/d_pt11-y_pt*Omega_pt/d_pt11)` |  |

### 6.var4 `var4` 5.铂降解-表面张力-随覆盖率变化

- 作用域：`root.comp1`

| 变量 | 表达式 | 描述 |
|---|---|---|
| `y_total_1` | `log(vb_ox/vf_ox)+log(10^(-2*PH))+n_pt*F_const/R_const/T_fc*(U0_ox-phis_ca_cl)` |  |
| `y_total_2_1` | `omega_pto_pto*theta1/2/R_const/T_fc+log(theta1/2)+(2-theta1)/theta1*log(1-theta1/2)` |  |
| `y_total_2_2` | `omega_pto_pto*theta2/2/R_const/T_fc+log(theta2/2)+(2-theta2)/theta2*log(1-theta2/2)` |  |
| `y_total_2_3` | `omega_pto_pto*theta3/2/R_const/T_fc+log(theta3/2)+(2-theta3)/theta3*log(1-theta3/2)` |  |
| `y_total1` | `y_pt+gamma_pt*theta1*R_const*T_fc*(y_total_1+y_total_2_1)` |  |
| `y_total2` | `y_pt+gamma_pt*theta2*R_const*T_fc*(y_total_1+y_total_2_2)` |  |
| `y_total3` | `y_pt+gamma_pt*theta3*R_const*T_fc*(y_total_1+y_total_2_3)` |  |

### 6.var7 `var7` 5.铂降解-表面张力-恒定

- 作用域：`root.comp1`

| 变量 | 表达式 | 描述 |
|---|---|---|
| `y_total1` | `y_pt` |  |
| `y_total2` | `y_pt` |  |
| `y_total3` | `y_pt` |  |
| `y_total4` | `y_pt` |  |
| `y_total5` | `y_pt` |  |
| `y_total6` | `y_pt` |  |
| `y_total7` | `y_pt` |  |
| `y_total8` | `y_pt` |  |
| `y_total9` | `y_pt` |  |
| `y_total10` | `y_pt` |  |
| `y_total11` | `y_pt` |  |

## 7. 阴极尾气循环模块实态

当前模型中循环模块位于变量节点 `var64`，标签为“循环气体”。核心关系如下：

| 变量 | 当前表达式 | 描述 | 守恒含义 |
|---|---|---|---|
| `W_c_out` | `(W_c_O2_out+W_c_N2_out+W_c_H2O_out)*L_CH*W_cell` |  | 出口气相 O2/N2/H2O 通量求和后乘几何面积；当前不含液态水。 |
| `W_c_cyc` | `alpha_cyc*W_c_out` | 循环流量 | 循环流量由循环比乘出口气相流量得到。 |
| `W_c_O2_cyc` | `W_c_cyc*YO2_out` | 循环中的氧气流量 |  |
| `W_c_N2_cyc` | `W_c_cyc*YN2_out` | 循环中的氮气流量 |  |
| `W_c_v_cyc` | `W_c_cyc*YH2O_out` | 循环中的水蒸气流量 |  |
| `W_c_in_amb` | `W_c_in-W_c_cyc` | 进入电堆的流量不变，加湿空气进入的流量减少 | 总入堆流量不变时，新鲜空气流量随循环流量降低。 |
| `W_c_O2_in_amb` | `W_c_in_amb*Y_c_O2_in` | 进入的加湿空气中氧气流量 |  |
| `W_c_N2_in_amb` | `W_c_in_amb*Y_c_N2_in` | 进入的加湿空气中氮气流量 |  |
| `W_c_v_in_amb` | `W_c_in_amb*Y_c_v_in` | 进入的加湿空气中水蒸气流量 |  |
| `Y_c_O2_in_total` | `(W_c_O2_cyc+W_c_O2_in_amb)/W_c_in` | 带循环的电堆入口氧气质量分数 | 新鲜空气与循环气按质量守恒混合后的入口质量分数。 |
| `Y_c_N2_in_total` | `(W_c_N2_cyc+W_c_N2_in_amb)/W_c_in` | 带循环的电堆入口氮气质量分数 | 新鲜空气与循环气按质量守恒混合后的入口质量分数。 |
| `Y_c_v_in_total` | `(W_c_v_cyc+W_c_v_in_amb)/W_c_in` | 带循环的电堆入口水蒸气质量分数 | 新鲜空气与循环气按质量守恒混合后的入口质量分数。 |
| `W_c_O2_in_total` | `W_c_in*Y_c_O2_in_total` | 带循环的电堆入口氧气流量 |  |
| `W_c_N2_in_total` | `W_c_in*Y_c_N2_in_total` | 带循环的电堆入口氮气流量 |  |
| `W_c_v_in_total` | `W_c_in*Y_c_v_in_total` | 带循环的电堆入口水蒸气流量 |  |
| `x_c_O2_in_total` | `Y_c_O2_in_total/M_O2/(Y_c_O2_in_total/M_O2+Y_c_N2_in_total/M_N2+Y_c_v_in_total/M_H2O)` | 带循环的电堆入口氧气摩尔分数 | 混合质量分数转换为氢燃料电池氧气相入口摩尔分数。 |
| `x_c_N2_in_total` | `Y_c_N2_in_total/M_N2/(Y_c_O2_in_total/M_O2+Y_c_N2_in_total/M_N2+Y_c_v_in_total/M_H2O)` | 带循环的电堆入口氮气摩尔分数 | 混合质量分数转换为氢燃料电池氧气相入口摩尔分数。 |
| `x_c_v_in_total` | `Y_c_v_in_total/M_H2O/(Y_c_O2_in_total/M_O2+Y_c_N2_in_total/M_N2+Y_c_v_in_total/M_H2O)` | 带循环的电堆入口水蒸气摩尔分数 | 混合质量分数转换为氢燃料电池氧气相入口摩尔分数。 |

## 8. 探针与派生量

| 探针标签 | 名称 | 表达式 | 单位 | 变量名 | 方法 | 选择集 | 判断 |
|---|---|---|---|---|---|---|---|
| `var10` | 宏观端电压 | `fc.phis0_ec1` | `V` | `V_cell` | `` | `` |  |
| `dom8` | 平均膜湿度 | `fc.aw` | `1` | `RH_mem` | `integration` | `3` |  |
| `dom12` | 阴极催化层平均湿度 | `fc.aw` | `1` | `RH_cl` | `integration` | `` |  |
| `bnd6` | 阳极入口边界压力 | `fc.pA` | `kPa` | `p_a_in_sim` | `integration` | `1` |  |
| `bnd7` | 阴极入口边界压力 | `fc.pA` | `kPa` | `p_c_in_sim` | `integration` | `16` |  |
| `bnd12` | 阴极入口气体湿度 | `fc.aw` | `1` | `RH_c_cyc_in` | `integration` | `16` |  |
| `dom10` | sigmal_mem | `fc.sigmal_iso` | `S/m` | `dom10` | `integration` | `3` |  |
| `bnd15` | 阴极出口气体湿度 | `fc.aw` | `1` | `bnd15` | `integration` | `9` |  |
| `bnd14` | 实时氧气化学计量比 | `fc.tfluxMagO2*W_cell*L_CH/W_c_O2_reacted` | `1` | `lam_c_cyc` | `integration` | `16` |  |
| `bnd16` | 实时氢气化学计量比 | `fc.tfluxMagH2*W_cell*L_CH/W_a_H2_reacted` | `1` | `lam_a_cyc` | `integration` | `1` |  |
| `dom13` | 阴极催化层氧气分压-铂带计算 | `fc.pO2` | `kPa` | `P_O2_cl` | `integration` | `` |  |
| `dom14` | 阳极催化层氢气分压-铂带计算 | `fc.pH2` | `kPa` | `P_H2_cl` | `integration` | `` |  |
| `dom15` | 燃料电池阴极电势 | `fc.phis` | `V` | `phis_ca_cl` | `integration` | `` |  |
| `bnd2` | 出口氧气分数 | `fc.tfluxMagO2/(fc.tfluxMagO2+fc.tfluxMagN2+fc.tfluxMagH2O)` | `1` | `YO2_out` | `integration` | `9` |  |
| `bnd3` | 出口氮气分数 | `fc.tfluxMagN2/(fc.tfluxMagO2+fc.tfluxMagN2+fc.tfluxMagH2O)` | `1` | `YN2_out` | `integration` | `9` |  |
| `bnd4` | 出口水蒸气分数 | `fc.tfluxMagH2O/(fc.tfluxMagO2+fc.tfluxMagN2+fc.tfluxMagH2O)` | `1` | `YH2O_out` | `integration` | `9` |  |
| `bnd9` | 氧气出口通量 | `fc.tfluxMagO2` | `kg/(m^2*s)` | `W_c_O2_out` | `integration` | `9` | HFC 内置气体组分总通量大小；适合无出口回流时做气相出口流量基准。 |
| `bnd10` | 氮气出口通量 | `fc.tfluxMagN2` | `kg/(m^2*s)` | `W_c_N2_out` | `integration` | `9` | HFC 内置气体组分总通量大小；适合无出口回流时做气相出口流量基准。 |
| `bnd11` | 水蒸气出口通量 | `fc.tfluxMagH2O` | `kg/(m^2*s)` | `W_c_H2O_out` | `integration` | `9` | HFC 内置气体组分总通量大小；适合无出口回流时做气相出口流量基准。 |
| `bnd13` | 氧气入口通量 | `fc.tfluxMagO2` | `kg/(m^2*s)` | `W_c_O2_in_cyc` | `integration` | `16` | HFC 内置气体组分总通量大小；适合无出口回流时做气相出口流量基准。 |
| `dom11` | 氧气分压 | `fc.pO2` | `kPa` | `dom11` | `integration` | `4, 5` |  |
| `dom1` | 归一化ECSA | `ECSA_pt/ECSA0_pt` | `1` | `dom1` | `integration` | `` |  |
| `dom2` | 归一化铂载量 | `m_pt_t/m_pt` | `1` | `dom2` | `integration` | `` |  |

## 9. 组件耦合算子

| 算子标签 | 名称 | 类型 | 选择集 |
|---|---|---|---|
| `builder_integrate11` | 积分 | `Integration` | `1, 5` |
| `builder_average1` | 平均值 | `Average` | `1, 5` |
| `builder_max1` | 最大算子 | `Maximum` | `1, 5` |
| `builder_integrate12` | 对特征选择积分 | `Integration` | `1` |
| `builder_average2` | 特征选择的平均值 | `Average` | `1` |
| `builder_min1` | 特征选择的最小值 | `Minimum` | `1` |
| `builder_integrate13` | 对特征选择积分 | `Integration` | `16` |
| `builder_average3` | 特征选择的平均值 | `Average` | `16` |
| `builder_min2` | 特征选择的最小值 | `Minimum` | `16` |
| `builder_integrate14` | 对特征选择积分 | `Integration` | `12` |
| `builder_average4` | 特征选择的平均值 | `Average` | `12` |
| `builder_min3` | 特征选择的最小值 | `Minimum` | `12` |
| `builder_integrate15` | 对特征选择积分 | `Integration` | `9` |
| `builder_average5` | 特征选择的平均值 | `Average` | `9` |
| `builder_min4` | 特征选择的最小值 | `Minimum` | `9` |
| `builder_integrate18` | 积分 | `Integration` | `10` |
| `builder_integrate19` | 对特征选择积分 | `Integration` | `1, 16` |
| `builder_integrate20` | 对特征选择积分 | `Integration` | `9, 12` |
| `builder_integrate21` | 对特征选择积分 | `Integration` | `6, 8` |

## 10. 当前本体判断

- 当前模型不是手写 PDE 模型，而是由 `HydrogenFuelCell + LaminarFlow + PorousMediaFlowDarcy + PhaseTransportFreePorous` 四个接口及三个多物理场耦合节点组成。
- 阴极尾气循环不是 COMSOL 独立物理场，而是 `var64` 变量节点加出口边界探针共同构成的零维混合模块。
- 你模型中真实使用的出口通量变量是 `fc.tfluxMagO2`、`fc.tfluxMagN2`、`fc.tfluxMagH2O`，单位为 `kg/(m^2*s)`，探针变量名分别为 `W_c_O2_out`、`W_c_N2_out`、`W_c_H2O_out`。
- `W_c_out = (W_c_O2_out+W_c_N2_out+W_c_H2O_out)*L_CH*W_cell` 表明当前循环流量基于出口气相 O2/N2/H2O，不包括液态水；这与“气液分离后气相尾气回流”的简化一致。
- 出口 `fc.wO2/fc.wN2/fc.wH2O` 探针存在，但严格质量守恒混合更建议由三个出口通量反算质量分数，避免普通边界平均与通量加权不一致。
- 后续修改模型时，应先查本文件中的 Java 标签、变量节点和探针名，再决定是否改 COMSOL 模型。
