Step:-1 (rpi-kubernets Setup )

Link:-https://github.com/DeepSightAILabs/rpi-kubernets

Step:-2 ( Backend )

```
sudo nerdctl -n k8s.io pull deepsightailabs/rpi_image:paddle_backend_21oct 
```

Step:-3 ( React )

```
sudo nerdctl -n k8s.io pull deepsightailabs/rpi_image:paddle_react_12sep 
```

Step:-4 

fr.yaml file keep it in the system host for Exposing the Ports 

```
apiVersion: v1
kind: Service
metadata:
  annotations:
    kubectl.kubernetes.io/last-applied-configuration: |
      {"apiVersion":"v1","kind":"Service","metadata":{"annotations":{},"creationTimestamp":"2025-06-23T11:17:59Z","name":"backend-service","namespace":"fr","resourceVersion":"1190195">
  creationTimestamp: "2025-08-21T12:24:16Z"
  name: backend-service
  namespace: default
  resourceVersion: "5673261"
  uid: 8f03ad05-2c67-40c8-9674-b916ba30c046
spec:
  clusterIP: 10.98.216.251
  clusterIPs:
  - 10.98.216.251
  externalTrafficPolicy: Cluster
  internalTrafficPolicy: Cluster
  ipFamilies:
  - IPv4
  ipFamilyPolicy: SingleStack
  ports:
  - name: main-port
    nodePort: 30105
    port: 8088
    protocol: TCP
    targetPort: 8088
  selector:
    app: backend
  sessionAffinity: None
  type: NodePort
status:
  loadBalancer: {}

```
shift+: SVC 

<img width="541" height="118" alt="image" src="https://github.com/user-attachments/assets/a01be27f-c10a-4a9d-bad5-576e260bbae6" />

Step:-5 ( Database Setup )

Link:- https://github.com/DeepSightAILabs/react-GUI/blob/paddle_fr_react/Database_schema.md

Step:-6 

**Change the System IP in ( Settings.ini ) and ( env )**


Step:-7 

**Setup the Openvino server in the system host 

Link:- https://github.com/Mohankrishna14/WikiCentral/wiki/openvino-outside-the-cluster-%5Boffline-setup%5D

Fr Models :-  https://drive.google.com/drive/folders/1dsaum_0aquugMxskasIYEX2Y41ONhstd?usp=drive_link

Step:-8 Milvus Setup 

```
cd $HOME
mkdir milvus
cd milvus
wget https://github.com/milvus-io/milvus/releases/download/v2.2.13/milvus-standalone-docker-compose.yml -O docker-compose.yml
sudo docker compose up -d
```
Stop Milvus

```
cd $HOME
cd milvus
sudo docker compose down
```

Settings.in and env zip file :- 

