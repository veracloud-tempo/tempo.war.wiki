# Welcome to the VeraCloud _Tempo_ wiki!

VeraCloud _Tempo_ is a flow-based programming tool. It uses a visual programming approach that allows programmers to connect predefined code blocks together to perform a task. The connected code blocks, known as 'nodes', usually a combination of input nodes, processing nodes and output nodes, when wired together make up a 'flow'.

## Runtime/Editor

VeraCloud _Tempo_ consists of JavaEE-based runtime deployed as a [Web Application Resource (WAR)](https://en.wikipedia.org/wiki/WAR_(file_format)) that you point a web browser at to access the flow editor. Within the browser you create your application by dragging nodes from your palette into a workspace and start to wire them together. With a single click, the application is deployed back to the runtime where it is run.

[[screenshots/tempo1.png]]
###### Figure 1. The VeraCloud _Tempo_ flow editor - showing the node palette (left), workspace (centre), info/debug sidebar (right).

## Creating your first flow

Once VeraCloud _Tempo_ is running, point a local browser at `http://localhost:8080/tempo`.

 1. **Add an Inject node**

    The Inject node allows you to inject messages into a flow, either by clicking the button on the node, or by setting a time interval between injects.

    Drag one onto the workspace from the palette.

    Open the sidebar (Ctrl-Space, or via the dropdown menu) and select the info tab.

    Select the newly added Inject node to see information about its properties and a description of what it does.

 2. **Add a Debug node**

    The Debug node causes any message to displayed in the Debug sidebar. By default, it just displays the payload of the message, but it is possible to display the entire message object.

 3. **Wire the two together**

    Connect the Inject and Debug nodes together by dragging between the output port of one to the input port of the other.

 4. **Deploy**

    At this point, the nodes only exists in the editor and must be deployed to the server.

    Click the deploy button.

    With the Debug sidebar tab selected, click the Inject button. You should see numbers appear in the sidebar. By default, the Inject node uses the number of milliseconds since January 1sr, 1970 as its payload.

    [[screenshots/tempo2.png]]
    ###### Figure 2. Debug output from your first flow - the time when you clicked the Inject node.

 5. **Add a Function node**

    The function node allows you to pass each message through a Java function.

    Wire the function node in between the Inject and Debug node. You may need to delete the existing wire (select it and hit delete on the keyboard).

    Double-click on the Function node to bring up the edit dialog. Copy the code bellow into the function field:

    ```java
    //@import java.util.Date;

    // Create a Date object from the payload
    Date date = new Date(msg.get("payload").getAsLong());

    // Change the payload to be a formatted Date string
    msg.set("payload", date.toString());

    // Return the message so it can be sent on
    return msg;
    ```

    Click OK to close the edit dialog and then click the deploy button.

    Now when you click the Inject button, the messages in the sidebar will be more readable time stamps.

    [[screenshots/tempo3.png]]
    ###### Figure 3. Debug output from your first flow - the formatted time when you clicked the Inject node.

## Source

The flow created in this examples in represented by the following JSON. It can be imported straight into the editor by pasting the JSON into the Import dialog (Ctrl-I via the dropdown menu).

```json
[
  {
    "id": "6af09d81.a831d4",
    "type": "inject",
    "z": "99334ea1.2ed5a",
    "name": "",
    "topic": "",
    "payload": "",
    "payloadType": "date",
    "repeat": "",
    "crontab": "",
    "once": false,
    "x": 214.5,
    "y": 92,
    "wires": [
      [
        "1db9341a.598c14"
      ]
    ]
  },
  {
    "id": "b99f0b51.195658",
    "type": "debug",
    "z": "99334ea1.2ed5a",
    "name": "",
    "active": true,
    "console": "false",
    "complete": "payload",
    "x": 550,
    "y": 220,
    "wires": []
  },
  {
    "id": "1db9341a.598c14",
    "type": "function",
    "z": "99334ea1.2ed5a",
    "name": "",
    "func": "//@import java.util.Date;\n\n// Create a Date object from the payload\nDate date = new Date(msg.get(\"payload\").getAsLong());\n\n// Change the payload to be a formatted Date string\nmsg.set(\"payload\", date.toString());\n\n// Return the message so it can be sent on\nreturn msg;",
    "outputs": 1,
    "noerr": 0,
    "x": 370,
    "y": 160,
    "wires": [
      [
        "b99f0b51.195658"
      ]
    ]
  }
]
```
    [[screenshots/tempo4.png]]
    ###### Figure 4. Debug output from your first flow - the formatted time when you clicked the Inject node.