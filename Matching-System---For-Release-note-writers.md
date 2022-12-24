# Matching Release Notes Hardware Lines  
  
● The plugin identifies Hardware Info lines in the Release Notes by looking for instances of square brackets containing a text string. `[xxxxxxxx]`  
● The text string inside the brackets is a human readable version of the `shortName` from the Object Model. For ease of reference we will identify this string as `rnName` going formward.  eg: `[rnName]`  
● The `rnName` is defined in a [dataset](https://github.com/MintyTrebor/ReleaseMgr/blob/main/RelMgrData/RelMgrData.json) that links the Object Model `shortName` to the `rnName`.  
● Multiple `rnNames` can be assigned to a single `shortName`. A `shortName` can only exist once in the dataset.  
● A `rnName` can also be used to map multiple `shortNames` into groups or categories.  
● The [dataset](https://github.com/MintyTrebor/ReleaseMgr/blob/main/RelMgrData/RelMgrData.json) is in JSON format and is downloaded from the [GitHub Repo](https://github.com/MintyTrebor/ReleaseMgr/blob/main/RelMgrData/RelMgrData.json) when the plugin loads in the users browser. This means that `rnNames` can be updated/added as required, without the need to update the plugin code. 
  
● In the [dataset](https://github.com/MintyTrebor/ReleaseMgr/blob/main/RelMgrData/RelMgrData.json) the following structure is used. `{shortName: “<OM shortName>”, rnName: [“<rnName>”,”<rnName>”]}`  
● For example below is the line for a Duet2 Wifi Board:  
`{"shortName": "2WiFi", "rnNames": ["Duet 2 Wifi", "Duet 2 and DueX", "Duet 2 WiFi and Duet 3 Mini 5 WiFi", "Duet 2 WiFi/Ethernet", "Duet 2", "Duet"]},`   
The image below shows a match being made with a Duet2 Wifi Board and the corrsponding [Duet2 WiFi/Ethernet] HW Info line in the release notes.  
![image](https://user-images.githubusercontent.com/26109080/194238565-6e465856-002d-4645-a5cb-2a719a28d53d.png)  
  
  
# Conditionality  
  
● A HW Info Line in a RN can follow any combination of the following 4 patterns:  
1: `[rnName]` xxxxxxxxxxxxxxx  
2: `[rnName][rnName]` xxxxxxxxxxxx  
3: `[rnName + rnName + rnName]` xxxxxxxxxxxxx  
4: `[rnName - xxxxxxxxxx]`  
● Condition 1 is a simple single instance of a `rnName`.  
● Condition 2 is an **_OR_** condition where the current users Hardware configuration can be matched to either or both `rnNames`.  
● Condition 3 is an _**AND**_ condition where all instances of `rnName` must be matched in the current Hardware configuration.  
  For example a Hardware Info line containing `[Duet 3 + EXP1XD]` would only apply to Duet 3 boards with the EXP1XD tool board.  
● Condition 4 is an _**IGNORE**_ condition where everything after & including ' - ' is ignored in the matching routine.  
● This structure allows for many different combinations, and maintains human readability, whilst allowing the plugin to match with a high degree of accuracy.  
● When using `[rnName in standalone mode]` and the plugin detects an SBC is present, the matching procedure will bypass its normal matching checks. If no SBC is present the matching procedure will ignore `in standalone mode` and match on the `rnName` component as standard.  
  
_Note: `rnNames` cannot contain the ‘ + ‘ symbol in the JSON [dataset](https://github.com/MintyTrebor/ReleaseMgr/blob/main/RelMgrData/RelMgrData.json), this character is reserved for use only in the Release Notes to identify **_AND_** conditions._  
  
# Validating Release Notes  
  
● When the global variable `releaseMgrDuet` is set to `true`, a hidden Release Note Compliance Assessment report is made available. The report will detail which Hardware Info lines from the selected release's Release Note will match with the current JSON [dataset](https://github.com/MintyTrebor/ReleaseMgr/blob/main/RelMgrData/RelMgrData.json).  
● Items in _red_ will _**never**_ match with the current [dataset](https://github.com/MintyTrebor/ReleaseMgr/blob/main/RelMgrData/RelMgrData.json), and therefore you must decide to change the Release Note text, update the [dataset](https://github.com/MintyTrebor/ReleaseMgr/blob/main/RelMgrData/RelMgrData.json), or ignore.  
● Items in _green_ will match using the current [dataset](https://github.com/MintyTrebor/ReleaseMgr/blob/main/RelMgrData/RelMgrData.json).  

![image](https://user-images.githubusercontent.com/26109080/194244154-dca5a862-0977-43d5-aa0a-3f1fe47923f5.png)


