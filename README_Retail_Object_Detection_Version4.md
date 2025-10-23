# 零售货架目标检测与计数

## 项目简介
本项目旨在实现零售货架商品的目标检测与计数。通过优化检测算法，本项目针对小目标检测、遮挡处理进行了改进，适用于零售行业智能货架管理与库存统计。

## 功能特点
- 基于 Detectron2 的目标检测实现
- 针对小目标检测与复杂遮挡场景优化
- 支持计数功能，并输出多类别统计结果

## 数据集
### 数据来源
- 自建零售货架数据集，共 2000 张图片，10 类商品，标注为 COCO 格式。

### 数据准备
1. 下载数据集并解压至 `datasets/retail/` 文件夹。
2. 确保标注文件为 COCO 格式（`instances_train.json`、`instances_val.json`）。

## 项目结构
```
.
├── configs/                 # 配置文件
├── datasets/                # 数据集文件夹
├── outputs/                 # 训练日志与模型权重
├── scripts/                 # 数据处理与推理脚本
├── notebooks/               # 实验记录与可视化
└── demo/                    # 推理演示图片/视频
```

## 环境配置
### 依赖
- Python 3.8+
- PyTorch 1.10+
- Detectron2
- Albumentations
- OpenCV

安装依赖：
```bash
pip install -r requirements.txt
```

## 快速开始
### 模型训练
1. 准备数据集并放置于 `datasets/retail/` 文件夹。
2. 运行以下命令开始训练：
   ```bash
   python train_net.py --config-file configs/retail.yaml --num-gpus 1
   ```

### 模型推理
使用训练好的模型进行推理：
```bash
python demo.py --input demo/input.jpg --output demo/output.jpg --config-file configs/retail.yaml --opts MODEL.WEIGHTS outputs/model_final.pth
```

## 实验结果
### 关键指标
| Metric           | Value       |
|-------------------|-------------|
| mAP              | 0.46        |
| FPS (Inference)  | 35 (RTX 3060) |
| Counting Error   | < 5%        |

### 可视化结果
![检测示例](demo/sample_result.jpg)

## 模型部署
1. 导出为 ONNX 模型：
   ```bash
   python export_model.py --config-file configs/retail.yaml --output onnx_model.onnx
   ```
2. 部署至云端或边缘设备，支持实时推理。

## TODO
- 增加多尺度特征融合以优化小目标检测。
- 扩展数据集以覆盖更多商品类别。