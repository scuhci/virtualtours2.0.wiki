``` 
 private addMattertagNode1 = (sdk: any) => {
    let matterTags: any = [];
    hotspots.map((e) => {
      matterTags.push({
        label: e.title,
        description: e.description,
        anchorPosition: {
          x: e.positionX,
          y: e.positionY,
          z: e.positionZ,
        },
        stemVector: { x: e.stemVectorX, y: e.stemVectorY, z: e.stemVectorZ },
        mediaType: e.type,
        mediaSrc: e.url,
        media: {
          type: "mattertag.media." + e.type,
          src: e.url,
        }
      });
      return 0;
    }
    );
    // @ts-ignore 

    sdk.Mattertag.add(matterTags).then(function (mattertagIds) {
      console.log(mattertagIds);
      sdk.Mattertag.getData()
        .then(function (mattertags: any) {
          for (let i = 0; i < matterTags.length; i++) {
            window.matchMedia("(min-width: 768px)").matches ? sdk.Asset.registerTexture(`${mattertags[i].sid}1`, getImage(mattertags[i].label)) : sdk.Mattertag.registerIcon(`${mattertags[i].sid}1`, icon2);
            sdk.Mattertag.editIcon(mattertags[i].sid, `${mattertags[i].sid}1`);
          }

        }).catch(function (error: any) {
          console.log(error)
        });
    })
  };

```