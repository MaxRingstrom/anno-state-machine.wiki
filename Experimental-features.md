# Vizualize the state machine
If you open the state machine implementation class you can find a commented out line with json that describes the state machine. Copy that line and paste it [here](http://maxringstrom.se/vis/#/). You will then see a digram of the state machine that you have declared.

```json
{"nodes":[{"id":0,"label":"GLOBAL","color":"#aaffff"},{"id":1,"label":"Init"},{"id":2,"label":"LoadingContent"},{"id":3,"label":"UpAndRunning"},{"id":4,"label":"Done"},{"id":5,"label":"Error"},{"id":6,"label":"Finish"}],"edges":[{"from":2,"to":3,"arrows":"to","label":"ContentLoaded (onContentLoaded)"},{"from":1,"to":2,"arrows":"to","label":"Start (startLoadingContent)"},{"from":4,"to":3,"arrows":"to","label":"CheckBoxCheckStateChanged (onUserNoLongerReadyToContinue)"},{"from":4,"to":6,"arrows":"to","label":"Next (onNext)"},{"from":3,"to":4,"arrows":"to","label":"CheckBoxCheckStateChanged (onUserReadyToContinue)"}]}
```

The json will result in the following diagram:
![](https://github.com/jayway/anno-state-machine/blob/develop/doc/diagrams/GeneratedDiagram.png)

You can pan and zoom the diagram as well as move the nodes to improve readability. Reload the diagram to try to get a better layout.

[Try it](http://maxringstrom.se/vis/#/?model=%7B%22nodes%22:%5B%7B%22id%22:0,%22label%22:%22GLOBAL%22,%22color%22:%22%23aaffff%22%7D,%7B%22id%22:1,%22label%22:%22Init%22%7D,%7B%22id%22:2,%22label%22:%22LoadingContent%22%7D,%7B%22id%22:3,%22label%22:%22UpAndRunning%22%7D,%7B%22id%22:4,%22label%22:%22Done%22%7D,%7B%22id%22:5,%22label%22:%22Error%22%7D,%7B%22id%22:6,%22label%22:%22Finish%22%7D%5D,%22edges%22:%5B%7B%22from%22:2,%22to%22:3,%22arrows%22:%22to%22,%22label%22:%22ContentLoaded%20(onContentLoaded)%22%7D,%7B%22from%22:1,%22to%22:2,%22arrows%22:%22to%22,%22label%22:%22Start%20(startLoadingContent)%22%7D,%7B%22from%22:4,%22to%22:3,%22arrows%22:%22to%22,%22label%22:%22CheckBoxCheckStateChanged%20(onUserNoLongerReadyToContinue)%22%7D,%7B%22from%22:4,%22to%22:6,%22arrows%22:%22to%22,%22label%22:%22Next%20(onNext)%22%7D,%7B%22from%22:3,%22to%22:4,%22arrows%22:%22to%22,%22label%22:%22CheckBoxCheckStateChanged%20(onUserReadyToContinue)%22%7D%5D%7D)
