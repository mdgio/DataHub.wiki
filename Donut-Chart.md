To create a chart like this,

![Socrata Donut Chart](https://raw.githubusercontent.com/wiki/mdgio/DataHub/HoverDonutSocrata.png)

copy the contents [here](https://github.com/mdgio/DataHub/blob/master/Examples/SocrataCharts/donutChart.json) and follow the instructions below.


***

The code will be altered in 5 places:

![Socrata Donut Parameters 1](https://raw.githubusercontent.com/wiki/mdgio/DataHub/DonutSocrataParameters1.png)

1. Update the URL to point to your Socrata dataset.  For example, in the sample above uses this Socrata dataset:
[https://data.maryland.gov/Budget/Per-Capita-County-Revenues-By-Source-Fiscal-Year-2/bu35-imdp](https://data.maryland.gov/Budget/Per-Capita-County-Revenues-By-Source-Fiscal-Year-2/bu35-imdp).
Get the URL that points to the data by using the final 9 characters from the Socrata URL like this:
[https://data.maryland.gov/resource/bu35-imdp.json](https://data.maryland.gov/resource/bu35-imdp.json).  Replace position 1 with this URL.

2. This is the field that the data is based on and it needs to be a numeric field to make the donut chart work, however if its contained in a string field, at position 2 this field is parsed as a number so that the chart can be drawn.

3. Create the pie chart to be based on that data.

![Socrata Donut Parameters 2](https://raw.githubusercontent.com/wiki/mdgio/DataHub/DonutSocrataParameters2.png)

4. Update the tooltip that populates in the middle of the donut chart.  In this example, the tooltip shows the county field followed by a colon, space and a dollar sign and then puts in the per capita value.

5. Update the field to categorize on.  Note, there must be enough colors available in the range below to cover the amount of categories you will have. 
