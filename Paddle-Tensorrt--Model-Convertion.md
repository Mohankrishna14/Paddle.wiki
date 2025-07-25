
Step :- 1
Pull the Image to ur System 
```
 sudo docker pull deepsightailabs/rpi_image:paddlefr_tensorrt_conversion_0.1
```

Step :- 2
Run the container 
```
docker run -dit --gpus all --name tensorrt_container2 --network host deepsightailabs/rpi_image:paddlefr_tensorrt_conversion_0.1
```
TO rum a new Container
```
sudo docker run -dit --gpus all   --name tensorrt_container2   --network host   nvcr.io/nvidia/tensorrt:22.12-py3
```

Step :- 3

```
 docker exec -it tensorrt_container2 bash
```

Step :- 4

Conversion Command from .onnx (Opt13 Model only) to .plan
```
polygraphy run opt13\&opt16/facerec_onnx_model_opt13/inference.onnx   --trt   --trt-min-shapes x:[1,3,112,112]   --trt-opt-shapes x:[1,3,112,112]   --trt-max-shapes x:[1,3,112,112]   --save-engine inference.plan
```

Step :- 5
Validation command for checking model is in correct format or not 
```
trtexec --loadEngine=inference.plan --verbose
```
<img width="1330" height="146" alt="image" src="https://github.com/user-attachments/assets/d2dcc5f2-93bd-4ada-ad3a-f86115efc2ce" />


Step :- 6
Inferencing Command 
```
python tensorrt_triton_inference.py --url localhost:8011   --model_name model1   --image1 images_fr/vipin.jpg   --image2 images_fr/ashwani.jpg
```
<img width="1578" height="62" alt="image" src="https://github.com/user-attachments/assets/4f601dc6-37bb-4d23-8432-e3b0b2d83006" />


Step :- 7
Running Tensorrt Container

```
 sudo docker run --rm --runtime=nvidia --shm-size=23g --ulimit memlock=-1 --ulimit stack=67108864 --name triton --gpus=1 --rm -p801:8000 -p8011:8001 -p8012:8002 -v/home/dsal/models2:/models nvcr.io/nvidia/tritonserver:22.12-py3 tritonserver --model-repository=/models --strict-model-config=false --log-verbose=1
```

<img width="341" height="140" alt="image" src="https://github.com/user-attachments/assets/dbbe26bf-269b-4e73-87d7-e4bca6eb0dc8" />
