Welcome to the simple-draft-editor wiki!
`import React from 'react';
import $ from 'jquery';
import Immutable from 'immutable';
import { Editor, EditorState, RichUtils, Entity, AtomicBlockUtils, CompositeDecorator, Modifier, DefaultDraftBlockRenderMap } from 'draft-js';
import HashtagSpan from './HashtagSpan';
import CommaQuote from './CommaQuote';
import Tags, { TAGS } from './Tags';
import Media from './Media';
import HeadingStyleControls from './HeadingStyleControls';
import BlockStyleControls from './BlockStyleControls';
import InlineStyleControls, { INLINE_STYLES } from './InlineStyleControls';
import EditorMenu from './EditorMenu';
import EditorHeading from './EditorHeading';
import EditorTitle from './EditorTitle';
import EditorSubtitle from './EditorSubtitle';
import EditorCoverImage from './EditorCoverImage';
import styles from './styles';
import HashtagStrategy from './Hashtag/hashtagStrategy';
import { SelectionState } from 'draft-js';


const TAG_ENTITY_KEY = Entity.create('TAG', 'IMMUTABLE');
let type_heading = '';

function getEntityStrategy(mutability) {
  return function (contentBlock, callback) {
    contentBlock.findEntityRanges(
      (character) => {
        const entityKey = character.getEntity();
        if (entityKey === null) {
          return false;
        }
        return Entity.get(entityKey).getMutability() === mutability;
      },
      callback,
    );
  };
}

/**
 * Super simple decorators for handles and hashtags, for demonstration
 * purposes only. Don't reuse these regexes.
 */
// const HASHTAG_REGEX = /#[\w\u0590-\u05ff]+/g;

function findWithRegex(regex, contentBlock, callback) {
  const text = contentBlock.getText();
  let matchArr;
  let start;
  while ((matchArr = regex.exec(text)) !== null) {
    start = matchArr.index;
    callback(start, start + matchArr[0].length);
  }
}

// function hashtagStrategy(contentBlock, callback) {
//   findWithRegex(HASHTAG_REGEX, contentBlock, callback);
// }


// This function will implement or remove later
function removeInlineStyles(editorState, inlineStyles) {
  const selection = editorState.getSelection();
  const nextContentState = Object.keys(inlineStyles)
    .reduce((contentState, style) => Modifier.removeInlineStyle(
      contentState,
      selection,
      style,
    ), editorState.getCurrentContent());

  return EditorState.push(
    editorState,
    nextContentState,
    'change-inline-style',
  );
}

// Custom overrides for "code" style.
const styleMap = {
  CODE: {
    backgroundColor: 'rgba(0, 0, 0, 0.05)',
    fontFamily: '"Inconsolata", "Menlo", "Consolas", monospace',
    fontSize: 22,
    padding: 2,
  },
};

function getBlockStyle(block) {
  switch (block.getType()) {
    case 'blockquote':
      return 'RichEditor-blockquote';
    default:
      return null;
  }
}

function mediaBlockRenderer(block) {
  if (block.getType() === 'atomic') {
    return {
      component: Media,
      editable: false,
    };
  }

  return null;
}


class RichEditor extends Editor {
  constructor(props) {
    super(props);
    const decorator = new CompositeDecorator([
      // {
      //   strategy: getEntityStrategy('IMMUTABLE'),
      //   component: HashtagSpan,
      // },
      {
        strategy: HashtagStrategy,
        component: HashtagSpan,
      },
    ]);

    const blockRenderMap = Immutable.Map({
      CommaQuote: {
        element: 'section',
        wrapper: <CommaQuote {...this.props} />,
      },
    });

    this.extendedBlockRenderMap = DefaultDraftBlockRenderMap.merge(blockRenderMap);

    this.state = {
      editorState: EditorState.createEmpty(decorator),
      typeaheadState: null,
      urlStyleCoverImage: 'url(/assets/img/yoko.jpg)',
      urlStyleAvatar: 'url(/assets/img/tate.jpg)',
      totalDraft: this.props.totalDraft,
      title: this.props.title,
      subTitle: this.props.subTitle,
      activeTag: false,
      isHashTag: false,
    };

    this.focus = () => this.refs.editor.focus();
    this.onChange = (editorState) => this._onChange(editorState);

    this.handleKeyCommand = command => this._handleKeyCommand(command);
    this.onTab = e => this._onTab(e);
    this.toggleBlockType = type => this._toggleBlockType(type);
    this.toggleInlineStyle = style => this._toggleInlineStyle(style);
    this.imageClick = () => this._imageClick();

    // Parse Link
    this.linkClick = () => this._linkClick();
    this.selectOnClick = e => this._selectOnClick(e);

    // Change heading
    this.changeHeading = e => this._changeHeading(e);

    // Page break
    this.pageBreak = () => this._pageBreak();

    // Typehead
    this.onTagSelectChange = e => this._onTagSelectChange(e);
    this.onResetTypeHeadState = () => this._onResetTypeHeadState();

    this.changeState = () => this._changeState();
  }

  componentWillMount() {
    const promise = $.getJSON('/Blog/api/getTagList');
    promise.then((data) => {
      $.each(data.entry, (key, value) => {
        TAGS[key] = value;
      });
    });
  }

  _onResetTypeHeadState() {
    this.setState({ typeaheadState: null });
  }

  _onTagSelectChange(e) {
    if (e.target.value === '') {
      return false;
    }
    const typeaheadState = this.getTypeaheadState();
    const text = typeaheadState.text;

    const { editorState } = this.state;
    const contentState = editorState.getCurrentContent();
    const selection2 = contentState.getSelectionAfter();

    const entitySelection = selection2.set(
      'anchorOffset', selection2.getFocusOffset() - text.length,
    );

    const contentStateWithEntity = Modifier.replaceText(
      editorState.getCurrentContent(),
      entitySelection,
      `#${e.target.value}`,
      null,
      TAG_ENTITY_KEY,
    );

    const nextEditorState = EditorState.push(
      editorState, contentStateWithEntity, 'apply-entity',
    );

    this.typeaheadState = null;
    this.setState({ editorState: nextEditorState, typeaheadState: null });
  }

  // TypeHead
  hasEntityAtSelection() {
    const { editorState } = this.state;

    const selection = editorState.getSelection();
    if (!selection.getHasFocus()) {
      return false;
    }

    const contentState = editorState.getCurrentContent();
    const block = contentState.getBlockForKey(selection.getStartKey());
    return !!block.getEntityAt(selection.getStartOffset() - 1);
  }

  getTypeaheadRange() {
    const selection = window.getSelection();
    if (selection.rangeCount === 0) {
      return null;
    }
    if (this.hasEntityAtSelection()) {
      return null;
    }

    const range = selection.getRangeAt(0);
    let text = range.startContainer.textContent;

    // Remove text that appears after the cursor..
    text = text.substring(0, range.startOffset);

    // ..and before the typeahead token.
    const index = text.lastIndexOf('#');
    if (index === -1) {
      return null;
    }

    text = text.substring(index);

    return {
      text,
      start: index,
      end: range.startOffset,
    };
  }

  getTypeaheadState(invalidate = true) {
    if (!invalidate) {
      return this.typeaheadState;
    }

    const typeaheadRange = this.getTypeaheadRange();
    let text = null;
    if (!typeaheadRange) {
      if (this.typeaheadState == null) {
        this.typeaheadState = null;
        return null;
      }
      if (typeof this.typeaheadState.text === 'undefined') {
        return null;
      }
      text = this.typeaheadState.text;
    } else {
      text = typeaheadRange.text;
    }

    this.typeaheadState = {
      text,
      selectedIndex: 0,
    };

    return this.typeaheadState;
  }

  _onTypeaheadChange(typeaheadState) {
    // this.setState({
    //   typeaheadState,
    // });
  }

  _onChange(editorState) {
    this.setState({ editorState });
    // Set typeahead visibility. Wait a frame to ensure that the cursor is
    // updated.
    window.requestAnimationFrame(() => {
      this._onTypeaheadChange(this.getTypeaheadState());
    });

    // this._detectHashTag(editorState);
    this._checkIsHashTag(editorState);
    // this._moveCaret(editorState, 3);
  }

  _uploadAjax(image_id) {
    const file_data = $('input[type=file]').prop('files')[0];
    const form_data = new FormData();
    form_data.append('file', file_data);
    form_data.append('image_type', '4');
    form_data.append('article_id', '1234567');
    $.ajax({
      url: '/Blog/api/apiuploadfile',
      dataType: 'json',
      cache: false,
      contentType: false,
      processData: false,
      data: form_data,
      type: 'post',
      success(response) {
        $(`#image-id-${image_id}`).attr('src', response.result.image_url);
        $(`#image-spinner-id-${image_id}`).fadeOut('slow');
        $(`#image-spinner-id-${image_id}`).remove();
      },
    });
  }

  _imageClick() {
    const { editorState } = this.state;
    $('#file_upload').remove();
    $('.RichEditor-root').append('<input type="file" name="file_upload" id="file_upload" style="position:absolute;top:-100px" />');
    $('#file_upload').trigger('click');
    $('#file_upload').on('change', () => {
      const date = new Date();
      const image_id = date.getTime();
      const entityKey = Entity.create('image', 'IMMUTABLE', { src: '', image_id });
      this.setState({
        editorState: AtomicBlockUtils.insertAtomicBlock(
          editorState,
          entityKey,
          ' ',
        ),
      });

      // Read file offline
      const input = $('#file_upload');
      if (input[0].files && input[0].files[0]) {
        const reader = new FileReader();
        reader.onload = function (e) {
          $(`#image-id-${image_id}`).attr('src', e.target.result);
          $(`#image-spinner-id-${image_id}`).fadeIn('slow');
        };
        reader.readAsDataURL(input[0].files[0]);
      }
      this._uploadAjax(image_id);
    });
  }
  _changeBlockType(type) {
    const nextEditorState = RichUtils.toggleBlockType(
      this.state.editorState,
      type,
    );
    this.onChange(
      removeInlineStyles(nextEditorState, INLINE_STYLES),
    );
  }
  // Start Parse link
  _getLinkAjax(text, handleData) {
    $.ajax({
      url: '/blog/link-parse',
      dataType: 'json',
      data: {
        link: text,
      },
      type: 'post',
      success(response) {
        handleData(response);
      },
    });
  }

  _linkClick() {
    const {
      editorState,
    } = this.state;
    $('#myModal').modal('show');
    $('#text-link').val('');
    $('#parse-link').click(() => {
      $('#myModal').modal('hide');
      const text = $('#text-link').val();
      const contentState = editorState.getCurrentContent();
      const selection = editorState.getSelection();
      const inserttext = EditorState.push(
        editorState,
        Modifier.replaceText(
          contentState,
          selection,
          text,
          editorState.getCurrentInlineStyle(),
          null
        ),
      );
      this.setState({
        editorState: inserttext,
      });
      const entityKey = Entity.create('loading', 'IMMUTABLE', { src: '' });
      this.setState({
        editorState: AtomicBlockUtils.insertAtomicBlock(
          inserttext,
          entityKey,
          ' ',
        ),
      });
      this._parseLink(editorState, text);
    });
  }

  _loadMore() {
    const {
      editorState,
    } = this.state;

    const entityKey2 = Entity.create('loading', 'IMMUTABLE', {
      src: '',
    });
    this.setState({
      editorState: AtomicBlockUtils.insertAtomicBlock(
        editorState,
        entityKey2,
        ' ',
      ),
    });
  }

  _parseLink(editorState, text = '') {
    const contentState = editorState.getCurrentContent();
    const startKey = editorState.getSelection().getStartKey();
    const selectedBlockType = editorState
      .getCurrentContent()
      .getBlockForKey(startKey);
    const selection = editorState.getSelection();
    let str = selectedBlockType.getText();
    if (text !== '') {
      str = text;
    }
    const strsub = str.substring(0, 5);
    if (/\s/g.test(str) === true) {
      return false;
    }
    if (strsub !== 'http:') {
      if (strsub !== 'https') {
        return false;
      }
    }

    this._getLinkAjax(str, (output) => {
      const selectionState = selection.merge({
        anchorKey: startKey,
        anchorOffset: 0,
        focusKey: startKey,
        focusOffset: selectedBlockType.getLength(),
        hasFocus: true,
      });

      const removertext = EditorState.push(
        editorState,
        Modifier.removeRange(contentState, selectionState, 'backward'),
      );
      this.setState({
        editorState: removertext,
      });

      const entityKey2 = Entity.create('link', 'IMMUTABLE', {
        src: output,
      });
      this.setState({
        editorState: AtomicBlockUtils.insertAtomicBlock(
          removertext,
          entityKey2,
          ' ',
        ),
      });
    });
  }
  // End parse link

  // Change heading
  _changeHeading(e) {
    if (e.target.value === 'normal') {
      this.toggleBlockType(type_heading);
    } else {
      this.toggleBlockType(e.target.value);
      type_heading = e.target.value;
    }
  }
  // End change heading

  // Page break
  _pageBreak() {
    const { editorState } = this.state;
    const contentState = editorState.getCurrentContent();
    const startKey = editorState.getSelection().getStartKey();
    const selectedBlockType = editorState
      .getCurrentContent()
      .getBlockForKey(startKey);
    const selection = editorState.getSelection();
    const selectionState = selection.merge({
      anchorKey: startKey,
      anchorOffset: 0,
      focusKey: startKey,
      focusOffset: selectedBlockType.getLength(),
      hasFocus: true,
    });

    const moveselect = EditorState.push(
      EditorState.moveFocusToEnd(editorState),
      Modifier.replaceText(contentState, selectionState, selectedBlockType.getText()),
    );
    this.setState({ editorState: moveselect });

    const entityKey = Entity.create('pagebreak', 'IMMUTABLE', {
      src: '',
    });
    this.setState({
      editorState: AtomicBlockUtils.insertAtomicBlock(
        moveselect,
        entityKey,
        ' ',
      ),
    });
  }
  // End page break

  _handleKeyCommand(command) {
    const { editorState } = this.state;

    // Parse link - Enter command
    if (command === 'split-block') {
      const parse = this._parseLink(editorState);
      if (parse !== false) {
        this._loadMore();
        return true;
      }
    }

    const newState = RichUtils.handleKeyCommand(editorState, command);
    if (newState) {
      this.onChange(newState);
      return true;
    }
    return false;
  }

  _onTab(e) {
    const maxDepth = 4;
    this.onChange(RichUtils.onTab(e, this.state.editorState, maxDepth));
  }

  _toggleBlockType(blockType) {
    this.onChange(
      RichUtils.toggleBlockType(
        this.state.editorState,
        blockType,
      ),
    );
  }

  _toggleInlineStyle(inlineStyle) {
    this.onChange(
      RichUtils.toggleInlineStyle(
        this.state.editorState,
        inlineStyle,
      ),
    );
  }

  _findWithRegex(regex, contentBlock, callback) {
    const text = contentBlock.getText();
    let matchArr, start;
    while ((matchArr = regex.exec(text)) !== null) {
      console.log('call');
      start = matchArr.index;
      callback(start, start + matchArr[0].length);
    }
  }

  _detectHashTag(editorState) {
    console.log('vô đây 999');

    const HASHTAG_REGEX = /\#[\w\u0590-\u05ff]+/g;
    
    const contentState = editorState.getCurrentContent();

    var nextContentState;

    contentState.getBlockMap().map(contentBlock => {
      this._findWithRegex(HASHTAG_REGEX, contentBlock, (start, end) => {
        let selectionState = SelectionState.createEmpty(contentBlock.getKey());
        selectionState = selectionState.merge({
          anchorOffset: start,
          focusKey: contentBlock.getKey(),
          focusOffset: end,
        });

        var tag = contentBlock.getText().slice(start, end);        
        var key = Entity.create('HashTagSpan', 'MUTABLE', {tag: tag});

        nextContentState = Modifier.replaceText(contentState, selectionState, tag, null, key);

        let nextEditorState = EditorState.push(
          editorState,
          nextContentState,
          'change-inline-style'
        );
   
        this.setState({
          editorState: nextEditorState
        });

      });
    });
  }

  _moveCaret(editorState, offset) {
    console.log('function::_moveCaret');
    let selectionState = editorState.getSelection();
    let contentState   = editorState.getCurrentContent();
    let startKey       = selectionState.getStartKey();
    let contentBlock   = contentState.getBlockForKey(startKey);

    if (contentBlock.getText().length > 9) {
      selectionState = selectionState.merge({
        anchorOffset: offset,
        focusKey: contentState.getFirstBlock().getKey(),
        focusOffset: offset,
      });

      let newState = EditorState.forceSelection(editorState, selectionState);

      this.setState({ editorState: newState });
      
      setTimeout(() => {
        this.focus()
      },0);
    }
  }

  _getLastCharAtSelection(editorState)
  {
    console.log('function::_getLastCharAtSelection');
    // get selection
    var selection = editorState.getSelection();
    // get block key at select
    var startKey = selection.getStartKey();
    // get content state
    const contentState = editorState.getCurrentContent();
    // get content block
    var contentBlock = contentState.getBlockForKey(startKey);    
    // get start offset, end offset of caret
    var startOffset = selection.getStartOffset();
    var endOffset   = selection.getEndOffset();
    // get last char at caret
    if (startOffset === endOffset && startOffset > 0) {
      endOffset = startOffset; 
      startOffset = startOffset - 1;
    } else {
      startOffset = endOffset - 1;
    }
    var lastChar = contentBlock.getText().slice(startOffset, endOffset);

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
    }

    return lastChar;
  }

  _checkIsHashTag(editorState) {
    console.log('function::_checkIsHashTag');

    let selection = editorState.getSelection();
    let startKey  = selection.getStartKey();
    let endKey    = selection.getEndKey();
    
    
    
    if (startKey !== endKey) {
      return null;
    }


    const contentState = editorState.getCurrentContent();
    let contentBlock   = contentState.getBlockForKey(startKey);

    let startOffset = selection.getStartOffset();
    let endOffset   = selection.getEndOffset();

    
    // console.log('getdecorator = ' + editorState.getDecorator().getPropsForKey(''));

    console.log('startOffset = '+startOffset);
    console.log('endOffset = '+endOffset);

    // get last character
    console.log(this._getLastCharAtSelection(editorState));

    // // // not selection text --> go ahead 1 char
    // if (startOffset === endOffset && startOffset > 0) {
    //   startOffset = endOffset = startOffset + 1;
    // }

    const focusOffset = selection.getFocusOffset();
    // console.log('focusOffset = '+focusOffset);
    
    let startEntityKey = contentBlock.getEntityAt(startOffset);
    // let startEntityKey = contentBlock.getEntityAt(focusOffset);

    // console.log(startEntityKey);

    if (startOffset === endOffset && startOffset > 0) {
      endOffset = startOffset; 
      startOffset = startOffset - 1;
    } else {
      startOffset = endOffset - 1;
    }


    for (let i = startOffset; i < endOffset; i++) {
      let entityKey = contentBlock.getEntityAt(i);
    }

    let isHashTag = false;
    
    if (startEntityKey != null) {
      const myEntity =  Entity.get(startEntityKey);
      let type = myEntity.getType();
      console.log('Entity Type = ' + type);
      // check is HashTag
      if (type === 'HashTagSpan') {
        isHashTag = true;
        // this.setState({ isHashTag: isHashTag });
        // this.setState({ activeTag: true });
        
        // get hashtag text
        // let data = myEntity.getData();
        // console.log('hashtag text = ' + data);

      // not hash tag
      } else {
        isHashTag = false;
        // this.setState({ isHashTag: isHashTag });
        // this.setState({ activeTag: false });
      }
      


    } else {
      isHashTag = false;
      // this.setState({ isHashTag: isHashTag });
      // this.setState({ activeTag: false });
    }

    console.log('isHashTag = ' + isHashTag);
  }

  _checkModeInputTag() {
    // const selectionState = this.state.editorState.getSelection();
    // const offset = selectionState.getAnchorOffset();
    // const focusOffset = selectionState.getFocusOffset();

    // const anchorKey = selectionState.getAnchorKey();
    // const contentState = this.state.editorState.getCurrentContent();
    // const currentContentBlock = contentState.getBlockForKey(anchorKey);
    // const currentContentBlockText = currentContentBlock.getText();

    // const selectionText = currentContentBlockText.slice(offset, focusOffset);

    // console.log(selectionText);

    
    let selection = this.state.editorState.getSelection();
    let startKey  = selection.getStartKey();
    let endKey    = selection.getEndKey();
 
    if (startKey !== endKey) {
      return null;
    }

    const contentState = this.state.editorState.getCurrentContent()
    let contentBlock   = contentState.getBlockForKey(startKey);

    let startOffset = selection.getStartOffset();
    let endOffset   = selection.getEndOffset();

    
    let startEntityKey = contentBlock.getEntityAt(startOffset);

    // console.log(startEntityKey);


    for (let i = startOffset; i < endOffset; i++) {
      let entityKey = contentBlock.getEntityAt(i);
    }
    if (startEntityKey != null) {
      const myEntity =  Entity.get(startEntityKey);
      let type = myEntity.getType();
      
      // check is HashTag
      if (type === 'HashTagSpan') {
        // this.setState({ isHashTag: true });

      }
      

      let data = myEntity.getData();
    }









    // const { editorState } = this.state;
    // const selectionState = editorState.getSelection();
    // const anchorKey = selectionState.getAnchorKey();
    // //console.log(anchorKey);
    // const currentContent = editorState.getCurrentContent();
    // const currentContentBlock = currentContent.getBlockForKey(anchorKey);

    // let start = selectionState.getStartOffset();
    // let end = selectionState.getEndOffset();
    // if (start === end) {
    //   start = end;
    // }

    // // console.log(start);
    // // console.log(end);
    
    // const selectedText = currentContentBlock.getText().slice(start, end);

    // console.log(selectedText);



    // const entity = this._getSelectionEntity(editorState);
    // console.log(entity);
  }

  _getSelectionEntity(editorState) {
    let entity;
    const selection = editorState.getSelection();
    let start = selection.getStartOffset();
    let end = selection.getEndOffset();

    if (start === end && start === 0) {
      end = 1;
    } else if (start === end) {
      start -= 1;
    }

    const block = this._getSelectedBlock(editorState);
    
    for (let i = start; i < end; i += 1) {
      const currentEntity = block.getEntityAt(i);

      if (!currentEntity) {
        entity = undefined;
        break;
      }
      if (i === start) {
        entity = currentEntity;
      } else if (entity !== currentEntity) {
        entity = undefined;
        break;
      }
    }
    return entity;
  }

  _getSelectedBlock(editorState) {
    if (editorState) {
      return this._getSelectedBlocksList(editorState).get(0);
    }
    return undefined;
  }

  _getSelectedBlocksList(editorState) {
    return this._getSelectedBlocksMap(editorState).toList();
  }

  _getSelectedBlocksMap(editorState) {
    const selectionState = editorState.getSelection();
    const contentState = editorState.getCurrentContent();
    const startKey = selectionState.getStartKey();
    const endKey = selectionState.getEndKey();
    const blockMap = contentState.getBlockMap();
   
    return blockMap
      .toSeq()
      .skipUntil((_, k) => k === startKey)
      .takeUntil((_, k) => k === endKey)
      .concat([[endKey, blockMap.get(endKey)]]);
  }

  renderTypeahead() {
    const { editorState } = this.state;
    if (this.state.typeaheadState === null) {
      return null;
    }
    return (
      <Tags
        editorState={editorState}
        typeaheadState={this.state.typeaheadState}
        onTagSelectChange={this.onTagSelectChange}
        onResetTypeHeadState={this.onResetTypeHeadState}
      />
    );
  }

  _changeState() {
    // change status of menu
    if (this.state.activeTag) {
      this.setState({ activeTag: false });
    } else {
      this.setState({ activeTag: true});
    } 
    // console.log(this.state.activeTag);

    // add HashTag element
    console.log('add tag by button');

      const {editorState} = this.state;
      const contentState = editorState.getCurrentContent();
      
      // console.log(contentState);
      // the entity is created from the content state and returns the actual entety
      // we don't need the actual entety but we do need a key
      const entityKey = Entity.create(
        'HashTagSpan',
        'MUTABLE',
        {data: '#'}
      );
      // console.log(entityKey);
      // this.setState({
      //   editorState: RichUtils.toggleLink(
      //     editorState,
      //     editorState.getSelection(),
      //     entityKey
      //   )
      // }, () => {
      //   setTimeout(() => this.refs.editor.focus(), 0);
      // });

      // add #
      const selection = editorState.getSelection();
      const nextContentState = Modifier.replaceText(contentState, selection, '#', null, entityKey);
      let nextEditorState = EditorState.push(
        editorState,
        nextContentState,
        'change-inline-style'
      );
 
      this.setState({
        editorState: nextEditorState,
        isHashTag: true,
      }, () => {
        setTimeout(() => this.refs.editor.focus(), 0);
      });

      console.log(66666); 
  }

  render() {
    const { editorState } = this.state;
    return (
      <div>
        <EditorHeading totalDraft={this.state.totalDraft} />
        <EditorMenu
          activeMenu={this.state.activeMenu}
          editorState={this.state.editorState}
          changeState={this.changeState}
          activeTag={this.state.activeTag}
        />
        <EditorCoverImage
          styleCoverImage={this.state.urlStyleCoverImage}
          styleAvatar={this.state.urlStyleAvatar}
          editorState={editorState}
        />
        <div className="editorBodyContent">
          <EditorTitle title={this.state.title} />
          <EditorSubtitle subTitle={this.state.subTitle} />
          <div className="RichEditor-editor editorBodyContent__textarea editorBodyContent__textarea--content">
            <Editor
              blockRendererFn={mediaBlockRenderer}
              blockStyleFn={getBlockStyle}
              blockRenderMap={this.extendedBlockRenderMap}
              customStyleMap={styleMap}
              editorState={editorState}
              handleKeyCommand={this.handleKeyCommand}
              onChange={this.onChange}
              onTab={this.onTab}
              placeholder="あなたの体験を聞かせてください"
              ref="editor"
            />
          </div>
        </div>
        <div style={styles.selectTypeHead}>
          {this.renderTypeahead()}
        </div>
      </div>
    );
  }
}

export default RichEditor;
`