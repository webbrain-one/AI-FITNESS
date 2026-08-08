

# AI-FITNESS
**Project Introduction**: A fitness action counting application based on human keypoint detection

**Clone Project:**

```bash
git clone git@github.com:ZHENGYANG-QIAN/Human-body-key-point-detection.git
```

### Human Keypoint Prediction

This project is based on Google's human pose estimation model [BlazePose: On-device Real-time Body Pose tracking](https://arxiv.org/pdf/2006.10204v1.pdf) [1], which is a lightweight, single-person keypoint detection model for edge devices. Its inference pipeline and network architecture are as follows.

![11b070cb-0ae3-4ba9-9d62-196c207c33ed](README.assets/11b070cb-0ae3-4ba9-9d62-196c207c33ed.png)

![00c94594-2eba-4522-830a-be0173b0ec63](README.assets/00c94594-2eba-4522-830a-be0173b0ec63.png)

Reproduction work for the BlazePose model can be found in [models](models)

### requirements

```python
pip install opencv-python==4.7.0.72
pip install mediapipe==0.9.1.0
pip install matplotlib==3.7.1
pip install numpy==1.24.2
pip install tqdm==4.65.0
pip install pillow==9.4.0
pip install requests==2.28.2
```

### MediaPipe

MediaPipe is a cross-platform, lightweight, open-source multimedia framework launched by Google, designed to provide efficient, easy-to-use, and reliable media processing solutions for developers and researchers. This project leverages the MediaPipe framework to run the pre-trained BlazePose model for human pose estimation.

You can click the following link for more information:  [Pose-mediapipe](https://google.github.io/mediapipe/solutions/pose)

By checking out my [tutorial](tutorial), you can quickly get started with human keypoint detection.

### Action Pose Classification
For common exercises like squats and push-ups, one 'up' and one 'down' constitute a complete repetition. We need to train a classifier to identify whether the current pose is 'up' or 'down'.

A commonly used method is the k-Nearest Neighbors (kNN) algorithm. You can read the related code in [SquatCounter](tutorial/SquatCounter.ipynb).

### Deployment

#### 1. Mobile

Mobile deployment currently includes the construction of an Android application. (You will need to modify, debug, and generate APK files using the professional Android development tool - Android Studio: [Download Android Studio & App Tools - Android Developers](https://developer.android.com/studio))

This project uses Google's Android machine learning application template (ML Kit): [Pose Detection | ML Kit | Google Developers](https://developers.google.com/ml-kit/vision/pose-detection). App source code can be found in [android](android).

<img src="README.assets/QQ图片20230614220914.jpg" alt="QQ图片20230614220914" style="zoom:50%;" />

#### 2. PC

PC deployment utilizes PyQt5, which is the Python wrapper for the Qt application framework. Due to its cross-platform capabilities, it can run on multiple platforms including Linux, Windows, and macOS. To learn how to use PyQt5: [PyQt5 · PyPI](https://pypi.org/project/PyQt5/)

Application source code can be found in [client](client).

![image-20230620140634468](README.assets/image-20230620140634468.png)

### References

\[1\]:Bazarevsky, Valentin, et al. "Blazepose: On-device real-time body pose tracking." *arXiv preprint arXiv:2006.10204* (2020). 

#### Further Reading

 [Robot Human Pose Recognition and Imitation Based on BlazePose Algorithm](https://github.com/TYZQ/graduation_project_2022) 

[Videos on Bilibili](https://www.bilibili.com/video/BV1dL4y1h7Q6?spm_id_from=333.1007.top_right_bar_window_custom_collection.content.click)

[Human Pose Recognition](https://blog.csdn.net/jieqiang3/article/details/122195209) 

[Action Classification for Human Keypoints](https://blog.csdn.net/chenpy/article/details/121466383) 

[MediaPipe](https://mediapipe.dev/) 

[Pose Detection  | ML Kit  | Google Developers](https://developers.google.com/ml-kit/vision/pose-detection)
