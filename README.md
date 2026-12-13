# Sheet Metal Flat Pattern & HVAC Insulation Jacketing Reference
# 钣金展开与管道保温外护放样几何手册（含 CAD/CAM R12 DXF 图层规范）

Open geometric formulas, ordinate station conventions, triangulation derivations, and CNC R12 DXF layer specifications (`CUT` / `BEND` / `ROLL` / `CENTER`) for industrial pipe insulation jacketing, HVAC ductwork, and sheet metal fabrication shops.

- **Live Web Handbook (GitHub Pages)**: https://muadibusul.github.io/sheet-metal-flat-pattern-handbook/
- **Chinese Metric Edition (士恒钣金 SheetMetal OS · 国标公制版)**: [https://sheetos.cn/](https://sheetos.cn/) · [20 种构件展开库](https://sheetos.cn/tools/) · [放样技术教程](https://sheetos.cn/guides/) · [Android & Windows 下载](https://sheetos.cn/download/)
- **North American Imperial Edition (SheetMetal OS · Fractional Inches & ASTM NPS)**: [https://sushiheng.com/](https://sushiheng.com/) · [20+ Fitting Calculators](https://sushiheng.com/tools/) · [Shop Guides](https://sushiheng.com/guides/) · [Windows & Mobile Download](https://sushiheng.com/download/)

---

## 1. CNC Laser & Plasma R12 DXF Layer Standard (`1:1` Millimeters / Inches)

To import flat patterns cleanly into fiber laser (CypCut / BySoft) and CNC plasma (Hypertherm ProNest / SheetCam) CAM software without cutting internal fold lines:

| Layer Name | DXF Color (ACI) | Line Purpose | CAM Action |
|---|---|---|---|
| `CUT` | `7` / `1` (White/Red) | Closed outer perimeter & internal cutouts (branch holes) | **Through-Cut** (with kerf compensation & lead-in/out) |
| `BEND` | `3` (Green) | Triangulation crease lines (square-to-round, box folds) | **Mark / Etch / Press-Brake Reference Only (DO NOT CUT)** |
| `ROLL` | `5` (Blue) | Cylinder / cone rolling axis & tangent boundaries | ** Etch / Shop Roll Direction Reference** |
| `CENTER` | `8` (Gray) | Quarter/center alignment marks & station tick marks | **No-Cut Reference / Marking** |

---

## 2. Core Parametric Unfolding Formulas

### 2.1 Segmented Mitered Elbow (虾米弯头 / Gore Layout)
For total bend angle $\theta$ (e.g., $90^\circ$) with $m$ full middle gores and $2$ half end-gores:
- Half-gore miter angle: $\alpha = \frac{\theta}{2(m + 1)}$
- Mean neutral radius from jacketing circumference $C$: $R = \frac{C}{2\pi}$
- Axial ordinate height at station $i \in [0, N]$ ($\varphi_i = \frac{2\pi i}{N}$):
  $$h_i = (R_b - R \cos\varphi_i)\tan\alpha$$
- Interactive reference & default station tables:
  - CN: [90° 弯头展开计算](https://sheetos.cn/tools/elbow/) · [任意角弯头展开](https://sheetos.cn/tools/arbitrary-elbow/) · [弯头展开图怎么看](https://sheetos.cn/guides/elbow-layout-reading/)
  - EN: [90° Mitered Elbow Layout](https://sushiheng.com/tools/elbow/) · [Arbitrary-Angle Elbow](https://sushiheng.com/tools/arbitrary-elbow/)

### 2.2 Square-to-Round Transition (天方地圆 · Triangulation Method)
Given bottom rectangle $A \times B$, top circle radius $r = C/(2\pi)$ at vertical height $H$ with plan offset $(e_x, e_y)$:
- True-length slant segment from corner $P_j(x_j, y_j, 0)$ to circle division node $Q_k(e_x + r\cos\theta_k, e_y + r\sin\theta_k, H)$:
  $$L_{j,k} = \sqrt{(x_{Q_k} - x_{P_j})^2 + (y_{Q_k} - y_{P_j})^2 + H^2}$$
- Chord step along round collar: $s = 2r\sin(\pi / N)$.
- Interactive reference:
  - CN: [正心天方地圆放样](https://sheetos.cn/tools/square-to-round/) · [偏心天方地圆展开](https://sheetos.cn/tools/eccentric-square-to-round/)
  - EN: [Square-to-Round Layout](https://sushiheng.com/tools/square-to-round/) · [Eccentric Square-to-Round](https://sushiheng.com/tools/eccentric-square-to-round/)

### 2.3 Pipe Tee & Lateral Saddle Intersection (三通马蹄口相贯线)
For main pipe radius $R$, branch radius $r \le R$, offset $e$, and intersection angle $\beta$:
- Radial penetration depth: $z_i = \sqrt{R^2 - (e + r\sin\varphi_i)^2}$
- Oblique axial ordinate: $y_{\text{axial}}(\varphi_i) = L_0 - \frac{r\cos\varphi_i \cos\beta + z_i}{\sin\beta}$
- Interactive reference:
  - CN: [等径/异径/偏心三通放样](https://sheetos.cn/tools/tee/) · [万能斜三通展开](https://sheetos.cn/tools/oblique-tee/) · [三通放样尺寸测量教程](https://sheetos.cn/guides/tee-inputs/)
  - EN: [Pipe Tee Saddle & Hole Layout](https://sushiheng.com/tools/tee/) · [Lateral / Oblique Tee](https://sushiheng.com/tools/oblique-tee/)

### 2.4 Concentric & Eccentric Reducers, Dome Heads & Valve Boxes
- CN: [正心/偏心大小头](https://sheetos.cn/tools/reducer/) · [三角形法偏心大小头](https://sheetos.cn/tools/eccentric-reducer/) · [橘瓣封头展开](https://sheetos.cn/tools/dome-head/) · [罐顶球缺](https://sheetos.cn/tools/dome-cap/) · [上方下圆阀门保温盒](https://sheetos.cn/tools/valve-box/) · [排盒（方桶）](https://sheetos.cn/tools/square-bucket/)
- EN: [Concentric & Eccentric Reducer](https://sushiheng.com/tools/reducer/) · [Gored Dome Head](https://sushiheng.com/tools/dome-head/) · [Removable Valve Insulation Box](https://sushiheng.com/tools/valve-box/)

---

## License
CC BY 4.0 — Free to share and cite for workshop training, CAD/CAM integration, and engineering education.
