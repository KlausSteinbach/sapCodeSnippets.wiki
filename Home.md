Welcome to SAP Code Snippets for different technologies from a software developer following craftmanships rules like DRY, etc.

# SAP Analytic Cloud

## Dropdown with KPI to update charts & tables
You would like to update several different widgets depending on the KPI selected in a dropdown box. This works on top of Datasphere as well as BW4HANA Query Live Data Model

1. In the Dropdown box you fill the manual input
   Text - fill the Text you want to see in the dropdown box
   ID - fill with technical name of the KPI in Datasphere or with GUID of the BW4HANA Query Live Data Model
2. The onSelect function of the dropdown box gets the following code
   var key = this.getSelectedKey();  //the key of the selected entry
   
   ChartID.removeMember(Feed.ValueAxis, ChartID.getMembers(Feed.ValueAxis)[0]);//remove KPI to be replaced
   ChartID.addMember(Feed.ValueAxis, key, 0);//add new KPI

   TableId.getDatasource().setDimensionFilter(Alias.MeasureDimension, key);//Overrides the Measure Dimension containing only new KPI
   
As this would be possible without any code with support of my idea
https://influence.sap.com/sap/ino/#/idea/355032
Please vote.
