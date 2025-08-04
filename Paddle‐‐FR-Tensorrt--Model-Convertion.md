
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


Inferencing Script

```
#!/usr/bin/env python3

"""
Compute cosine similarity between two face images using a TensorRT model
served via Triton Inference Server using gRPC protocol.

Usage:
    python triton_grpc_face_similarity.py \
        --url localhost:8001 \
        --model_name facerec_trt \
        --image1 path/to/image1.jpg \
        --image2 path/to/image2.jpg
"""

import argparse
import numpy as np
import cv2
import tritonclient.grpc as grpcclient
from tritonclient.grpc import InferInput, InferRequestedOutput


def preprocess(image_path):
    img = cv2.imread(image_path)
    if img is None:
        raise ValueError(f"Cannot read image: {image_path}")
    img = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
    img = cv2.resize(img, (112, 112))
    img = img.astype(np.float32) / 255.0
    img = img.transpose(2, 0, 1)  # [C, H, W]
    img = np.expand_dims(img, axis=0)  # [1, C, H, W]
    return img


def l2_normalize(vec):
    norm = np.linalg.norm(vec)
    return vec if norm == 0 else vec / norm


def cosine_similarity(a, b):
    return float(np.dot(a, b))


def get_embedding(client, model_name, input_name, output_name, image_np):
    infer_input = InferInput(input_name, image_np.shape, "FP32")
    infer_input.set_data_from_numpy(image_np)

    infer_output = InferRequestedOutput(output_name)

    response = client.infer(
        model_name=model_name,
        inputs=[infer_input],
        outputs=[infer_output]
    )

    embedding = response.as_numpy(output_name)[0]
    return embedding


def main():
    parser = argparse.ArgumentParser(description="Face similarity via Triton gRPC")
    parser.add_argument("--url", type=str, default="localhost:8001", help="Triton gRPC server URL")
    parser.add_argument("--model_name", type=str, default="facerec_trt", help="Model name")
    parser.add_argument("--image1", type=str, required=True)
    parser.add_argument("--image2", type=str, required=True)
    args = parser.parse_args()

    # Connect to Triton
    client = grpcclient.InferenceServerClient(url=args.url)

    # Get model metadata
    metadata = client.get_model_metadata(model_name=args.model_name)
    input_name = metadata.inputs[0].name
    output_name = metadata.outputs[0].name

    # Preprocess images
    img1 = preprocess(args.image1)
    img2 = preprocess(args.image2)

    # Run inference
    emb1 = get_embedding(client, args.model_name, input_name, output_name, img1)
    emb2 = get_embedding(client, args.model_name, input_name, output_name, img2)

    # Normalize
    emb1 = l2_normalize(emb1)
    emb2 = l2_normalize(emb2)

    # Cosine similarity
    sim = cosine_similarity(emb1, emb2)
    print(f"   ^|^e Cosine similarity: {sim:.4f}")


if __name__ == "__main__":
    main()


```
