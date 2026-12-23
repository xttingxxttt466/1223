YHCN 化學感測器數據分析報告
================
吳馬修（Mathew Willie Wurbe）｜指導教授：王志銘
中華民國 114 年 7 月

- [1. 研究目的](#1-研究目的)
- [2. 分析流程](#2-分析流程)
- [3. 示範資料（Excel 工作表對照表）](#3-示範資料excel-工作表對照表)
- [4. R 程式碼與分析輸出](#4-r-程式碼與分析輸出)
  - [4.1 表 1 與表 2 輸出](#41-表-1-與表-2-輸出)
  - [4.2 圖 2–5（基礎光譜與溶劑環境）](#42-圖-25基礎光譜與溶劑環境)
  - [4.3 圖 6–11（陰離子篩選與 CN⁻
    滴定）](#43-圖-611陰離子篩選與-cn-滴定)
  - [4.4 圖
    15–20（離子競爭光譜與長條圖）](#44-圖-1520離子競爭光譜與長條圖)
  - [4.5 圖 21（線性回歸與 LOD 計算）](#45-圖-21線性回歸與-lod-計算)
  - [4.6 圖 22（pH 依賴性）](#46-圖-22ph-依賴性)
  - [4.7 附錄（AIE 研究與時間依賴性）](#47-附錄aie-研究與時間依賴性)

> **使用說明與數據聲明**：本報告配合模擬數據檔
> `YHCN_47_Subplots_Simulated_Data.xlsx`
> 使用。所有光譜與點位數值皆為依據論文趨勢重建之模擬數據，僅供 R
> 語言繪圖、線性回歸與報告流程練習使用，請勿當作真實實驗結果發表。

# 1. 研究目的

本報告示範如何使用 R 語言讀取多工作表 Excel
數據檔（`YHCN_47_Subplots_Simulated_Data.xlsx`），進行三種氰化物（\$
ext{CN}^-\$）化學劑量感測器 **YHCN（1–3）**
之光譜資料整理、線性回歸計算偵測極限（LOD）與完整視覺化。

# 2. 分析流程

1.  載入 `knitr`、`readxl`、`dplyr` 並指定
    `C:/Users/justi/Desktop/分子生物學/期末報告/YHCN_47_Subplots_Simulated_Data.xlsx`。
2.  讀取 `Table1_Materials` 與 `Table2_Instruments` 輸出表格。
3.  每個圖表各自放在獨立區塊（chunk），先執行一次 `setup`
    後，按哪個區塊的 Run 就會單獨出現那一張圖，並附完整顏色圖例。
4.  使用 `lm()` 計算 LOD 並輸出摘要表與校正曲線。

# 3. 示範資料（Excel 工作表對照表）

| Excel 工作表名稱 | 對應圖表內容 | R 輸出類型 |
|:---|:---|:---|
| `Table1_Materials` / `Table2_Instruments` | 表 1 材料列表、表 2 儀器列表 | 表格輸出 |
| `Fig2a_UV` ~ `App9b_Time_FL` | 光譜圖、長條圖、LOD 回歸圖、pH 圖與時間圖 | 圖表輸出 |

# 4. R 程式碼與分析輸出

## 4.1 表 1 與表 2 輸出

``` r
t1 <- read_excel(data_file, sheet = "Table1_Materials")
kable(t1, caption = "表 1　材料列表")
```

| Experiment                  | Materials                | Brand                 |
|:----------------------------|:-------------------------|:----------------------|
| Absorbance and Fluorescence | YHCN (1-3)               | Prof. Y.J Chang’s lab |
| Anions                      | Acetate (CH3COO-)        | Sigma-Aldrich         |
| NA                          | Bromide (Br-)            | Sigma-Aldrich         |
| NA                          | Chloride (Cl-)           | Sigma-Aldrich         |
| NA                          | Perchlorate (ClO4-)      | Sigma-Aldrich         |
| NA                          | Cyanide (CN-)            | Sigma-Aldrich         |
| NA                          | Floride (F-)             | Sigma-Aldrich         |
| NA                          | Iodide (I-)              | Sigma-Aldrich         |
| NA                          | Hydrogen sulfate (HSO4-) | Sigma-Aldrich         |
| NA                          | Nitrate (NO3-)           | Sigma-Aldrich         |
| NA                          | Phosphate (PO43-)        | Sigma-Aldrich         |
| NA                          | Sulphate (SO42-)         | Sigma-Aldrich         |

表 1　材料列表

``` r
t2 <- read_excel(data_file, sheet = "Table2_Instruments")
kable(t2, caption = "表 2　儀器列表")
```

| Category                  | Instrument                      |
|:--------------------------|:--------------------------------|
| UV-vis spectrometer       | Thermo Scientific Evolution 220 |
| Fluorescence spectrometer | Hitachi F-7000                  |
| Centrifuge                | Kubota 5910                     |
| pH meter                  | Eutech Instruments pH 510       |
| Thermal bath              | Firstek Scientific              |
| Vortex mixture            | Scientific Industries           |

表 2　儀器列表

## 4.2 圖 2–5（基礎光譜與溶劑環境）

``` r
plot_mat("Fig2a_UV", "圖 2a：YHCN (1-3) 吸收光譜", "Absorbance")
```

<img src="YHCN_RMarkdown_Template-v5_files/figure-gfm/fig2a-uv-1.png" alt="" style="display: block; margin: auto;" />

``` r
plot_mat("Fig2b_FL", "圖 2b：YHCN (1-3) 螢光光譜", "Fluorescence Intensity (a.u.)")
```

<img src="YHCN_RMarkdown_Template-v5_files/figure-gfm/fig2b-fl-1.png" alt="" style="display: block; margin: auto;" />

``` r
plot_mat("Fig3a_UV", "圖 3a：YHCN-1 + CN- 不同水含量吸收光譜", "Absorbance")
```

<img src="YHCN_RMarkdown_Template-v5_files/figure-gfm/fig3a-uv-1.png" alt="" style="display: block; margin: auto;" />

``` r
plot_mat("Fig3b_FL", "圖 3b：YHCN-1 + CN- 不同水含量螢光光譜", "Fluorescence Intensity (a.u.)")
```

<img src="YHCN_RMarkdown_Template-v5_files/figure-gfm/fig3b-fl-1.png" alt="" style="display: block; margin: auto;" />

``` r
plot_mat("Fig4a_UV", "圖 4a：YHCN-2 + CN- 不同水含量吸收光譜", "Absorbance")
```

<img src="YHCN_RMarkdown_Template-v5_files/figure-gfm/fig4a-uv-1.png" alt="" style="display: block; margin: auto;" />

``` r
plot_mat("Fig4b_FL", "圖 4b：YHCN-2 + CN- 不同水含量螢光光譜", "Fluorescence Intensity (a.u.)")
```

<img src="YHCN_RMarkdown_Template-v5_files/figure-gfm/fig4b-fl-1.png" alt="" style="display: block; margin: auto;" />

``` r
plot_mat("Fig5a_UV", "圖 5a：YHCN-3 + CN- 不同水含量吸收光譜", "Absorbance")
```

<img src="YHCN_RMarkdown_Template-v5_files/figure-gfm/fig5a-uv-1.png" alt="" style="display: block; margin: auto;" />

``` r
plot_mat("Fig5b_FL", "圖 5b：YHCN-3 + CN- 不同水含量螢光光譜", "Fluorescence Intensity (a.u.)")
```

<img src="YHCN_RMarkdown_Template-v5_files/figure-gfm/fig5b-fl-1.png" alt="" style="display: block; margin: auto;" />

## 4.3 圖 6–11（陰離子篩選與 CN⁻ 滴定）

``` r
plot_mat("Fig6a_UV", "圖 6a：YHCN-1 陰離子篩選吸收光譜", "Absorbance")
```

<img src="YHCN_RMarkdown_Template-v5_files/figure-gfm/fig6a-uv-1.png" alt="" style="display: block; margin: auto;" />

``` r
plot_mat("Fig6b_FL", "圖 6b：YHCN-1 陰離子篩選螢光光譜", "Fluorescence Intensity (a.u.)")
```

<img src="YHCN_RMarkdown_Template-v5_files/figure-gfm/fig6b-fl-1.png" alt="" style="display: block; margin: auto;" />

``` r
plot_mat("Fig7a_UV", "圖 7a：YHCN-2 陰離子篩選吸收光譜", "Absorbance")
```

<img src="YHCN_RMarkdown_Template-v5_files/figure-gfm/fig7a-uv-1.png" alt="" style="display: block; margin: auto;" />

``` r
plot_mat("Fig7b_FL", "圖 7b：YHCN-2 陰離子篩選螢光光譜", "Fluorescence Intensity (a.u.)")
```

<img src="YHCN_RMarkdown_Template-v5_files/figure-gfm/fig7b-fl-1.png" alt="" style="display: block; margin: auto;" />

``` r
plot_mat("Fig8a_UV", "圖 8a：YHCN-3 陰離子篩選吸收光譜", "Absorbance")
```

<img src="YHCN_RMarkdown_Template-v5_files/figure-gfm/fig8a-uv-1.png" alt="" style="display: block; margin: auto;" />

``` r
plot_mat("Fig8b_FL", "圖 8b：YHCN-3 陰離子篩選螢光光譜", "Fluorescence Intensity (a.u.)")
```

<img src="YHCN_RMarkdown_Template-v5_files/figure-gfm/fig8b-fl-1.png" alt="" style="display: block; margin: auto;" />

``` r
plot_mat("Fig9a_UV", "圖 9a：YHCN-1 CN- 滴定吸收光譜", "Absorbance")
```

<img src="YHCN_RMarkdown_Template-v5_files/figure-gfm/fig9a-uv-1.png" alt="" style="display: block; margin: auto;" />

``` r
plot_mat("Fig9b_FL", "圖 9b：YHCN-1 CN- 滴定螢光光譜", "Fluorescence Intensity (a.u.)")
```

<img src="YHCN_RMarkdown_Template-v5_files/figure-gfm/fig9b-fl-1.png" alt="" style="display: block; margin: auto;" />

``` r
plot_mat("Fig10a_UV", "圖 10a：YHCN-2 CN- 滴定吸收光譜", "Absorbance")
```

<img src="YHCN_RMarkdown_Template-v5_files/figure-gfm/fig10a-uv-1.png" alt="" style="display: block; margin: auto;" />

``` r
plot_mat("Fig10b_FL", "圖 10b：YHCN-2 CN- 滴定螢光光譜", "Fluorescence Intensity (a.u.)")
```

<img src="YHCN_RMarkdown_Template-v5_files/figure-gfm/fig10b-fl-1.png" alt="" style="display: block; margin: auto;" />

``` r
plot_mat("Fig11a_UV", "圖 11a：YHCN-3 CN- 滴定吸收光譜", "Absorbance")
```

<img src="YHCN_RMarkdown_Template-v5_files/figure-gfm/fig11a-uv-1.png" alt="" style="display: block; margin: auto;" />

``` r
plot_mat("Fig11b_FL", "圖 11b：YHCN-3 CN- 滴定螢光光譜", "Fluorescence Intensity (a.u.)")
```

<img src="YHCN_RMarkdown_Template-v5_files/figure-gfm/fig11b-fl-1.png" alt="" style="display: block; margin: auto;" />

## 4.4 圖 15–20（離子競爭光譜與長條圖）

``` r
plot_mat("Fig15a_UV", "圖 15a：YHCN-1 離子競爭吸收光譜", "Absorbance")
```

<img src="YHCN_RMarkdown_Template-v5_files/figure-gfm/fig15a-uv-1.png" alt="" style="display: block; margin: auto;" />

``` r
plot_mat("Fig15b_FL", "圖 15b：YHCN-1 離子競爭螢光光譜", "Fluorescence Intensity (a.u.)")
```

<img src="YHCN_RMarkdown_Template-v5_files/figure-gfm/fig15b-fl-1.png" alt="" style="display: block; margin: auto;" />

``` r
plot_bar("Fig16_Bar", "圖 16：YHCN-1 離子競爭長條圖", "Fluorescence Intensity at 492 nm")
```

<img src="YHCN_RMarkdown_Template-v5_files/figure-gfm/fig16-bar-1.png" alt="" style="display: block; margin: auto;" />

``` r
plot_mat("Fig17a_UV", "圖 17a：YHCN-2 離子競爭吸收光譜", "Absorbance")
```

<img src="YHCN_RMarkdown_Template-v5_files/figure-gfm/fig17a-uv-1.png" alt="" style="display: block; margin: auto;" />

``` r
plot_mat("Fig17b_FL", "圖 17b：YHCN-2 離子競爭螢光光譜", "Fluorescence Intensity (a.u.)")
```

<img src="YHCN_RMarkdown_Template-v5_files/figure-gfm/fig17b-fl-1.png" alt="" style="display: block; margin: auto;" />

``` r
plot_bar("Fig18_Bar", "圖 18：YHCN-2 離子競爭長條圖", "Fluorescence Intensity at 462 nm")
```

<img src="YHCN_RMarkdown_Template-v5_files/figure-gfm/fig18-bar-1.png" alt="" style="display: block; margin: auto;" />

``` r
plot_mat("Fig19a_UV", "圖 19a：YHCN-3 離子競爭吸收光譜", "Absorbance")
```

<img src="YHCN_RMarkdown_Template-v5_files/figure-gfm/fig19a-uv-1.png" alt="" style="display: block; margin: auto;" />

``` r
plot_mat("Fig19b_FL", "圖 19b：YHCN-3 離子競爭螢光光譜", "Fluorescence Intensity (a.u.)")
```

<img src="YHCN_RMarkdown_Template-v5_files/figure-gfm/fig19b-fl-1.png" alt="" style="display: block; margin: auto;" />

``` r
plot_bar("Fig20_Bar", "圖 20：YHCN-3 離子競爭長條圖", "Fluorescence Intensity at 596 nm")
```

<img src="YHCN_RMarkdown_Template-v5_files/figure-gfm/fig20-bar-1.png" alt="" style="display: block; margin: auto;" />

## 4.5 圖 21（線性回歸與 LOD 計算）

``` r
calc_one <- function(sheet_name, probe_name, blank_sd) {
  df <- read_excel(data_file, sheet = sheet_name)
  x_v <- suppressWarnings(as.numeric(df[[1]]))
  y_v <- suppressWarnings(as.numeric(df[[2]]))
  m <- lm(y_v ~ x_v)
  slope <- coef(m)[2]
  data.frame(
    Probe = probe_name,
    Intercept = round(coef(m)[1], 4),
    Slope = round(slope, 4),
    R_squared = round(summary(m)$r.squared, 4),
    LOD_uM = round(3 * blank_sd / abs(slope), 3)
  )
}

lod_summary <- bind_rows(
  calc_one("Fig21a_LOD_YHCN1", "YHCN-1 (515 nm)", 0.00060),
  calc_one("Fig21b_LOD_YHCN2", "YHCN-2 (522 nm)", 0.00155),
  calc_one("Fig21c_LOD_YHCN3", "YHCN-3 (478 nm)", 0.00190)
)
kable(lod_summary, caption = "表 3　LOD 線性回歸摘要表（模擬數據）")
```

|               | Probe           | Intercept |   Slope | R_squared | LOD_uM |
|:--------------|:----------------|----------:|--------:|----------:|-------:|
| (Intercept)…1 | YHCN-1 (515 nm) |    0.3621 | -0.0339 |    0.9869 |  0.053 |
| (Intercept)…2 | YHCN-2 (522 nm) |    0.5393 | -0.0235 |    0.9733 |  0.198 |
| (Intercept)…3 | YHCN-3 (478 nm) |    0.5154 | -0.0307 |    0.9753 |  0.185 |

表 3　LOD 線性回歸摘要表（模擬數據）

``` r
plot_lod("Fig21a_LOD_YHCN1", "圖 21a：YHCN-1 LOD 校正曲線", "Absorbance (515 nm)")
```

<img src="YHCN_RMarkdown_Template-v5_files/figure-gfm/fig21a-lod-1.png" alt="" style="display: block; margin: auto;" />

``` r
plot_lod("Fig21b_LOD_YHCN2", "圖 21b：YHCN-2 LOD 校正曲線", "Absorbance (522 nm)")
```

<img src="YHCN_RMarkdown_Template-v5_files/figure-gfm/fig21b-lod-1.png" alt="" style="display: block; margin: auto;" />

``` r
plot_lod("Fig21c_LOD_YHCN3", "圖 21c：YHCN-3 LOD 校正曲線", "Absorbance (478 nm)")
```

<img src="YHCN_RMarkdown_Template-v5_files/figure-gfm/fig21c-lod-1.png" alt="" style="display: block; margin: auto;" />

## 4.6 圖 22（pH 依賴性）

``` r
plot_mat("Fig22a_pH_YHCN1", "圖 22a：YHCN-1 pH 依賴性", "Fluorescence Intensity (492 nm)", add_points = TRUE, ph_breaks = TRUE)
```

<img src="YHCN_RMarkdown_Template-v5_files/figure-gfm/fig22a-ph-1.png" alt="" style="display: block; margin: auto;" />

``` r
plot_mat("Fig22b_pH_YHCN2", "圖 22b：YHCN-2 pH 依賴性", "Fluorescence Intensity (462 nm)", add_points = TRUE, ph_breaks = TRUE)
```

<img src="YHCN_RMarkdown_Template-v5_files/figure-gfm/fig22b-ph-1.png" alt="" style="display: block; margin: auto;" />

``` r
plot_mat("Fig22c_pH_YHCN3", "圖 22c：YHCN-3 pH 依賴性", "Fluorescence Intensity (596 nm)", add_points = TRUE, ph_breaks = TRUE)
```

<img src="YHCN_RMarkdown_Template-v5_files/figure-gfm/fig22c-ph-1.png" alt="" style="display: block; margin: auto;" />

## 4.7 附錄（AIE 研究與時間依賴性）

``` r
plot_mat("App1a_AIE_UV", "附錄 1a：YHCN-1 AIE 吸收光譜", "Absorbance")
```

<img src="YHCN_RMarkdown_Template-v5_files/figure-gfm/app1a-aie-uv-1.png" alt="" style="display: block; margin: auto;" />

``` r
plot_mat("App1b_AIE_FL", "附錄 1b：YHCN-1 AIE 螢光光譜", "Fluorescence Intensity (a.u.)")
```

<img src="YHCN_RMarkdown_Template-v5_files/figure-gfm/app1b-aie-fl-1.png" alt="" style="display: block; margin: auto;" />

``` r
plot_mat("App3a_AIE_UV", "附錄 3a：YHCN-2 AIE 吸收光譜", "Absorbance")
```

<img src="YHCN_RMarkdown_Template-v5_files/figure-gfm/app3a-aie-uv-1.png" alt="" style="display: block; margin: auto;" />

``` r
plot_mat("App3b_AIE_FL", "附錄 3b：YHCN-2 AIE 螢光光譜", "Fluorescence Intensity (a.u.)")
```

<img src="YHCN_RMarkdown_Template-v5_files/figure-gfm/app3b-aie-fl-1.png" alt="" style="display: block; margin: auto;" />

``` r
plot_mat("App5a_AIE_UV", "附錄 5a：YHCN-3 AIE 吸收光譜", "Absorbance")
```

<img src="YHCN_RMarkdown_Template-v5_files/figure-gfm/app5a-aie-uv-1.png" alt="" style="display: block; margin: auto;" />

``` r
plot_mat("App5b_AIE_FL", "附錄 5b：YHCN-3 AIE 螢光光譜", "Fluorescence Intensity (a.u.)")
```

<img src="YHCN_RMarkdown_Template-v5_files/figure-gfm/app5b-aie-fl-1.png" alt="" style="display: block; margin: auto;" />

``` r
plot_mat("App7a_Time_UV", "附錄 7a：YHCN-1 時間依賴性 (吸光度)", "Absorbance (515 nm)", add_points = TRUE)
```

<img src="YHCN_RMarkdown_Template-v5_files/figure-gfm/app7a-time-uv-1.png" alt="" style="display: block; margin: auto;" />

``` r
plot_mat("App7b_Time_FL", "附錄 7b：YHCN-1 時間依賴性 (螢光)", "Fluorescence Intensity (492 nm)", add_points = TRUE)
```

<img src="YHCN_RMarkdown_Template-v5_files/figure-gfm/app7b-time-fl-1.png" alt="" style="display: block; margin: auto;" />

``` r
plot_mat("App8a_Time_UV", "附錄 8a：YHCN-2 時間依賴性 (吸光度)", "Absorbance (522 nm)", add_points = TRUE)
```

<img src="YHCN_RMarkdown_Template-v5_files/figure-gfm/app8a-time-uv-1.png" alt="" style="display: block; margin: auto;" />

``` r
plot_mat("App8b_Time_FL", "附錄 8b：YHCN-2 時間依賴性 (螢光)", "Fluorescence Intensity (465 nm)", add_points = TRUE)
```

<img src="YHCN_RMarkdown_Template-v5_files/figure-gfm/app8b-time-fl-1.png" alt="" style="display: block; margin: auto;" />

``` r
plot_mat("App9a_Time_UV", "附錄 9a：YHCN-3 時間依賴性 (吸光度)", "Absorbance (475 nm)", add_points = TRUE)
```

<img src="YHCN_RMarkdown_Template-v5_files/figure-gfm/app9a-time-uv-1.png" alt="" style="display: block; margin: auto;" />

``` r
plot_mat("App9b_Time_FL", "附錄 9b：YHCN-3 時間依賴性 (螢光)", "Fluorescence Intensity (595 nm)", add_points = TRUE)
```

<img src="YHCN_RMarkdown_Template-v5_files/figure-gfm/app9b-time-fl-1.png" alt="" style="display: block; margin: auto;" />






