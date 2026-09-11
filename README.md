# pet_suv_calculator

Pet SUV Calculator（PET 标准化摄取值计算器）

简要说明
- 该仓库包含一组脚本，用于从 PET DICOM 序列生成 NIfTI、计算多种类型的 SUV（例如基于体重的 SUV_BW、基于瘦体重的 SUV_LBM、基于体表面积的 SUV_BSA），以及绘制 SUV 直方图/累积分布等可视化工具。
- 目标用户：放射影像研究者、核医学/影像处理工程师和想将 PET DICOM 转换为 SUV 图像的开发者。

目录结构（仓库根目录）
- pet_suv.py            — PET DICOM 序列读取、SUV 基础计算、可视化与保存（SimpleITK 实现）
- pet_suv2.py           — DICOM -> NIfTI 转换（dicom2nifti），SUV 单一因子计算与保存（nibabel 实现）
- pet_suv_whole.py      — 计算三种 SUV（BW, LBM, BSA），生成三路 SUV 图像（nibabel）
- pet_suv_lbm.py        — 支持使用 LBM（Lean Body Mass）计算的流程封装（复用脚本模块）
- suv_hist.py           — 绘制 SUV 直方图 + CDF 并标注 SUVmax/SUVmean/SUVpeak
- multi_suv_hist.py     — 批量绘制/调用 suv_hist.plot_suv_histogram 的示例脚本
- LICENSE               — 仓库许可（请查看仓库中的 LICENSE 文件）
- README.md             — 本文档（建议替换当前仓库根 README）

快速开始（安装与依赖）
1. 推荐使用 Python 3.8+ 虚拟环境：
   python -m venv .venv
   source .venv/bin/activate  # Linux/macOS
   .venv\Scripts\activate     # Windows

2. 安装依赖（示例）：
   pip install numpy nibabel pydicom dicom2nifti SimpleITK matplotlib scipy

3. 可选（如使用某些脚本）：
   - dicom2nifti 需要 GDCM/GDCM 兼容环境（若报错请查 dicom2nifti 文档）
   - SimpleITK 用于读取 DICOM 序列并保存 NIfTI

模块与脚本说明（按用途归类）

A. DICOM -> NIfTI -> SUV（完整流程）
- pet_suv2.py
  - 功能：读取 DICOM 文件，计算 SUV 因子（基于 DICOM 中 RadiopharmaceuticalInformationSequence），将 DICOM 转换为 NIfTI 并输出 SUV NIfTI（使用 nibabel）。
  - 主要函数：
    - conv_time(time_str) -> float：将 DICOM 时间字符串 (HHMMSS.FFFFFF) 转为秒。
    - calculate_suv_factor(dcm_path) -> float：从单个 DICOM 文件读取放射药物注射剂量、注射时间、半衰期、患者体重并计算 SUV 因子（1000*weight/decay-corrected-dose）。
    - convert_pet_to_suv(pet_nii_path, suv_factor) -> out_path：把 NIfTI 图像像素值乘以 suv_factor 并保存为 SUV.nii.gz。
    - convert_pet_dicom_to_nifti(dicom_folder, output_folder) -> None：主流程，转换并计算保存。

- pet_suv.py
  - 功能：使用 SimpleITK 读取 DICOM 序列、计算 SUV，并可保存/可视化结果。包含若干默认值与不同实现的 SUV 计算函数。
  - 主要函数：
    - find_pet_series(folder) -> dict：扫描目录查找 PT 模态序列。
    - load_pet_dicom_series(folder_path, series_id) -> (image_np, info)：读取 DICOM 序列为 NumPy 数组并返回包含必要 tag 的 info 字典（如 RadionuclideTotalDose、HalfLife、PatientWeight、AcquisitionTime）。
    - calculate_suv2(image_np, info) / calculate_suv(image_np, info) -> suv_image：两种计算实现，依据读取的 info 进行衰变校正与 SUV 转换。
    - visualize_suv(suv_image) / save_suv(suv_image, save_dir)

B. 支持 LBM / 多因子计算
- pet_suv_lbm.py & pet_suv_whole.py
  - pet_suv_whole.py：实现了 calculate_suv_factors(dcm_path, height, sex) 返回三种因子 (BW, LBM, BSA)，并能为每种因子生成一张 SUV NIfTI（SUV_BW, SUV_LBM, SUV_BSA）。
  - pet_suv_lbm.py：提供以 LBM 为计算依据的完整流程封装（可配置 use_lbm、height、sex）。

