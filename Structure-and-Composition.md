# Structure and Compositions

When structuring the component, the following has to be considered:
+ should be able to integrate new features seamlessly
+ should be predictable
+ should not store specific business rules
+ should be KISS, DRY
+ should respect the components lifecycle - mount, unmount, render etc.
+ should be reactive
+ should have dumb views
+ should have an internal HMVC
+ should be isolated (stand by its own)
+ should not contain external dependencies

How should components be structured? It's best to structure them hierachically. I personally like the concept of __Atomic Design Pattern__. 

> Atomic design is methodology for creating design systems. - Brad Frost

The components, as well as the folder structure will have the following levels:

1. Atoms
2. Molecules
3. Organisms
4. Template
5. Pages

The components should have the following lifecycles:
- componentWillMount
- componentWillUnmount
- render
- componentDidMount
- componentShouldUpdate


## Dimensions
```javascript

function computeOrientation(props) {

  const { width, height, wrapperWidth, wrapperHeight } = props;
  const imageAspectRatio = width / height;
  const wrapperAspectRatio = wrapperWidth / wrapperHeight;
  
  const isPortrait = imageAspectRatio < wrapperAspectRatio;
  const isLandscape = imageAspectRatio > wrapperAspectRatio;
  const isPerfectFit = imageAspectRatio === wrapperAspectRatio;
  
  return {
    isPortrait,
    isLandscape,
    isPerfectFit
  }
}


function computeDimensions(props) {
  const { width, height, wrapperWidth, wrapperHeight } = props;
  
  const orientation = computeOrientation(props);
  
  if (orientation.isPortrait) {
    // height is greated than wrapper height, offset height
    const widthRatio = width / wrapperWidth;
    
    const isWidthLessThanWrapper =  widthRatio < 1;
    const isWidthEqual = widthRatio === 1;
    const isWidthGreaterThanWrapper = widthRatio > 1;
  
    const endWidth = wrapperWidth; // scale up, fit to wrapper width
    const endHeight = height / widthRatio; // scale up, now greater than wrapper height
    const max_x = 0;
    const max_y = 0;
    const min_x = 0;
    const min_y = -1 * Math.abs(wrapperHeight - endHeight);
    const offset_x = 0;
    const offset_y = min_y / 2;

    return {
      width: endWidth,
      height: endHeight,
      max_x,
      max_y,
      min_x,
      min_y,
      offset_x,
      offset_y
    }
    
  } else if (orientation.isLandscape) {
    // image width is greater/smaller than wrapper width, offset width
    
    const heightRatio = height / wrapperHeight;

    const endWidth = width / heightRatio; // scale up, fit to wrapper width
    const endHeight = wrapperHeight; // scale up, now greater than wrapper height
    const max_x = 0;
    const max_y = 0;
    const min_x = -1 * Math.abs(wrapperWidth - endWidth);
    const min_y = 0;
    const offset_x = min_x / 2;
    const offset_y = 0;

    return {
      width: endWidth,
      height: endHeight,
      max_x,
      max_y,
      min_x,
      min_y,
      offset_x,
      offset_y
    }
  } else {
    // height is the same, unable to reposition
  }
}



```

