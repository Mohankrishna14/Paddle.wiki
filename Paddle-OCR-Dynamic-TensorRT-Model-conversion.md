Main Step Convert your Paddle model with OPT 13 version
```
paddlex --paddle2onnx --paddle_model_dir inference/ --onnx_model_dir paddle_ocr.onnx --opset_version 13
```

Step:- 1  For Rec Model 

```
trtexec --onnx=Ocr_opt/rec_paddle_ocr_onnx_opt13/inference.onnx  --saveEngine=krishna/rec_model_dynamic.plan  --minShapes=x:1x3x48x32  --optShapes=x:1x3x48x320   --maxShapes=x:1x3x48x2048
```
For Det Model 
```
trtexec --onnx=Ocr_opt/det_paddle_ocr_onnx_opt13/inference.onnx  --saveEngine=det_model_dynamic.plan  --minShapes=x:1x3x320x320  --optShapes=x:1x3x640x640  --maxShapes=x:1x3x960x960  --fp16
```


Reference repo 

```
https://github.com/jahongir7174/PaddleOCR-onnx/blob/master/main.py
```

Inferencing Command for Rec_model

```
python rec_host_infer.py --url localhost:8021   --model_name model1   --image_path alpr.png
```
<img width="1230" height="59" alt="image" src="https://github.com/user-attachments/assets/8e72c646-ca8a-42b9-bf87-bee28cfac01d" />


Inferencing Command for Det_model

```
python det_host_infer.py --url localhost:8021   --model_name model2   --image_path alpr.png 
```

<img width="1234" height="109" alt="image" src="https://github.com/user-attachments/assets/2e3b7fea-956e-4083-9aa8-5574d83d690d" />