C. 统计与可视化
- suv_hist.py
  - 功能：plot_suv_histogram(pet_file, roi_file=None, voxel_size_mm=2.0, peak_size_cm3=1.0, bins=100, suv_threshold=None)
  - 输出：显示直方图（bins）、CDF、标注 SUVmax/SUVmean/SUVpeak，并可高亮指定阈值区间并打印占比。
- multi_suv_hist.py
  - 功能：示例批量调用 suv_hist.plot_suv_histogram，适合对多个 SUV 文件绘图。

接口与输入输出约定（重要）
- 读取 DICOM 时依赖的 DICOM 标签（脚本中常用）：
  - RadiopharmaceuticalInformationSequence[0].RadionuclideTotalDose
  - RadiopharmaceuticalInformationSequence[0].RadiopharmaceuticalStartTime
  - RadiopharmaceuticalInformationSequence[0].RadionuclideHalfLife
  - AcquisitionTime 或 SeriesTime
  - PatientWeight
- 时间字符串格式：HHMMSS（或 HHMMSS.FFFFFF），脚本中有 conv_time/time_to_seconds 的转换实现 — 请确保 DICOM 中 tag 格式/时区与医院系统一致。
- 输出 NIfTI 命名示例：
  - PET.nii.gz（中间文件）
  - SUV.nii.gz 或 SUV_BW.nii.gz、SUV_LBM.nii.gz、SUV_BSA.nii.gz

使用示例（命令行）
- 将 PET DICOM 目录转换并计算单一 SUV（pet_suv2.py）：
  python pet_suv2.py
  （脚本内默认路径请改为你的 DICOM 文件夹与输出目录；或将脚本封装为命令行参数）

- 使用 pet_suv_whole.py 生成三路 SUV（需提供身高 height 参数）：
  python pet_suv_whole.py

- 绘制 SUV 直方图（suv_hist.py）：
  python suv_hist.py

示例：以 pet_suv2.py 为基础的典型流程
1. 准备 DICOM 文件夹（包含 .dcm 文件）。
2. 运行 convert_pet_dicom_to_nifti(dicom_folder, output_folder)。
3. 输出 PET.nii.gz 以及 SUV.nii.gz（或类似命名）。
4. 使用 suv_hist.plot_suv_histogram 查看 SUV 分布并标注关键指标。

注意事项与已知假设
- 本代码依赖 DICOM 标准 tag，可变医院厂商实现可能导致 tag 名称/位置差异（例如 RadiopharmaceuticalInformationSequence 可能缺失或字段命名不同），在生产环境需做更健壮的容错处理。
- 时间相关：脚本假设注射时间与扫描时间在同一日；若跨日或注射时间未知，需额外处理。
- 单位与常数：脚本使用 1000 * weight / decay_corrected_dose 计算（常见做法），但请在临床/研究环境中与标准文献或质控团队确认公式与单位。
- dicom2nifti/ SimpleITK 的 DICOM -> NIfTI 转换对方向/重定向有处理（脚本中使用 reorient/compression），但仍建议可视化检查输出方向与标注一致性。
- LBM/BSA 计算：提供 Janmahasatian（janma）与 James（james）等常见公式，注意不同公式适用范围与精度差别。

测试与示例数据
- 仓库内示例路径均为 Windows 风格（D:\\Data\\...），请替换为你的本地路径或挂载路径。
- 建议准备一组小规模示例 DICOM（非受保护数据）用来验证 pipeline。

改进建议（Todo）
- 将脚本参数化（argparse），使其支持命令行参数（输入目录、输出目录、height、sex、use_lbm、peak_size 等）。
- 增加对缺失 DICOM tag 的容错与交互式输入（例如当 RadiopharmaceuticalInformationSequence 缺失时，允许用户手动输入 dose/half-life/inject_time）。
- 添加单元测试与示例数据（小样本 DICOM 或合成 NIfTI）以便 CI 校验。
- 将绘图保存为文件（PNG/PDF）并提供批量处理模式。
- 提供 Dockerfile 或 Conda 环境文件以简化依赖安装。

许可
- 本仓库已包含 LICENSE 文件，请遵从 LICENSE 规定使用/发布。

联系方式/贡献
- 欢迎提交 issue 或 pull request；在提交前请说明数据敏感性（仅上传非受保护示例数据）。
