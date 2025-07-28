Step:-1
```
sudo docker run -dit --gpus all   --name tensorrt_Ocr_container   --network host   nvcr.io/nvidia/tensorrt:22.12-py3
```

Step:-2
```
docker exec -it tensorrt_Ocr_container bash 
```
Conversion of .onnx to .plan for (Det model)

Step:-3
```

```

Step:-4
```
trtexec --loadEngine=inference.plan --verbose
```

Step:-5

Conversion of .onnx to .plan for (Rec Model)

```

```