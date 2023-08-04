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
