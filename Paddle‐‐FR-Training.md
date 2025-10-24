# PaddleFR Inference and Dataset Preparation and Training Guide (Final)

This guide outlines the steps to set up a PaddleOCR training container, perform inference on cropped images, create and prepare a custom dataset with the required structure, and proceed with training and model conversion.
### follow this readme for reference : [link](https://drive.google.com/file/d/19H9exaN5gE8thhhEKG6ZvIY9dZfTqPWa/view?usp=sharing)

## 1. Connect to a GPU Device
Ensure your system has a GPU and Docker is configured to use it. Verify GPU availability with:
```
nvidia-smi
```

## 2. Run the PaddleFR Training Container
Launch the PaddleOCR container with GPU support and mount the current directory to `/workspace` inside the container.

```bash
docker run --gpus all -dit   --name paddlefr_training   -p 9977:8888   deepsightailabs/rpi_image:july2025paddlefr_train_0.1  bash
```

Enter the container:
```bash
docker exec -it paddlefr_training bash
```

##  3 Create the Custom Dataset
Create the dataset with a specified train-validation split.
* copy the cropped face data set into container

```bash
cd
cd PaddleX
source fr_env/bin/activate
python3 prepare_face_data.py --input_dir crops/ --output_dir face_rec_dataset
```
<img width="1441" height="154" alt="image" src="https://github.com/user-attachments/assets/4639bde1-15dc-4218-abdf-7d3089ae79c2" />


**Output**:
- The dataset is created in `train_data/rec/mydataset` with the structure:

```
face_rec_dataroot      # Root directory of the dataset, the directory name can be changed
├── train              # Directory for saving the training dataset, the directory name cannot be changed
   ├── images          # Directory for saving images, the directory name can be changed but should correspond to the content in label.txt
      ├── xxx.jpg      # Face image file
      ├── xxx.jpg      # Face image file
      ...
   └──label.txt       # Training set annotation file, the file name cannot be changed. Each line gives the relative path of the image to `train` and the face image class (face identity) id, separated by a space. Example content: images/image_06765.jpg 0
├── val                # Directory for saving the validation dataset, the directory name cannot be changed
   ├── images          # Directory for saving images, the directory name can be changed but should correspond to the content in pair_label.txt
      ├── xxx.jpg      # Face image file
      ├── xxx.jpg      # Face image file
      ...
   └── pair_label.txt  # Validation dataset annotation file, the file name cannot be changed. Each line gives the paths of two images to be compared and a 0 or 1 label indicating whether the pair of images belong to the same person, separated by spaces.
```


- Example content of the validation set annotation file `pair_label.txt` :
```
# Face image 1.jpg Face image 2.jpg Label (0 indicates the two face images do not belong to the same person, 1 indicates they do)
images/Angela_Merkel_0001.jpg images/Angela_Merkel_0002.jpg 1
images/Bruce_Gebhardt_0001.jpg images/Masao_Azuma_0001.jpg 0
images/Francis_Ford_Coppola_0001.jpg images/Francis_Ford_Coppola_0002.jpg 1
images/Jason_Kidd_0006.jpg images/Jason_Kidd_0008.jpg 1
images/Miyako_Miyazaki_0002.jpg images/Munir_Akram_0002.jpg 0
```

## 4. Check the Dataset - [Paddle Face Feature](https://paddlepaddle.github.io/PaddleX/latest/en/module_usage/tutorials/cv_modules/face_feature.html#414-data-organization-for-face-feature-module).

command to check the dataset is proper or not :

```bash
python main.py -c paddlex/configs/modules/face_feature/MobileFaceNet.yaml -o Global.mode=check_dataset -o Global.dataset_dir=face_rec_dataset
```

<img width="1899" height="84" alt="image" src="https://github.com/user-attachments/assets/c34b2443-7b3c-4552-bc31-9f33e5648e44" />

## 5. Train the Model
Train the recognition model using the prepared dataset and configuration.

```bash
python main.py -c paddlex/configs/modules/face_feature/MobileFaceNet.yaml -o Global.mode=train -o Global.dataset_dir=face_rec_dataset
```

- Edit the configuration file to adjust training parameters (e.g., learning rate, batch size).
<img width="1893" height="869" alt="image" src="https://github.com/user-attachments/assets/8ed9f3ba-4568-4b37-a53d-fec6b75797e4" />


## 6. Convert Paddle Model to ONNX
Convert the inference model to ONNX format:

```bash
paddlex --paddle2onnx --paddle_model_dir "output/best_model/inference" --onnx_model_dir "facerec_onnx_model" --opset_version 11
```

**Notes**:
- Ensure `paddlex` is installed in the container. If not, install it:
  ```bash
  pip3 install paddlex
  ```

## 7. Convert ONNX Model to OpenVINO
Convert the ONNX model to OpenVINO format:

```bash
mo --input_model "facerec_onnx_model/inference.onnx" --output_dir openvino_model --input_shape "[1,3,112,112]"
```


## 8. Inference
Perform inference on cropped images, rename them based on inference results, and create the custom dataset.

### 8.1 Perform Inference on Cropped Images with `openvino` model betweenn two images

```bash
python face_similarity.py --model_dir openvino_model --image1 ashwani_12.png --image2 vipin_23.png
```
<img width="1899" height="157" alt="image" src="https://github.com/user-attachments/assets/5d731101-ab94-4173-a69c-8cf04e5edd28" />


### 8.2 Perform Inference on Cropped Images with `openvino` model on a folder of images to form a similarity matrix

```bash
python face_similarity_matrix.py --model_dir openvino_model --image_dir output_dataset/val/images/ --output_prefix output/similarity
```
<img width="1895" height="118" alt="image" src="https://github.com/user-attachments/assets/e4b27299-374c-4e72-979b-6ceda3d99f3b" />


### 8.3 Perform Inference on Cropped Images with `paddle` model betweenn two images
```bash
python compute_face_similarity.py --model_dir openvino_model --image1 ashwani_12.png --image2 vipin_23.png
```
<img width="1907" height="373" alt="image" src="https://github.com/user-attachments/assets/d0910fc2-3fc1-4ce2-8d0f-b3093a719027" />


### 8.4 Perform Inference on Cropped Images with `paddle` model on a folder of images to form a similarity matrix

```bash
python compute_similarity_matrix.py --model_dir openvino_model --image_dir output_dataset/val/images/ --output_prefix output/similarity
```
<img width="1890" height="176" alt="image" src="https://github.com/user-attachments/assets/0e9cfaa4-a2df-43ec-b308-48c5be20660e" />

