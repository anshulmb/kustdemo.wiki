# Directory Structure

![image](https://github.com/user-attachments/assets/c35820c4-0cdb-4acc-8b33-491e2abe6829)

## Summary of Steps
 1. Set up the directory structure.

1.  Define the base configuration in the base directory.

1.  Customize the base for dev and prod environments in the overlays directory.

1.  Create namespaces for dev and prod.

1.  Apply the configurations using kubectl apply -k.

1.  Verify the deployment using kubectl get all -n <namespace>.

1.  Generate final YAML (optional) using kustomize build.




