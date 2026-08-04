# Air Quality Route Visualization Dashboard

![Air Quality Route Visualization Dashboard](3dLineSeriesMap-darkGold.png)

This demo application belongs to the set of examples for LightningChart JS, data visualization library for JavaScript.

LightningChart JS is entirely GPU accelerated and performance optimized charting library for presenting massive amounts of data. It offers an easy way of creating sophisticated and interactive charts and adding them to your website or web application.

The demo can be used as an example or a seed project. Local execution requires the following steps:

-   Make sure that relevant version of [Node.js](https://nodejs.org/en/download/) is installed
-   Open the project folder in a terminal:

          npm install              # fetches dependencies
          npm start                # builds an application and starts the development server

-   The application is available at _http://localhost:8080_ in your browser, webpack-dev-server provides hot reload functionality.


## Description

This example is a multi-chart LightningChart JS dashboard visualizing PM2.5 concentration along a driving route in Dublin, Ireland. PM2.5 refers to particulate matter 2.5 µm or less in diameter. These microscopic pollutants can penetrate deep into the body and cause severe heart and lung diseases.

The **3D chart** plots PM2.5 over longitude and latitude along the route, while the **XY chart** shows mobile sensor measurement locations on a map.

The first two **Gauge** charts display the average and peak PM2.5 values relative to WHO guideline limits (5 µg/m³ yearly, 15 µg/m³ daily). The **Pie** chart shows the proportion of time spent above the 15 µg/m³ threshold. The third **Gauge** chart shows the cumulative time above threshold.

The 3D and XY chart use a shared data set:
```javascript
const dataSet = new DataSet({
    schema: {
        x: { pattern: null },
        y: { pattern: null },
        PM25_ugm3: { pattern: null },
        time: { pattern: 'progressive' },
        distance: { pattern: 'progressive' },
        value: { pattern: null },
        pointSize: { pattern: null }
    }
})
dataSet.setMaxSampleCount(500_000)

series3D.setDataSet(dataSet, { x: 'x', y: 'PM25_ugm3', z: 'y', time: 'time', distance: 'distance' })
series2D.setDataSet(dataSet, { x: 'x', y: 'y', size: 'pointSize', lookupValue:'value' })
```

Data: [Google Project Air View](https://data.gov.ie/dataset/google-airview-data-dublin-city)
Map: [OpenStreetMap](https://www.openstreetmap.org/#map=12/53.3590/-6.2553)
WHO PM2.5 guideline reference: [WHO Global Air Quality Guidelines (PDF)](https://iris.who.int/server/api/core/bitstreams/551b515e-2a32-4e1a-a58c-cdaecd395b19/content)

The visualized data segment represents a 47-minute, 25 km route driven on 26 May 2021, with 2847 total samples. Pollutant values were sampled at 1-second intervals, with linear interpolation applied where necessary and all interpolated readings explicitly marked in the visualization.



## API Links

* [3D chart]
* [3D line series]
* [3D Axis]
* [XY axis]
* [Point series]
* [Data set]
* [Image fill]
* [Paletted fill style]
* [Color lookup table]


## Support

If you notice an error in the example code, please open an issue on [GitHub][0] repository of the entire example.

Official [API documentation][1] can be found on [LightningChart][2] website.

If the docs and other materials do not solve your problem as well as implementation help is needed, ask on [StackOverflow][3] (tagged lightningchart).

If you think you found a bug in the LightningChart JavaScript library, please contact sales@lightningchart.com.

Direct developer email support can be purchased through a [Support Plan][4] or by contacting sales@lightningchart.com.

[0]: https://github.com/Arction/
[1]: https://lightningchart.com/lightningchart-js-api-documentation/
[2]: https://lightningchart.com
[3]: https://stackoverflow.com/questions/tagged/lightningchart
[4]: https://lightningchart.com/support-services/

© LightningChart Ltd 2009-2026. All rights reserved.


[3D chart]: https://lightningchart.com/js-charts/api-documentation/v9.0.0/classes/Chart3D.html
[3D line series]: https://lightningchart.com/js-charts/api-documentation/v9.0.0/classes/LineSeries3D.html
[3D Axis]: https://lightningchart.com/js-charts/api-documentation/v9.0.0/classes/Axis3D.html
[XY axis]: https://lightningchart.com/js-charts/api-documentation/v9.0.0/classes/Axis.html
[Point series]: https://lightningchart.com/js-charts/api-documentation/v9.0.0/classes/PointLineAreaSeries.html
[Data set]: https://lightningchart.com/js-charts/api-documentation/v9.0.0/classes/DataSet.html
[Image fill]: https://lightningchart.com/js-charts/api-documentation/v9.0.0/classes/ImageFill.html
[Paletted fill style]: https://lightningchart.com/js-charts/api-documentation/v9.0.0/classes/PalettedFill.html
[Color lookup table]: https://lightningchart.com/js-charts/api-documentation/v9.0.0/classes/LUT.html

