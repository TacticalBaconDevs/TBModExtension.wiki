Welcome to the TBModExtension wiki!

# Create a extension
1. create a visual studio framework dll with the name TBModExtension_<YOUR_NAME>.dll
2. create a class with the name "TBModExtensionAPI" or "TBModExtensionAPI_v*"
3. copy the fields and methods of the newest/highest API from here: [APIs](https://github.com/TacticalBaconDevs/TBModExtension/tree/master/APIs) 
4. build your dll
5. put it next to the "TBModExtension.dll" (in the callExtension_x64.exe folder or addon folder)
6. test with [callExtension_x64.exe](https://github.com/TacticalBaconDevs/TBModExtension/blob/master/%23callExtension/callExtension_x64.exe) or with the **arma3.exe**
7. execute `"TBModExtension" callExtension ["<YOUR_FNC_NAME>", [<PARAMS>]]`

# Important things
## reserved fncs
- status [syncTask]
    - **explanation:** returns the taskStatus of the taskId (QUEUE -> [CUSTOM_STATUS] -> DONE/ERROR)
    - **Parameter1:** taskId (integer)
- check [syncTask]
    - **explanation:** returns if the extension is loaded
    - **Parameter1:** dllName (string)

## how it works
1. you call the TBModExtension
2. syncTask get executed and if the return of one is 1 (successful) or -1 (error) it returns
3. if return is 0 (no syncTask was executed) your call is put in the threadpool, you get a taskId as return and the taskStatus is set to QUEUE
4. if the threadpool execute your call all asyncTasks get executed, if it was successful your taskStatus is set to DONE or if something fails to ERROR... the extensions can set the taskStatus between QUEUE and DONE/ERROR itself
