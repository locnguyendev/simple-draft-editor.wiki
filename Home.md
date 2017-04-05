Welcome to the simple-draft-editor wiki!
`
    /*----*/
    let decorationList = editorState.getDecorator().getDecorations(contentBlock, contentState);
    let decorator = editorState.getDecorator();

    // get last char decoration
    let list = [];
    decorationList.map(a => list.push(a));
    console.log('decorationList = ' + decorationList);

    // console.log('decorationList-LastKey = ' + list[startOffset] +';');
    
    // console.log('key = ' + startKey);

    if (list[startOffset] != undefined) {
      let decoratorKey = list[startOffset].replace('.','-');
      // let decoratorKey = startKey + '-1-0';
      // let decoratorKey = '0.0';
      console.log('decorator-key = '+ decoratorKey);

      let lastCharDecorationType = editorState.getDecorator().getComponentForKey(decoratorKey).name;
      console.log('decorator-type = ' + lastCharDecorationType);
      // console.log('decorator-prop = ' + editorState.getDecorator().getComponentForKey(decoratorKey));

      if(lastCharDecorationType === 'HashtagSpan') {
          console.log('an cam');
          this.setState({ isHashTag: true });
          this.setState({activeTag: true});
      } else {
          this.setState({ isHashTag: false });
          this.setState({activeTag: false});
      }
    } else {
          this.setState({ isHashTag: false });
          this.setState({activeTag: false});
    }`