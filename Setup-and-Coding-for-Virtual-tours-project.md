* Setting up: 
```
git clone git@github.com:scuhci/virtualtours2.0.git
cd virtualtours2.0 
yarn install
yarn bootstrap
yarn virtualtours
```
* Go to localhost:8000 

* Should be able to see the virtual campus tours. 

* Optional steps in case you don't have brew or node.js installed: 
  * Install homebrew: https://mac.install.guide/homebrew/3.html
  * To install yarn: ```brew install yarn```
  * Install nvm: ``` brew install nvm```
  * Install node.js at version 16: ```nvm install 16.14.0```

* Project structure: 
  * This project uses lerna, following the official Matterport SDK example project (https://github.com/matterport/showcase-sdk-examples) 
  * Under "packages": 
  * The "bundle" folder contains all the Matterport SDK files. Current version is 3.1.75.3, same as the Matterport SDK example. 
  * The "common" and "core" folders are library functions. To be able to refer to "common" and "core" from your own project, make sure when 
    to run ```yarn bootstrap``` then can import needed functions from '@mp/common' and '@mp/core'. 
  * Our main project "virtualtours" is a react/react-router/typescript 
  * The project "sandbox" is a simpler playground version for us to test around or quick start.  
  * If want to create new projects, copy the "sandbox" folder, go to its "package.json" file, then change name to project name. Then go to 
    overall "package.json" file and under "scripts", add ```"[project name]": "lerna run develop --scope=[project name] --stream --no- 
    sort",```
* How to consume Matterport space: 
```export class MainView extends Component<Props, State> {
  private sdk: any = null;
  private sdkKey: string = sdkKey;


  constructor(props: Props) {
    super(props);

  }

  async componentDidMount() {
    this.sdk = await GetSDK('sdk-iframe', this.sdkKey);
  }


  render() {
    //m refers to Matterport space ID, applicationKey is space's application key.
    const src = `./bundle/showcase.html?m=eE6srFdgFSR&applicationKey=prigk78dz4crrmb7p98czk0kc`;
    return (
      <div>
        <FrameView src={src}></FrameView>
      </div>
    );
  }
}
```

To get the MsID, go to the Matterport space, click "share", copy link in search engine and copy past where it says on url, "m=". 
To get the applicationKey, go to settings, then developer tools, then look for SDK key management and copy that key. 




