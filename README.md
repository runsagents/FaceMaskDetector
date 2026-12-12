# Face mask detection in images and video

[January 2021 source](https://github.com/runsagents/FaceMaskDetector/tree/beb91776a1aa73462c15b5a4657fa53493684381) · [First demo](new.gif) · [Second demo](test_et7oykBp.gif)

I trained a MobileNetV2 classifier in PyTorch to distinguish faces with and without masks. I built a Flask app to apply the model to uploaded images and video clips.

![Face detection and classification on a sample clip](new.gif)

## From a frame to a prediction

The [image pipeline](https://github.com/runsagents/FaceMaskDetector/blob/beb91776a1aa73462c15b5a4657fa53493684381/app.py#L62-L84) uses MTCNN to locate faces. It crops each face, runs the classifier and draws a coloured box around the result.

The [video loop](https://github.com/runsagents/FaceMaskDetector/blob/beb91776a1aa73462c15b5a4657fa53493684381/app.py#L95-L164) runs detection and classification every [25 frames](https://github.com/runsagents/FaceMaskDetector/blob/beb91776a1aa73462c15b5a4657fa53493684381/app.py#L12-L15). It reuses the last boxes and predictions between those frames. That saves computation, but a box can lag behind a moving face.

## What the archive contains

The [Flask application](app.py), [trained model](models/face_classification_v2.pt), [Dockerfile](Dockerfile) and recorded demos are here. The training scripts and full dataset are outside the repository. The Azure demo has been retired.

[MIT licence](LICENSE)
