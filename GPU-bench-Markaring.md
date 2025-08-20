**step :-1 **
```
git clone https://github.com/triton-inference-server/server
```
<img width="873" height="141" alt="image" src="https://github.com/user-attachments/assets/6095ba2e-02bb-4a42-8e2e-d4d6dabce81c" />

**step:-2**
```
 sudo docker pull nvcr.io/nvidia/tritonserver:22.12-py3
```
<img width="794" height="109" alt="image" src="https://github.com/user-attachments/assets/4e4c6b69-26bd-4348-9826-c6518da46c59" />

**Load the models like this in the host**

<img width="344" height="142" alt="image" src="https://github.com/user-attachments/assets/1defcc48-a57c-4e6f-a487-31b1d194fc43" />

**step:-3**
```
 sudo docker run --rm --runtime=nvidia --shm-size=23g --ulimit memlock=-1 --ulimit stack=67108864 --name triton --gpus=1 --rm -p800:8000 -p8001:8001 -p8002:8002 -v/home/dsal/models2:/models nvcr.io/nvidia/tritonserver:22.12-py3 tritonserver --model-repository=/models --strict-model-config=false --log-verbose=1
```
**Run the Triton container **

**step:- 4**
```
docker run -it --rm --net=host nvcr.io/nvidia/tritonserver:22.12-py3-sdk
```
<img width="1486" height="109" alt="image" src="https://github.com/user-attachments/assets/5a57d403-c7ea-449a-9d9e-149c5513a9b8" />

```
docker exec -it dazzling_khayyam bash
```

**go inside the container and run this **

Step:-5 
```
perf_analyzer -m model1 -i grpc -u localhost:8001 -b 1 -p 5000                      
```
<img width="1325" height="480" alt="image" src="https://github.com/user-attachments/assets/3c88ef89-f436-4cb7-ad83-d15f89bc0a71" />

**change the Concurrency according to you**

Step:-6
```
perf_analyzer -m model1 -i grpc -u localhost:8001 -b 1 -p 5000 --concurrency 2    
```                  
Step:- 7
```
watch -n 1 nvidia-smi
```
