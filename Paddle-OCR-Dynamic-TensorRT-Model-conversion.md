Main Step Convert your Paddle model with OPT 13 version
```
paddlex --paddle2onnx --paddle_model_dir inference/ --onnx_model_dir paddle_ocr.onnx --opset_version 13
```

Step:- 1  For Rec Model 

```
trtexec --onnx=Ocr_opt/rec_paddle_ocr_onnx_opt13/inference.onnx  --saveEngine=krishna/rec_model_dynamic.plan  --minShapes=x:1x3x48x32  --optShapes=x:1x3x48x320   --maxShapes=x:1x3x48x2048
```

Step:-2 

```
import tensorrt as trt
import pycuda.driver as cuda
import pycuda.autoinit
import numpy as np
import cv2
import sys

from utils.util import CTCDecoder  # Use your own implementation

TRT_LOGGER = trt.Logger()

class TRTRecognizer:
    def __init__(self, engine_path):
        self.engine = self._load_engine(engine_path)
        self.context = self.engine.create_execution_context()
        self.ctc_decoder = CTCDecoder()
        self.input_shape = (1, 3, 48, 320)  # [N, C, H, W]

        # New API: Find input/output tensor names
        self.input_name = None
        self.output_name = None

        for idx in range(self.engine.num_bindings):
            name = self.engine.get_tensor_name(idx)
            mode = self.engine.get_tensor_mode(name)
            if mode == trt.TensorIOMode.INPUT:
                self.input_name = name
            else:
                self.output_name = name

    def _load_engine(self, engine_path):
        with open(engine_path, "rb") as f:
            engine_data = f.read()
        runtime = trt.Runtime(TRT_LOGGER)
        return runtime.deserialize_cuda_engine(engine_data)

    def preprocess(self, img_path, width=None):
        img = cv2.imread(img_path)
        if img is None:
            raise ValueError(f"Image not found: {img_path}")
        h, w = self.input_shape[2], width or self.input_shape[3]
        img = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
        img = cv2.resize(img, (w, h))
        img = img.astype('float32') / 255.0
        img -= 0.5
        img /= 0.5
        img = img.transpose(2, 0, 1)
        img = np.expand_dims(img, axis=0)
        return np.ascontiguousarray(img, dtype=np.float32)

    def infer(self, img_array):
        self.context.set_input_shape(self.input_name, img_array.shape)
        output_shape = self.context.get_tensor_shape(self.output_name)

        input_size = trt.volume(img_array.shape) * np.dtype(np.float32).itemsize
        output_size = trt.volume(output_shape) * np.dtype(np.float32).itemsize

        d_input = cuda.mem_alloc(input_size)
        d_output = cuda.mem_alloc(output_size)
        host_output = np.empty(output_shape, dtype=np.float32)

        try:
            cuda.memcpy_htod(d_input, img_array)
            bindings = {
                self.input_name: int(d_input),
                self.output_name: int(d_output)
            }
            self.context.execute_v2(bindings=[bindings[self.engine.get_tensor_name(i)] for i in range(self.engine.num_bindings)])
            cuda.Context.synchronize()
            cuda.memcpy_dtoh(host_output, d_output)
        finally:
            d_input.free()
            d_output.free()
        return host_output.reshape(output_shape)

    def decode(self, model_output):
        text, conf = self.ctc_decoder(model_output)
        return text, conf

    def destroy(self):
        del self.context
        del self.engine

if __name__ == '__main__':
    if len(sys.argv) != 3:
        print("Usage: python dynamic_infer.py rec_model.plan image.jpg")
        sys.exit(1)

    model_path, image_path = sys.argv[1], sys.argv[2]
    recognizer = TRTRecognizer(model_path)
    input_img = recognizer.preprocess(image_path)
    output = recognizer.infer(input_img)
    text, conf = recognizer.decode(output)

    print("Text:", text)
    print("Confidence:", conf)
    recognizer.destroy()

```

Reference repo 

```
https://github.com/jahongir7174/PaddleOCR-onnx/blob/master/main.py
```
