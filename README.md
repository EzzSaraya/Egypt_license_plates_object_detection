
## Egypt License plates object detection(yolov11)
This project uses the **Egypt License Plate** dataset hosted on **Roboflow**.
## Dataset
The dataset is automatically downloaded inside the notebook using:

```python
from roboflow import Roboflow
rf = Roboflow(api_key="YOUR_KEY")
project = rf.workspace("pham-duc-hao-tzqzw").project("egypt-license-plate")
dataset = project.version(3).download("yolov11")
