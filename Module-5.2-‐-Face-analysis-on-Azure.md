| **Service**                     | **Description**                                                                                                                                                          | **Capabilities**                                                                                                            |
|---------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|
| **Azure AI Vision**             | Offers face detection and basic face analysis such as returning bounding box coordinates around a face.                                                                    | Face detection, bounding box coordinates.                                                                                   |
| **Azure AI Video Indexer**      | Detects and identifies faces in videos.                                                                                                                                     | Face detection and identification in video content.                                                                         |
| **Azure AI Face**               | Provides a wide range of facial analysis capabilities with pre-built algorithms to detect, recognize, and analyze faces.                                                    | Face detection, facial attributes (accessories, blur, exposure, glasses, head pose, mask, noise, occlusion), head pose coordinates, glasses detection, occlusion detection, and more.  |

### Face Service Capabilities

| **Attribute**         | **Description**                                                                                                                                               |
|-----------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Accessories**       | Indicates presence of accessories like headwear, glasses, and mask with confidence scores.                                                                     |
| **Blur**              | Measures how blurred the face is, indicating the face’s prominence in the image.                                                                               |
| **Exposure**          | Determines if the face in the image is underexposed or overexposed.                                                                                            |
| **Glasses**           | Detects whether the person is wearing glasses.                                                                                                                 |
| **Head Pose**         | Calculates the face's orientation in 3D space.                                                                                                                 |
| **Mask**              | Indicates whether the face is wearing a mask.                                                                                                                  |
| **Noise**             | Assesses visual noise in the image, such as graininess from high ISO settings.                                                                                  |
| **Occlusion**         | Detects objects blocking the face in the image.                                                                                                                |

### Responsible AI Use

| **Access Policy**          | **Details**                                                                                                                                               |
|----------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Limited Access Policy**  | Requires customers to submit an intake form for additional capabilities such as comparing faces for similarity and identifying named individuals.          |
| **General Access**         | Anyone can use basic capabilities like face detection, glasses detection, occlusion, blur, noise, and exposure analysis, and head pose coordinates.        |

### Azure Resources for Face Service

| **Resource Type**       | **Description**                                                                                                                                               |
|-------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Face**                | Specific resource for Face service, useful for tracking utilization and costs separately if not using other Azure AI services.                                 |
| **Azure AI Services**   | General resource that includes Azure AI Face along with other Azure AI services, simplifying administration and development for multiple AI services.           |

### Tips for Accurate Results

| **Consideration**     | **Details**                                                                                                                                                      |
|-----------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Image Format**      | Supported formats are JPEG, PNG, GIF, and BMP.                                                                                                                    |
| **File Size**         | Images should be 6 MB or smaller.                                                                                                                                 |
| **Face Size Range**   | Face sizes should range from 36 x 36 pixels to 4096 x 4096 pixels for detection.                                                                                   |
| **Other Issues**      | Accuracy can be affected by extreme face angles, extreme lighting, and occlusion (objects blocking the face, such as a hand).                                      |