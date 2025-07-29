Resshape Your .onnx Model for rec
```
python3 -m paddle2onnx.optimize --input_model krishna/rec_paddle_ocr_onnx_opt13/inference.onnx  --output_model mohan/paddle_ocr_rec.onnx --input_shape_dict "{'x':[1,3,48,320]}" 
```

Step:-1
```
sudo docker run -dit --gpus all   --name tensorrt_Ocr_container   --network host   nvcr.io/nvidia/tensorrt:22.12-py3
```

Step:-2
```
docker exec -it tensorrt_Ocr_container bash 
```
Conversion of .onnx to .plan for (Rec model)

Step:-3
```
 polygraphy run rec_ocr_reshape_opt13/paddle_ocr_rec.onnx   --trt   --input-shapes x:[1,3,48,320]   --save-engine rec_model.plan
```

Step:-4
```
trtexec --loadEngine=inference.plan --verbose
```

Step:-5

Conversion of .onnx to .plan for (Det Model)

```

```