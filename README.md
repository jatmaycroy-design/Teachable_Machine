# Teachable_Machine
Supervised Learning 
To provide a specific README, I need to know what your model classifies (e.g., "Cats vs. Dogs," "Happy vs. Sad faces," etc.).

Since I cannot "see" the training labels inside that specific private URL without your input, I have designed a **universal, professional README template** below.

Simply replace the **bracketed text** (like `[Model Name]`) with your specific details.

---

# [Model Name] – Teachable Machine Project

A custom machine learning model trained using [Google Teachable Machine](https://teachablemachine.withgoogle.com/) to classify **[mention what your model does, e.g., hand gestures / different types of fruit]**.

## 🚀 Live Demo

You can interact with the model directly here:
[https://teachablemachine.withgoogle.com/models/MGtdg6UYV/](https://teachablemachine.withgoogle.com/models/MGtdg6UYV/)

## 📊 Model Details

* **Model Type:** [Image / Audio / Pose]
* **Classes:** - `Class 1`: [Label Name]
* `Class 2`: [Label Name]
* `Class 3`: [Label Name]


* **Framework:** TensorFlow.js / Keras

## 🛠️ How to Use This Model

### Option 1: Web Integration (JavaScript)

To use this model in a website, include the Teachable Machine library and use the following snippet:

```html
<div>Teachable Machine Model</div>
<button type="button" onclick="init()">Start</button>
<div id="webcam-container"></div>
<div id="label-container"></div>

<script src="https://cdn.jsdelivr.net/npm/@tensorflow/tfjs@1.3.1/dist/tf.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/@teachablemachine/image@0.8/dist/teachablemachine-image.min.js"></script>
<script type="text/javascript">
    const URL = "https://teachablemachine.withgoogle.com/models/MGtdg6UYV/";

    let model, webcam, labelContainer, maxPredictions;

    async function init() {
        const modelURL = URL + "model.json";
        const metadataURL = URL + "metadata.json";

        model = await tmImage.load(modelURL, metadataURL);
        maxPredictions = model.getTotalClasses();

        // Convenience function to setup a webcam
        const flip = true; 
        webcam = new tmImage.Webcam(200, 200, flip); 
        await webcam.setup(); 
        await webcam.play();
        window.requestAnimationFrame(loop);

        document.getElementById("webcam-container").appendChild(webcam.canvas);
        labelContainer = document.getElementById("label-container");
        for (let i = 0; i < maxPredictions; i++) {
            labelContainer.appendChild(document.createElement("div"));
        }
    }

    async function loop() {
        webcam.update(); 
        await predict();
        window.requestAnimationFrame(loop);
    }

    async function predict() {
        const prediction = await model.predict(webcam.canvas);
        for (let i = 0; i < maxPredictions; i++) {
            const classPrediction =
                prediction[i].className + ": " + prediction[i].probability.toFixed(2);
            labelContainer.children[i].innerHTML = classPrediction;
        }
    }
</script>

```

### Option 2: Python (TensorFlow/Keras)

If you export the model as a `.h5` file, you can run it locally:

1. Install dependencies: `pip install tensorflow pillow numpy`
2. Load and predict:

```python
from keras.models import load_model
from PIL import Image, ImageOps
import numpy as np

# Load the model
model = load_model('keras_model.h5')
# Create the array of the right shape to feed into the keras model
data = np.ndarray(shape=(1, 224, 224, 3), dtype=np.float32)
# Replace this with the path to your image
image = Image.open('test_image.jpg')
# resize the image to a 224x224
size = (224, 224)
image = ImageOps.fit(image, size, Image.ANTIALIAS)

# turn the image into a numpy array
image_array = np.asarray(image)
# Normalize the image
normalized_image_array = (image_array.astype(np.float32) / 127.0) - 1
# Load the image into the array
data[0] = normalized_image_array

# run the inference
prediction = model.predict(data)
print(prediction)

```

## 📝 Training Process

This model was trained using the following parameters:

* **Epochs:** [e.g., 50]
* **Batch Size:** [e.g., 16]
* **Learning Rate:** [e.g., 0.001]

## 📜 License

This project is licensed under the MIT License - see the [LICENSE](https://www.google.com/search?q=LICENSE) file for details.

---

*Created with ❤️ using [Teachable Machine*](https://teachablemachine.withgoogle.com/)
