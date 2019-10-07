# Documentation for JavaScript Chart
 The designing of the chart is through  [chart.js](https://github.com/chartjs/Chart.js/releases/tag/v2.8.0 ).   
Gantt chart source code referenced in this document can be found at [codepen](https://codepen.io/pursianKatze/pen/OmbWvZ )
##  **Getting Started**
_Required files:_
 [chart.js](https://github.com/chartjs/Chart.js/releases/download/v2.8.0/Chart.js)
***
_components:_
 ### newD3comp.cmp

***
1. Add the chart.js file to the static resources through the setup UI (search 'Static Resources').
2. In the developers console, select FILE > NEW > LIGHTNING COMPONENT 
add the following below aura:component:
```apex
<aura:component >
    <ltng:require scripts="{!$Resource.Chartjs}" afterScriptsLoaded="{!c.myAction}"></ltng:require>
	<div class="THIS">
		<canvas aura:id="myChart"></canvas>
	</div>
</aura:component>
```
3. Make the controller that the canvas is referencing.
``` javascript
({
    myAction : function(component, event, helper) {
        var barOptions_stacked = {
            hover :{
                animationDuration:10
            },
            scales: {
                xAxes: [{
                    label:"Duration",
                    ticks: {
                        beginAtZero:true,
                        fontFamily: "'Open Sans Bold', sans-serif",
                        fontSize:11
                    },
                    scaleLabel:{
                        display:false
                    },
                    gridLines: {
                    }, 
                    stacked: true
                }],
                yAxes: [{
                    gridLines: {
                        display:false,
                        color: "#fff",
                        zeroLineColor: "#fff",
                        zeroLineWidth: 0
                    },
                    ticks: {
                        fontFamily: "'Open Sans Bold', sans-serif",
                        fontSize:11
                    },
                    stacked: true
                }]
            },
            legend:{
                display:false
            },
        };
        
        var ctx = component.find("myChart").getElement();
        var myChart = new Chart(ctx, {    
            type: 'horizontalBar',
            data: {
                labels: ["1", "2", "3", "4", "5"],
                
                datasets: [{
                    data: [50,150, 300, 400, 500],
                    backgroundColor: "rgba(63,103,126,0)",
                    hoverBackgroundColor: "rgba(50,90,100,0)"
                    
                },{
                    data: [100, 100, 200, 200, 400],
                    backgroundColor: ['red', 'green', 'blue', 'yellow', 'orange'],
                }]
            },
            options: barOptions_stacked,
        });
        
        // this part to make the tooltip only active on your real dataset
        var originalGetElementAtEvent = myChart.getElementAtEvent;
        myChart.getElementAtEvent = function (e) {
            return originalGetElementAtEvent.apply(this, arguments).filter(function (e) {
                return e._datasetIndex === 1;
            });
        }
        
        
    }
})

```
4. Chart JS has some limitations, the labels for y-axis can be changed but the x-axis can only take in integers as data.
```apex

```

4. Create a harness for your component, FILE> NEW> LIGHTNING APPLICATION, and call the previously created component
```apex
<aura:application >
    <c:ChartJs/>
</aura:application>
```