[fr_files.zip](https://github.com/user-attachments/files/23575769/fr_files.zip)


FR env

```
REACT_APP_PRIVATE_IP=localhost
REACT_APP_PORT=30102

# Face Recognition Server Configuration
REACT_APP_FACE_RECOGNITION_IP=192.168.1.116
REACT_APP_FACE_RECOGNITION_PORT=30105



# for logo and background image
REACT_APP_LOGO_PATH="/root/react-GUI/reactapp/public/deepsight_logo.png"
REACT_APP_BACKGROUND_PATH="/root/react-GUI/reactapp/public/background.jpg"

# camera feed frame rate control (Frame called after every milliseconds)
REACT_APP_FEED_SHOW="false"
REACT_APP_FEED_FRAME=5000

# for SIA SUFFIX field
REACT_APP_SUFFIX_SHOW="false"

# Dashboard Standalone
REACT_APP_FTP_DASHBOARD="false"
REACT_APP_PROVISIONING_SHOW="false"

REACT_APP_ROI_SHOW="true"

REACT_APP_SPLIT_IMAGE="true"
# video saving latest cil tag changes
REACT_APP_VIDEO_SAVING="false"
REACT_APP_VIDEO_SAVING_OPTION={"intrusion" : 1, "face_mask": 1, "helmet" : 1,
"multiple_person" : 1, "loitering" : 1, "crowd_count" : 1}

# SITE SERVER SPECIFIC
REACT_APP_CLUSTER="Location"
REACT_APP_SITE="Sub-Location"

# Access
REACT_APP_DASHBOARD_ACCESS={"name":"Dashboard Access","children":[{"name":"provisioning","children":[{"name":"view_camera"},{"name":"add_camera"},{"name":"delete_camera"},{"name":"edit_camera"}]},{"name":"alert_dashboard","children":[{"name":"view_alert"}]},{"name":"user_management","children":[{"name":"view_user"},{"name":"add_user"},{"name":"delete_user"},{"name":"edit_user"}]}]}




REACT_APP_SITE_ACCESS={"name":"Clusters","children":[{"name":"default","children":[{"name":"coilannealing"},{"name":"barannealing"},{"name":"coilconditioning"},{"name":"barconditioning"},{"name":"bbd"},{"name":"cfd"},{"name":"billetyard"},{"name":"site1"},{"name":"site2"},{"name":"site3"},{"name":"site4"},{"name":"gate1"},{"name":"gate2"},{"name":"gate3"},{"name":"gate4"}]}]}



REACT_APP_FEATURE_JSON={"camera_fault":{"name":"Camera Fault","display":true,"json":[{"id":"email_list","display":true,"value":"","type":{"name":"Email List","type":"email"}},{"id":"start_time","display":true,"value":"00:00:00","type":{"name":"Start Time","type":"input_box","default":"00:00:00","input_type":"time"}},{"id":"end_time","display":true,"value":"23:59:00","type":{"name":"End Time","type":"input_box","default":"23:59:00","input_type":"time"}},{"id":"video_saving_check","display":false,"value":false,"type":{"name":"Video Saving","type":"checkbox","default":false}}]},"fr":{"name":"Face Recognition","display":true,"json":[{"id":"perimeter","display":false,"value":0,"type":{"type":""}},{"id":"face_intrusion","display":false,"value":true,"type":{"type":""}},{"id":"email_list","display":true,"value":"","type":{"name":"Email List","type":"email"}},{"id":"roi","display":true,"value":{"total_roi":1,"roi_1":{"name":"ROI1","perimeter":0}},"type":{"name":"ROI","type":"roi","default":""}},{"id":"threshold","display":true,"value":0.2,"type":{"name":"Threshold","type":"slider","default":0.2,"min":0,"max":1,"step":0.01}},{"id":"perimeter_overlap","display":true,"value":0.5,"type":{"name":"Overlap","type":""}},{"id":"face_ratio","display":true,"value":0.2,"type":{"name":"Face Percentage","type":"slider","default":0.2,"min":0,"max":1,"step":0.01}},{"id":"fr_camera_type","display":false,"value":"entry","type":{"name":"Entry Type","type":"radio","values":["entry","exit","null"],"default":"entry"}},{"id":"file_name","display":false,"value":0,"type":{"type":""}},{"id":"start_time","display":true,"value":"00:00:00","type":{"name":"Start Time","type":"input_box","default":"00:00:00","input_type":"time"}},{"id":"end_time","display":true,"value":"23:59:00","type":{"name":"End Time","type":"input_box","default":"23:59:59","input_type":"time"}},{"id":"video_saving_check","display":false,"value":true,"type":{"name":"Video Saving","type":"checkbox","default":true}}]},"Authorized":{"name":"Authorized Person","display":true,"json":[{"id":"email_list","display":true,"value":"","type":{"name":"Email List","type":"email"}},{"id":"roi","display":true,"value":{"total_roi":1,"roi_1":{"name":"ROI1","perimeter":0}},"type":{"name":"ROI","type":"roi","default":""}},{"id":"threshold","display":true,"value":0.2,"type":{"name":"Threshold","type":"slider","default":0.2,"min":0,"max":1,"step":0.01}},{"id":"start_time","display":true,"value":"00:00:00","type":{"name":"Start Time","type":"input_box","default":"00:00:00","input_type":"time"}},{"id":"end_time","display":true,"value":"23:59:59","type":{"name":"End Time","type":"input_box","default":"23:59:59","input_type":"time"}},{"id":"video_saving_check","display":false,"value":true,"type":{"name":"Video Saving","type":"checkbox","default":true}}]},"authorized":{"name":"Authorized Person","display":true,"json":[{"id":"email_list","display":true,"value":"","type":{"name":"Email List","type":"email"}},{"id":"roi","display":true,"value":{"total_roi":1,"roi_1":{"name":"ROI1","perimeter":0}},"type":{"name":"ROI","type":"roi","default":""}},{"id":"threshold","display":true,"value":0.2,"type":{"name":"Threshold","type":"slider","default":0.2,"min":0,"max":1,"step":0.01}},{"id":"start_time","display":true,"value":"00:00:00","type":{"name":"Start Time","type":"input_box","default":"00:00:00","input_type":"time"}},{"id":"end_time","display":true,"value":"23:59:59","type":{"name":"End Time","type":"input_box","default":"23:59:59","input_type":"time"}},{"id":"video_saving_check","display":false,"value":true,"type":{"name":"Video Saving","type":"checkbox","default":true}}]},"Unauthorized":{"name":"Unauthorized Person","display":true,"json":[{"id":"email_list","display":true,"value":"","type":{"name":"Email List","type":"email"}},{"id":"roi","display":true,"value":{"total_roi":1,"roi_1":{"name":"ROI1","perimeter":0}},"type":{"name":"ROI","type":"roi","default":""}},{"id":"threshold","display":true,"value":0.2,"type":{"name":"Threshold","type":"slider","default":0.2,"min":0,"max":1,"step":0.01}},{"id":"start_time","display":true,"value":"00:00:00","type":{"name":"Start Time","type":"input_box","default":"00:00:00","input_type":"time"}},{"id":"end_time","display":true,"value":"23:59:59","type":{"name":"End Time","type":"input_box","default":"23:59:59","input_type":"time"}},{"id":"video_saving_check","display":false,"value":true,"type":{"name":"Video Saving","type":"checkbox","default":true}}]},"unauthorized":{"name":"Unauthorized Person","display":true,"json":[{"id":"email_list","display":true,"value":"","type":{"name":"Email List","type":"email"}},{"id":"roi","display":true,"value":{"total_roi":1,"roi_1":{"name":"ROI1","perimeter":0}},"type":{"name":"ROI","type":"roi","default":""}},{"id":"threshold","display":true,"value":0.2,"type":{"name":"Threshold","type":"slider","default":0.2,"min":0,"max":1,"step":0.01}},{"id":"start_time","display":true,"value":"00:00:00","type":{"name":"Start Time","type":"input_box","default":"00:00:00","input_type":"time"}},{"id":"end_time","display":true,"value":"23:59:59","type":{"name":"End Time","type":"input_box","default":"23:59:59","input_type":"time"}},{"id":"video_saving_check","display":false,"value":true,"type":{"name":"Video Saving","type":"checkbox","default":true}}]},"Unrecognized":{"name":"Unrecognized Person","display":true,"json":[{"id":"email_list","display":true,"value":"","type":{"name":"Email List","type":"email"}},{"id":"roi","display":true,"value":{"total_roi":1,"roi_1":{"name":"ROI1","perimeter":0}},"type":{"name":"ROI","type":"roi","default":""}},{"id":"threshold","display":true,"value":0.2,"type":{"name":"Threshold","type":"slider","default":0.2,"min":0,"max":1,"step":0.01}},{"id":"start_time","display":true,"value":"00:00:00","type":{"name":"Start Time","type":"input_box","default":"00:00:00","input_type":"time"}},{"id":"end_time","display":true,"value":"23:59:59","type":{"name":"End Time","type":"input_box","default":"23:59:59","input_type":"time"}},{"id":"video_saving_check","display":false,"value":true,"type":{"name":"Video Saving","type":"checkbox","default":true}}]},"un_recognized":{"name":"Unrecognized Person","display":true,"json":[{"id":"email_list","display":true,"value":"","type":{"name":"Email List","type":"email"}},{"id":"roi","display":true,"value":{"total_roi":1,"roi_1":{"name":"ROI1","perimeter":0}},"type":{"name":"ROI","type":"roi","default":""}},{"id":"threshold","display":true,"value":0.2,"type":{"name":"Threshold","type":"slider","default":0.2,"min":0,"max":1,"step":0.01}},{"id":"start_time","display":true,"value":"00:00:00","type":{"name":"Start Time","type":"input_box","default":"00:00:00","input_type":"time"}},{"id":"end_time","display":true,"value":"23:59:59","type":{"name":"End Time","type":"input_box","default":"23:59:59","input_type":"time"}},{"id":"video_saving_check","display":false,"value":true,"type":{"name":"Video Saving","type":"checkbox","default":true}}]}}



REACT_APP_FEATURE_ALERTS={"Unauthorized Alerts":[{"field":"feature_type","headerName":"Feature Type","flex":0.12,"minWidth":120},{"field":"person_name","headerName":"Person Name","flex":0.12,"minWidth":120},{"field":"site","headerName":"Site","flex":0.12,"minWidth":120},{"field":"camera_name","headerName":"Camera Name","flex":0.24,"minWidth":240},{"field":"alert_timestamp","headerName":"Start Alert Timestamp","flex":0.24,"minWidth":240,"type":"dateTime"}],"Authorized Alerts":[{"field":"feature_type","headerName":"Feature Type","flex":0.12,"minWidth":120},{"field":"person_name","headerName":"Person Name","flex":0.12,"minWidth":120},{"field":"site","headerName":"Site","flex":0.12,"minWidth":120},{"field":"camera_name","headerName":"Camera Name","flex":0.24,"minWidth":240},{"field":"alert_timestamp","headerName":"Start Alert Timestamp","flex":0.24,"minWidth":240,"type":"dateTime"}],"Camera Fault":[{"field":"feature_type","headerName":"Feature Type","flex":0.12,"minWidth":120},{"field":"camera_name","headerName":"Camera Name","flex":0.24,"minWidth":240},{"field":"site","headerName":"Site","flex":0.12,"minWidth":120},{"field":"alert_timestamp","headerName":"Start Alert Timestamp","flex":0.24,"minWidth":240,"type":"dateTime"}]}




REACT_APP_ALERT_VIDEO="false"
REACT_APP_FACE_CORRECTION="true"

REACT_APP_PROVISIONING_FIELDS={"camera_name":{"name":"Camera Name","display":true,"default":"","disabled":false,"required":true},"rtsp":{"name":"RTSP Link","display":true,"default":"","disabled":false,"required":false},"dss_id":{"name":"DSS ID","display":false,"default":"","disabled":false,"required":false},"dss_channel":{"name":"DSS Channel","display":false,"default":"","disabled":false,"required":false},"channel_number":{"name":"CHANNEL NUMBER","display":false,"default":"","disabled":false,"required":false},"ip_speaker":{"name":"IP Speaker","display":true,"default":"","disabled":false,"required":false},"location":{"name":"Location","display":true,"default":"","disabled":false,"required":true},"sub-location":{"name":"Sub-Location","display":true,"default":"","disabled":false,"required":true},"cluster":{"name":"Cluster","display":true,"default":"default","disabled":false,"required":true},"site":{"name":"Site","display":true,"default":"","disabled":false,"required":true}}


REACT_APP_IMAGE_ENV="local"

REACT_APP_RELOAD_RATE = 1800000

REACT_APP_S3_BUCKET_NAME = deepsightbuccket

```

