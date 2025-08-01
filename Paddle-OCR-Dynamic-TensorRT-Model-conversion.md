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

