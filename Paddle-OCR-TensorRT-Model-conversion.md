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

Running Triton on host
```
sudo docker run --rm --runtime=nvidia --shm-size=23g --ulimit memlock=-1 --ulimit stack=67108864 --name triton3 --gpus=1 --rm -p801:8000 -p8011:8001 -p8012:8002 -v/home/dsal/models3:/models nvcr.io/nvidia/tritonserver:22.12-py3 tritonserver --model-repository=/models --strict-model-config=false --log-verbose=1
```