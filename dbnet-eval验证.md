## 3. 实验结果
DBNet和DBNet++在ICDAR2015，MSRA-TD500，SCUT-CTW1500，Total-Text和MLT2017数据集上训练。另外，我们在SynthText数据集上进行了预训练，并提供预训练权重下载链接。所有训练结果如下：

<details>
   <summary>在采用图模式的ascend 910上实验结果，mindspore版本为2.3.1</summary>

   ### ICDAR2015

   <div align="center">

   | **model name** | **backbone** | **pretrained** | **cards** | **batch size** | **jit level** | **graph compile** | **ms/step** | img/s                                   | **recall** | **precision** | **f-score** | **recipe**                             | **weight**                                                                                                                                                                                                    |
   |----------------|-----------|----------------|--------------|----------------|------------|-------------------|------------|---------------|-------------|-------------|-----------------------------------------|----------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
   | DBNet          | MobileNetV3  | ImageNet       | 1         | 10             | O2| 321.15 s          | 100         | 100                                     | **76.31%(76.26%)**     | **78.27%(78.26%)**        | **77.28%(77.25%)**      | [yaml](db_mobilenetv3_icdar15.yaml)    | [ckpt](https://download.mindspore.cn/toolkits/mindocr/dbnet/dbnet_mobilenetv3-62c44539.ckpt) \| [mindir](https://download.mindspore.cn/toolkits/mindocr/dbnet/dbnet_mobilenetv3-62c44539-f14c6a13.mindir)       |
   | DBNet          | MobileNetV3  | ImageNet       | 8         | 8              | O2| 309.39 s          | 66.64       | 960                                     | 76.22%     | 77.98%        | 77.09%      | [yaml](db_mobilenetv3_icdar15_8p.yaml) | Coming soon                                                                                                                                                                                                     |
   | DBNet          | ResNet-18    | ImageNet       | 1         | 20             | O2| 75.23 s           | 185.19      | 108                                     | 80.12%     | 83.41%        | 81.73%      | [yaml](db_r18_icdar15.yaml)            | [ckpt](https://download.mindspore.cn/toolkits/mindocr/dbnet/dbnet_resnet18-0c0c4cfa.ckpt) \| [mindir](https://download.mindspore.cn/toolkits/mindocr/dbnet/dbnet_resnet18-0c0c4cfa-cf46eb8b.mindir)             |
   | DBNet          | ResNet-50    | ImageNet       | 1         | 10             | O2| 110.54 s          | 132.98      | 75.2                                    | 83.53%     | **86.62%(86.58%)**        | **85.05%(85.03%)**      | [yaml](db_r50_icdar15.yaml)            | [ckpt](https://download.mindspore.cn/toolkits/mindocr/dbnet/dbnet_resnet50-c3a4aa24.ckpt) \| [mindir](https://download.mindspore.cn/toolkits/mindocr/dbnet/dbnet_resnet50-c3a4aa24-fbf95c82.mindir)             |
   | DBNet          | ResNet-50    | ImageNet       | 8         | 10             | O2| 107.91 s          | 183.92      | 435                                     | 82.62%     | 88.54%        | 85.48%      | [yaml](db_r50_icdar15_8p.yaml)         | Coming soon                                                                                                                                                                                                     |
   |                |           |                |              |                |            |                   |             |             |                                         |                                        |
   | DBNet++        | ResNet-50    | SynthText      | 1         | 32             | O2| 184.74 s          | 409.21      | 78,.2| 86.81%(86.86%)     | 86.85%(86.86%)        | 86.86%      |  [yaml](dbpp_r50_icdar15_910.yaml)     | [ckpt](https://download.mindspore.cn/toolkits/mindocr/dbnet/dbnetpp_resnet50_910-35dc71f2.ckpt) \| [mindir](https://download.mindspore.cn/toolkits/mindocr/dbnet/dbnetpp_resnet50_910-35dc71f2-e61a9c37.mindir) |
   </div>

   > 链接中模型DBNet的MindIR导出时的输入Shape为`(1,3,736,1280)`，模型DBNet++的MindIR导出时的输入Shape为`(1,3,1152,2048)`。
   ### MSRA-TD500

   <div align="center">

   | **model name** | **backbone** | **pretrained** | **cards** | **batch size** | **jit level** | **graph compile** | **ms/step** | **img/s**   | **recall** | **precision** | **f-score** | **recipe**                | **weight**                                                                                      |
   |----------------|---------|----------------|--------------|----------------|-------------|-------------------|-------------|-------------|------------|-------------|------------------|---------------------------|-------------------------------------------------------------------------------------------------|
   | DBNet          | ResNet-18    | SynthText      | 1       | 20             | O2| 76.18 s           | 163.34      | 121.7       | 79.90%     | **88.07%(86.92%)**        | **83.78%(83.26%)**      | [yaml](db_r18_td500.yaml) | [ckpt](https://download.mindspore.cn/toolkits/mindocr/dbnet/dbnet_resnet18_td500-b5abff68.ckpt) |
   | DBNet          | ResNet-50    | SynthText      | 1       | 20             | O2| 108.45 s          | 280.90      | 71.2|  **84.02%(83.33%)**    | **87.48%(86.15%)**     | **85.71%(84.72%)**      | [yaml](db_r50_td500.yaml) | [ckpt](https://download.mindspore.cn/toolkits/mindocr/dbnet/dbnet_resnet50_td500-0d12b5e8.ckpt) |
   </div>

   > MSRA-TD500数据集有300训练集图片和200测试集图片，参考论文[Real-time Scene Text Detection with Differentiable Binarization](https://arxiv.org/abs/1911.08947)，我们训练此权重额外使用了来自HUST-TR400数据集的400训练集图片。可以在此下载全部[数据集](https://paddleocr.bj.bcebos.com/dataset/TD_TR.tar)用于训练。
   ### SCUT-CTW1500

   <div align="center">

   | **model name** | **backbone** | **pretrained** | **cards** | **batch size** | **jit level** | **graph compile** | **ms/step** | **img/s**   | **recall** | **precision** | **f-score** | **recipe**                  | **weight**                                                                                        |
   |----------------|---------|----------------|--------------|----------------|------------|-------------------|------------|-------------|------------|-------------|-------------|-----------------------------|---------------------------------------------------------------------------------------------------|
   | DBNet          | ResNet-18    | SynthText      | 1       | 20             | O2| 73.18 s           | 163.80      | 122.1       | **85.68%(85.62%)**     | 85.33%(85.41%)        | 85.50%(85.52%)      | [yaml](db_r18_ctw1500.yaml) | [ckpt](https://download.mindspore.cn/toolkits/mindocr/dbnet/dbnet_resnet18_ctw1500-0864b040.ckpt) |
   | DBNet          | ResNet-50    | SynthText      | 1       | 20             | O2| 110.34 s          | 180.11      | 71.4|  87.83%    | **84.71%(84.04%)**     | **86.25%(85.89%)**      | [yaml](db_r50_ctw1500.yaml) | [ckpt](https://download.mindspore.cn/toolkits/mindocr/dbnet/dbnet_resnet50_ctw1500-f637e3d3.ckpt) |
   </div>

   ### Total-Text

   <div align="center">

   | **model name** | **backbone** | **pretrained** | **cards** | **batch size** | **jit level** | **graph compile** | **ms/step** | **img/s**   | **recall** | **precision** | **f-score** | **recipe**                    | **weight**                                                                                          |
   |----------------|---------|----------------|--------------|----------------|------------|-------------------|------------|-------------|------------|-------------|-------------|-------------------------------|-----------------------------------------------------------------------------------------------------|
   | DBNet          | ResNet-18    | SynthText      | 1       | 20             | O2| 77.78 s           | 206.40      | 96.9        | **83.66%(83.21%)**     | **87.61%(86.97%)**        | **85.59%(85.05%)**      | [yaml](db_r18_totaltext.yaml) | [ckpt](https://download.mindspore.cn/toolkits/mindocr/dbnet/dbnet_resnet18_totaltext-fb456ff4.ckpt) |
   | DBNet          | ResNet-50    | SynthText      | 1       | 20             | O2| 109.15 s          | 289.44      | 69.1|  **84.79%(84.65%)**    | 87.07%(87.33%)     | 85.91%(85.97%)      | [yaml](db_r50_totaltext.yaml) | [ckpt](https://download.mindspore.cn/toolkits/mindocr/dbnet/dbnet_resnet50_totaltext-76d6f421.ckpt) |
   </div>

   ### MLT2017

   <div align="center">

   | **model name** | **backbone** | **pretrained** | **cards** | **batch size** | **jit level** | **graph compile** | **ms/step** | **img/s**    | **recall** | **precision** | **f-score** | **recipe**                  | **weight**                                                                                        |
   |----------------|---------|----------------|--------------|----------------|------------|-------------------|------------|--------------|------------|-------------|-------------|-----------------------------|---------------------------------------------------------------------------------------------------|
   | DBNet          | ResNet-18    | SynthText      | 8       | 20             | O2| 73.76 s           | 464.00      | 344.8        | **73.62%(73.54%)**     | **83.93%(83.91%)**        | **78.44%(78.38%)**      | [yaml](db_r18_mlt2017.yaml) | [ckpt](https://download.mindspore.cn/toolkits/mindocr/dbnet/dbnet_resnet18_mlt2017-5af33809.ckpt) |
   | DBNet          | ResNet-50    | SynthText      | 8       | 20             | O2| 105.12 s          | 523.60      | 305.6|  76.04%(76.11%)    | **84.51%(84.48%)**     | 80.05%(80.08%)      | [yaml](db_r50_mlt2017.yaml) | [ckpt](https://download.mindspore.cn/toolkits/mindocr/dbnet/dbnet_resnet50_mlt2017-3bd6e569.ckpt) |
   </div>

   ### SynthText

   <div align="center">

   | **model name** | **backbone** | **pretrained** | **cards** | **batch size** | **jit level** | **graph compile** | **ms/step** | **img/s**  | **train loss** | **recipe**                    | **weight**                                                                                          |
   |----------------|---------|----------------|--------------|----------------|----------------|-------------------|----------------|------------|----------------|-------------------------------|-----------------------------------------------------------------------------------------------------|
   | DBNet          | ResNet-18    | ImageNet       | 1       | 16             | O2| 78.46 s           | 131.83      | 121.37     | 2.41           | [yaml](db_r18_synthtext.yaml) | [ckpt](https://download.mindspore.cn/toolkits/mindocr/dbnet/dbnet_resnet18_synthtext-251ef3dd.ckpt) |
   | DBNet          | ResNet-50    | ImageNet       | 1       | 16             | O2| 108.93 s          | 195.07      | 82.02|  2.25          | [yaml](db_r50_synthtext.yaml) | [ckpt](https://download.mindspore.cn/toolkits/mindocr/dbnet/dbnet_resnet50_synthtext-40655acb.ckpt) |
   </div>

</details>

<details>
   <summary>在采用图模式的ascend 910*上实验结果，mindspore版本为2.3.1</summary>

   ### ICDAR2015

   <div align="center">

   | **model name** | **backbone** | **pretrained** | **cards** | **batch size** | **jit level** | **graph compile** | **ms/step** | **img/s** | **recall** | **precision** | **f-score** | **recipe**                             | **weight**                                                                                                 |
   |----------------|-------|----------------|--------------|----------------|------------|-------------------|------------|-----------|------------|-------------|-------------|----------------------------------------|------------------------------------------------------------------------------------------------------------|
   | DBNet          | MobileNetV3  | ImageNet       | 1     | 10             | O2| 403.87 s          | 65.69       | 152.23    | 74.68%(74.72%)     | 79.38%(79.43%)        | 76.95%(77.00%)      | [yaml](db_mobilenetv3_icdar15.yaml)    | [ckpt](https://download-mindspore.osinfra.cn/toolkits/mindocr/dbnet/dbnet_mobilenetv3-e72f9b8b-910v2.ckpt) |
   | DBNet          | MobileNetV3  | ImageNet       | 8     | 8              | O2| 405.35 s          | 54.46       | 1175.12   | 76.27%(76.31%)     | **76.06%(75.12%)**     | **76.17%(75.71%)**      | [yaml](db_mobilenetv3_icdar15_8p.yaml) | [ckpt](https://download-mindspore.osinfra.cn/toolkits/mindocr/dbnet/dbnet_mobilenetv3-7e89e1df-910v2.ckpt) |
   | DBNet          | ResNet-50    | ImageNet       | 1     | 10             | O2| 147.81 s          | 155.62      | 64.25     | 84.50%     | 85.36%     | 84.93%      | [yaml](db_r50_icdar15.yaml)            | [ckpt](https://download-mindspore.osinfra.cn/toolkits/mindocr/dbnet/dbnet_resnet50-48153c3b-910v2.ckpt)    |
   | DBNet          | ResNet-50    | ImageNet       | 8     | 10             | O2| 151.23 s          | 159.22      | 502.4     |  81.15%(81.80%)    | **87.63%(85.38%)**     | **84.26%(83.55%)**      | [yaml](db_r50_icdar15_8p.yaml)         | [ckpt](https://download-mindspore.osinfra.cn/toolkits/mindocr/dbnet/dbnet_resnet50-e10bad35-910v2.ckpt)    |

   </div>
</details>
#### 注释：
- DBNet的训练时长受数据处理部分和不同运行环境的影响非常大。