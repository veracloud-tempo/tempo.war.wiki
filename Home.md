# Welcome to the VeraCloud _Tempo_ wiki!

VeraCloud _Tempo_ is a flow-based programming tool. It uses a visual programming approach that allows programmers to connect predefined code blocks together to perform a task. The connected code blocks, known as 'nodes', usually a combination of input nodes, processing nodes and output nodes, when wired together make up a 'flow'.

## Runtime/Editor

VeraCloud _Tempo_ consists of JavaEE-based runtime deployed as a [Web Application Resource (WAR)](https://en.wikipedia.org/wiki/WAR_(file_format)) that you point a web browser at to access the flow editor. Within the browser you create your application by dragging nodes from your palette into a workspace and start to wire them together. With a single click, the application is deployed back to the runtime where it is run.

[[screenshots/tempo1.png]]
###### Figure 1. The VeraCloud _Tempo_ flow editor - showing the node palette (left), workspace (centre), info/debug sidebar (right).

## Creating your first flow

Once VeraCloud _Tempo_ is running, point a local browser at `http://localhost:8080/tempo`.

 1. Add an Inject node

The Inject node allows you to inject messages into a flow, either by clicking the button on the node, or by setting a time interval between injects.

Drag one onto the workspace from the palette.

Open the sidebar (Ctrl-Space, or via the dropdown menu) and select the info tab.

Select the newly added Inject node to see information about its properties and a description of what it does (Figure 1).