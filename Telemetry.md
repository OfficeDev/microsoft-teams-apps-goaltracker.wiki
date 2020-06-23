
The Goal tracker app logs telemetry to [Azure Application Insights](https://azure.microsoft.com/en-us/services/monitor/)  . You can go to the respective Application Insights blade of the Azure App Services to view basic telemetry about your services, such as requests, failures, and dependency errors, custom events, traces etc. .

The app integrates with Application Insights to gather activity analytics, as described [here](https://blog.botframework.com/2019/03/21/bot-analytics-behind-the-scenes/)

The app logs a few kinds of events:

`Trace`  logs keeps the track of application events and also logs the user activities.

`Exceptions`  logs keeps the records of exceptions tracked in the application.

_Application Insights queries:_

 - This query gives the total number times personal goals were saved.
 ```
customEvents  
| extend Team = tostring(customDimensions.Team)  
| where name == "Personal goal saved" and Conversation Id =="<<Conversation id>>"  
| summarize count(Team)

```

 - This query gives the total number of times team goals were saved for a team.
 ```
 customEvents  
| extend Team = tostring(customDimensions.Team)  
| where name == "Personal goal saved" and Team Id =="<<Team id>>"  
| summarize dcount(Team)
```