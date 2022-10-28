# Output Camera Blocks & Operators

In VFX Graph, the Camera Type refers to only one camera in the game. However, in some cases, such as split-screen, we want to refer to the camera as "The currently rendering camera". Output Camera feature provides blocks and operators that are only compatible with output contexts, and that enable getting values from the currently rendering camera.

## Output Camera (Operator)

The output Camera Operator gets values from the Currently rendering Camera. 
It is only working when connected to an Output Context.

![image](https://user-images.githubusercontent.com/4037271/198511368-3f63de83-8ea4-4746-bca6-c85910e5513c.png)

- **Position** the world-space position of the camera
- **Forward** the world-space direction (forward vector) of the camera
- **Up** the world-space up vector of the camera
- **Right** the worls-space right vector of the camera
- **Resolution** the current rendering resolution of the camera (in pixels)
- **NearFarPlane** the near and far plane distances of the camera, encoded in X and Y components
- **FieldOfView** the field of View of the camera projection, in radians
- **Ratio** the rendering ratio (width/height) of the camera

## Output Camera Position to View (Operator)

The output Camera Position to view operator outputs in Camera space an input position based on a Mode, at the near plane distance + offset.
See below for camera modes.

![image](https://user-images.githubusercontent.com/4037271/198511384-96707f0b-d4c9-4aca-8892-228856e4dcdb.png)

- **Position** the input position to transform
- **Position Mode** the position mode for use as referential in camera space
- **Near Plane Offset** an offset to the near plane for the particles

## Transform Position to Output Camera (Block)

The Transform Position to Output Camera transforms particle positions to camera space based on a Mode, at the near plane distance + offset.
See below for camera modes.

![image](https://user-images.githubusercontent.com/4037271/198511395-a20c2efc-a2cc-4c32-9f70-91af847d4c90.png)

- **Position Mode** the position mode for use as referential in camera space
- **Near Plane Offset** an offset to the near plane for the particles

## Position Modes

There are four camera Modes available in the **Transform Position to Output Camera** block and **Output Camera Position to View** operator dropdown.

In all modes the positions are set in an orthogonal referential as follows:
- X : Camera Right Axis
- Y : Camera Up Axis
- Z : Camera Forward Axis

The modes control how X and Y axis scales depending on the screen ratio.

### 1 - Normalize to Viewport

The **Normalize to Viewport** mode scales the axis as follows:
- X Axis scales from Left (-1.0) to Right (1.0)
- Y Axis scales from Bottom (-1.0) to Top (1.0)

![sspos-normalize](https://user-images.githubusercontent.com/4037271/198529921-83785d35-a1b5-42e6-926c-d44f9dfcec4c.gif)

### 2 - Ratio Correct (Width)

The **Ratio Correct (Width)** mode scales the axis as follows:
- X Axis scales from Left (-1.0) to Right (1.0)
- Y Axis scales accordingly to maintain correcgt aspect ratio in coordinates

![sspos-ratiocorrect-width](https://user-images.githubusercontent.com/4037271/198530049-d226819e-b4e9-43d4-994f-22dade807c82.gif)

### 3 - Ratio Correct (Height)

The **Ratio Correct (Width)** mode scales the axis as follows:
- Y Axis scales from Bottom (-1.0) to Top (1.0)
- X Axis scales accordingly to maintain correcgt aspect ratio in coordinates

![sspos-ratiocorrect-height](https://user-images.githubusercontent.com/4037271/198530076-7d5db047-1874-451e-91c2-281a1a79f1b7.gif)

### 4 - Ratio Correct (Auto)

The **Ratio Correct (Auto)** chooses automatically between Ratio Correct Width and Height based on screen ratio, so the shorter axis (between witdth, and height) is chosen.

![sspos-ratiocorrect-auto](https://user-images.githubusercontent.com/4037271/198530091-1f96e5c3-d692-4e92-8df8-4196ca1119d0.gif)



