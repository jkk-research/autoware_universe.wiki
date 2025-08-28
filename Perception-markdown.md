```mermaid
graph BT

K["perception/object_recognition/<br/>prediction/objects"]:::topic 
A(["map_based_prediction"]):::node

T["perception/object_recognition/<br/>tracking/objects"]:::topic

DBT(["detection_by_tracker"]):::node

MOT(["multi_object_tracker"]):::node

detO["perception/object_recognition/<br/>detection/objects"]:::topic

OLF(["object_lanelet_filter"]):::node

OBF["perception/object_recognition/<br/>detection/<br/>objects_before_filter"]:::topic

OAM1(["object_association_merger1"]):::node

DBTO["perception/object_recognition/<br/>detection/<br/>detection_by_tracker_<br/>objects"]:::topic

CRF["perception/object_recognition/<br/>detection/<br/>centerpoint_roi_cluster_fusion/<br/>objects"]:::topic

OAM2(["object_association_merger2"]):::node

CVO["perception/object_recognition/<br/>detection/<br/>centerpoint/validation/<br/>objects"]:::topic

CCO["perception/object_recognition/<br/>detection/<br/>clustering/<br/>camera_lidar_fusion/<br/>objects"]:::topic

OPVA(["obstacle_pointcloud_based<br/>_validator_node"]):::node

DOFR(["detected_object_feature_remover"]):::node

CRFO["perception/object_recognition/<br/>detection/<br/>centerpoint/<br/>roi_fusion/<br/>objects"]:::topic

PMPC["perception/object_recognition/<br/>detection/<br/>pointcloud_map_filtered/<br/>pointcloud"]:::topic

CCFO["perception/object_recognition/<br/>detection/<br/>clustering/<br/>camera_lidar_fusion/<br/>objects_with_feature"]:::topic

RDOF(["roi_detected_object_fusion"]):::node

CPO["perception/object_recognition/<br/>detection/<br/>centerpoint/objects"]:::topic

LCP(["lidar_centerpoint"]):::node

CPC["sensing/lidar/concatenated/pointcloud"]:::sensing

Camera_info1["sensing/camera/<br/>camera0/<br/>camera_info"]:::sensing

Camera_info2["sensing/camera/<br/>camera0/<br/>camera_info"]:::sensing

Camera_info3["sensing/camera/<br/>camera0/<br/>camera_info"]:::sensing

Camera_info4["sensing/camera/<br/>camera0/<br/>camera_info"]:::sensing

rois1["perception/object_recognition/<br/>detection/<br/>rois0"]:::sensing


rois2["perception/object_recognition/<br/>detection/<br/>rois0"]:::sensing


rois3["perception/object_recognition/<br/>detection/<br/>rois0"]:::sensing

yolox(["tensorrt_yolox"]):::node

Camera_image["sensing/camera/<br/>camera0/<br/>image_rect_color"]:::sensing

voxel(["voxel_based_compare_map_filter"]):::node

PCD["map/pointcloud_map"]:::sensing

OSPMF["perception/obstacle_segmention/<br/>pointcloud_map_filtered/<br/>downsampled/<br/>pointcloud"]:::topic

LCF_shape_estimation(["lidar_camera_fusion_<br/>shape_estimation"]):::node

shape_estimation(["shape_estimation"]):::node

CCLFFC["perception/object_recognition/<br/>detection/<br/>clustering/<br/>camera_lidar_fusion/<br/>filtered/<br/>clusters"]:::topic

low_intensity_filter(["low_intensity_filter"]):::node

CCLFC["perception/object_recognition/<br/>detection/<br/>clustering/<br/>camera_lidar_fusion/<br/>clusters"]:::topic

roi_cluster_fusion(["roi_cluster_fusion"]):::node

CC["perception/object_recognition/<br/>detection/<br/>clustering/<br/>clusters"]:::topic

autoware_cluster_merger(["autoware_cluster_merger"]):::node

PODroi_cluster["perception/object_recognition/<br/>detection/<br/>clustering/<br/>roi_cluster/<br/>clusters"]:::topic

PODeuc_cluster["perception/object_recognition/<br/>detection/<br/>clustering/<br/>euclidean_cluster/<br/>clusters"]:::topic

roi_pointcloud_fusion(["roi_pointcloud_fusion"]):::node

euclidean_cluster(["euclidean_cluster"]):::node

PODsegmentedPC["perception/object_recognition/<br/>detection/<br/>segmentation_based_filtered/<br/>pointcloud"]:::topic

segmentation_pointcloud_fusion(["segmentation_pointcloud_fusion"]):::node

mask0["perception/object_recognition/<br/>detection/<br>/mask0"]:::sensing

yolox2(["tensorrt_yolox"]):::node

Camera_image2["sensing/camera/<br/>camera0/<br/>image_rect_color"]:::sensing

PODclusteringobjectsfeature["perception/object_recognition/<br/>detection/<br/>clustering/<br/>objects_with_feature"]:::topic

planning("planning"):::planning


K --> planning
A --> K 
T --> A
T --> DBT
MOT --> T
detO --> MOT
OLF --> detO
OBF --> OLF
OAM1 --> OBF
DBTO --> DBT
OAM1 <--> DBTO
CRF --> OAM1
OAM2 --> CRF
CVO --> OAM2
CCO --> OAM2
OPVA --> CVO
DOFR --> CCO
CRFO --> OPVA
PMPC ----> OPVA
CCFO --> DOFR
RDOF --> CRFO
CPO --> RDOF
LCP --> CPO
CPC --> LCP
Camera_info1 ----> RDOF
rois1 -->RDOF
yolox --> rois1
Camera_image --> yolox
voxel --> PMPC
PCD --> voxel
OSPMF --> voxel
LCF_shape_estimation --> CCFO
CCLFFC --> LCF_shape_estimation
low_intensity_filter --> CCLFFC
CCLFC -->low_intensity_filter
roi_cluster_fusion --> CCLFC
CC ---> roi_cluster_fusion
Camera_info2 --> roi_cluster_fusion
rois2 --> roi_cluster_fusion
autoware_cluster_merger --> CC
PODroi_cluster --> autoware_cluster_merger
PODeuc_cluster --> autoware_cluster_merger
roi_pointcloud_fusion --> PODroi_cluster
PMPC --> roi_pointcloud_fusion
rois3 --> roi_pointcloud_fusion
Camera_info3 --> roi_pointcloud_fusion
euclidean_cluster --> PODeuc_cluster
PODsegmentedPC --> euclidean_cluster
segmentation_pointcloud_fusion --> PODsegmentedPC
Camera_info4  --> segmentation_pointcloud_fusion
PMPC ---> segmentation_pointcloud_fusion
mask0 --> segmentation_pointcloud_fusion
yolox2 ---> mask0
CC -------> shape_estimation
shape_estimation --------> PODclusteringobjectsfeature
PODclusteringobjectsfeature --> DBT
Camera_image2 --> yolox2


classDef topic fill:#34aec5,stroke:#152742,stroke-width:2px,color:#152742  
classDef dark fill:#152742,stroke:#34aec5,stroke-width:2px,color:#34aec5
classDef white fill:#ffffff,stroke:#152742,stroke-width:2px,color:#152742
classDef red fill:#ef4638,stroke:#152742,stroke-width:2px,color:#fff
classDef node fill:#138b7b,stroke:#152742,stroke-width:2px,color:#fff
classDef sensing fill:#ef4638,stroke:#152742,stroke-width:2px,color:#fff
classDef planning fill:#9b59b6,stroke:#152742,stroke-width:3px,color:#fff

```

Zöld : Node
Piros: sensortól ékező topic
Kék: A perception részhez tartozó topic

Csak azok a topikok jelennek meg ami egy másik nodehoz csatlakozik 