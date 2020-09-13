## SimpleUI

SimpleUI is an UI framework/library build on top of JavaFx. Its split into two general parts: The UI state and the scene tree. SimpleUI constructs the scene tree from the state which can then be shown to the user. The same state produces always the same scene. To create interactive interfaces, the state can be updated which then triggers SimpleUI to modify or rebuild the existing scene tree to match the new state.



TODO

- creating a scene tree from the ui-state ❌

- updating the state and scene ❌

  - how to update
  - Mutation process in depth

- performance optimizations ❌

- properties and elements ❌

  - elements

    - e.g.:

      ```
      MyElement
      - accepts all properties from the node-group
      - accepts all properties from the region-group
      - accepts all properties from the event-group
      - accepts some special properties
      	* XyzProp:
      		this properties defines ...
      ```

  - properties

    - dont explain every property, only the general categories/groups and important props (e.g. itemListprop, mutationProp, idProp) + where to find the other properties

- custom properties and elements❌ 

- modifying existing elements❌ 

- streams❌

- sui profiler❌

- using simpleui with simpleapplication view system❌