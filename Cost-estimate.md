## Assumptions

The estimate below assumes:
-   Tenant has 1 team containing 100 users.
-   Bot is installed by 100 users.

## [](/wiki/Cost-estimate#estimated-load)Estimated load
**Data storage**: 1 GB max.

**Table data operations (monthly)**:
  - Storage is called to add new goal through personal scope.
    -   1 end user adds 15 goals per month = 15 write calls to storage
    -   Total number of write calls for PersonalGoalDetailEntity table = 100 users *  15 goals = 1500 calls.

  - Storage is called to add new goal through teams scope by team owner.
    -   1 team owner updates 15 goals per month = 15 write calls to storage
    -   Total number of write calls for TeamGoalDetailEntity table = 100 users *  15 posts = 1500 calls.

  - Storage is called to add notes through personal scope.
    -   1 end user adds 10 notes per month = 10 add note calls to storage
    -   Total number of add note calls for PersonalGoalNoteDetailEntity table = 100 users *  10 posts = 1000 calls.

  - Storage is called to align personal goals with team goals.
    -   1 end user aligns 10 goals per month = 10 write calls to storage
    -   Total number of write calls for PersonalGoalDetailEntity table = 100 users *  10 posts = 1000 calls.
    -   Total number of write calls for TeamGoalDetailEntity table = 100 users *  10 posts = 1000 calls.

  - Storage is called to retrieve personal goal details.
    -   1 end user views goals 10 times per day = 300 times per month = 300 read calls to storage
    -   Total number of read calls for PersonalGoalDetailEntity table = 100 users *  300 posts = 30000 calls.

  - Storage is called to retrieve team goal details.
    -   1 end user views goals 10 times per day = 300 times per month = 300 read calls to storage
    -   Total number of read calls for TeamGoalDetailEntity table = 100 users *  300 posts = 30000 calls.

  - Storage is called to retrieve goal note details.
    -   1 end user views goals note 10 times per day = 300 times per month = 300 read calls to storage
    -   Total number of read calls for PersonalGoalNoteDetailEntity table = 100 users *  300 posts = 30000 calls.

  - Storage is called to retrieve goal status details.
    -   1 end user views goals status 10 times per day = 300 times per month = 300 read calls to storage
    -   Total number of read calls for PersonalGoalDetailEntity table = 100 users *  300 posts = 30000 calls.

  - Azure Search service reads data for indexing
    -   For instantly reflecting data in Azure Search service, indexer is triggered manually whenever change happens to database.

- Total estimated read calls: 1,20,000 calls
- Total estimated write calls: 5000 calls
- Total storage calls: 1,25,000 calls

## SKU recommendations

The recommended SKU for a production environment is:

 - App Service: Standard (S1)
 - Azure Search: Basic (The Azure Search service cannot be upgraded once it is provisioned, so select a tier that will meet your anticipated needs).
## [](https://github.com/OfficeDev/microsoft-teams-TODO-app/wiki/Cost-estimate#estimated-cost)Estimated cost


|**Resource**|**Tier**|**Load**|**Monthly price**|
|--------------------------|-----------------|-------------------------|--------------------------------------
|Bot Channels Registration|F0|N/A|Free|
|App Service Plan|S1 |744 hours|$74.40|
| App Service (Messaging Extension)| -|  |(charged to App Service Plan)|
| Azure Search|B||$75.14|
|Application Insights (Bot)|||(free up to 5 GB)|
| Storage account (Table)| Standard_LRS|< 1GB data & 182,004 operations| $0.05 + $0.01 = $0.06 |
|Total|||**$149.6**|