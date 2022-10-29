# VFXGraph Debug Stats

In the VFX Extension menu, you can toggle the Toggle Debug Stats menu entry to display additional information about particle systems and spawn systems. Many of these informations will require you to attach the graph window to a scene instance to be displayed correctly.

![](https://raw.githubusercontent.com/peeweek/net.peeweek.vfxgraph-extras/master/Documentation%7E/DebugStats.png)

## Spawn Contexts Debug Stats

Next to Spawn Contexts, the debug stats display the state of the currently running instance (attached) in scene.
- Header Bar
  - **Play/Pause/Unknown** icon
  - **CurrentTime** / **Loop Time**
  - A **progress bar** for the current playing state 
    - **Green** if Playing
    - **Orange** if Delayed
    - **Red** if Stopped
    - **Gray** if unable to evaluate 
  - A Summary Message about the current play state, and the loop state
- The list of currently required **VFX Event Attributes**

![image](https://user-images.githubusercontent.com/4037271/198814630-fa4bc2b5-d063-4790-95a2-8af2b639ff39.png)

If the VFXGraph window is not attached, the panel will display an "Unknown State" and prompt to attach to a relevant component. 

![image](https://user-images.githubusercontent.com/4037271/198814598-62ecd2d2-d135-4b9e-864d-5092f7012142.png)


## Particle Systems

Next to Particle/Particle Strip Initialize Contexts, the debug stats display the state of the currently running instance of the System (attached) in scene.
- Header Bar "System Info"
  - A **Progress Bar** showing the current occupancy of the system (alive/max particles)
  - Some **Flags** showing if the System is **Enabled/Disabled**, **Awake/Sleeping** and **Visible/Culled**

- The overall GPU memory footprint of this system (computed from System Capacity × Stored Attribute memory footprint) *
- The list of currently stored **Attributes** as footprint

_* the memory footprint seemingly includes unused allocation in buffers that speed up computing at the expense of more memory allocation, these attributes are depicted as **(unused)** in the list_

![image](https://user-images.githubusercontent.com/4037271/198814748-a1b20a51-1605-4d13-9c57-d8e39c05816c.png)
