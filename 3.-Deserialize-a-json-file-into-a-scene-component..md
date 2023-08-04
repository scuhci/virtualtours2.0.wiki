How to deserialize scene object json files and create scene objects in a few steps: 
1. Create scene component. 
2. 	  ```
	  function Box() {
	     this.inputs = {
	       visible: false,
	     };
	 
	     this.onInit = function() {
	     var THREE = this.context.three;
	     var geometry = new THREE.BoxGeometry(1, 1, 1);
             this.material = new THREE.MeshBasicMaterial();
             var mesh = new THREE.Mesh( geometry, this.material );
	     this.outputs.objectRoot = mesh;
	    };
	 
	     this.onEvent = function(type, data) {
	     }
	 
	     this.onInputsUpdated = function(previous) {
	     };
	 
	     this.onTick = function(tickDelta) {
	     }
	 
	     this.onDestroy = function() {
	       this.material.dispose();
	     };
	  }
          export const type = 'box';
          export const createBoxClosure = function () {
          return function () {
          return new Box();
    }
}
```
	 To consume the component, register the component with the sdk. In sandbox, this code is in Main.tsx. 
	 ```  
           async componentDidMount() {
           this.sdk = await GetSDK('sdk-iframe', this.sdkKey);
           await Promise.all([
           this.sdk.Scene.register("box", createBoxClosure()),
        ])
          const box_nodes = await this.sdk.Scene.deserialize(JSON.stringify(boxes));
          for (let i = 0; i < box_nodes.length; ++i) {
             box_nodes[i].start();
          }
        }
        ```