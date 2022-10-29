# VFX Advanced Event Tester

The VFX Advanced Event Tester enables making test configurations for your effects, especially effects that require code to run in your game. It can simulate events and compute **VFXEventAttribute** payloads.

![image](https://user-images.githubusercontent.com/4037271/198815324-229ecad1-23a7-4abb-bd29-15ecdad1e040.png)

## Usage

The VFX Event Tester Window can be opened using the `Window/Visual Effects/VFX Advanced Event Tester`. 

Upon opening, the window displays this header, in wait for selecting a Visual Effect in the scene.

![image](https://user-images.githubusercontent.com/4037271/198815364-dde324bf-5d7e-40ac-899d-1b05fc1478b4.png)

Upon selecting Game Objects with Visual Effect Components, the Target property field changes to match Selection. Using the lock button, you can prevent selection to change the target.

![image](https://user-images.githubusercontent.com/4037271/198815408-2dc6b52e-81e2-4267-ad20-3193b02124b9.png)

In order to start testing events on the Visual Effect, click the "Create Test Component on Game Object" to add a **VFX Event Test Container component** . When Created, the button is replaced by the actual inspector.

![image](https://user-images.githubusercontent.com/4037271/198815472-7dc6d8ab-f943-4f57-9e85-0e66a7e9d7df.png)

When the VFXEventTest component is added to the game object a list is prompted to add VFX Event Tests.

### VFX Event Tests

![image](https://user-images.githubusercontent.com/4037271/198815757-a809fdcf-7459-4788-ae44-c279bf1463ce.png)


VFX Event Tests provides a single test case for events in VFX, it is composed by:
- Events that can be fired by an **Update Behaviour**
  - A Single Event : For instance an explosion
  - An event launched at the start of the Behaviour
  - An event launched at the end of the Behaviour
- Optional Update Loop
- Optional Single Event

- The Update Behaviour is defined in its own category, you can change it using the `...` button on the right side of the header bar

![image](https://user-images.githubusercontent.com/4037271/198816039-031f8333-63ea-47a1-b512-643624dd0e3d.png)

- Finally a list Event Attribute Modifiers that enable to compute Event Attributes. 

![image](https://user-images.githubusercontent.com/4037271/198815887-04d9290e-b688-4725-9f5c-cc1ee41a4035.png)

in order to add an event attribute modifier, click the `+` button of the list 

![image](https://user-images.githubusercontent.com/4037271/198815904-3d0352eb-8370-44e6-b61a-9808773adf4b.png)


## VFX Event Test Container components

The VFXEventTest component is a component that holds configuration for the tests. It is editor-only.

![image](https://user-images.githubusercontent.com/4037271/198815337-cf118c07-e93e-451f-a52b-74f778513d21.png)

These components can be added next to the Visual Effects by the VFX Advanced Event Tester.

## API

You can create **Update Behaviors** and **Event Attribute Modifiers** by extending the classes `VFXEventSendUpdateBehavior` and `VFXEventAttributeSetup` classes.

