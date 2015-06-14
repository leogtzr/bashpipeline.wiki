# SEQ FLOW

1. Edit your **bp_flow.env** file.
2. Set **SEQ** as **FLOW_TYPE**

Example:
```
export PROJ_NAME="Project name"
export FLOW_TYPE=SEQ
export WORKING_DIR=my_directory_with_scripts
export DEBUG=1
export DEBUG_FILE=log_`date '+%Y%m%S_%H%M%S'`.log
export INCLUDE_DATE_LOG=1
```
# DOC FLOW
1. Edit your **bp_flow.env** file.
2. Set **DOC** as **FLOW_TYPE**
3. Set the flow file in the **FLOW_FILE** variable.
Example:
```
export FLOW_TYPE=DOC
export FLOW_FILE=project2.flow
```
4. Modify the FLOW_FILE file.
Example:
