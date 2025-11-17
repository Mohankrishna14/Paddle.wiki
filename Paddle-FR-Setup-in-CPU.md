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

 

