```
from kubernetes.client.rest import ApiException
from kubernetes.client import Configuration, ApiClient, CoreV1Api, AppsV1Api, V1Pod, \
     V1Service, V1ServiceSpec, V1ServicePort, V1Endpoints, V1EndpointSubset, \
     V1EndpointAddress, CoreV1EndpointPort, V1ObjectMeta
 
# Configuration and Client Generation Methods
def getConfiguration(k8sApiUrl : str, keyFilePath : str, certFilePath : str) -> Configuration:
    import urllib3
    urllib3.disable_warnings()
    config = Configuration()
    config.host=k8sApiUrl
    config.key_file=keyFilePath
    config.cert_file=certFilePath
    config.verify_ssl=False
    return config
 
def getCoreK8sClient(config : Configuration) -> CoreV1Api:
    apiClient = ApiClient(configuration=config)
    return CoreV1Api(api_client=apiClient)
 
def getAppsK8sClient(config : Configuration) -> AppsV1Api:
    apiClient = ApiClient(configuration=config)
    return AppsV1Api(apiClient)
```