<!DOCTYPE html>
<html>
<head><meta charset="utf-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Tutorial 1 - MIST region detection, functional annotation and imputation (Melanoma)</title><script src="https://cdnjs.cloudflare.com/ajax/libs/require.js/2.1.10/require.min.js"></script>




<style type="text/css">
    pre { line-height: 125%; }
td.linenos .normal { color: inherit; background-color: transparent; padding-left: 5px; padding-right: 5px; }
span.linenos { color: inherit; background-color: transparent; padding-left: 5px; padding-right: 5px; }
td.linenos .special { color: #000000; background-color: #ffffc0; padding-left: 5px; padding-right: 5px; }
span.linenos.special { color: #000000; background-color: #ffffc0; padding-left: 5px; padding-right: 5px; }
.highlight .hll { background-color: var(--jp-cell-editor-active-background) }
.highlight { background: var(--jp-cell-editor-background); color: var(--jp-mirror-editor-variable-color) }
.highlight .c { color: var(--jp-mirror-editor-comment-color); font-style: italic } /* Comment */
.highlight .err { color: var(--jp-mirror-editor-error-color) } /* Error */
.highlight .k { color: var(--jp-mirror-editor-keyword-color); font-weight: bold } /* Keyword */
.highlight .o { color: var(--jp-mirror-editor-operator-color); font-weight: bold } /* Operator */
.highlight .p { color: var(--jp-mirror-editor-punctuation-color) } /* Punctuation */
.highlight .ch { color: var(--jp-mirror-editor-comment-color); font-style: italic } /* Comment.Hashbang */
.highlight .cm { color: var(--jp-mirror-editor-comment-color); font-style: italic } /* Comment.Multiline */
.highlight .cp { color: var(--jp-mirror-editor-comment-color); font-style: italic } /* Comment.Preproc */
.highlight .cpf { color: var(--jp-mirror-editor-comment-color); font-style: italic } /* Comment.PreprocFile */
.highlight .c1 { color: var(--jp-mirror-editor-comment-color); font-style: italic } /* Comment.Single */
.highlight .cs { color: var(--jp-mirror-editor-comment-color); font-style: italic } /* Comment.Special */
.highlight .kc { color: var(--jp-mirror-editor-keyword-color); font-weight: bold } /* Keyword.Constant */
.highlight .kd { color: var(--jp-mirror-editor-keyword-color); font-weight: bold } /* Keyword.Declaration */
.highlight .kn { color: var(--jp-mirror-editor-keyword-color); font-weight: bold } /* Keyword.Namespace */
.highlight .kp { color: var(--jp-mirror-editor-keyword-color); font-weight: bold } /* Keyword.Pseudo */
.highlight .kr { color: var(--jp-mirror-editor-keyword-color); font-weight: bold } /* Keyword.Reserved */
.highlight .kt { color: var(--jp-mirror-editor-keyword-color); font-weight: bold } /* Keyword.Type */
.highlight .m { color: var(--jp-mirror-editor-number-color) } /* Literal.Number */
.highlight .s { color: var(--jp-mirror-editor-string-color) } /* Literal.String */
.highlight .ow { color: var(--jp-mirror-editor-operator-color); font-weight: bold } /* Operator.Word */
.highlight .w { color: var(--jp-mirror-editor-variable-color) } /* Text.Whitespace */
.highlight .mb { color: var(--jp-mirror-editor-number-color) } /* Literal.Number.Bin */
.highlight .mf { color: var(--jp-mirror-editor-number-color) } /* Literal.Number.Float */
.highlight .mh { color: var(--jp-mirror-editor-number-color) } /* Literal.Number.Hex */
.highlight .mi { color: var(--jp-mirror-editor-number-color) } /* Literal.Number.Integer */
.highlight .mo { color: var(--jp-mirror-editor-number-color) } /* Literal.Number.Oct */
.highlight .sa { color: var(--jp-mirror-editor-string-color) } /* Literal.String.Affix */
.highlight .sb { color: var(--jp-mirror-editor-string-color) } /* Literal.String.Backtick */
.highlight .sc { color: var(--jp-mirror-editor-string-color) } /* Literal.String.Char */
.highlight .dl { color: var(--jp-mirror-editor-string-color) } /* Literal.String.Delimiter */
.highlight .sd { color: var(--jp-mirror-editor-string-color) } /* Literal.String.Doc */
.highlight .s2 { color: var(--jp-mirror-editor-string-color) } /* Literal.String.Double */
.highlight .se { color: var(--jp-mirror-editor-string-color) } /* Literal.String.Escape */
.highlight .sh { color: var(--jp-mirror-editor-string-color) } /* Literal.String.Heredoc */
.highlight .si { color: var(--jp-mirror-editor-string-color) } /* Literal.String.Interpol */
.highlight .sx { color: var(--jp-mirror-editor-string-color) } /* Literal.String.Other */
.highlight .sr { color: var(--jp-mirror-editor-string-color) } /* Literal.String.Regex */
.highlight .s1 { color: var(--jp-mirror-editor-string-color) } /* Literal.String.Single */
.highlight .ss { color: var(--jp-mirror-editor-string-color) } /* Literal.String.Symbol */
.highlight .il { color: var(--jp-mirror-editor-number-color) } /* Literal.Number.Integer.Long */
  </style>



<style type="text/css">
/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

/*
 * Mozilla scrollbar styling
 */

/* use standard opaque scrollbars for most nodes */
[data-jp-theme-scrollbars='true'] {
  scrollbar-color: rgb(var(--jp-scrollbar-thumb-color))
    var(--jp-scrollbar-background-color);
}

/* for code nodes, use a transparent style of scrollbar. These selectors
 * will match lower in the tree, and so will override the above */
[data-jp-theme-scrollbars='true'] .CodeMirror-hscrollbar,
[data-jp-theme-scrollbars='true'] .CodeMirror-vscrollbar {
  scrollbar-color: rgba(var(--jp-scrollbar-thumb-color), 0.5) transparent;
}

/* tiny scrollbar */

.jp-scrollbar-tiny {
  scrollbar-color: rgba(var(--jp-scrollbar-thumb-color), 0.5) transparent;
  scrollbar-width: thin;
}

/*
 * Webkit scrollbar styling
 */

/* use standard opaque scrollbars for most nodes */

[data-jp-theme-scrollbars='true'] ::-webkit-scrollbar,
[data-jp-theme-scrollbars='true'] ::-webkit-scrollbar-corner {
  background: var(--jp-scrollbar-background-color);
}

[data-jp-theme-scrollbars='true'] ::-webkit-scrollbar-thumb {
  background: rgb(var(--jp-scrollbar-thumb-color));
  border: var(--jp-scrollbar-thumb-margin) solid transparent;
  background-clip: content-box;
  border-radius: var(--jp-scrollbar-thumb-radius);
}

[data-jp-theme-scrollbars='true'] ::-webkit-scrollbar-track:horizontal {
  border-left: var(--jp-scrollbar-endpad) solid
    var(--jp-scrollbar-background-color);
  border-right: var(--jp-scrollbar-endpad) solid
    var(--jp-scrollbar-background-color);
}

[data-jp-theme-scrollbars='true'] ::-webkit-scrollbar-track:vertical {
  border-top: var(--jp-scrollbar-endpad) solid
    var(--jp-scrollbar-background-color);
  border-bottom: var(--jp-scrollbar-endpad) solid
    var(--jp-scrollbar-background-color);
}

/* for code nodes, use a transparent style of scrollbar */

[data-jp-theme-scrollbars='true'] .CodeMirror-hscrollbar::-webkit-scrollbar,
[data-jp-theme-scrollbars='true'] .CodeMirror-vscrollbar::-webkit-scrollbar,
[data-jp-theme-scrollbars='true']
  .CodeMirror-hscrollbar::-webkit-scrollbar-corner,
[data-jp-theme-scrollbars='true']
  .CodeMirror-vscrollbar::-webkit-scrollbar-corner {
  background-color: transparent;
}

[data-jp-theme-scrollbars='true']
  .CodeMirror-hscrollbar::-webkit-scrollbar-thumb,
[data-jp-theme-scrollbars='true']
  .CodeMirror-vscrollbar::-webkit-scrollbar-thumb {
  background: rgba(var(--jp-scrollbar-thumb-color), 0.5);
  border: var(--jp-scrollbar-thumb-margin) solid transparent;
  background-clip: content-box;
  border-radius: var(--jp-scrollbar-thumb-radius);
}

[data-jp-theme-scrollbars='true']
  .CodeMirror-hscrollbar::-webkit-scrollbar-track:horizontal {
  border-left: var(--jp-scrollbar-endpad) solid transparent;
  border-right: var(--jp-scrollbar-endpad) solid transparent;
}

[data-jp-theme-scrollbars='true']
  .CodeMirror-vscrollbar::-webkit-scrollbar-track:vertical {
  border-top: var(--jp-scrollbar-endpad) solid transparent;
  border-bottom: var(--jp-scrollbar-endpad) solid transparent;
}

/* tiny scrollbar */

.jp-scrollbar-tiny::-webkit-scrollbar,
.jp-scrollbar-tiny::-webkit-scrollbar-corner {
  background-color: transparent;
  height: 4px;
  width: 4px;
}

.jp-scrollbar-tiny::-webkit-scrollbar-thumb {
  background: rgba(var(--jp-scrollbar-thumb-color), 0.5);
}

.jp-scrollbar-tiny::-webkit-scrollbar-track:horizontal {
  border-left: 0px solid transparent;
  border-right: 0px solid transparent;
}

.jp-scrollbar-tiny::-webkit-scrollbar-track:vertical {
  border-top: 0px solid transparent;
  border-bottom: 0px solid transparent;
}

/*
 * Phosphor
 */

.lm-ScrollBar[data-orientation='horizontal'] {
  min-height: 16px;
  max-height: 16px;
  min-width: 45px;
  border-top: 1px solid #a0a0a0;
}

.lm-ScrollBar[data-orientation='vertical'] {
  min-width: 16px;
  max-width: 16px;
  min-height: 45px;
  border-left: 1px solid #a0a0a0;
}

.lm-ScrollBar-button {
  background-color: #f0f0f0;
  background-position: center center;
  min-height: 15px;
  max-height: 15px;
  min-width: 15px;
  max-width: 15px;
}

.lm-ScrollBar-button:hover {
  background-color: #dadada;
}

.lm-ScrollBar-button.lm-mod-active {
  background-color: #cdcdcd;
}

.lm-ScrollBar-track {
  background: #f0f0f0;
}

.lm-ScrollBar-thumb {
  background: #cdcdcd;
}

.lm-ScrollBar-thumb:hover {
  background: #bababa;
}

.lm-ScrollBar-thumb.lm-mod-active {
  background: #a0a0a0;
}

.lm-ScrollBar[data-orientation='horizontal'] .lm-ScrollBar-thumb {
  height: 100%;
  min-width: 15px;
  border-left: 1px solid #a0a0a0;
  border-right: 1px solid #a0a0a0;
}

.lm-ScrollBar[data-orientation='vertical'] .lm-ScrollBar-thumb {
  width: 100%;
  min-height: 15px;
  border-top: 1px solid #a0a0a0;
  border-bottom: 1px solid #a0a0a0;
}

.lm-ScrollBar[data-orientation='horizontal']
  .lm-ScrollBar-button[data-action='decrement'] {
  background-image: var(--jp-icon-caret-left);
  background-size: 17px;
}

.lm-ScrollBar[data-orientation='horizontal']
  .lm-ScrollBar-button[data-action='increment'] {
  background-image: var(--jp-icon-caret-right);
  background-size: 17px;
}

.lm-ScrollBar[data-orientation='vertical']
  .lm-ScrollBar-button[data-action='decrement'] {
  background-image: var(--jp-icon-caret-up);
  background-size: 17px;
}

.lm-ScrollBar[data-orientation='vertical']
  .lm-ScrollBar-button[data-action='increment'] {
  background-image: var(--jp-icon-caret-down);
  background-size: 17px;
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Copyright (c) 2014-2017, PhosphorJS Contributors
|
| Distributed under the terms of the BSD 3-Clause License.
|
| The full license is in the file LICENSE, distributed with this software.
|----------------------------------------------------------------------------*/


/* <DEPRECATED> */ .p-Widget, /* </DEPRECATED> */
.lm-Widget {
  box-sizing: border-box;
  position: relative;
  overflow: hidden;
  cursor: default;
}


/* <DEPRECATED> */ .p-Widget.p-mod-hidden, /* </DEPRECATED> */
.lm-Widget.lm-mod-hidden {
  display: none !important;
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Copyright (c) 2014-2017, PhosphorJS Contributors
|
| Distributed under the terms of the BSD 3-Clause License.
|
| The full license is in the file LICENSE, distributed with this software.
|----------------------------------------------------------------------------*/


/* <DEPRECATED> */ .p-CommandPalette, /* </DEPRECATED> */
.lm-CommandPalette {
  display: flex;
  flex-direction: column;
  -webkit-user-select: none;
  -moz-user-select: none;
  -ms-user-select: none;
  user-select: none;
}


/* <DEPRECATED> */ .p-CommandPalette-search, /* </DEPRECATED> */
.lm-CommandPalette-search {
  flex: 0 0 auto;
}


/* <DEPRECATED> */ .p-CommandPalette-content, /* </DEPRECATED> */
.lm-CommandPalette-content {
  flex: 1 1 auto;
  margin: 0;
  padding: 0;
  min-height: 0;
  overflow: auto;
  list-style-type: none;
}


/* <DEPRECATED> */ .p-CommandPalette-header, /* </DEPRECATED> */
.lm-CommandPalette-header {
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}


/* <DEPRECATED> */ .p-CommandPalette-item, /* </DEPRECATED> */
.lm-CommandPalette-item {
  display: flex;
  flex-direction: row;
}


/* <DEPRECATED> */ .p-CommandPalette-itemIcon, /* </DEPRECATED> */
.lm-CommandPalette-itemIcon {
  flex: 0 0 auto;
}


/* <DEPRECATED> */ .p-CommandPalette-itemContent, /* </DEPRECATED> */
.lm-CommandPalette-itemContent {
  flex: 1 1 auto;
  overflow: hidden;
}


/* <DEPRECATED> */ .p-CommandPalette-itemShortcut, /* </DEPRECATED> */
.lm-CommandPalette-itemShortcut {
  flex: 0 0 auto;
}


/* <DEPRECATED> */ .p-CommandPalette-itemLabel, /* </DEPRECATED> */
.lm-CommandPalette-itemLabel {
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}

.lm-close-icon {
	border:1px solid transparent;
  background-color: transparent;
  position: absolute;
	z-index:1;
	right:3%;
	top: 0;
	bottom: 0;
	margin: auto;
	padding: 7px 0;
	display: none;
	vertical-align: middle;
  outline: 0;
  cursor: pointer;
}
.lm-close-icon:after {
	content: "X";
	display: block;
	width: 15px;
	height: 15px;
	text-align: center;
	color:#000;
	font-weight: normal;
	font-size: 12px;
	cursor: pointer;
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Copyright (c) 2014-2017, PhosphorJS Contributors
|
| Distributed under the terms of the BSD 3-Clause License.
|
| The full license is in the file LICENSE, distributed with this software.
|----------------------------------------------------------------------------*/


/* <DEPRECATED> */ .p-DockPanel, /* </DEPRECATED> */
.lm-DockPanel {
  z-index: 0;
}


/* <DEPRECATED> */ .p-DockPanel-widget, /* </DEPRECATED> */
.lm-DockPanel-widget {
  z-index: 0;
}


/* <DEPRECATED> */ .p-DockPanel-tabBar, /* </DEPRECATED> */
.lm-DockPanel-tabBar {
  z-index: 1;
}


/* <DEPRECATED> */ .p-DockPanel-handle, /* </DEPRECATED> */
.lm-DockPanel-handle {
  z-index: 2;
}


/* <DEPRECATED> */ .p-DockPanel-handle.p-mod-hidden, /* </DEPRECATED> */
.lm-DockPanel-handle.lm-mod-hidden {
  display: none !important;
}


/* <DEPRECATED> */ .p-DockPanel-handle:after, /* </DEPRECATED> */
.lm-DockPanel-handle:after {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  content: '';
}


/* <DEPRECATED> */
.p-DockPanel-handle[data-orientation='horizontal'],
/* </DEPRECATED> */
.lm-DockPanel-handle[data-orientation='horizontal'] {
  cursor: ew-resize;
}


/* <DEPRECATED> */
.p-DockPanel-handle[data-orientation='vertical'],
/* </DEPRECATED> */
.lm-DockPanel-handle[data-orientation='vertical'] {
  cursor: ns-resize;
}


/* <DEPRECATED> */
.p-DockPanel-handle[data-orientation='horizontal']:after,
/* </DEPRECATED> */
.lm-DockPanel-handle[data-orientation='horizontal']:after {
  left: 50%;
  min-width: 8px;
  transform: translateX(-50%);
}


/* <DEPRECATED> */
.p-DockPanel-handle[data-orientation='vertical']:after,
/* </DEPRECATED> */
.lm-DockPanel-handle[data-orientation='vertical']:after {
  top: 50%;
  min-height: 8px;
  transform: translateY(-50%);
}


/* <DEPRECATED> */ .p-DockPanel-overlay, /* </DEPRECATED> */
.lm-DockPanel-overlay {
  z-index: 3;
  box-sizing: border-box;
  pointer-events: none;
}


/* <DEPRECATED> */ .p-DockPanel-overlay.p-mod-hidden, /* </DEPRECATED> */
.lm-DockPanel-overlay.lm-mod-hidden {
  display: none !important;
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Copyright (c) 2014-2017, PhosphorJS Contributors
|
| Distributed under the terms of the BSD 3-Clause License.
|
| The full license is in the file LICENSE, distributed with this software.
|----------------------------------------------------------------------------*/


/* <DEPRECATED> */ .p-Menu, /* </DEPRECATED> */
.lm-Menu {
  z-index: 10000;
  position: absolute;
  white-space: nowrap;
  overflow-x: hidden;
  overflow-y: auto;
  outline: none;
  -webkit-user-select: none;
  -moz-user-select: none;
  -ms-user-select: none;
  user-select: none;
}


/* <DEPRECATED> */ .p-Menu-content, /* </DEPRECATED> */
.lm-Menu-content {
  margin: 0;
  padding: 0;
  display: table;
  list-style-type: none;
}


/* <DEPRECATED> */ .p-Menu-item, /* </DEPRECATED> */
.lm-Menu-item {
  display: table-row;
}


/* <DEPRECATED> */
.p-Menu-item.p-mod-hidden,
.p-Menu-item.p-mod-collapsed,
/* </DEPRECATED> */
.lm-Menu-item.lm-mod-hidden,
.lm-Menu-item.lm-mod-collapsed {
  display: none !important;
}


/* <DEPRECATED> */
.p-Menu-itemIcon,
.p-Menu-itemSubmenuIcon,
/* </DEPRECATED> */
.lm-Menu-itemIcon,
.lm-Menu-itemSubmenuIcon {
  display: table-cell;
  text-align: center;
}


/* <DEPRECATED> */ .p-Menu-itemLabel, /* </DEPRECATED> */
.lm-Menu-itemLabel {
  display: table-cell;
  text-align: left;
}


/* <DEPRECATED> */ .p-Menu-itemShortcut, /* </DEPRECATED> */
.lm-Menu-itemShortcut {
  display: table-cell;
  text-align: right;
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Copyright (c) 2014-2017, PhosphorJS Contributors
|
| Distributed under the terms of the BSD 3-Clause License.
|
| The full license is in the file LICENSE, distributed with this software.
|----------------------------------------------------------------------------*/


/* <DEPRECATED> */ .p-MenuBar, /* </DEPRECATED> */
.lm-MenuBar {
  outline: none;
  -webkit-user-select: none;
  -moz-user-select: none;
  -ms-user-select: none;
  user-select: none;
}


/* <DEPRECATED> */ .p-MenuBar-content, /* </DEPRECATED> */
.lm-MenuBar-content {
  margin: 0;
  padding: 0;
  display: flex;
  flex-direction: row;
  list-style-type: none;
}


/* <DEPRECATED> */ .p--MenuBar-item, /* </DEPRECATED> */
.lm-MenuBar-item {
  box-sizing: border-box;
}


/* <DEPRECATED> */
.p-MenuBar-itemIcon,
.p-MenuBar-itemLabel,
/* </DEPRECATED> */
.lm-MenuBar-itemIcon,
.lm-MenuBar-itemLabel {
  display: inline-block;
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Copyright (c) 2014-2017, PhosphorJS Contributors
|
| Distributed under the terms of the BSD 3-Clause License.
|
| The full license is in the file LICENSE, distributed with this software.
|----------------------------------------------------------------------------*/


/* <DEPRECATED> */ .p-ScrollBar, /* </DEPRECATED> */
.lm-ScrollBar {
  display: flex;
  -webkit-user-select: none;
  -moz-user-select: none;
  -ms-user-select: none;
  user-select: none;
}


/* <DEPRECATED> */
.p-ScrollBar[data-orientation='horizontal'],
/* </DEPRECATED> */
.lm-ScrollBar[data-orientation='horizontal'] {
  flex-direction: row;
}


/* <DEPRECATED> */
.p-ScrollBar[data-orientation='vertical'],
/* </DEPRECATED> */
.lm-ScrollBar[data-orientation='vertical'] {
  flex-direction: column;
}


/* <DEPRECATED> */ .p-ScrollBar-button, /* </DEPRECATED> */
.lm-ScrollBar-button {
  box-sizing: border-box;
  flex: 0 0 auto;
}


/* <DEPRECATED> */ .p-ScrollBar-track, /* </DEPRECATED> */
.lm-ScrollBar-track {
  box-sizing: border-box;
  position: relative;
  overflow: hidden;
  flex: 1 1 auto;
}


/* <DEPRECATED> */ .p-ScrollBar-thumb, /* </DEPRECATED> */
.lm-ScrollBar-thumb {
  box-sizing: border-box;
  position: absolute;
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Copyright (c) 2014-2017, PhosphorJS Contributors
|
| Distributed under the terms of the BSD 3-Clause License.
|
| The full license is in the file LICENSE, distributed with this software.
|----------------------------------------------------------------------------*/


/* <DEPRECATED> */ .p-SplitPanel-child, /* </DEPRECATED> */
.lm-SplitPanel-child {
  z-index: 0;
}


/* <DEPRECATED> */ .p-SplitPanel-handle, /* </DEPRECATED> */
.lm-SplitPanel-handle {
  z-index: 1;
}


/* <DEPRECATED> */ .p-SplitPanel-handle.p-mod-hidden, /* </DEPRECATED> */
.lm-SplitPanel-handle.lm-mod-hidden {
  display: none !important;
}


/* <DEPRECATED> */ .p-SplitPanel-handle:after, /* </DEPRECATED> */
.lm-SplitPanel-handle:after {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  content: '';
}


/* <DEPRECATED> */
.p-SplitPanel[data-orientation='horizontal'] > .p-SplitPanel-handle,
/* </DEPRECATED> */
.lm-SplitPanel[data-orientation='horizontal'] > .lm-SplitPanel-handle {
  cursor: ew-resize;
}


/* <DEPRECATED> */
.p-SplitPanel[data-orientation='vertical'] > .p-SplitPanel-handle,
/* </DEPRECATED> */
.lm-SplitPanel[data-orientation='vertical'] > .lm-SplitPanel-handle {
  cursor: ns-resize;
}


/* <DEPRECATED> */
.p-SplitPanel[data-orientation='horizontal'] > .p-SplitPanel-handle:after,
/* </DEPRECATED> */
.lm-SplitPanel[data-orientation='horizontal'] > .lm-SplitPanel-handle:after {
  left: 50%;
  min-width: 8px;
  transform: translateX(-50%);
}


/* <DEPRECATED> */
.p-SplitPanel[data-orientation='vertical'] > .p-SplitPanel-handle:after,
/* </DEPRECATED> */
.lm-SplitPanel[data-orientation='vertical'] > .lm-SplitPanel-handle:after {
  top: 50%;
  min-height: 8px;
  transform: translateY(-50%);
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Copyright (c) 2014-2017, PhosphorJS Contributors
|
| Distributed under the terms of the BSD 3-Clause License.
|
| The full license is in the file LICENSE, distributed with this software.
|----------------------------------------------------------------------------*/


/* <DEPRECATED> */ .p-TabBar, /* </DEPRECATED> */
.lm-TabBar {
  display: flex;
  -webkit-user-select: none;
  -moz-user-select: none;
  -ms-user-select: none;
  user-select: none;
}


/* <DEPRECATED> */ .p-TabBar[data-orientation='horizontal'], /* </DEPRECATED> */
.lm-TabBar[data-orientation='horizontal'] {
  flex-direction: row;
  align-items: flex-end;
}


/* <DEPRECATED> */ .p-TabBar[data-orientation='vertical'], /* </DEPRECATED> */
.lm-TabBar[data-orientation='vertical'] {
  flex-direction: column;
  align-items: flex-end;
}


/* <DEPRECATED> */ .p-TabBar-content, /* </DEPRECATED> */
.lm-TabBar-content {
  margin: 0;
  padding: 0;
  display: flex;
  flex: 1 1 auto;
  list-style-type: none;
}


/* <DEPRECATED> */
.p-TabBar[data-orientation='horizontal'] > .p-TabBar-content,
/* </DEPRECATED> */
.lm-TabBar[data-orientation='horizontal'] > .lm-TabBar-content {
  flex-direction: row;
}


/* <DEPRECATED> */
.p-TabBar[data-orientation='vertical'] > .p-TabBar-content,
/* </DEPRECATED> */
.lm-TabBar[data-orientation='vertical'] > .lm-TabBar-content {
  flex-direction: column;
}


/* <DEPRECATED> */ .p-TabBar-tab, /* </DEPRECATED> */
.lm-TabBar-tab {
  display: flex;
  flex-direction: row;
  box-sizing: border-box;
  overflow: hidden;
}


/* <DEPRECATED> */
.p-TabBar-tabIcon,
.p-TabBar-tabCloseIcon,
/* </DEPRECATED> */
.lm-TabBar-tabIcon,
.lm-TabBar-tabCloseIcon {
  flex: 0 0 auto;
}


/* <DEPRECATED> */ .p-TabBar-tabLabel, /* </DEPRECATED> */
.lm-TabBar-tabLabel {
  flex: 1 1 auto;
  overflow: hidden;
  white-space: nowrap;
}


.lm-TabBar-tabInput {
  user-select: all;
  width: 100%;
  box-sizing : border-box;
}


/* <DEPRECATED> */ .p-TabBar-tab.p-mod-hidden, /* </DEPRECATED> */
.lm-TabBar-tab.lm-mod-hidden {
  display: none !important;
}


.lm-TabBar-addButton.lm-mod-hidden {
  display: none !important;
}


/* <DEPRECATED> */ .p-TabBar.p-mod-dragging .p-TabBar-tab, /* </DEPRECATED> */
.lm-TabBar.lm-mod-dragging .lm-TabBar-tab {
  position: relative;
}


/* <DEPRECATED> */
.p-TabBar.p-mod-dragging[data-orientation='horizontal'] .p-TabBar-tab,
/* </DEPRECATED> */
.lm-TabBar.lm-mod-dragging[data-orientation='horizontal'] .lm-TabBar-tab {
  left: 0;
  transition: left 150ms ease;
}


/* <DEPRECATED> */
.p-TabBar.p-mod-dragging[data-orientation='vertical'] .p-TabBar-tab,
/* </DEPRECATED> */
.lm-TabBar.lm-mod-dragging[data-orientation='vertical'] .lm-TabBar-tab {
  top: 0;
  transition: top 150ms ease;
}


/* <DEPRECATED> */
.p-TabBar.p-mod-dragging .p-TabBar-tab.p-mod-dragging,
/* </DEPRECATED> */
.lm-TabBar.lm-mod-dragging .lm-TabBar-tab.lm-mod-dragging {
  transition: none;
}

.lm-TabBar-tabLabel .lm-TabBar-tabInput {
  user-select: all;
  width: 100%;
  box-sizing : border-box;
  background: inherit;
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Copyright (c) 2014-2017, PhosphorJS Contributors
|
| Distributed under the terms of the BSD 3-Clause License.
|
| The full license is in the file LICENSE, distributed with this software.
|----------------------------------------------------------------------------*/


/* <DEPRECATED> */ .p-TabPanel-tabBar, /* </DEPRECATED> */
.lm-TabPanel-tabBar {
  z-index: 1;
}


/* <DEPRECATED> */ .p-TabPanel-stackedPanel, /* </DEPRECATED> */
.lm-TabPanel-stackedPanel {
  z-index: 0;
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Copyright (c) 2014-2017, PhosphorJS Contributors
|
| Distributed under the terms of the BSD 3-Clause License.
|
| The full license is in the file LICENSE, distributed with this software.
|----------------------------------------------------------------------------*/

@charset "UTF-8";
html{
  -webkit-box-sizing:border-box;
          box-sizing:border-box; }

*,
*::before,
*::after{
  -webkit-box-sizing:inherit;
          box-sizing:inherit; }

body{
  font-size:14px;
  font-weight:400;
  letter-spacing:0;
  line-height:1.28581;
  text-transform:none;
  color:#182026;
  font-family:-apple-system, "BlinkMacSystemFont", "Segoe UI", "Roboto", "Oxygen", "Ubuntu", "Cantarell", "Open Sans", "Helvetica Neue", "Icons16", sans-serif; }

p{
  margin-bottom:10px;
  margin-top:0; }

small{
  font-size:12px; }

strong{
  font-weight:600; }

::-moz-selection{
  background:rgba(125, 188, 255, 0.6); }

::selection{
  background:rgba(125, 188, 255, 0.6); }
.bp3-heading{
  color:#182026;
  font-weight:600;
  margin:0 0 10px;
  padding:0; }
  .bp3-dark .bp3-heading{
    color:#f5f8fa; }

h1.bp3-heading, .bp3-running-text h1{
  font-size:36px;
  line-height:40px; }

h2.bp3-heading, .bp3-running-text h2{
  font-size:28px;
  line-height:32px; }

h3.bp3-heading, .bp3-running-text h3{
  font-size:22px;
  line-height:25px; }

h4.bp3-heading, .bp3-running-text h4{
  font-size:18px;
  line-height:21px; }

h5.bp3-heading, .bp3-running-text h5{
  font-size:16px;
  line-height:19px; }

h6.bp3-heading, .bp3-running-text h6{
  font-size:14px;
  line-height:16px; }
.bp3-ui-text{
  font-size:14px;
  font-weight:400;
  letter-spacing:0;
  line-height:1.28581;
  text-transform:none; }

.bp3-monospace-text{
  font-family:monospace;
  text-transform:none; }

.bp3-text-muted{
  color:#5c7080; }
  .bp3-dark .bp3-text-muted{
    color:#a7b6c2; }

.bp3-text-disabled{
  color:rgba(92, 112, 128, 0.6); }
  .bp3-dark .bp3-text-disabled{
    color:rgba(167, 182, 194, 0.6); }

.bp3-text-overflow-ellipsis{
  overflow:hidden;
  text-overflow:ellipsis;
  white-space:nowrap;
  word-wrap:normal; }
.bp3-running-text{
  font-size:14px;
  line-height:1.5; }
  .bp3-running-text h1{
    color:#182026;
    font-weight:600;
    margin-bottom:20px;
    margin-top:40px; }
    .bp3-dark .bp3-running-text h1{
      color:#f5f8fa; }
  .bp3-running-text h2{
    color:#182026;
    font-weight:600;
    margin-bottom:20px;
    margin-top:40px; }
    .bp3-dark .bp3-running-text h2{
      color:#f5f8fa; }
  .bp3-running-text h3{
    color:#182026;
    font-weight:600;
    margin-bottom:20px;
    margin-top:40px; }
    .bp3-dark .bp3-running-text h3{
      color:#f5f8fa; }
  .bp3-running-text h4{
    color:#182026;
    font-weight:600;
    margin-bottom:20px;
    margin-top:40px; }
    .bp3-dark .bp3-running-text h4{
      color:#f5f8fa; }
  .bp3-running-text h5{
    color:#182026;
    font-weight:600;
    margin-bottom:20px;
    margin-top:40px; }
    .bp3-dark .bp3-running-text h5{
      color:#f5f8fa; }
  .bp3-running-text h6{
    color:#182026;
    font-weight:600;
    margin-bottom:20px;
    margin-top:40px; }
    .bp3-dark .bp3-running-text h6{
      color:#f5f8fa; }
  .bp3-running-text hr{
    border:none;
    border-bottom:1px solid rgba(16, 22, 26, 0.15);
    margin:20px 0; }
    .bp3-dark .bp3-running-text hr{
      border-color:rgba(255, 255, 255, 0.15); }
  .bp3-running-text p{
    margin:0 0 10px;
    padding:0; }

.bp3-text-large{
  font-size:16px; }

.bp3-text-small{
  font-size:12px; }
a{
  color:#106ba3;
  text-decoration:none; }
  a:hover{
    color:#106ba3;
    cursor:pointer;
    text-decoration:underline; }
  a .bp3-icon, a .bp3-icon-standard, a .bp3-icon-large{
    color:inherit; }
  a code,
  .bp3-dark a code{
    color:inherit; }
  .bp3-dark a,
  .bp3-dark a:hover{
    color:#48aff0; }
    .bp3-dark a .bp3-icon, .bp3-dark a .bp3-icon-standard, .bp3-dark a .bp3-icon-large,
    .bp3-dark a:hover .bp3-icon,
    .bp3-dark a:hover .bp3-icon-standard,
    .bp3-dark a:hover .bp3-icon-large{
      color:inherit; }
.bp3-running-text code, .bp3-code{
  font-family:monospace;
  text-transform:none;
  background:rgba(255, 255, 255, 0.7);
  border-radius:3px;
  -webkit-box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.2);
          box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.2);
  color:#5c7080;
  font-size:smaller;
  padding:2px 5px; }
  .bp3-dark .bp3-running-text code, .bp3-running-text .bp3-dark code, .bp3-dark .bp3-code{
    background:rgba(16, 22, 26, 0.3);
    -webkit-box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.4);
            box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.4);
    color:#a7b6c2; }
  .bp3-running-text a > code, a > .bp3-code{
    color:#137cbd; }
    .bp3-dark .bp3-running-text a > code, .bp3-running-text .bp3-dark a > code, .bp3-dark a > .bp3-code{
      color:inherit; }

.bp3-running-text pre, .bp3-code-block{
  font-family:monospace;
  text-transform:none;
  background:rgba(255, 255, 255, 0.7);
  border-radius:3px;
  -webkit-box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.15);
          box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.15);
  color:#182026;
  display:block;
  font-size:13px;
  line-height:1.4;
  margin:10px 0;
  padding:13px 15px 12px;
  word-break:break-all;
  word-wrap:break-word; }
  .bp3-dark .bp3-running-text pre, .bp3-running-text .bp3-dark pre, .bp3-dark .bp3-code-block{
    background:rgba(16, 22, 26, 0.3);
    -webkit-box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.4);
            box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.4);
    color:#f5f8fa; }
  .bp3-running-text pre > code, .bp3-code-block > code{
    background:none;
    -webkit-box-shadow:none;
            box-shadow:none;
    color:inherit;
    font-size:inherit;
    padding:0; }

.bp3-running-text kbd, .bp3-key{
  -webkit-box-align:center;
      -ms-flex-align:center;
          align-items:center;
  background:#ffffff;
  border-radius:3px;
  -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.1), 0 0 0 rgba(16, 22, 26, 0), 0 1px 1px rgba(16, 22, 26, 0.2);
          box-shadow:0 0 0 1px rgba(16, 22, 26, 0.1), 0 0 0 rgba(16, 22, 26, 0), 0 1px 1px rgba(16, 22, 26, 0.2);
  color:#5c7080;
  display:-webkit-inline-box;
  display:-ms-inline-flexbox;
  display:inline-flex;
  font-family:inherit;
  font-size:12px;
  height:24px;
  -webkit-box-pack:center;
      -ms-flex-pack:center;
          justify-content:center;
  line-height:24px;
  min-width:24px;
  padding:3px 6px;
  vertical-align:middle; }
  .bp3-running-text kbd .bp3-icon, .bp3-key .bp3-icon, .bp3-running-text kbd .bp3-icon-standard, .bp3-key .bp3-icon-standard, .bp3-running-text kbd .bp3-icon-large, .bp3-key .bp3-icon-large{
    margin-right:5px; }
  .bp3-dark .bp3-running-text kbd, .bp3-running-text .bp3-dark kbd, .bp3-dark .bp3-key{
    background:#394b59;
    -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.2), 0 0 0 rgba(16, 22, 26, 0), 0 1px 1px rgba(16, 22, 26, 0.4);
            box-shadow:0 0 0 1px rgba(16, 22, 26, 0.2), 0 0 0 rgba(16, 22, 26, 0), 0 1px 1px rgba(16, 22, 26, 0.4);
    color:#a7b6c2; }
.bp3-running-text blockquote, .bp3-blockquote{
  border-left:solid 4px rgba(167, 182, 194, 0.5);
  margin:0 0 10px;
  padding:0 20px; }
  .bp3-dark .bp3-running-text blockquote, .bp3-running-text .bp3-dark blockquote, .bp3-dark .bp3-blockquote{
    border-color:rgba(115, 134, 148, 0.5); }
.bp3-running-text ul,
.bp3-running-text ol, .bp3-list{
  margin:10px 0;
  padding-left:30px; }
  .bp3-running-text ul li:not(:last-child), .bp3-running-text ol li:not(:last-child), .bp3-list li:not(:last-child){
    margin-bottom:5px; }
  .bp3-running-text ul ol, .bp3-running-text ol ol, .bp3-list ol,
  .bp3-running-text ul ul,
  .bp3-running-text ol ul,
  .bp3-list ul{
    margin-top:5px; }

.bp3-list-unstyled{
  list-style:none;
  margin:0;
  padding:0; }
  .bp3-list-unstyled li{
    padding:0; }
.bp3-rtl{
  text-align:right; }

.bp3-dark{
  color:#f5f8fa; }

:focus{
  outline:rgba(19, 124, 189, 0.6) auto 2px;
  outline-offset:2px;
  -moz-outline-radius:6px; }

.bp3-focus-disabled :focus{
  outline:none !important; }
  .bp3-focus-disabled :focus ~ .bp3-control-indicator{
    outline:none !important; }

.bp3-alert{
  max-width:400px;
  padding:20px; }

.bp3-alert-body{
  display:-webkit-box;
  display:-ms-flexbox;
  display:flex; }
  .bp3-alert-body .bp3-icon{
    font-size:40px;
    margin-right:20px;
    margin-top:0; }

.bp3-alert-contents{
  word-break:break-word; }

.bp3-alert-footer{
  display:-webkit-box;
  display:-ms-flexbox;
  display:flex;
  -webkit-box-orient:horizontal;
  -webkit-box-direction:reverse;
      -ms-flex-direction:row-reverse;
          flex-direction:row-reverse;
  margin-top:10px; }
  .bp3-alert-footer .bp3-button{
    margin-left:10px; }
.bp3-breadcrumbs{
  -webkit-box-align:center;
      -ms-flex-align:center;
          align-items:center;
  cursor:default;
  display:-webkit-box;
  display:-ms-flexbox;
  display:flex;
  -ms-flex-wrap:wrap;
      flex-wrap:wrap;
  height:30px;
  list-style:none;
  margin:0;
  padding:0; }
  .bp3-breadcrumbs > li{
    -webkit-box-align:center;
        -ms-flex-align:center;
            align-items:center;
    display:-webkit-box;
    display:-ms-flexbox;
    display:flex; }
    .bp3-breadcrumbs > li::after{
      background:url("data:image/svg+xml,%3csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16'%3e%3cpath fill-rule='evenodd' clip-rule='evenodd' d='M10.71 7.29l-4-4a1.003 1.003 0 00-1.42 1.42L8.59 8 5.3 11.29c-.19.18-.3.43-.3.71a1.003 1.003 0 001.71.71l4-4c.18-.18.29-.43.29-.71 0-.28-.11-.53-.29-.71z' fill='%235C7080'/%3e%3c/svg%3e");
      content:"";
      display:block;
      height:16px;
      margin:0 5px;
      width:16px; }
    .bp3-breadcrumbs > li:last-of-type::after{
      display:none; }

.bp3-breadcrumb,
.bp3-breadcrumb-current,
.bp3-breadcrumbs-collapsed{
  -webkit-box-align:center;
      -ms-flex-align:center;
          align-items:center;
  display:-webkit-inline-box;
  display:-ms-inline-flexbox;
  display:inline-flex;
  font-size:16px; }

.bp3-breadcrumb,
.bp3-breadcrumbs-collapsed{
  color:#5c7080; }

.bp3-breadcrumb:hover{
  text-decoration:none; }

.bp3-breadcrumb.bp3-disabled{
  color:rgba(92, 112, 128, 0.6);
  cursor:not-allowed; }

.bp3-breadcrumb .bp3-icon{
  margin-right:5px; }

.bp3-breadcrumb-current{
  color:inherit;
  font-weight:600; }
  .bp3-breadcrumb-current .bp3-input{
    font-size:inherit;
    font-weight:inherit;
    vertical-align:baseline; }

.bp3-breadcrumbs-collapsed{
  background:#ced9e0;
  border:none;
  border-radius:3px;
  cursor:pointer;
  margin-right:2px;
  padding:1px 5px;
  vertical-align:text-bottom; }
  .bp3-breadcrumbs-collapsed::before{
    background:url("data:image/svg+xml,%3csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16'%3e%3cg fill='%235C7080'%3e%3ccircle cx='2' cy='8.03' r='2'/%3e%3ccircle cx='14' cy='8.03' r='2'/%3e%3ccircle cx='8' cy='8.03' r='2'/%3e%3c/g%3e%3c/svg%3e") center no-repeat;
    content:"";
    display:block;
    height:16px;
    width:16px; }
  .bp3-breadcrumbs-collapsed:hover{
    background:#bfccd6;
    color:#182026;
    text-decoration:none; }

.bp3-dark .bp3-breadcrumb,
.bp3-dark .bp3-breadcrumbs-collapsed{
  color:#a7b6c2; }

.bp3-dark .bp3-breadcrumbs > li::after{
  color:#a7b6c2; }

.bp3-dark .bp3-breadcrumb.bp3-disabled{
  color:rgba(167, 182, 194, 0.6); }

.bp3-dark .bp3-breadcrumb-current{
  color:#f5f8fa; }

.bp3-dark .bp3-breadcrumbs-collapsed{
  background:rgba(16, 22, 26, 0.4); }
  .bp3-dark .bp3-breadcrumbs-collapsed:hover{
    background:rgba(16, 22, 26, 0.6);
    color:#f5f8fa; }
.bp3-button{
  display:-webkit-inline-box;
  display:-ms-inline-flexbox;
  display:inline-flex;
  -webkit-box-orient:horizontal;
  -webkit-box-direction:normal;
      -ms-flex-direction:row;
          flex-direction:row;
  -webkit-box-align:center;
      -ms-flex-align:center;
          align-items:center;
  border:none;
  border-radius:3px;
  cursor:pointer;
  font-size:14px;
  -webkit-box-pack:center;
      -ms-flex-pack:center;
          justify-content:center;
  padding:5px 10px;
  text-align:left;
  vertical-align:middle;
  min-height:30px;
  min-width:30px; }
  .bp3-button > *{
    -webkit-box-flex:0;
        -ms-flex-positive:0;
            flex-grow:0;
    -ms-flex-negative:0;
        flex-shrink:0; }
  .bp3-button > .bp3-fill{
    -webkit-box-flex:1;
        -ms-flex-positive:1;
            flex-grow:1;
    -ms-flex-negative:1;
        flex-shrink:1; }
  .bp3-button::before,
  .bp3-button > *{
    margin-right:7px; }
  .bp3-button:empty::before,
  .bp3-button > :last-child{
    margin-right:0; }
  .bp3-button:empty{
    padding:0 !important; }
  .bp3-button:disabled, .bp3-button.bp3-disabled{
    cursor:not-allowed; }
  .bp3-button.bp3-fill{
    display:-webkit-box;
    display:-ms-flexbox;
    display:flex;
    width:100%; }
  .bp3-button.bp3-align-right,
  .bp3-align-right .bp3-button{
    text-align:right; }
  .bp3-button.bp3-align-left,
  .bp3-align-left .bp3-button{
    text-align:left; }
  .bp3-button:not([class*="bp3-intent-"]){
    background-color:#f5f8fa;
    background-image:-webkit-gradient(linear, left top, left bottom, from(rgba(255, 255, 255, 0.8)), to(rgba(255, 255, 255, 0)));
    background-image:linear-gradient(to bottom, rgba(255, 255, 255, 0.8), rgba(255, 255, 255, 0));
    -webkit-box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.2), inset 0 -1px 0 rgba(16, 22, 26, 0.1);
            box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.2), inset 0 -1px 0 rgba(16, 22, 26, 0.1);
    color:#182026; }
    .bp3-button:not([class*="bp3-intent-"]):hover{
      background-clip:padding-box;
      background-color:#ebf1f5;
      -webkit-box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.2), inset 0 -1px 0 rgba(16, 22, 26, 0.1);
              box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.2), inset 0 -1px 0 rgba(16, 22, 26, 0.1); }
    .bp3-button:not([class*="bp3-intent-"]):active, .bp3-button:not([class*="bp3-intent-"]).bp3-active{
      background-color:#d8e1e8;
      background-image:none;
      -webkit-box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.2), inset 0 1px 2px rgba(16, 22, 26, 0.2);
              box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.2), inset 0 1px 2px rgba(16, 22, 26, 0.2); }
    .bp3-button:not([class*="bp3-intent-"]):disabled, .bp3-button:not([class*="bp3-intent-"]).bp3-disabled{
      background-color:rgba(206, 217, 224, 0.5);
      background-image:none;
      -webkit-box-shadow:none;
              box-shadow:none;
      color:rgba(92, 112, 128, 0.6);
      cursor:not-allowed;
      outline:none; }
      .bp3-button:not([class*="bp3-intent-"]):disabled.bp3-active, .bp3-button:not([class*="bp3-intent-"]):disabled.bp3-active:hover, .bp3-button:not([class*="bp3-intent-"]).bp3-disabled.bp3-active, .bp3-button:not([class*="bp3-intent-"]).bp3-disabled.bp3-active:hover{
        background:rgba(206, 217, 224, 0.7); }
  .bp3-button.bp3-intent-primary{
    background-color:#137cbd;
    background-image:-webkit-gradient(linear, left top, left bottom, from(rgba(255, 255, 255, 0.1)), to(rgba(255, 255, 255, 0)));
    background-image:linear-gradient(to bottom, rgba(255, 255, 255, 0.1), rgba(255, 255, 255, 0));
    -webkit-box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.4), inset 0 -1px 0 rgba(16, 22, 26, 0.2);
            box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.4), inset 0 -1px 0 rgba(16, 22, 26, 0.2);
    color:#ffffff; }
    .bp3-button.bp3-intent-primary:hover, .bp3-button.bp3-intent-primary:active, .bp3-button.bp3-intent-primary.bp3-active{
      color:#ffffff; }
    .bp3-button.bp3-intent-primary:hover{
      background-color:#106ba3;
      -webkit-box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.4), inset 0 -1px 0 rgba(16, 22, 26, 0.2);
              box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.4), inset 0 -1px 0 rgba(16, 22, 26, 0.2); }
    .bp3-button.bp3-intent-primary:active, .bp3-button.bp3-intent-primary.bp3-active{
      background-color:#0e5a8a;
      background-image:none;
      -webkit-box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.4), inset 0 1px 2px rgba(16, 22, 26, 0.2);
              box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.4), inset 0 1px 2px rgba(16, 22, 26, 0.2); }
    .bp3-button.bp3-intent-primary:disabled, .bp3-button.bp3-intent-primary.bp3-disabled{
      background-color:rgba(19, 124, 189, 0.5);
      background-image:none;
      border-color:transparent;
      -webkit-box-shadow:none;
              box-shadow:none;
      color:rgba(255, 255, 255, 0.6); }
  .bp3-button.bp3-intent-success{
    background-color:#0f9960;
    background-image:-webkit-gradient(linear, left top, left bottom, from(rgba(255, 255, 255, 0.1)), to(rgba(255, 255, 255, 0)));
    background-image:linear-gradient(to bottom, rgba(255, 255, 255, 0.1), rgba(255, 255, 255, 0));
    -webkit-box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.4), inset 0 -1px 0 rgba(16, 22, 26, 0.2);
            box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.4), inset 0 -1px 0 rgba(16, 22, 26, 0.2);
    color:#ffffff; }
    .bp3-button.bp3-intent-success:hover, .bp3-button.bp3-intent-success:active, .bp3-button.bp3-intent-success.bp3-active{
      color:#ffffff; }
    .bp3-button.bp3-intent-success:hover{
      background-color:#0d8050;
      -webkit-box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.4), inset 0 -1px 0 rgba(16, 22, 26, 0.2);
              box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.4), inset 0 -1px 0 rgba(16, 22, 26, 0.2); }
    .bp3-button.bp3-intent-success:active, .bp3-button.bp3-intent-success.bp3-active{
      background-color:#0a6640;
      background-image:none;
      -webkit-box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.4), inset 0 1px 2px rgba(16, 22, 26, 0.2);
              box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.4), inset 0 1px 2px rgba(16, 22, 26, 0.2); }
    .bp3-button.bp3-intent-success:disabled, .bp3-button.bp3-intent-success.bp3-disabled{
      background-color:rgba(15, 153, 96, 0.5);
      background-image:none;
      border-color:transparent;
      -webkit-box-shadow:none;
              box-shadow:none;
      color:rgba(255, 255, 255, 0.6); }
  .bp3-button.bp3-intent-warning{
    background-color:#d9822b;
    background-image:-webkit-gradient(linear, left top, left bottom, from(rgba(255, 255, 255, 0.1)), to(rgba(255, 255, 255, 0)));
    background-image:linear-gradient(to bottom, rgba(255, 255, 255, 0.1), rgba(255, 255, 255, 0));
    -webkit-box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.4), inset 0 -1px 0 rgba(16, 22, 26, 0.2);
            box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.4), inset 0 -1px 0 rgba(16, 22, 26, 0.2);
    color:#ffffff; }
    .bp3-button.bp3-intent-warning:hover, .bp3-button.bp3-intent-warning:active, .bp3-button.bp3-intent-warning.bp3-active{
      color:#ffffff; }
    .bp3-button.bp3-intent-warning:hover{
      background-color:#bf7326;
      -webkit-box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.4), inset 0 -1px 0 rgba(16, 22, 26, 0.2);
              box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.4), inset 0 -1px 0 rgba(16, 22, 26, 0.2); }
    .bp3-button.bp3-intent-warning:active, .bp3-button.bp3-intent-warning.bp3-active{
      background-color:#a66321;
      background-image:none;
      -webkit-box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.4), inset 0 1px 2px rgba(16, 22, 26, 0.2);
              box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.4), inset 0 1px 2px rgba(16, 22, 26, 0.2); }
    .bp3-button.bp3-intent-warning:disabled, .bp3-button.bp3-intent-warning.bp3-disabled{
      background-color:rgba(217, 130, 43, 0.5);
      background-image:none;
      border-color:transparent;
      -webkit-box-shadow:none;
              box-shadow:none;
      color:rgba(255, 255, 255, 0.6); }
  .bp3-button.bp3-intent-danger{
    background-color:#db3737;
    background-image:-webkit-gradient(linear, left top, left bottom, from(rgba(255, 255, 255, 0.1)), to(rgba(255, 255, 255, 0)));
    background-image:linear-gradient(to bottom, rgba(255, 255, 255, 0.1), rgba(255, 255, 255, 0));
    -webkit-box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.4), inset 0 -1px 0 rgba(16, 22, 26, 0.2);
            box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.4), inset 0 -1px 0 rgba(16, 22, 26, 0.2);
    color:#ffffff; }
    .bp3-button.bp3-intent-danger:hover, .bp3-button.bp3-intent-danger:active, .bp3-button.bp3-intent-danger.bp3-active{
      color:#ffffff; }
    .bp3-button.bp3-intent-danger:hover{
      background-color:#c23030;
      -webkit-box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.4), inset 0 -1px 0 rgba(16, 22, 26, 0.2);
              box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.4), inset 0 -1px 0 rgba(16, 22, 26, 0.2); }
    .bp3-button.bp3-intent-danger:active, .bp3-button.bp3-intent-danger.bp3-active{
      background-color:#a82a2a;
      background-image:none;
      -webkit-box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.4), inset 0 1px 2px rgba(16, 22, 26, 0.2);
              box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.4), inset 0 1px 2px rgba(16, 22, 26, 0.2); }
    .bp3-button.bp3-intent-danger:disabled, .bp3-button.bp3-intent-danger.bp3-disabled{
      background-color:rgba(219, 55, 55, 0.5);
      background-image:none;
      border-color:transparent;
      -webkit-box-shadow:none;
              box-shadow:none;
      color:rgba(255, 255, 255, 0.6); }
  .bp3-button[class*="bp3-intent-"] .bp3-button-spinner .bp3-spinner-head{
    stroke:#ffffff; }
  .bp3-button.bp3-large,
  .bp3-large .bp3-button{
    min-height:40px;
    min-width:40px;
    font-size:16px;
    padding:5px 15px; }
    .bp3-button.bp3-large::before,
    .bp3-button.bp3-large > *,
    .bp3-large .bp3-button::before,
    .bp3-large .bp3-button > *{
      margin-right:10px; }
    .bp3-button.bp3-large:empty::before,
    .bp3-button.bp3-large > :last-child,
    .bp3-large .bp3-button:empty::before,
    .bp3-large .bp3-button > :last-child{
      margin-right:0; }
  .bp3-button.bp3-small,
  .bp3-small .bp3-button{
    min-height:24px;
    min-width:24px;
    padding:0 7px; }
  .bp3-button.bp3-loading{
    position:relative; }
    .bp3-button.bp3-loading[class*="bp3-icon-"]::before{
      visibility:hidden; }
    .bp3-button.bp3-loading .bp3-button-spinner{
      margin:0;
      position:absolute; }
    .bp3-button.bp3-loading > :not(.bp3-button-spinner){
      visibility:hidden; }
  .bp3-button[class*="bp3-icon-"]::before{
    font-family:"Icons16", sans-serif;
    font-size:16px;
    font-style:normal;
    font-weight:400;
    line-height:1;
    -moz-osx-font-smoothing:grayscale;
    -webkit-font-smoothing:antialiased;
    color:#5c7080; }
  .bp3-button .bp3-icon, .bp3-button .bp3-icon-standard, .bp3-button .bp3-icon-large{
    color:#5c7080; }
    .bp3-button .bp3-icon.bp3-align-right, .bp3-button .bp3-icon-standard.bp3-align-right, .bp3-button .bp3-icon-large.bp3-align-right{
      margin-left:7px; }
  .bp3-button .bp3-icon:first-child:last-child,
  .bp3-button .bp3-spinner + .bp3-icon:last-child{
    margin:0 -7px; }
  .bp3-dark .bp3-button:not([class*="bp3-intent-"]){
    background-color:#394b59;
    background-image:-webkit-gradient(linear, left top, left bottom, from(rgba(255, 255, 255, 0.05)), to(rgba(255, 255, 255, 0)));
    background-image:linear-gradient(to bottom, rgba(255, 255, 255, 0.05), rgba(255, 255, 255, 0));
    -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.4);
            box-shadow:0 0 0 1px rgba(16, 22, 26, 0.4);
    color:#f5f8fa; }
    .bp3-dark .bp3-button:not([class*="bp3-intent-"]):hover, .bp3-dark .bp3-button:not([class*="bp3-intent-"]):active, .bp3-dark .bp3-button:not([class*="bp3-intent-"]).bp3-active{
      color:#f5f8fa; }
    .bp3-dark .bp3-button:not([class*="bp3-intent-"]):hover{
      background-color:#30404d;
      -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.4);
              box-shadow:0 0 0 1px rgba(16, 22, 26, 0.4); }
    .bp3-dark .bp3-button:not([class*="bp3-intent-"]):active, .bp3-dark .bp3-button:not([class*="bp3-intent-"]).bp3-active{
      background-color:#202b33;
      background-image:none;
      -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.6), inset 0 1px 2px rgba(16, 22, 26, 0.2);
              box-shadow:0 0 0 1px rgba(16, 22, 26, 0.6), inset 0 1px 2px rgba(16, 22, 26, 0.2); }
    .bp3-dark .bp3-button:not([class*="bp3-intent-"]):disabled, .bp3-dark .bp3-button:not([class*="bp3-intent-"]).bp3-disabled{
      background-color:rgba(57, 75, 89, 0.5);
      background-image:none;
      -webkit-box-shadow:none;
              box-shadow:none;
      color:rgba(167, 182, 194, 0.6); }
      .bp3-dark .bp3-button:not([class*="bp3-intent-"]):disabled.bp3-active, .bp3-dark .bp3-button:not([class*="bp3-intent-"]).bp3-disabled.bp3-active{
        background:rgba(57, 75, 89, 0.7); }
    .bp3-dark .bp3-button:not([class*="bp3-intent-"]) .bp3-button-spinner .bp3-spinner-head{
      background:rgba(16, 22, 26, 0.5);
      stroke:#8a9ba8; }
    .bp3-dark .bp3-button:not([class*="bp3-intent-"])[class*="bp3-icon-"]::before{
      color:#a7b6c2; }
    .bp3-dark .bp3-button:not([class*="bp3-intent-"]) .bp3-icon, .bp3-dark .bp3-button:not([class*="bp3-intent-"]) .bp3-icon-standard, .bp3-dark .bp3-button:not([class*="bp3-intent-"]) .bp3-icon-large{
      color:#a7b6c2; }
  .bp3-dark .bp3-button[class*="bp3-intent-"]{
    -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.4);
            box-shadow:0 0 0 1px rgba(16, 22, 26, 0.4); }
    .bp3-dark .bp3-button[class*="bp3-intent-"]:hover{
      -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.4);
              box-shadow:0 0 0 1px rgba(16, 22, 26, 0.4); }
    .bp3-dark .bp3-button[class*="bp3-intent-"]:active, .bp3-dark .bp3-button[class*="bp3-intent-"].bp3-active{
      -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.4), inset 0 1px 2px rgba(16, 22, 26, 0.2);
              box-shadow:0 0 0 1px rgba(16, 22, 26, 0.4), inset 0 1px 2px rgba(16, 22, 26, 0.2); }
    .bp3-dark .bp3-button[class*="bp3-intent-"]:disabled, .bp3-dark .bp3-button[class*="bp3-intent-"].bp3-disabled{
      background-image:none;
      -webkit-box-shadow:none;
              box-shadow:none;
      color:rgba(255, 255, 255, 0.3); }
    .bp3-dark .bp3-button[class*="bp3-intent-"] .bp3-button-spinner .bp3-spinner-head{
      stroke:#8a9ba8; }
  .bp3-button:disabled::before,
  .bp3-button:disabled .bp3-icon, .bp3-button:disabled .bp3-icon-standard, .bp3-button:disabled .bp3-icon-large, .bp3-button.bp3-disabled::before,
  .bp3-button.bp3-disabled .bp3-icon, .bp3-button.bp3-disabled .bp3-icon-standard, .bp3-button.bp3-disabled .bp3-icon-large, .bp3-button[class*="bp3-intent-"]::before,
  .bp3-button[class*="bp3-intent-"] .bp3-icon, .bp3-button[class*="bp3-intent-"] .bp3-icon-standard, .bp3-button[class*="bp3-intent-"] .bp3-icon-large{
    color:inherit !important; }
  .bp3-button.bp3-minimal{
    background:none;
    -webkit-box-shadow:none;
            box-shadow:none; }
    .bp3-button.bp3-minimal:hover{
      background:rgba(167, 182, 194, 0.3);
      -webkit-box-shadow:none;
              box-shadow:none;
      color:#182026;
      text-decoration:none; }
    .bp3-button.bp3-minimal:active, .bp3-button.bp3-minimal.bp3-active{
      background:rgba(115, 134, 148, 0.3);
      -webkit-box-shadow:none;
              box-shadow:none;
      color:#182026; }
    .bp3-button.bp3-minimal:disabled, .bp3-button.bp3-minimal:disabled:hover, .bp3-button.bp3-minimal.bp3-disabled, .bp3-button.bp3-minimal.bp3-disabled:hover{
      background:none;
      color:rgba(92, 112, 128, 0.6);
      cursor:not-allowed; }
      .bp3-button.bp3-minimal:disabled.bp3-active, .bp3-button.bp3-minimal:disabled:hover.bp3-active, .bp3-button.bp3-minimal.bp3-disabled.bp3-active, .bp3-button.bp3-minimal.bp3-disabled:hover.bp3-active{
        background:rgba(115, 134, 148, 0.3); }
    .bp3-dark .bp3-button.bp3-minimal{
      background:none;
      -webkit-box-shadow:none;
              box-shadow:none;
      color:inherit; }
      .bp3-dark .bp3-button.bp3-minimal:hover, .bp3-dark .bp3-button.bp3-minimal:active, .bp3-dark .bp3-button.bp3-minimal.bp3-active{
        background:none;
        -webkit-box-shadow:none;
                box-shadow:none; }
      .bp3-dark .bp3-button.bp3-minimal:hover{
        background:rgba(138, 155, 168, 0.15); }
      .bp3-dark .bp3-button.bp3-minimal:active, .bp3-dark .bp3-button.bp3-minimal.bp3-active{
        background:rgba(138, 155, 168, 0.3);
        color:#f5f8fa; }
      .bp3-dark .bp3-button.bp3-minimal:disabled, .bp3-dark .bp3-button.bp3-minimal:disabled:hover, .bp3-dark .bp3-button.bp3-minimal.bp3-disabled, .bp3-dark .bp3-button.bp3-minimal.bp3-disabled:hover{
        background:none;
        color:rgba(167, 182, 194, 0.6);
        cursor:not-allowed; }
        .bp3-dark .bp3-button.bp3-minimal:disabled.bp3-active, .bp3-dark .bp3-button.bp3-minimal:disabled:hover.bp3-active, .bp3-dark .bp3-button.bp3-minimal.bp3-disabled.bp3-active, .bp3-dark .bp3-button.bp3-minimal.bp3-disabled:hover.bp3-active{
          background:rgba(138, 155, 168, 0.3); }
    .bp3-button.bp3-minimal.bp3-intent-primary{
      color:#106ba3; }
      .bp3-button.bp3-minimal.bp3-intent-primary:hover, .bp3-button.bp3-minimal.bp3-intent-primary:active, .bp3-button.bp3-minimal.bp3-intent-primary.bp3-active{
        background:none;
        -webkit-box-shadow:none;
                box-shadow:none;
        color:#106ba3; }
      .bp3-button.bp3-minimal.bp3-intent-primary:hover{
        background:rgba(19, 124, 189, 0.15);
        color:#106ba3; }
      .bp3-button.bp3-minimal.bp3-intent-primary:active, .bp3-button.bp3-minimal.bp3-intent-primary.bp3-active{
        background:rgba(19, 124, 189, 0.3);
        color:#106ba3; }
      .bp3-button.bp3-minimal.bp3-intent-primary:disabled, .bp3-button.bp3-minimal.bp3-intent-primary.bp3-disabled{
        background:none;
        color:rgba(16, 107, 163, 0.5); }
        .bp3-button.bp3-minimal.bp3-intent-primary:disabled.bp3-active, .bp3-button.bp3-minimal.bp3-intent-primary.bp3-disabled.bp3-active{
          background:rgba(19, 124, 189, 0.3); }
      .bp3-button.bp3-minimal.bp3-intent-primary .bp3-button-spinner .bp3-spinner-head{
        stroke:#106ba3; }
      .bp3-dark .bp3-button.bp3-minimal.bp3-intent-primary{
        color:#48aff0; }
        .bp3-dark .bp3-button.bp3-minimal.bp3-intent-primary:hover{
          background:rgba(19, 124, 189, 0.2);
          color:#48aff0; }
        .bp3-dark .bp3-button.bp3-minimal.bp3-intent-primary:active, .bp3-dark .bp3-button.bp3-minimal.bp3-intent-primary.bp3-active{
          background:rgba(19, 124, 189, 0.3);
          color:#48aff0; }
        .bp3-dark .bp3-button.bp3-minimal.bp3-intent-primary:disabled, .bp3-dark .bp3-button.bp3-minimal.bp3-intent-primary.bp3-disabled{
          background:none;
          color:rgba(72, 175, 240, 0.5); }
          .bp3-dark .bp3-button.bp3-minimal.bp3-intent-primary:disabled.bp3-active, .bp3-dark .bp3-button.bp3-minimal.bp3-intent-primary.bp3-disabled.bp3-active{
            background:rgba(19, 124, 189, 0.3); }
    .bp3-button.bp3-minimal.bp3-intent-success{
      color:#0d8050; }
      .bp3-button.bp3-minimal.bp3-intent-success:hover, .bp3-button.bp3-minimal.bp3-intent-success:active, .bp3-button.bp3-minimal.bp3-intent-success.bp3-active{
        background:none;
        -webkit-box-shadow:none;
                box-shadow:none;
        color:#0d8050; }
      .bp3-button.bp3-minimal.bp3-intent-success:hover{
        background:rgba(15, 153, 96, 0.15);
        color:#0d8050; }
      .bp3-button.bp3-minimal.bp3-intent-success:active, .bp3-button.bp3-minimal.bp3-intent-success.bp3-active{
        background:rgba(15, 153, 96, 0.3);
        color:#0d8050; }
      .bp3-button.bp3-minimal.bp3-intent-success:disabled, .bp3-button.bp3-minimal.bp3-intent-success.bp3-disabled{
        background:none;
        color:rgba(13, 128, 80, 0.5); }
        .bp3-button.bp3-minimal.bp3-intent-success:disabled.bp3-active, .bp3-button.bp3-minimal.bp3-intent-success.bp3-disabled.bp3-active{
          background:rgba(15, 153, 96, 0.3); }
      .bp3-button.bp3-minimal.bp3-intent-success .bp3-button-spinner .bp3-spinner-head{
        stroke:#0d8050; }
      .bp3-dark .bp3-button.bp3-minimal.bp3-intent-success{
        color:#3dcc91; }
        .bp3-dark .bp3-button.bp3-minimal.bp3-intent-success:hover{
          background:rgba(15, 153, 96, 0.2);
          color:#3dcc91; }
        .bp3-dark .bp3-button.bp3-minimal.bp3-intent-success:active, .bp3-dark .bp3-button.bp3-minimal.bp3-intent-success.bp3-active{
          background:rgba(15, 153, 96, 0.3);
          color:#3dcc91; }
        .bp3-dark .bp3-button.bp3-minimal.bp3-intent-success:disabled, .bp3-dark .bp3-button.bp3-minimal.bp3-intent-success.bp3-disabled{
          background:none;
          color:rgba(61, 204, 145, 0.5); }
          .bp3-dark .bp3-button.bp3-minimal.bp3-intent-success:disabled.bp3-active, .bp3-dark .bp3-button.bp3-minimal.bp3-intent-success.bp3-disabled.bp3-active{
            background:rgba(15, 153, 96, 0.3); }
    .bp3-button.bp3-minimal.bp3-intent-warning{
      color:#bf7326; }
      .bp3-button.bp3-minimal.bp3-intent-warning:hover, .bp3-button.bp3-minimal.bp3-intent-warning:active, .bp3-button.bp3-minimal.bp3-intent-warning.bp3-active{
        background:none;
        -webkit-box-shadow:none;
                box-shadow:none;
        color:#bf7326; }
      .bp3-button.bp3-minimal.bp3-intent-warning:hover{
        background:rgba(217, 130, 43, 0.15);
        color:#bf7326; }
      .bp3-button.bp3-minimal.bp3-intent-warning:active, .bp3-button.bp3-minimal.bp3-intent-warning.bp3-active{
        background:rgba(217, 130, 43, 0.3);
        color:#bf7326; }
      .bp3-button.bp3-minimal.bp3-intent-warning:disabled, .bp3-button.bp3-minimal.bp3-intent-warning.bp3-disabled{
        background:none;
        color:rgba(191, 115, 38, 0.5); }
        .bp3-button.bp3-minimal.bp3-intent-warning:disabled.bp3-active, .bp3-button.bp3-minimal.bp3-intent-warning.bp3-disabled.bp3-active{
          background:rgba(217, 130, 43, 0.3); }
      .bp3-button.bp3-minimal.bp3-intent-warning .bp3-button-spinner .bp3-spinner-head{
        stroke:#bf7326; }
      .bp3-dark .bp3-button.bp3-minimal.bp3-intent-warning{
        color:#ffb366; }
        .bp3-dark .bp3-button.bp3-minimal.bp3-intent-warning:hover{
          background:rgba(217, 130, 43, 0.2);
          color:#ffb366; }
        .bp3-dark .bp3-button.bp3-minimal.bp3-intent-warning:active, .bp3-dark .bp3-button.bp3-minimal.bp3-intent-warning.bp3-active{
          background:rgba(217, 130, 43, 0.3);
          color:#ffb366; }
        .bp3-dark .bp3-button.bp3-minimal.bp3-intent-warning:disabled, .bp3-dark .bp3-button.bp3-minimal.bp3-intent-warning.bp3-disabled{
          background:none;
          color:rgba(255, 179, 102, 0.5); }
          .bp3-dark .bp3-button.bp3-minimal.bp3-intent-warning:disabled.bp3-active, .bp3-dark .bp3-button.bp3-minimal.bp3-intent-warning.bp3-disabled.bp3-active{
            background:rgba(217, 130, 43, 0.3); }
    .bp3-button.bp3-minimal.bp3-intent-danger{
      color:#c23030; }
      .bp3-button.bp3-minimal.bp3-intent-danger:hover, .bp3-button.bp3-minimal.bp3-intent-danger:active, .bp3-button.bp3-minimal.bp3-intent-danger.bp3-active{
        background:none;
        -webkit-box-shadow:none;
                box-shadow:none;
        color:#c23030; }
      .bp3-button.bp3-minimal.bp3-intent-danger:hover{
        background:rgba(219, 55, 55, 0.15);
        color:#c23030; }
      .bp3-button.bp3-minimal.bp3-intent-danger:active, .bp3-button.bp3-minimal.bp3-intent-danger.bp3-active{
        background:rgba(219, 55, 55, 0.3);
        color:#c23030; }
      .bp3-button.bp3-minimal.bp3-intent-danger:disabled, .bp3-button.bp3-minimal.bp3-intent-danger.bp3-disabled{
        background:none;
        color:rgba(194, 48, 48, 0.5); }
        .bp3-button.bp3-minimal.bp3-intent-danger:disabled.bp3-active, .bp3-button.bp3-minimal.bp3-intent-danger.bp3-disabled.bp3-active{
          background:rgba(219, 55, 55, 0.3); }
      .bp3-button.bp3-minimal.bp3-intent-danger .bp3-button-spinner .bp3-spinner-head{
        stroke:#c23030; }
      .bp3-dark .bp3-button.bp3-minimal.bp3-intent-danger{
        color:#ff7373; }
        .bp3-dark .bp3-button.bp3-minimal.bp3-intent-danger:hover{
          background:rgba(219, 55, 55, 0.2);
          color:#ff7373; }
        .bp3-dark .bp3-button.bp3-minimal.bp3-intent-danger:active, .bp3-dark .bp3-button.bp3-minimal.bp3-intent-danger.bp3-active{
          background:rgba(219, 55, 55, 0.3);
          color:#ff7373; }
        .bp3-dark .bp3-button.bp3-minimal.bp3-intent-danger:disabled, .bp3-dark .bp3-button.bp3-minimal.bp3-intent-danger.bp3-disabled{
          background:none;
          color:rgba(255, 115, 115, 0.5); }
          .bp3-dark .bp3-button.bp3-minimal.bp3-intent-danger:disabled.bp3-active, .bp3-dark .bp3-button.bp3-minimal.bp3-intent-danger.bp3-disabled.bp3-active{
            background:rgba(219, 55, 55, 0.3); }
  .bp3-button.bp3-outlined{
    background:none;
    -webkit-box-shadow:none;
            box-shadow:none;
    border:1px solid rgba(24, 32, 38, 0.2);
    -webkit-box-sizing:border-box;
            box-sizing:border-box; }
    .bp3-button.bp3-outlined:hover{
      background:rgba(167, 182, 194, 0.3);
      -webkit-box-shadow:none;
              box-shadow:none;
      color:#182026;
      text-decoration:none; }
    .bp3-button.bp3-outlined:active, .bp3-button.bp3-outlined.bp3-active{
      background:rgba(115, 134, 148, 0.3);
      -webkit-box-shadow:none;
              box-shadow:none;
      color:#182026; }
    .bp3-button.bp3-outlined:disabled, .bp3-button.bp3-outlined:disabled:hover, .bp3-button.bp3-outlined.bp3-disabled, .bp3-button.bp3-outlined.bp3-disabled:hover{
      background:none;
      color:rgba(92, 112, 128, 0.6);
      cursor:not-allowed; }
      .bp3-button.bp3-outlined:disabled.bp3-active, .bp3-button.bp3-outlined:disabled:hover.bp3-active, .bp3-button.bp3-outlined.bp3-disabled.bp3-active, .bp3-button.bp3-outlined.bp3-disabled:hover.bp3-active{
        background:rgba(115, 134, 148, 0.3); }
    .bp3-dark .bp3-button.bp3-outlined{
      background:none;
      -webkit-box-shadow:none;
              box-shadow:none;
      color:inherit; }
      .bp3-dark .bp3-button.bp3-outlined:hover, .bp3-dark .bp3-button.bp3-outlined:active, .bp3-dark .bp3-button.bp3-outlined.bp3-active{
        background:none;
        -webkit-box-shadow:none;
                box-shadow:none; }
      .bp3-dark .bp3-button.bp3-outlined:hover{
        background:rgba(138, 155, 168, 0.15); }
      .bp3-dark .bp3-button.bp3-outlined:active, .bp3-dark .bp3-button.bp3-outlined.bp3-active{
        background:rgba(138, 155, 168, 0.3);
        color:#f5f8fa; }
      .bp3-dark .bp3-button.bp3-outlined:disabled, .bp3-dark .bp3-button.bp3-outlined:disabled:hover, .bp3-dark .bp3-button.bp3-outlined.bp3-disabled, .bp3-dark .bp3-button.bp3-outlined.bp3-disabled:hover{
        background:none;
        color:rgba(167, 182, 194, 0.6);
        cursor:not-allowed; }
        .bp3-dark .bp3-button.bp3-outlined:disabled.bp3-active, .bp3-dark .bp3-button.bp3-outlined:disabled:hover.bp3-active, .bp3-dark .bp3-button.bp3-outlined.bp3-disabled.bp3-active, .bp3-dark .bp3-button.bp3-outlined.bp3-disabled:hover.bp3-active{
          background:rgba(138, 155, 168, 0.3); }
    .bp3-button.bp3-outlined.bp3-intent-primary{
      color:#106ba3; }
      .bp3-button.bp3-outlined.bp3-intent-primary:hover, .bp3-button.bp3-outlined.bp3-intent-primary:active, .bp3-button.bp3-outlined.bp3-intent-primary.bp3-active{
        background:none;
        -webkit-box-shadow:none;
                box-shadow:none;
        color:#106ba3; }
      .bp3-button.bp3-outlined.bp3-intent-primary:hover{
        background:rgba(19, 124, 189, 0.15);
        color:#106ba3; }
      .bp3-button.bp3-outlined.bp3-intent-primary:active, .bp3-button.bp3-outlined.bp3-intent-primary.bp3-active{
        background:rgba(19, 124, 189, 0.3);
        color:#106ba3; }
      .bp3-button.bp3-outlined.bp3-intent-primary:disabled, .bp3-button.bp3-outlined.bp3-intent-primary.bp3-disabled{
        background:none;
        color:rgba(16, 107, 163, 0.5); }
        .bp3-button.bp3-outlined.bp3-intent-primary:disabled.bp3-active, .bp3-button.bp3-outlined.bp3-intent-primary.bp3-disabled.bp3-active{
          background:rgba(19, 124, 189, 0.3); }
      .bp3-button.bp3-outlined.bp3-intent-primary .bp3-button-spinner .bp3-spinner-head{
        stroke:#106ba3; }
      .bp3-dark .bp3-button.bp3-outlined.bp3-intent-primary{
        color:#48aff0; }
        .bp3-dark .bp3-button.bp3-outlined.bp3-intent-primary:hover{
          background:rgba(19, 124, 189, 0.2);
          color:#48aff0; }
        .bp3-dark .bp3-button.bp3-outlined.bp3-intent-primary:active, .bp3-dark .bp3-button.bp3-outlined.bp3-intent-primary.bp3-active{
          background:rgba(19, 124, 189, 0.3);
          color:#48aff0; }
        .bp3-dark .bp3-button.bp3-outlined.bp3-intent-primary:disabled, .bp3-dark .bp3-button.bp3-outlined.bp3-intent-primary.bp3-disabled{
          background:none;
          color:rgba(72, 175, 240, 0.5); }
          .bp3-dark .bp3-button.bp3-outlined.bp3-intent-primary:disabled.bp3-active, .bp3-dark .bp3-button.bp3-outlined.bp3-intent-primary.bp3-disabled.bp3-active{
            background:rgba(19, 124, 189, 0.3); }
    .bp3-button.bp3-outlined.bp3-intent-success{
      color:#0d8050; }
      .bp3-button.bp3-outlined.bp3-intent-success:hover, .bp3-button.bp3-outlined.bp3-intent-success:active, .bp3-button.bp3-outlined.bp3-intent-success.bp3-active{
        background:none;
        -webkit-box-shadow:none;
                box-shadow:none;
        color:#0d8050; }
      .bp3-button.bp3-outlined.bp3-intent-success:hover{
        background:rgba(15, 153, 96, 0.15);
        color:#0d8050; }
      .bp3-button.bp3-outlined.bp3-intent-success:active, .bp3-button.bp3-outlined.bp3-intent-success.bp3-active{
        background:rgba(15, 153, 96, 0.3);
        color:#0d8050; }
      .bp3-button.bp3-outlined.bp3-intent-success:disabled, .bp3-button.bp3-outlined.bp3-intent-success.bp3-disabled{
        background:none;
        color:rgba(13, 128, 80, 0.5); }
        .bp3-button.bp3-outlined.bp3-intent-success:disabled.bp3-active, .bp3-button.bp3-outlined.bp3-intent-success.bp3-disabled.bp3-active{
          background:rgba(15, 153, 96, 0.3); }
      .bp3-button.bp3-outlined.bp3-intent-success .bp3-button-spinner .bp3-spinner-head{
        stroke:#0d8050; }
      .bp3-dark .bp3-button.bp3-outlined.bp3-intent-success{
        color:#3dcc91; }
        .bp3-dark .bp3-button.bp3-outlined.bp3-intent-success:hover{
          background:rgba(15, 153, 96, 0.2);
          color:#3dcc91; }
        .bp3-dark .bp3-button.bp3-outlined.bp3-intent-success:active, .bp3-dark .bp3-button.bp3-outlined.bp3-intent-success.bp3-active{
          background:rgba(15, 153, 96, 0.3);
          color:#3dcc91; }
        .bp3-dark .bp3-button.bp3-outlined.bp3-intent-success:disabled, .bp3-dark .bp3-button.bp3-outlined.bp3-intent-success.bp3-disabled{
          background:none;
          color:rgba(61, 204, 145, 0.5); }
          .bp3-dark .bp3-button.bp3-outlined.bp3-intent-success:disabled.bp3-active, .bp3-dark .bp3-button.bp3-outlined.bp3-intent-success.bp3-disabled.bp3-active{
            background:rgba(15, 153, 96, 0.3); }
    .bp3-button.bp3-outlined.bp3-intent-warning{
      color:#bf7326; }
      .bp3-button.bp3-outlined.bp3-intent-warning:hover, .bp3-button.bp3-outlined.bp3-intent-warning:active, .bp3-button.bp3-outlined.bp3-intent-warning.bp3-active{
        background:none;
        -webkit-box-shadow:none;
                box-shadow:none;
        color:#bf7326; }
      .bp3-button.bp3-outlined.bp3-intent-warning:hover{
        background:rgba(217, 130, 43, 0.15);
        color:#bf7326; }
      .bp3-button.bp3-outlined.bp3-intent-warning:active, .bp3-button.bp3-outlined.bp3-intent-warning.bp3-active{
        background:rgba(217, 130, 43, 0.3);
        color:#bf7326; }
      .bp3-button.bp3-outlined.bp3-intent-warning:disabled, .bp3-button.bp3-outlined.bp3-intent-warning.bp3-disabled{
        background:none;
        color:rgba(191, 115, 38, 0.5); }
        .bp3-button.bp3-outlined.bp3-intent-warning:disabled.bp3-active, .bp3-button.bp3-outlined.bp3-intent-warning.bp3-disabled.bp3-active{
          background:rgba(217, 130, 43, 0.3); }
      .bp3-button.bp3-outlined.bp3-intent-warning .bp3-button-spinner .bp3-spinner-head{
        stroke:#bf7326; }
      .bp3-dark .bp3-button.bp3-outlined.bp3-intent-warning{
        color:#ffb366; }
        .bp3-dark .bp3-button.bp3-outlined.bp3-intent-warning:hover{
          background:rgba(217, 130, 43, 0.2);
          color:#ffb366; }
        .bp3-dark .bp3-button.bp3-outlined.bp3-intent-warning:active, .bp3-dark .bp3-button.bp3-outlined.bp3-intent-warning.bp3-active{
          background:rgba(217, 130, 43, 0.3);
          color:#ffb366; }
        .bp3-dark .bp3-button.bp3-outlined.bp3-intent-warning:disabled, .bp3-dark .bp3-button.bp3-outlined.bp3-intent-warning.bp3-disabled{
          background:none;
          color:rgba(255, 179, 102, 0.5); }
          .bp3-dark .bp3-button.bp3-outlined.bp3-intent-warning:disabled.bp3-active, .bp3-dark .bp3-button.bp3-outlined.bp3-intent-warning.bp3-disabled.bp3-active{
            background:rgba(217, 130, 43, 0.3); }
    .bp3-button.bp3-outlined.bp3-intent-danger{
      color:#c23030; }
      .bp3-button.bp3-outlined.bp3-intent-danger:hover, .bp3-button.bp3-outlined.bp3-intent-danger:active, .bp3-button.bp3-outlined.bp3-intent-danger.bp3-active{
        background:none;
        -webkit-box-shadow:none;
                box-shadow:none;
        color:#c23030; }
      .bp3-button.bp3-outlined.bp3-intent-danger:hover{
        background:rgba(219, 55, 55, 0.15);
        color:#c23030; }
      .bp3-button.bp3-outlined.bp3-intent-danger:active, .bp3-button.bp3-outlined.bp3-intent-danger.bp3-active{
        background:rgba(219, 55, 55, 0.3);
        color:#c23030; }
      .bp3-button.bp3-outlined.bp3-intent-danger:disabled, .bp3-button.bp3-outlined.bp3-intent-danger.bp3-disabled{
        background:none;
        color:rgba(194, 48, 48, 0.5); }
        .bp3-button.bp3-outlined.bp3-intent-danger:disabled.bp3-active, .bp3-button.bp3-outlined.bp3-intent-danger.bp3-disabled.bp3-active{
          background:rgba(219, 55, 55, 0.3); }
      .bp3-button.bp3-outlined.bp3-intent-danger .bp3-button-spinner .bp3-spinner-head{
        stroke:#c23030; }
      .bp3-dark .bp3-button.bp3-outlined.bp3-intent-danger{
        color:#ff7373; }
        .bp3-dark .bp3-button.bp3-outlined.bp3-intent-danger:hover{
          background:rgba(219, 55, 55, 0.2);
          color:#ff7373; }
        .bp3-dark .bp3-button.bp3-outlined.bp3-intent-danger:active, .bp3-dark .bp3-button.bp3-outlined.bp3-intent-danger.bp3-active{
          background:rgba(219, 55, 55, 0.3);
          color:#ff7373; }
        .bp3-dark .bp3-button.bp3-outlined.bp3-intent-danger:disabled, .bp3-dark .bp3-button.bp3-outlined.bp3-intent-danger.bp3-disabled{
          background:none;
          color:rgba(255, 115, 115, 0.5); }
          .bp3-dark .bp3-button.bp3-outlined.bp3-intent-danger:disabled.bp3-active, .bp3-dark .bp3-button.bp3-outlined.bp3-intent-danger.bp3-disabled.bp3-active{
            background:rgba(219, 55, 55, 0.3); }
    .bp3-button.bp3-outlined:disabled, .bp3-button.bp3-outlined.bp3-disabled, .bp3-button.bp3-outlined:disabled:hover, .bp3-button.bp3-outlined.bp3-disabled:hover{
      border-color:rgba(92, 112, 128, 0.1); }
    .bp3-dark .bp3-button.bp3-outlined{
      border-color:rgba(255, 255, 255, 0.4); }
      .bp3-dark .bp3-button.bp3-outlined:disabled, .bp3-dark .bp3-button.bp3-outlined:disabled:hover, .bp3-dark .bp3-button.bp3-outlined.bp3-disabled, .bp3-dark .bp3-button.bp3-outlined.bp3-disabled:hover{
        border-color:rgba(255, 255, 255, 0.2); }
    .bp3-button.bp3-outlined.bp3-intent-primary{
      border-color:rgba(16, 107, 163, 0.6); }
      .bp3-button.bp3-outlined.bp3-intent-primary:disabled, .bp3-button.bp3-outlined.bp3-intent-primary.bp3-disabled{
        border-color:rgba(16, 107, 163, 0.2); }
      .bp3-dark .bp3-button.bp3-outlined.bp3-intent-primary{
        border-color:rgba(72, 175, 240, 0.6); }
        .bp3-dark .bp3-button.bp3-outlined.bp3-intent-primary:disabled, .bp3-dark .bp3-button.bp3-outlined.bp3-intent-primary.bp3-disabled{
          border-color:rgba(72, 175, 240, 0.2); }
    .bp3-button.bp3-outlined.bp3-intent-success{
      border-color:rgba(13, 128, 80, 0.6); }
      .bp3-button.bp3-outlined.bp3-intent-success:disabled, .bp3-button.bp3-outlined.bp3-intent-success.bp3-disabled{
        border-color:rgba(13, 128, 80, 0.2); }
      .bp3-dark .bp3-button.bp3-outlined.bp3-intent-success{
        border-color:rgba(61, 204, 145, 0.6); }
        .bp3-dark .bp3-button.bp3-outlined.bp3-intent-success:disabled, .bp3-dark .bp3-button.bp3-outlined.bp3-intent-success.bp3-disabled{
          border-color:rgba(61, 204, 145, 0.2); }
    .bp3-button.bp3-outlined.bp3-intent-warning{
      border-color:rgba(191, 115, 38, 0.6); }
      .bp3-button.bp3-outlined.bp3-intent-warning:disabled, .bp3-button.bp3-outlined.bp3-intent-warning.bp3-disabled{
        border-color:rgba(191, 115, 38, 0.2); }
      .bp3-dark .bp3-button.bp3-outlined.bp3-intent-warning{
        border-color:rgba(255, 179, 102, 0.6); }
        .bp3-dark .bp3-button.bp3-outlined.bp3-intent-warning:disabled, .bp3-dark .bp3-button.bp3-outlined.bp3-intent-warning.bp3-disabled{
          border-color:rgba(255, 179, 102, 0.2); }
    .bp3-button.bp3-outlined.bp3-intent-danger{
      border-color:rgba(194, 48, 48, 0.6); }
      .bp3-button.bp3-outlined.bp3-intent-danger:disabled, .bp3-button.bp3-outlined.bp3-intent-danger.bp3-disabled{
        border-color:rgba(194, 48, 48, 0.2); }
      .bp3-dark .bp3-button.bp3-outlined.bp3-intent-danger{
        border-color:rgba(255, 115, 115, 0.6); }
        .bp3-dark .bp3-button.bp3-outlined.bp3-intent-danger:disabled, .bp3-dark .bp3-button.bp3-outlined.bp3-intent-danger.bp3-disabled{
          border-color:rgba(255, 115, 115, 0.2); }

a.bp3-button{
  text-align:center;
  text-decoration:none;
  -webkit-transition:none;
  transition:none; }
  a.bp3-button, a.bp3-button:hover, a.bp3-button:active{
    color:#182026; }
  a.bp3-button.bp3-disabled{
    color:rgba(92, 112, 128, 0.6); }

.bp3-button-text{
  -webkit-box-flex:0;
      -ms-flex:0 1 auto;
          flex:0 1 auto; }

.bp3-button.bp3-align-left .bp3-button-text, .bp3-button.bp3-align-right .bp3-button-text,
.bp3-button-group.bp3-align-left .bp3-button-text,
.bp3-button-group.bp3-align-right .bp3-button-text{
  -webkit-box-flex:1;
      -ms-flex:1 1 auto;
          flex:1 1 auto; }
.bp3-button-group{
  display:-webkit-inline-box;
  display:-ms-inline-flexbox;
  display:inline-flex; }
  .bp3-button-group .bp3-button{
    -webkit-box-flex:0;
        -ms-flex:0 0 auto;
            flex:0 0 auto;
    position:relative;
    z-index:4; }
    .bp3-button-group .bp3-button:focus{
      z-index:5; }
    .bp3-button-group .bp3-button:hover{
      z-index:6; }
    .bp3-button-group .bp3-button:active, .bp3-button-group .bp3-button.bp3-active{
      z-index:7; }
    .bp3-button-group .bp3-button:disabled, .bp3-button-group .bp3-button.bp3-disabled{
      z-index:3; }
    .bp3-button-group .bp3-button[class*="bp3-intent-"]{
      z-index:9; }
      .bp3-button-group .bp3-button[class*="bp3-intent-"]:focus{
        z-index:10; }
      .bp3-button-group .bp3-button[class*="bp3-intent-"]:hover{
        z-index:11; }
      .bp3-button-group .bp3-button[class*="bp3-intent-"]:active, .bp3-button-group .bp3-button[class*="bp3-intent-"].bp3-active{
        z-index:12; }
      .bp3-button-group .bp3-button[class*="bp3-intent-"]:disabled, .bp3-button-group .bp3-button[class*="bp3-intent-"].bp3-disabled{
        z-index:8; }
  .bp3-button-group:not(.bp3-minimal) > .bp3-popover-wrapper:not(:first-child) .bp3-button,
  .bp3-button-group:not(.bp3-minimal) > .bp3-button:not(:first-child){
    border-bottom-left-radius:0;
    border-top-left-radius:0; }
  .bp3-button-group:not(.bp3-minimal) > .bp3-popover-wrapper:not(:last-child) .bp3-button,
  .bp3-button-group:not(.bp3-minimal) > .bp3-button:not(:last-child){
    border-bottom-right-radius:0;
    border-top-right-radius:0;
    margin-right:-1px; }
  .bp3-button-group.bp3-minimal .bp3-button{
    background:none;
    -webkit-box-shadow:none;
            box-shadow:none; }
    .bp3-button-group.bp3-minimal .bp3-button:hover{
      background:rgba(167, 182, 194, 0.3);
      -webkit-box-shadow:none;
              box-shadow:none;
      color:#182026;
      text-decoration:none; }
    .bp3-button-group.bp3-minimal .bp3-button:active, .bp3-button-group.bp3-minimal .bp3-button.bp3-active{
      background:rgba(115, 134, 148, 0.3);
      -webkit-box-shadow:none;
              box-shadow:none;
      color:#182026; }
    .bp3-button-group.bp3-minimal .bp3-button:disabled, .bp3-button-group.bp3-minimal .bp3-button:disabled:hover, .bp3-button-group.bp3-minimal .bp3-button.bp3-disabled, .bp3-button-group.bp3-minimal .bp3-button.bp3-disabled:hover{
      background:none;
      color:rgba(92, 112, 128, 0.6);
      cursor:not-allowed; }
      .bp3-button-group.bp3-minimal .bp3-button:disabled.bp3-active, .bp3-button-group.bp3-minimal .bp3-button:disabled:hover.bp3-active, .bp3-button-group.bp3-minimal .bp3-button.bp3-disabled.bp3-active, .bp3-button-group.bp3-minimal .bp3-button.bp3-disabled:hover.bp3-active{
        background:rgba(115, 134, 148, 0.3); }
    .bp3-dark .bp3-button-group.bp3-minimal .bp3-button{
      background:none;
      -webkit-box-shadow:none;
              box-shadow:none;
      color:inherit; }
      .bp3-dark .bp3-button-group.bp3-minimal .bp3-button:hover, .bp3-dark .bp3-button-group.bp3-minimal .bp3-button:active, .bp3-dark .bp3-button-group.bp3-minimal .bp3-button.bp3-active{
        background:none;
        -webkit-box-shadow:none;
                box-shadow:none; }
      .bp3-dark .bp3-button-group.bp3-minimal .bp3-button:hover{
        background:rgba(138, 155, 168, 0.15); }
      .bp3-dark .bp3-button-group.bp3-minimal .bp3-button:active, .bp3-dark .bp3-button-group.bp3-minimal .bp3-button.bp3-active{
        background:rgba(138, 155, 168, 0.3);
        color:#f5f8fa; }
      .bp3-dark .bp3-button-group.bp3-minimal .bp3-button:disabled, .bp3-dark .bp3-button-group.bp3-minimal .bp3-button:disabled:hover, .bp3-dark .bp3-button-group.bp3-minimal .bp3-button.bp3-disabled, .bp3-dark .bp3-button-group.bp3-minimal .bp3-button.bp3-disabled:hover{
        background:none;
        color:rgba(167, 182, 194, 0.6);
        cursor:not-allowed; }
        .bp3-dark .bp3-button-group.bp3-minimal .bp3-button:disabled.bp3-active, .bp3-dark .bp3-button-group.bp3-minimal .bp3-button:disabled:hover.bp3-active, .bp3-dark .bp3-button-group.bp3-minimal .bp3-button.bp3-disabled.bp3-active, .bp3-dark .bp3-button-group.bp3-minimal .bp3-button.bp3-disabled:hover.bp3-active{
          background:rgba(138, 155, 168, 0.3); }
    .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-primary{
      color:#106ba3; }
      .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-primary:hover, .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-primary:active, .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-primary.bp3-active{
        background:none;
        -webkit-box-shadow:none;
                box-shadow:none;
        color:#106ba3; }
      .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-primary:hover{
        background:rgba(19, 124, 189, 0.15);
        color:#106ba3; }
      .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-primary:active, .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-primary.bp3-active{
        background:rgba(19, 124, 189, 0.3);
        color:#106ba3; }
      .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-primary:disabled, .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-primary.bp3-disabled{
        background:none;
        color:rgba(16, 107, 163, 0.5); }
        .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-primary:disabled.bp3-active, .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-primary.bp3-disabled.bp3-active{
          background:rgba(19, 124, 189, 0.3); }
      .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-primary .bp3-button-spinner .bp3-spinner-head{
        stroke:#106ba3; }
      .bp3-dark .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-primary{
        color:#48aff0; }
        .bp3-dark .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-primary:hover{
          background:rgba(19, 124, 189, 0.2);
          color:#48aff0; }
        .bp3-dark .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-primary:active, .bp3-dark .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-primary.bp3-active{
          background:rgba(19, 124, 189, 0.3);
          color:#48aff0; }
        .bp3-dark .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-primary:disabled, .bp3-dark .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-primary.bp3-disabled{
          background:none;
          color:rgba(72, 175, 240, 0.5); }
          .bp3-dark .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-primary:disabled.bp3-active, .bp3-dark .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-primary.bp3-disabled.bp3-active{
            background:rgba(19, 124, 189, 0.3); }
    .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-success{
      color:#0d8050; }
      .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-success:hover, .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-success:active, .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-success.bp3-active{
        background:none;
        -webkit-box-shadow:none;
                box-shadow:none;
        color:#0d8050; }
      .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-success:hover{
        background:rgba(15, 153, 96, 0.15);
        color:#0d8050; }
      .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-success:active, .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-success.bp3-active{
        background:rgba(15, 153, 96, 0.3);
        color:#0d8050; }
      .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-success:disabled, .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-success.bp3-disabled{
        background:none;
        color:rgba(13, 128, 80, 0.5); }
        .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-success:disabled.bp3-active, .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-success.bp3-disabled.bp3-active{
          background:rgba(15, 153, 96, 0.3); }
      .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-success .bp3-button-spinner .bp3-spinner-head{
        stroke:#0d8050; }
      .bp3-dark .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-success{
        color:#3dcc91; }
        .bp3-dark .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-success:hover{
          background:rgba(15, 153, 96, 0.2);
          color:#3dcc91; }
        .bp3-dark .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-success:active, .bp3-dark .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-success.bp3-active{
          background:rgba(15, 153, 96, 0.3);
          color:#3dcc91; }
        .bp3-dark .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-success:disabled, .bp3-dark .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-success.bp3-disabled{
          background:none;
          color:rgba(61, 204, 145, 0.5); }
          .bp3-dark .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-success:disabled.bp3-active, .bp3-dark .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-success.bp3-disabled.bp3-active{
            background:rgba(15, 153, 96, 0.3); }
    .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-warning{
      color:#bf7326; }
      .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-warning:hover, .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-warning:active, .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-warning.bp3-active{
        background:none;
        -webkit-box-shadow:none;
                box-shadow:none;
        color:#bf7326; }
      .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-warning:hover{
        background:rgba(217, 130, 43, 0.15);
        color:#bf7326; }
      .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-warning:active, .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-warning.bp3-active{
        background:rgba(217, 130, 43, 0.3);
        color:#bf7326; }
      .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-warning:disabled, .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-warning.bp3-disabled{
        background:none;
        color:rgba(191, 115, 38, 0.5); }
        .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-warning:disabled.bp3-active, .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-warning.bp3-disabled.bp3-active{
          background:rgba(217, 130, 43, 0.3); }
      .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-warning .bp3-button-spinner .bp3-spinner-head{
        stroke:#bf7326; }
      .bp3-dark .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-warning{
        color:#ffb366; }
        .bp3-dark .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-warning:hover{
          background:rgba(217, 130, 43, 0.2);
          color:#ffb366; }
        .bp3-dark .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-warning:active, .bp3-dark .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-warning.bp3-active{
          background:rgba(217, 130, 43, 0.3);
          color:#ffb366; }
        .bp3-dark .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-warning:disabled, .bp3-dark .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-warning.bp3-disabled{
          background:none;
          color:rgba(255, 179, 102, 0.5); }
          .bp3-dark .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-warning:disabled.bp3-active, .bp3-dark .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-warning.bp3-disabled.bp3-active{
            background:rgba(217, 130, 43, 0.3); }
    .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-danger{
      color:#c23030; }
      .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-danger:hover, .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-danger:active, .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-danger.bp3-active{
        background:none;
        -webkit-box-shadow:none;
                box-shadow:none;
        color:#c23030; }
      .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-danger:hover{
        background:rgba(219, 55, 55, 0.15);
        color:#c23030; }
      .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-danger:active, .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-danger.bp3-active{
        background:rgba(219, 55, 55, 0.3);
        color:#c23030; }
      .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-danger:disabled, .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-danger.bp3-disabled{
        background:none;
        color:rgba(194, 48, 48, 0.5); }
        .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-danger:disabled.bp3-active, .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-danger.bp3-disabled.bp3-active{
          background:rgba(219, 55, 55, 0.3); }
      .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-danger .bp3-button-spinner .bp3-spinner-head{
        stroke:#c23030; }
      .bp3-dark .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-danger{
        color:#ff7373; }
        .bp3-dark .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-danger:hover{
          background:rgba(219, 55, 55, 0.2);
          color:#ff7373; }
        .bp3-dark .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-danger:active, .bp3-dark .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-danger.bp3-active{
          background:rgba(219, 55, 55, 0.3);
          color:#ff7373; }
        .bp3-dark .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-danger:disabled, .bp3-dark .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-danger.bp3-disabled{
          background:none;
          color:rgba(255, 115, 115, 0.5); }
          .bp3-dark .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-danger:disabled.bp3-active, .bp3-dark .bp3-button-group.bp3-minimal .bp3-button.bp3-intent-danger.bp3-disabled.bp3-active{
            background:rgba(219, 55, 55, 0.3); }
  .bp3-button-group .bp3-popover-wrapper,
  .bp3-button-group .bp3-popover-target{
    display:-webkit-box;
    display:-ms-flexbox;
    display:flex;
    -webkit-box-flex:1;
        -ms-flex:1 1 auto;
            flex:1 1 auto; }
  .bp3-button-group.bp3-fill{
    display:-webkit-box;
    display:-ms-flexbox;
    display:flex;
    width:100%; }
  .bp3-button-group .bp3-button.bp3-fill,
  .bp3-button-group.bp3-fill .bp3-button:not(.bp3-fixed){
    -webkit-box-flex:1;
        -ms-flex:1 1 auto;
            flex:1 1 auto; }
  .bp3-button-group.bp3-vertical{
    -webkit-box-align:stretch;
        -ms-flex-align:stretch;
            align-items:stretch;
    -webkit-box-orient:vertical;
    -webkit-box-direction:normal;
        -ms-flex-direction:column;
            flex-direction:column;
    vertical-align:top; }
    .bp3-button-group.bp3-vertical.bp3-fill{
      height:100%;
      width:unset; }
    .bp3-button-group.bp3-vertical .bp3-button{
      margin-right:0 !important;
      width:100%; }
    .bp3-button-group.bp3-vertical:not(.bp3-minimal) > .bp3-popover-wrapper:first-child .bp3-button,
    .bp3-button-group.bp3-vertical:not(.bp3-minimal) > .bp3-button:first-child{
      border-radius:3px 3px 0 0; }
    .bp3-button-group.bp3-vertical:not(.bp3-minimal) > .bp3-popover-wrapper:last-child .bp3-button,
    .bp3-button-group.bp3-vertical:not(.bp3-minimal) > .bp3-button:last-child{
      border-radius:0 0 3px 3px; }
    .bp3-button-group.bp3-vertical:not(.bp3-minimal) > .bp3-popover-wrapper:not(:last-child) .bp3-button,
    .bp3-button-group.bp3-vertical:not(.bp3-minimal) > .bp3-button:not(:last-child){
      margin-bottom:-1px; }
  .bp3-button-group.bp3-align-left .bp3-button{
    text-align:left; }
  .bp3-dark .bp3-button-group:not(.bp3-minimal) > .bp3-popover-wrapper:not(:last-child) .bp3-button,
  .bp3-dark .bp3-button-group:not(.bp3-minimal) > .bp3-button:not(:last-child){
    margin-right:1px; }
  .bp3-dark .bp3-button-group.bp3-vertical > .bp3-popover-wrapper:not(:last-child) .bp3-button,
  .bp3-dark .bp3-button-group.bp3-vertical > .bp3-button:not(:last-child){
    margin-bottom:1px; }
.bp3-callout{
  font-size:14px;
  line-height:1.5;
  background-color:rgba(138, 155, 168, 0.15);
  border-radius:3px;
  padding:10px 12px 9px;
  position:relative;
  width:100%; }
  .bp3-callout[class*="bp3-icon-"]{
    padding-left:40px; }
    .bp3-callout[class*="bp3-icon-"]::before{
      font-family:"Icons20", sans-serif;
      font-size:20px;
      font-style:normal;
      font-weight:400;
      line-height:1;
      -moz-osx-font-smoothing:grayscale;
      -webkit-font-smoothing:antialiased;
      color:#5c7080;
      left:10px;
      position:absolute;
      top:10px; }
  .bp3-callout.bp3-callout-icon{
    padding-left:40px; }
    .bp3-callout.bp3-callout-icon > .bp3-icon:first-child{
      color:#5c7080;
      left:10px;
      position:absolute;
      top:10px; }
  .bp3-callout .bp3-heading{
    line-height:20px;
    margin-bottom:5px;
    margin-top:0; }
    .bp3-callout .bp3-heading:last-child{
      margin-bottom:0; }
  .bp3-dark .bp3-callout{
    background-color:rgba(138, 155, 168, 0.2); }
    .bp3-dark .bp3-callout[class*="bp3-icon-"]::before{
      color:#a7b6c2; }
  .bp3-callout.bp3-intent-primary{
    background-color:rgba(19, 124, 189, 0.15); }
    .bp3-callout.bp3-intent-primary[class*="bp3-icon-"]::before,
    .bp3-callout.bp3-intent-primary > .bp3-icon:first-child,
    .bp3-callout.bp3-intent-primary .bp3-heading{
      color:#106ba3; }
    .bp3-dark .bp3-callout.bp3-intent-primary{
      background-color:rgba(19, 124, 189, 0.25); }
      .bp3-dark .bp3-callout.bp3-intent-primary[class*="bp3-icon-"]::before,
      .bp3-dark .bp3-callout.bp3-intent-primary > .bp3-icon:first-child,
      .bp3-dark .bp3-callout.bp3-intent-primary .bp3-heading{
        color:#48aff0; }
  .bp3-callout.bp3-intent-success{
    background-color:rgba(15, 153, 96, 0.15); }
    .bp3-callout.bp3-intent-success[class*="bp3-icon-"]::before,
    .bp3-callout.bp3-intent-success > .bp3-icon:first-child,
    .bp3-callout.bp3-intent-success .bp3-heading{
      color:#0d8050; }
    .bp3-dark .bp3-callout.bp3-intent-success{
      background-color:rgba(15, 153, 96, 0.25); }
      .bp3-dark .bp3-callout.bp3-intent-success[class*="bp3-icon-"]::before,
      .bp3-dark .bp3-callout.bp3-intent-success > .bp3-icon:first-child,
      .bp3-dark .bp3-callout.bp3-intent-success .bp3-heading{
        color:#3dcc91; }
  .bp3-callout.bp3-intent-warning{
    background-color:rgba(217, 130, 43, 0.15); }
    .bp3-callout.bp3-intent-warning[class*="bp3-icon-"]::before,
    .bp3-callout.bp3-intent-warning > .bp3-icon:first-child,
    .bp3-callout.bp3-intent-warning .bp3-heading{
      color:#bf7326; }
    .bp3-dark .bp3-callout.bp3-intent-warning{
      background-color:rgba(217, 130, 43, 0.25); }
      .bp3-dark .bp3-callout.bp3-intent-warning[class*="bp3-icon-"]::before,
      .bp3-dark .bp3-callout.bp3-intent-warning > .bp3-icon:first-child,
      .bp3-dark .bp3-callout.bp3-intent-warning .bp3-heading{
        color:#ffb366; }
  .bp3-callout.bp3-intent-danger{
    background-color:rgba(219, 55, 55, 0.15); }
    .bp3-callout.bp3-intent-danger[class*="bp3-icon-"]::before,
    .bp3-callout.bp3-intent-danger > .bp3-icon:first-child,
    .bp3-callout.bp3-intent-danger .bp3-heading{
      color:#c23030; }
    .bp3-dark .bp3-callout.bp3-intent-danger{
      background-color:rgba(219, 55, 55, 0.25); }
      .bp3-dark .bp3-callout.bp3-intent-danger[class*="bp3-icon-"]::before,
      .bp3-dark .bp3-callout.bp3-intent-danger > .bp3-icon:first-child,
      .bp3-dark .bp3-callout.bp3-intent-danger .bp3-heading{
        color:#ff7373; }
  .bp3-running-text .bp3-callout{
    margin:20px 0; }
.bp3-card{
  background-color:#ffffff;
  border-radius:3px;
  -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.15), 0 0 0 rgba(16, 22, 26, 0), 0 0 0 rgba(16, 22, 26, 0);
          box-shadow:0 0 0 1px rgba(16, 22, 26, 0.15), 0 0 0 rgba(16, 22, 26, 0), 0 0 0 rgba(16, 22, 26, 0);
  padding:20px;
  -webkit-transition:-webkit-transform 200ms cubic-bezier(0.4, 1, 0.75, 0.9), -webkit-box-shadow 200ms cubic-bezier(0.4, 1, 0.75, 0.9);
  transition:-webkit-transform 200ms cubic-bezier(0.4, 1, 0.75, 0.9), -webkit-box-shadow 200ms cubic-bezier(0.4, 1, 0.75, 0.9);
  transition:transform 200ms cubic-bezier(0.4, 1, 0.75, 0.9), box-shadow 200ms cubic-bezier(0.4, 1, 0.75, 0.9);
  transition:transform 200ms cubic-bezier(0.4, 1, 0.75, 0.9), box-shadow 200ms cubic-bezier(0.4, 1, 0.75, 0.9), -webkit-transform 200ms cubic-bezier(0.4, 1, 0.75, 0.9), -webkit-box-shadow 200ms cubic-bezier(0.4, 1, 0.75, 0.9); }
  .bp3-card.bp3-dark,
  .bp3-dark .bp3-card{
    background-color:#30404d;
    -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.4), 0 0 0 rgba(16, 22, 26, 0), 0 0 0 rgba(16, 22, 26, 0);
            box-shadow:0 0 0 1px rgba(16, 22, 26, 0.4), 0 0 0 rgba(16, 22, 26, 0), 0 0 0 rgba(16, 22, 26, 0); }

.bp3-elevation-0{
  -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.15), 0 0 0 rgba(16, 22, 26, 0), 0 0 0 rgba(16, 22, 26, 0);
          box-shadow:0 0 0 1px rgba(16, 22, 26, 0.15), 0 0 0 rgba(16, 22, 26, 0), 0 0 0 rgba(16, 22, 26, 0); }
  .bp3-elevation-0.bp3-dark,
  .bp3-dark .bp3-elevation-0{
    -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.4), 0 0 0 rgba(16, 22, 26, 0), 0 0 0 rgba(16, 22, 26, 0);
            box-shadow:0 0 0 1px rgba(16, 22, 26, 0.4), 0 0 0 rgba(16, 22, 26, 0), 0 0 0 rgba(16, 22, 26, 0); }

.bp3-elevation-1{
  -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.1), 0 0 0 rgba(16, 22, 26, 0), 0 1px 1px rgba(16, 22, 26, 0.2);
          box-shadow:0 0 0 1px rgba(16, 22, 26, 0.1), 0 0 0 rgba(16, 22, 26, 0), 0 1px 1px rgba(16, 22, 26, 0.2); }
  .bp3-elevation-1.bp3-dark,
  .bp3-dark .bp3-elevation-1{
    -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.2), 0 0 0 rgba(16, 22, 26, 0), 0 1px 1px rgba(16, 22, 26, 0.4);
            box-shadow:0 0 0 1px rgba(16, 22, 26, 0.2), 0 0 0 rgba(16, 22, 26, 0), 0 1px 1px rgba(16, 22, 26, 0.4); }

.bp3-elevation-2{
  -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.1), 0 1px 1px rgba(16, 22, 26, 0.2), 0 2px 6px rgba(16, 22, 26, 0.2);
          box-shadow:0 0 0 1px rgba(16, 22, 26, 0.1), 0 1px 1px rgba(16, 22, 26, 0.2), 0 2px 6px rgba(16, 22, 26, 0.2); }
  .bp3-elevation-2.bp3-dark,
  .bp3-dark .bp3-elevation-2{
    -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.2), 0 1px 1px rgba(16, 22, 26, 0.4), 0 2px 6px rgba(16, 22, 26, 0.4);
            box-shadow:0 0 0 1px rgba(16, 22, 26, 0.2), 0 1px 1px rgba(16, 22, 26, 0.4), 0 2px 6px rgba(16, 22, 26, 0.4); }

.bp3-elevation-3{
  -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.1), 0 2px 4px rgba(16, 22, 26, 0.2), 0 8px 24px rgba(16, 22, 26, 0.2);
          box-shadow:0 0 0 1px rgba(16, 22, 26, 0.1), 0 2px 4px rgba(16, 22, 26, 0.2), 0 8px 24px rgba(16, 22, 26, 0.2); }
  .bp3-elevation-3.bp3-dark,
  .bp3-dark .bp3-elevation-3{
    -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.2), 0 2px 4px rgba(16, 22, 26, 0.4), 0 8px 24px rgba(16, 22, 26, 0.4);
            box-shadow:0 0 0 1px rgba(16, 22, 26, 0.2), 0 2px 4px rgba(16, 22, 26, 0.4), 0 8px 24px rgba(16, 22, 26, 0.4); }

.bp3-elevation-4{
  -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.1), 0 4px 8px rgba(16, 22, 26, 0.2), 0 18px 46px 6px rgba(16, 22, 26, 0.2);
          box-shadow:0 0 0 1px rgba(16, 22, 26, 0.1), 0 4px 8px rgba(16, 22, 26, 0.2), 0 18px 46px 6px rgba(16, 22, 26, 0.2); }
  .bp3-elevation-4.bp3-dark,
  .bp3-dark .bp3-elevation-4{
    -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.2), 0 4px 8px rgba(16, 22, 26, 0.4), 0 18px 46px 6px rgba(16, 22, 26, 0.4);
            box-shadow:0 0 0 1px rgba(16, 22, 26, 0.2), 0 4px 8px rgba(16, 22, 26, 0.4), 0 18px 46px 6px rgba(16, 22, 26, 0.4); }

.bp3-card.bp3-interactive:hover{
  -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.1), 0 2px 4px rgba(16, 22, 26, 0.2), 0 8px 24px rgba(16, 22, 26, 0.2);
          box-shadow:0 0 0 1px rgba(16, 22, 26, 0.1), 0 2px 4px rgba(16, 22, 26, 0.2), 0 8px 24px rgba(16, 22, 26, 0.2);
  cursor:pointer; }
  .bp3-card.bp3-interactive:hover.bp3-dark,
  .bp3-dark .bp3-card.bp3-interactive:hover{
    -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.2), 0 2px 4px rgba(16, 22, 26, 0.4), 0 8px 24px rgba(16, 22, 26, 0.4);
            box-shadow:0 0 0 1px rgba(16, 22, 26, 0.2), 0 2px 4px rgba(16, 22, 26, 0.4), 0 8px 24px rgba(16, 22, 26, 0.4); }

.bp3-card.bp3-interactive:active{
  -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.1), 0 0 0 rgba(16, 22, 26, 0), 0 1px 1px rgba(16, 22, 26, 0.2);
          box-shadow:0 0 0 1px rgba(16, 22, 26, 0.1), 0 0 0 rgba(16, 22, 26, 0), 0 1px 1px rgba(16, 22, 26, 0.2);
  opacity:0.9;
  -webkit-transition-duration:0;
          transition-duration:0; }
  .bp3-card.bp3-interactive:active.bp3-dark,
  .bp3-dark .bp3-card.bp3-interactive:active{
    -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.2), 0 0 0 rgba(16, 22, 26, 0), 0 1px 1px rgba(16, 22, 26, 0.4);
            box-shadow:0 0 0 1px rgba(16, 22, 26, 0.2), 0 0 0 rgba(16, 22, 26, 0), 0 1px 1px rgba(16, 22, 26, 0.4); }

.bp3-collapse{
  height:0;
  overflow-y:hidden;
  -webkit-transition:height 200ms cubic-bezier(0.4, 1, 0.75, 0.9);
  transition:height 200ms cubic-bezier(0.4, 1, 0.75, 0.9); }
  .bp3-collapse .bp3-collapse-body{
    -webkit-transition:-webkit-transform 200ms cubic-bezier(0.4, 1, 0.75, 0.9);
    transition:-webkit-transform 200ms cubic-bezier(0.4, 1, 0.75, 0.9);
    transition:transform 200ms cubic-bezier(0.4, 1, 0.75, 0.9);
    transition:transform 200ms cubic-bezier(0.4, 1, 0.75, 0.9), -webkit-transform 200ms cubic-bezier(0.4, 1, 0.75, 0.9); }
    .bp3-collapse .bp3-collapse-body[aria-hidden="true"]{
      display:none; }

.bp3-context-menu .bp3-popover-target{
  display:block; }

.bp3-context-menu-popover-target{
  position:fixed; }

.bp3-divider{
  border-bottom:1px solid rgba(16, 22, 26, 0.15);
  border-right:1px solid rgba(16, 22, 26, 0.15);
  margin:5px; }
  .bp3-dark .bp3-divider{
    border-color:rgba(16, 22, 26, 0.4); }
.bp3-dialog-container{
  opacity:1;
  -webkit-transform:scale(1);
          transform:scale(1);
  -webkit-box-align:center;
      -ms-flex-align:center;
          align-items:center;
  display:-webkit-box;
  display:-ms-flexbox;
  display:flex;
  -webkit-box-pack:center;
      -ms-flex-pack:center;
          justify-content:center;
  min-height:100%;
  pointer-events:none;
  -webkit-user-select:none;
     -moz-user-select:none;
      -ms-user-select:none;
          user-select:none;
  width:100%; }
  .bp3-dialog-container.bp3-overlay-enter > .bp3-dialog, .bp3-dialog-container.bp3-overlay-appear > .bp3-dialog{
    opacity:0;
    -webkit-transform:scale(0.5);
            transform:scale(0.5); }
  .bp3-dialog-container.bp3-overlay-enter-active > .bp3-dialog, .bp3-dialog-container.bp3-overlay-appear-active > .bp3-dialog{
    opacity:1;
    -webkit-transform:scale(1);
            transform:scale(1);
    -webkit-transition-delay:0;
            transition-delay:0;
    -webkit-transition-duration:300ms;
            transition-duration:300ms;
    -webkit-transition-property:opacity, -webkit-transform;
    transition-property:opacity, -webkit-transform;
    transition-property:opacity, transform;
    transition-property:opacity, transform, -webkit-transform;
    -webkit-transition-timing-function:cubic-bezier(0.54, 1.12, 0.38, 1.11);
            transition-timing-function:cubic-bezier(0.54, 1.12, 0.38, 1.11); }
  .bp3-dialog-container.bp3-overlay-exit > .bp3-dialog{
    opacity:1;
    -webkit-transform:scale(1);
            transform:scale(1); }
  .bp3-dialog-container.bp3-overlay-exit-active > .bp3-dialog{
    opacity:0;
    -webkit-transform:scale(0.5);
            transform:scale(0.5);
    -webkit-transition-delay:0;
            transition-delay:0;
    -webkit-transition-duration:300ms;
            transition-duration:300ms;
    -webkit-transition-property:opacity, -webkit-transform;
    transition-property:opacity, -webkit-transform;
    transition-property:opacity, transform;
    transition-property:opacity, transform, -webkit-transform;
    -webkit-transition-timing-function:cubic-bezier(0.54, 1.12, 0.38, 1.11);
            transition-timing-function:cubic-bezier(0.54, 1.12, 0.38, 1.11); }

.bp3-dialog{
  background:#ebf1f5;
  border-radius:6px;
  -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.1), 0 4px 8px rgba(16, 22, 26, 0.2), 0 18px 46px 6px rgba(16, 22, 26, 0.2);
          box-shadow:0 0 0 1px rgba(16, 22, 26, 0.1), 0 4px 8px rgba(16, 22, 26, 0.2), 0 18px 46px 6px rgba(16, 22, 26, 0.2);
  display:-webkit-box;
  display:-ms-flexbox;
  display:flex;
  -webkit-box-orient:vertical;
  -webkit-box-direction:normal;
      -ms-flex-direction:column;
          flex-direction:column;
  margin:30px 0;
  padding-bottom:20px;
  pointer-events:all;
  -webkit-user-select:text;
     -moz-user-select:text;
      -ms-user-select:text;
          user-select:text;
  width:500px; }
  .bp3-dialog:focus{
    outline:0; }
  .bp3-dialog.bp3-dark,
  .bp3-dark .bp3-dialog{
    background:#293742;
    -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.2), 0 4px 8px rgba(16, 22, 26, 0.4), 0 18px 46px 6px rgba(16, 22, 26, 0.4);
            box-shadow:0 0 0 1px rgba(16, 22, 26, 0.2), 0 4px 8px rgba(16, 22, 26, 0.4), 0 18px 46px 6px rgba(16, 22, 26, 0.4);
    color:#f5f8fa; }

.bp3-dialog-header{
  -webkit-box-align:center;
      -ms-flex-align:center;
          align-items:center;
  background:#ffffff;
  border-radius:6px 6px 0 0;
  -webkit-box-shadow:0 1px 0 rgba(16, 22, 26, 0.15);
          box-shadow:0 1px 0 rgba(16, 22, 26, 0.15);
  display:-webkit-box;
  display:-ms-flexbox;
  display:flex;
  -webkit-box-flex:0;
      -ms-flex:0 0 auto;
          flex:0 0 auto;
  min-height:40px;
  padding-left:20px;
  padding-right:5px;
  z-index:30; }
  .bp3-dialog-header .bp3-icon-large,
  .bp3-dialog-header .bp3-icon{
    color:#5c7080;
    -webkit-box-flex:0;
        -ms-flex:0 0 auto;
            flex:0 0 auto;
    margin-right:10px; }
  .bp3-dialog-header .bp3-heading{
    overflow:hidden;
    text-overflow:ellipsis;
    white-space:nowrap;
    word-wrap:normal;
    -webkit-box-flex:1;
        -ms-flex:1 1 auto;
            flex:1 1 auto;
    line-height:inherit;
    margin:0; }
    .bp3-dialog-header .bp3-heading:last-child{
      margin-right:20px; }
  .bp3-dark .bp3-dialog-header{
    background:#30404d;
    -webkit-box-shadow:0 1px 0 rgba(16, 22, 26, 0.4);
            box-shadow:0 1px 0 rgba(16, 22, 26, 0.4); }
    .bp3-dark .bp3-dialog-header .bp3-icon-large,
    .bp3-dark .bp3-dialog-header .bp3-icon{
      color:#a7b6c2; }

.bp3-dialog-body{
  -webkit-box-flex:1;
      -ms-flex:1 1 auto;
          flex:1 1 auto;
  line-height:18px;
  margin:20px; }

.bp3-dialog-footer{
  -webkit-box-flex:0;
      -ms-flex:0 0 auto;
          flex:0 0 auto;
  margin:0 20px; }

.bp3-dialog-footer-actions{
  display:-webkit-box;
  display:-ms-flexbox;
  display:flex;
  -webkit-box-pack:end;
      -ms-flex-pack:end;
          justify-content:flex-end; }
  .bp3-dialog-footer-actions .bp3-button{
    margin-left:10px; }
.bp3-multistep-dialog-panels{
  display:-webkit-box;
  display:-ms-flexbox;
  display:flex; }

.bp3-multistep-dialog-left-panel{
  display:-webkit-box;
  display:-ms-flexbox;
  display:flex;
  -webkit-box-flex:1;
      -ms-flex:1;
          flex:1;
  -webkit-box-orient:vertical;
  -webkit-box-direction:normal;
      -ms-flex-direction:column;
          flex-direction:column; }
  .bp3-dark .bp3-multistep-dialog-left-panel{
    background:#202b33; }

.bp3-multistep-dialog-right-panel{
  background-color:#f5f8fa;
  border-left:1px solid rgba(16, 22, 26, 0.15);
  border-radius:0 0 6px 0;
  -webkit-box-flex:3;
      -ms-flex:3;
          flex:3;
  min-width:0; }
  .bp3-dark .bp3-multistep-dialog-right-panel{
    background-color:#293742;
    border-left:1px solid rgba(16, 22, 26, 0.4); }

.bp3-multistep-dialog-footer{
  background-color:#ffffff;
  border-radius:0 0 6px 0;
  border-top:1px solid rgba(16, 22, 26, 0.15);
  padding:10px; }
  .bp3-dark .bp3-multistep-dialog-footer{
    background:#30404d;
    border-top:1px solid rgba(16, 22, 26, 0.4); }

.bp3-dialog-step-container{
  background-color:#f5f8fa;
  border-bottom:1px solid rgba(16, 22, 26, 0.15); }
  .bp3-dark .bp3-dialog-step-container{
    background:#293742;
    border-bottom:1px solid rgba(16, 22, 26, 0.4); }
  .bp3-dialog-step-container.bp3-dialog-step-viewed{
    background-color:#ffffff; }
    .bp3-dark .bp3-dialog-step-container.bp3-dialog-step-viewed{
      background:#30404d; }

.bp3-dialog-step{
  -webkit-box-align:center;
      -ms-flex-align:center;
          align-items:center;
  background-color:#f5f8fa;
  border-radius:6px;
  cursor:not-allowed;
  display:-webkit-box;
  display:-ms-flexbox;
  display:flex;
  margin:4px;
  padding:6px 14px; }
  .bp3-dark .bp3-dialog-step{
    background:#293742; }
  .bp3-dialog-step-viewed .bp3-dialog-step{
    background-color:#ffffff;
    cursor:pointer; }
    .bp3-dark .bp3-dialog-step-viewed .bp3-dialog-step{
      background:#30404d; }
  .bp3-dialog-step:hover{
    background-color:#f5f8fa; }
    .bp3-dark .bp3-dialog-step:hover{
      background:#293742; }

.bp3-dialog-step-icon{
  -webkit-box-align:center;
      -ms-flex-align:center;
          align-items:center;
  background-color:rgba(92, 112, 128, 0.6);
  border-radius:50%;
  color:#ffffff;
  display:-webkit-box;
  display:-ms-flexbox;
  display:flex;
  height:25px;
  -webkit-box-pack:center;
      -ms-flex-pack:center;
          justify-content:center;
  width:25px; }
  .bp3-dark .bp3-dialog-step-icon{
    background-color:rgba(167, 182, 194, 0.6); }
  .bp3-active.bp3-dialog-step-viewed .bp3-dialog-step-icon{
    background-color:#2b95d6; }
  .bp3-dialog-step-viewed .bp3-dialog-step-icon{
    background-color:#8a9ba8; }

.bp3-dialog-step-title{
  color:rgba(92, 112, 128, 0.6);
  -webkit-box-flex:1;
      -ms-flex:1;
          flex:1;
  padding-left:10px; }
  .bp3-dark .bp3-dialog-step-title{
    color:rgba(167, 182, 194, 0.6); }
  .bp3-active.bp3-dialog-step-viewed .bp3-dialog-step-title{
    color:#2b95d6; }
  .bp3-dialog-step-viewed:not(.bp3-active) .bp3-dialog-step-title{
    color:#182026; }
    .bp3-dark .bp3-dialog-step-viewed:not(.bp3-active) .bp3-dialog-step-title{
      color:#f5f8fa; }
.bp3-drawer{
  background:#ffffff;
  -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.1), 0 4px 8px rgba(16, 22, 26, 0.2), 0 18px 46px 6px rgba(16, 22, 26, 0.2);
          box-shadow:0 0 0 1px rgba(16, 22, 26, 0.1), 0 4px 8px rgba(16, 22, 26, 0.2), 0 18px 46px 6px rgba(16, 22, 26, 0.2);
  display:-webkit-box;
  display:-ms-flexbox;
  display:flex;
  -webkit-box-orient:vertical;
  -webkit-box-direction:normal;
      -ms-flex-direction:column;
          flex-direction:column;
  margin:0;
  padding:0; }
  .bp3-drawer:focus{
    outline:0; }
  .bp3-drawer.bp3-position-top{
    height:50%;
    left:0;
    right:0;
    top:0; }
    .bp3-drawer.bp3-position-top.bp3-overlay-enter, .bp3-drawer.bp3-position-top.bp3-overlay-appear{
      -webkit-transform:translateY(-100%);
              transform:translateY(-100%); }
    .bp3-drawer.bp3-position-top.bp3-overlay-enter-active, .bp3-drawer.bp3-position-top.bp3-overlay-appear-active{
      -webkit-transform:translateY(0);
              transform:translateY(0);
      -webkit-transition-delay:0;
              transition-delay:0;
      -webkit-transition-duration:200ms;
              transition-duration:200ms;
      -webkit-transition-property:-webkit-transform;
      transition-property:-webkit-transform;
      transition-property:transform;
      transition-property:transform, -webkit-transform;
      -webkit-transition-timing-function:cubic-bezier(0.4, 1, 0.75, 0.9);
              transition-timing-function:cubic-bezier(0.4, 1, 0.75, 0.9); }
    .bp3-drawer.bp3-position-top.bp3-overlay-exit{
      -webkit-transform:translateY(0);
              transform:translateY(0); }
    .bp3-drawer.bp3-position-top.bp3-overlay-exit-active{
      -webkit-transform:translateY(-100%);
              transform:translateY(-100%);
      -webkit-transition-delay:0;
              transition-delay:0;
      -webkit-transition-duration:100ms;
              transition-duration:100ms;
      -webkit-transition-property:-webkit-transform;
      transition-property:-webkit-transform;
      transition-property:transform;
      transition-property:transform, -webkit-transform;
      -webkit-transition-timing-function:cubic-bezier(0.4, 1, 0.75, 0.9);
              transition-timing-function:cubic-bezier(0.4, 1, 0.75, 0.9); }
  .bp3-drawer.bp3-position-bottom{
    bottom:0;
    height:50%;
    left:0;
    right:0; }
    .bp3-drawer.bp3-position-bottom.bp3-overlay-enter, .bp3-drawer.bp3-position-bottom.bp3-overlay-appear{
      -webkit-transform:translateY(100%);
              transform:translateY(100%); }
    .bp3-drawer.bp3-position-bottom.bp3-overlay-enter-active, .bp3-drawer.bp3-position-bottom.bp3-overlay-appear-active{
      -webkit-transform:translateY(0);
              transform:translateY(0);
      -webkit-transition-delay:0;
              transition-delay:0;
      -webkit-transition-duration:200ms;
              transition-duration:200ms;
      -webkit-transition-property:-webkit-transform;
      transition-property:-webkit-transform;
      transition-property:transform;
      transition-property:transform, -webkit-transform;
      -webkit-transition-timing-function:cubic-bezier(0.4, 1, 0.75, 0.9);
              transition-timing-function:cubic-bezier(0.4, 1, 0.75, 0.9); }
    .bp3-drawer.bp3-position-bottom.bp3-overlay-exit{
      -webkit-transform:translateY(0);
              transform:translateY(0); }
    .bp3-drawer.bp3-position-bottom.bp3-overlay-exit-active{
      -webkit-transform:translateY(100%);
              transform:translateY(100%);
      -webkit-transition-delay:0;
              transition-delay:0;
      -webkit-transition-duration:100ms;
              transition-duration:100ms;
      -webkit-transition-property:-webkit-transform;
      transition-property:-webkit-transform;
      transition-property:transform;
      transition-property:transform, -webkit-transform;
      -webkit-transition-timing-function:cubic-bezier(0.4, 1, 0.75, 0.9);
              transition-timing-function:cubic-bezier(0.4, 1, 0.75, 0.9); }
  .bp3-drawer.bp3-position-left{
    bottom:0;
    left:0;
    top:0;
    width:50%; }
    .bp3-drawer.bp3-position-left.bp3-overlay-enter, .bp3-drawer.bp3-position-left.bp3-overlay-appear{
      -webkit-transform:translateX(-100%);
              transform:translateX(-100%); }
    .bp3-drawer.bp3-position-left.bp3-overlay-enter-active, .bp3-drawer.bp3-position-left.bp3-overlay-appear-active{
      -webkit-transform:translateX(0);
              transform:translateX(0);
      -webkit-transition-delay:0;
              transition-delay:0;
      -webkit-transition-duration:200ms;
              transition-duration:200ms;
      -webkit-transition-property:-webkit-transform;
      transition-property:-webkit-transform;
      transition-property:transform;
      transition-property:transform, -webkit-transform;
      -webkit-transition-timing-function:cubic-bezier(0.4, 1, 0.75, 0.9);
              transition-timing-function:cubic-bezier(0.4, 1, 0.75, 0.9); }
    .bp3-drawer.bp3-position-left.bp3-overlay-exit{
      -webkit-transform:translateX(0);
              transform:translateX(0); }
    .bp3-drawer.bp3-position-left.bp3-overlay-exit-active{
      -webkit-transform:translateX(-100%);
              transform:translateX(-100%);
      -webkit-transition-delay:0;
              transition-delay:0;
      -webkit-transition-duration:100ms;
              transition-duration:100ms;
      -webkit-transition-property:-webkit-transform;
      transition-property:-webkit-transform;
      transition-property:transform;
      transition-property:transform, -webkit-transform;
      -webkit-transition-timing-function:cubic-bezier(0.4, 1, 0.75, 0.9);
              transition-timing-function:cubic-bezier(0.4, 1, 0.75, 0.9); }
  .bp3-drawer.bp3-position-right{
    bottom:0;
    right:0;
    top:0;
    width:50%; }
    .bp3-drawer.bp3-position-right.bp3-overlay-enter, .bp3-drawer.bp3-position-right.bp3-overlay-appear{
      -webkit-transform:translateX(100%);
              transform:translateX(100%); }
    .bp3-drawer.bp3-position-right.bp3-overlay-enter-active, .bp3-drawer.bp3-position-right.bp3-overlay-appear-active{
      -webkit-transform:translateX(0);
              transform:translateX(0);
      -webkit-transition-delay:0;
              transition-delay:0;
      -webkit-transition-duration:200ms;
              transition-duration:200ms;
      -webkit-transition-property:-webkit-transform;
      transition-property:-webkit-transform;
      transition-property:transform;
      transition-property:transform, -webkit-transform;
      -webkit-transition-timing-function:cubic-bezier(0.4, 1, 0.75, 0.9);
              transition-timing-function:cubic-bezier(0.4, 1, 0.75, 0.9); }
    .bp3-drawer.bp3-position-right.bp3-overlay-exit{
      -webkit-transform:translateX(0);
              transform:translateX(0); }
    .bp3-drawer.bp3-position-right.bp3-overlay-exit-active{
      -webkit-transform:translateX(100%);
              transform:translateX(100%);
      -webkit-transition-delay:0;
              transition-delay:0;
      -webkit-transition-duration:100ms;
              transition-duration:100ms;
      -webkit-transition-property:-webkit-transform;
      transition-property:-webkit-transform;
      transition-property:transform;
      transition-property:transform, -webkit-transform;
      -webkit-transition-timing-function:cubic-bezier(0.4, 1, 0.75, 0.9);
              transition-timing-function:cubic-bezier(0.4, 1, 0.75, 0.9); }
  .bp3-drawer:not(.bp3-position-top):not(.bp3-position-bottom):not(.bp3-position-left):not(
  .bp3-position-right):not(.bp3-vertical){
    bottom:0;
    right:0;
    top:0;
    width:50%; }
    .bp3-drawer:not(.bp3-position-top):not(.bp3-position-bottom):not(.bp3-position-left):not(
    .bp3-position-right):not(.bp3-vertical).bp3-overlay-enter, .bp3-drawer:not(.bp3-position-top):not(.bp3-position-bottom):not(.bp3-position-left):not(
    .bp3-position-right):not(.bp3-vertical).bp3-overlay-appear{
      -webkit-transform:translateX(100%);
              transform:translateX(100%); }
    .bp3-drawer:not(.bp3-position-top):not(.bp3-position-bottom):not(.bp3-position-left):not(
    .bp3-position-right):not(.bp3-vertical).bp3-overlay-enter-active, .bp3-drawer:not(.bp3-position-top):not(.bp3-position-bottom):not(.bp3-position-left):not(
    .bp3-position-right):not(.bp3-vertical).bp3-overlay-appear-active{
      -webkit-transform:translateX(0);
              transform:translateX(0);
      -webkit-transition-delay:0;
              transition-delay:0;
      -webkit-transition-duration:200ms;
              transition-duration:200ms;
      -webkit-transition-property:-webkit-transform;
      transition-property:-webkit-transform;
      transition-property:transform;
      transition-property:transform, -webkit-transform;
      -webkit-transition-timing-function:cubic-bezier(0.4, 1, 0.75, 0.9);
              transition-timing-function:cubic-bezier(0.4, 1, 0.75, 0.9); }
    .bp3-drawer:not(.bp3-position-top):not(.bp3-position-bottom):not(.bp3-position-left):not(
    .bp3-position-right):not(.bp3-vertical).bp3-overlay-exit{
      -webkit-transform:translateX(0);
              transform:translateX(0); }
    .bp3-drawer:not(.bp3-position-top):not(.bp3-position-bottom):not(.bp3-position-left):not(
    .bp3-position-right):not(.bp3-vertical).bp3-overlay-exit-active{
      -webkit-transform:translateX(100%);
              transform:translateX(100%);
      -webkit-transition-delay:0;
              transition-delay:0;
      -webkit-transition-duration:100ms;
              transition-duration:100ms;
      -webkit-transition-property:-webkit-transform;
      transition-property:-webkit-transform;
      transition-property:transform;
      transition-property:transform, -webkit-transform;
      -webkit-transition-timing-function:cubic-bezier(0.4, 1, 0.75, 0.9);
              transition-timing-function:cubic-bezier(0.4, 1, 0.75, 0.9); }
  .bp3-drawer:not(.bp3-position-top):not(.bp3-position-bottom):not(.bp3-position-left):not(
  .bp3-position-right).bp3-vertical{
    bottom:0;
    height:50%;
    left:0;
    right:0; }
    .bp3-drawer:not(.bp3-position-top):not(.bp3-position-bottom):not(.bp3-position-left):not(
    .bp3-position-right).bp3-vertical.bp3-overlay-enter, .bp3-drawer:not(.bp3-position-top):not(.bp3-position-bottom):not(.bp3-position-left):not(
    .bp3-position-right).bp3-vertical.bp3-overlay-appear{
      -webkit-transform:translateY(100%);
              transform:translateY(100%); }
    .bp3-drawer:not(.bp3-position-top):not(.bp3-position-bottom):not(.bp3-position-left):not(
    .bp3-position-right).bp3-vertical.bp3-overlay-enter-active, .bp3-drawer:not(.bp3-position-top):not(.bp3-position-bottom):not(.bp3-position-left):not(
    .bp3-position-right).bp3-vertical.bp3-overlay-appear-active{
      -webkit-transform:translateY(0);
              transform:translateY(0);
      -webkit-transition-delay:0;
              transition-delay:0;
      -webkit-transition-duration:200ms;
              transition-duration:200ms;
      -webkit-transition-property:-webkit-transform;
      transition-property:-webkit-transform;
      transition-property:transform;
      transition-property:transform, -webkit-transform;
      -webkit-transition-timing-function:cubic-bezier(0.4, 1, 0.75, 0.9);
              transition-timing-function:cubic-bezier(0.4, 1, 0.75, 0.9); }
    .bp3-drawer:not(.bp3-position-top):not(.bp3-position-bottom):not(.bp3-position-left):not(
    .bp3-position-right).bp3-vertical.bp3-overlay-exit{
      -webkit-transform:translateY(0);
              transform:translateY(0); }
    .bp3-drawer:not(.bp3-position-top):not(.bp3-position-bottom):not(.bp3-position-left):not(
    .bp3-position-right).bp3-vertical.bp3-overlay-exit-active{
      -webkit-transform:translateY(100%);
              transform:translateY(100%);
      -webkit-transition-delay:0;
              transition-delay:0;
      -webkit-transition-duration:100ms;
              transition-duration:100ms;
      -webkit-transition-property:-webkit-transform;
      transition-property:-webkit-transform;
      transition-property:transform;
      transition-property:transform, -webkit-transform;
      -webkit-transition-timing-function:cubic-bezier(0.4, 1, 0.75, 0.9);
              transition-timing-function:cubic-bezier(0.4, 1, 0.75, 0.9); }
  .bp3-drawer.bp3-dark,
  .bp3-dark .bp3-drawer{
    background:#30404d;
    -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.2), 0 4px 8px rgba(16, 22, 26, 0.4), 0 18px 46px 6px rgba(16, 22, 26, 0.4);
            box-shadow:0 0 0 1px rgba(16, 22, 26, 0.2), 0 4px 8px rgba(16, 22, 26, 0.4), 0 18px 46px 6px rgba(16, 22, 26, 0.4);
    color:#f5f8fa; }

.bp3-drawer-header{
  -webkit-box-align:center;
      -ms-flex-align:center;
          align-items:center;
  border-radius:0;
  -webkit-box-shadow:0 1px 0 rgba(16, 22, 26, 0.15);
          box-shadow:0 1px 0 rgba(16, 22, 26, 0.15);
  display:-webkit-box;
  display:-ms-flexbox;
  display:flex;
  -webkit-box-flex:0;
      -ms-flex:0 0 auto;
          flex:0 0 auto;
  min-height:40px;
  padding:5px;
  padding-left:20px;
  position:relative; }
  .bp3-drawer-header .bp3-icon-large,
  .bp3-drawer-header .bp3-icon{
    color:#5c7080;
    -webkit-box-flex:0;
        -ms-flex:0 0 auto;
            flex:0 0 auto;
    margin-right:10px; }
  .bp3-drawer-header .bp3-heading{
    overflow:hidden;
    text-overflow:ellipsis;
    white-space:nowrap;
    word-wrap:normal;
    -webkit-box-flex:1;
        -ms-flex:1 1 auto;
            flex:1 1 auto;
    line-height:inherit;
    margin:0; }
    .bp3-drawer-header .bp3-heading:last-child{
      margin-right:20px; }
  .bp3-dark .bp3-drawer-header{
    -webkit-box-shadow:0 1px 0 rgba(16, 22, 26, 0.4);
            box-shadow:0 1px 0 rgba(16, 22, 26, 0.4); }
    .bp3-dark .bp3-drawer-header .bp3-icon-large,
    .bp3-dark .bp3-drawer-header .bp3-icon{
      color:#a7b6c2; }

.bp3-drawer-body{
  -webkit-box-flex:1;
      -ms-flex:1 1 auto;
          flex:1 1 auto;
  line-height:18px;
  overflow:auto; }

.bp3-drawer-footer{
  -webkit-box-shadow:inset 0 1px 0 rgba(16, 22, 26, 0.15);
          box-shadow:inset 0 1px 0 rgba(16, 22, 26, 0.15);
  -webkit-box-flex:0;
      -ms-flex:0 0 auto;
          flex:0 0 auto;
  padding:10px 20px;
  position:relative; }
  .bp3-dark .bp3-drawer-footer{
    -webkit-box-shadow:inset 0 1px 0 rgba(16, 22, 26, 0.4);
            box-shadow:inset 0 1px 0 rgba(16, 22, 26, 0.4); }
.bp3-editable-text{
  cursor:text;
  display:inline-block;
  max-width:100%;
  position:relative;
  vertical-align:top;
  white-space:nowrap; }
  .bp3-editable-text::before{
    bottom:-3px;
    left:-3px;
    position:absolute;
    right:-3px;
    top:-3px;
    border-radius:3px;
    content:"";
    -webkit-transition:background-color 100ms cubic-bezier(0.4, 1, 0.75, 0.9), -webkit-box-shadow 100ms cubic-bezier(0.4, 1, 0.75, 0.9);
    transition:background-color 100ms cubic-bezier(0.4, 1, 0.75, 0.9), -webkit-box-shadow 100ms cubic-bezier(0.4, 1, 0.75, 0.9);
    transition:background-color 100ms cubic-bezier(0.4, 1, 0.75, 0.9), box-shadow 100ms cubic-bezier(0.4, 1, 0.75, 0.9);
    transition:background-color 100ms cubic-bezier(0.4, 1, 0.75, 0.9), box-shadow 100ms cubic-bezier(0.4, 1, 0.75, 0.9), -webkit-box-shadow 100ms cubic-bezier(0.4, 1, 0.75, 0.9); }
  .bp3-editable-text:hover::before{
    -webkit-box-shadow:0 0 0 0 rgba(19, 124, 189, 0), 0 0 0 0 rgba(19, 124, 189, 0), inset 0 0 0 1px rgba(16, 22, 26, 0.15);
            box-shadow:0 0 0 0 rgba(19, 124, 189, 0), 0 0 0 0 rgba(19, 124, 189, 0), inset 0 0 0 1px rgba(16, 22, 26, 0.15); }
  .bp3-editable-text.bp3-editable-text-editing::before{
    background-color:#ffffff;
    -webkit-box-shadow:0 0 0 1px #137cbd, 0 0 0 3px rgba(19, 124, 189, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.2);
            box-shadow:0 0 0 1px #137cbd, 0 0 0 3px rgba(19, 124, 189, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.2); }
  .bp3-editable-text.bp3-disabled::before{
    -webkit-box-shadow:none;
            box-shadow:none; }
  .bp3-editable-text.bp3-intent-primary .bp3-editable-text-input,
  .bp3-editable-text.bp3-intent-primary .bp3-editable-text-content{
    color:#137cbd; }
  .bp3-editable-text.bp3-intent-primary:hover::before{
    -webkit-box-shadow:0 0 0 0 rgba(19, 124, 189, 0), 0 0 0 0 rgba(19, 124, 189, 0), inset 0 0 0 1px rgba(19, 124, 189, 0.4);
            box-shadow:0 0 0 0 rgba(19, 124, 189, 0), 0 0 0 0 rgba(19, 124, 189, 0), inset 0 0 0 1px rgba(19, 124, 189, 0.4); }
  .bp3-editable-text.bp3-intent-primary.bp3-editable-text-editing::before{
    -webkit-box-shadow:0 0 0 1px #137cbd, 0 0 0 3px rgba(19, 124, 189, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.2);
            box-shadow:0 0 0 1px #137cbd, 0 0 0 3px rgba(19, 124, 189, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.2); }
  .bp3-editable-text.bp3-intent-success .bp3-editable-text-input,
  .bp3-editable-text.bp3-intent-success .bp3-editable-text-content{
    color:#0f9960; }
  .bp3-editable-text.bp3-intent-success:hover::before{
    -webkit-box-shadow:0 0 0 0 rgba(15, 153, 96, 0), 0 0 0 0 rgba(15, 153, 96, 0), inset 0 0 0 1px rgba(15, 153, 96, 0.4);
            box-shadow:0 0 0 0 rgba(15, 153, 96, 0), 0 0 0 0 rgba(15, 153, 96, 0), inset 0 0 0 1px rgba(15, 153, 96, 0.4); }
  .bp3-editable-text.bp3-intent-success.bp3-editable-text-editing::before{
    -webkit-box-shadow:0 0 0 1px #0f9960, 0 0 0 3px rgba(15, 153, 96, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.2);
            box-shadow:0 0 0 1px #0f9960, 0 0 0 3px rgba(15, 153, 96, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.2); }
  .bp3-editable-text.bp3-intent-warning .bp3-editable-text-input,
  .bp3-editable-text.bp3-intent-warning .bp3-editable-text-content{
    color:#d9822b; }
  .bp3-editable-text.bp3-intent-warning:hover::before{
    -webkit-box-shadow:0 0 0 0 rgba(217, 130, 43, 0), 0 0 0 0 rgba(217, 130, 43, 0), inset 0 0 0 1px rgba(217, 130, 43, 0.4);
            box-shadow:0 0 0 0 rgba(217, 130, 43, 0), 0 0 0 0 rgba(217, 130, 43, 0), inset 0 0 0 1px rgba(217, 130, 43, 0.4); }
  .bp3-editable-text.bp3-intent-warning.bp3-editable-text-editing::before{
    -webkit-box-shadow:0 0 0 1px #d9822b, 0 0 0 3px rgba(217, 130, 43, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.2);
            box-shadow:0 0 0 1px #d9822b, 0 0 0 3px rgba(217, 130, 43, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.2); }
  .bp3-editable-text.bp3-intent-danger .bp3-editable-text-input,
  .bp3-editable-text.bp3-intent-danger .bp3-editable-text-content{
    color:#db3737; }
  .bp3-editable-text.bp3-intent-danger:hover::before{
    -webkit-box-shadow:0 0 0 0 rgba(219, 55, 55, 0), 0 0 0 0 rgba(219, 55, 55, 0), inset 0 0 0 1px rgba(219, 55, 55, 0.4);
            box-shadow:0 0 0 0 rgba(219, 55, 55, 0), 0 0 0 0 rgba(219, 55, 55, 0), inset 0 0 0 1px rgba(219, 55, 55, 0.4); }
  .bp3-editable-text.bp3-intent-danger.bp3-editable-text-editing::before{
    -webkit-box-shadow:0 0 0 1px #db3737, 0 0 0 3px rgba(219, 55, 55, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.2);
            box-shadow:0 0 0 1px #db3737, 0 0 0 3px rgba(219, 55, 55, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.2); }
  .bp3-dark .bp3-editable-text:hover::before{
    -webkit-box-shadow:0 0 0 0 rgba(19, 124, 189, 0), 0 0 0 0 rgba(19, 124, 189, 0), inset 0 0 0 1px rgba(255, 255, 255, 0.15);
            box-shadow:0 0 0 0 rgba(19, 124, 189, 0), 0 0 0 0 rgba(19, 124, 189, 0), inset 0 0 0 1px rgba(255, 255, 255, 0.15); }
  .bp3-dark .bp3-editable-text.bp3-editable-text-editing::before{
    background-color:rgba(16, 22, 26, 0.3);
    -webkit-box-shadow:0 0 0 1px #137cbd, 0 0 0 3px rgba(19, 124, 189, 0.3), inset 0 0 0 1px rgba(16, 22, 26, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.4);
            box-shadow:0 0 0 1px #137cbd, 0 0 0 3px rgba(19, 124, 189, 0.3), inset 0 0 0 1px rgba(16, 22, 26, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.4); }
  .bp3-dark .bp3-editable-text.bp3-disabled::before{
    -webkit-box-shadow:none;
            box-shadow:none; }
  .bp3-dark .bp3-editable-text.bp3-intent-primary .bp3-editable-text-content{
    color:#48aff0; }
  .bp3-dark .bp3-editable-text.bp3-intent-primary:hover::before{
    -webkit-box-shadow:0 0 0 0 rgba(72, 175, 240, 0), 0 0 0 0 rgba(72, 175, 240, 0), inset 0 0 0 1px rgba(72, 175, 240, 0.4);
            box-shadow:0 0 0 0 rgba(72, 175, 240, 0), 0 0 0 0 rgba(72, 175, 240, 0), inset 0 0 0 1px rgba(72, 175, 240, 0.4); }
  .bp3-dark .bp3-editable-text.bp3-intent-primary.bp3-editable-text-editing::before{
    -webkit-box-shadow:0 0 0 1px #48aff0, 0 0 0 3px rgba(72, 175, 240, 0.3), inset 0 0 0 1px rgba(16, 22, 26, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.4);
            box-shadow:0 0 0 1px #48aff0, 0 0 0 3px rgba(72, 175, 240, 0.3), inset 0 0 0 1px rgba(16, 22, 26, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.4); }
  .bp3-dark .bp3-editable-text.bp3-intent-success .bp3-editable-text-content{
    color:#3dcc91; }
  .bp3-dark .bp3-editable-text.bp3-intent-success:hover::before{
    -webkit-box-shadow:0 0 0 0 rgba(61, 204, 145, 0), 0 0 0 0 rgba(61, 204, 145, 0), inset 0 0 0 1px rgba(61, 204, 145, 0.4);
            box-shadow:0 0 0 0 rgba(61, 204, 145, 0), 0 0 0 0 rgba(61, 204, 145, 0), inset 0 0 0 1px rgba(61, 204, 145, 0.4); }
  .bp3-dark .bp3-editable-text.bp3-intent-success.bp3-editable-text-editing::before{
    -webkit-box-shadow:0 0 0 1px #3dcc91, 0 0 0 3px rgba(61, 204, 145, 0.3), inset 0 0 0 1px rgba(16, 22, 26, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.4);
            box-shadow:0 0 0 1px #3dcc91, 0 0 0 3px rgba(61, 204, 145, 0.3), inset 0 0 0 1px rgba(16, 22, 26, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.4); }
  .bp3-dark .bp3-editable-text.bp3-intent-warning .bp3-editable-text-content{
    color:#ffb366; }
  .bp3-dark .bp3-editable-text.bp3-intent-warning:hover::before{
    -webkit-box-shadow:0 0 0 0 rgba(255, 179, 102, 0), 0 0 0 0 rgba(255, 179, 102, 0), inset 0 0 0 1px rgba(255, 179, 102, 0.4);
            box-shadow:0 0 0 0 rgba(255, 179, 102, 0), 0 0 0 0 rgba(255, 179, 102, 0), inset 0 0 0 1px rgba(255, 179, 102, 0.4); }
  .bp3-dark .bp3-editable-text.bp3-intent-warning.bp3-editable-text-editing::before{
    -webkit-box-shadow:0 0 0 1px #ffb366, 0 0 0 3px rgba(255, 179, 102, 0.3), inset 0 0 0 1px rgba(16, 22, 26, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.4);
            box-shadow:0 0 0 1px #ffb366, 0 0 0 3px rgba(255, 179, 102, 0.3), inset 0 0 0 1px rgba(16, 22, 26, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.4); }
  .bp3-dark .bp3-editable-text.bp3-intent-danger .bp3-editable-text-content{
    color:#ff7373; }
  .bp3-dark .bp3-editable-text.bp3-intent-danger:hover::before{
    -webkit-box-shadow:0 0 0 0 rgba(255, 115, 115, 0), 0 0 0 0 rgba(255, 115, 115, 0), inset 0 0 0 1px rgba(255, 115, 115, 0.4);
            box-shadow:0 0 0 0 rgba(255, 115, 115, 0), 0 0 0 0 rgba(255, 115, 115, 0), inset 0 0 0 1px rgba(255, 115, 115, 0.4); }
  .bp3-dark .bp3-editable-text.bp3-intent-danger.bp3-editable-text-editing::before{
    -webkit-box-shadow:0 0 0 1px #ff7373, 0 0 0 3px rgba(255, 115, 115, 0.3), inset 0 0 0 1px rgba(16, 22, 26, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.4);
            box-shadow:0 0 0 1px #ff7373, 0 0 0 3px rgba(255, 115, 115, 0.3), inset 0 0 0 1px rgba(16, 22, 26, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.4); }

.bp3-editable-text-input,
.bp3-editable-text-content{
  color:inherit;
  display:inherit;
  font:inherit;
  letter-spacing:inherit;
  max-width:inherit;
  min-width:inherit;
  position:relative;
  resize:none;
  text-transform:inherit;
  vertical-align:top; }

.bp3-editable-text-input{
  background:none;
  border:none;
  -webkit-box-shadow:none;
          box-shadow:none;
  padding:0;
  white-space:pre-wrap;
  width:100%; }
  .bp3-editable-text-input::-webkit-input-placeholder{
    color:rgba(92, 112, 128, 0.6);
    opacity:1; }
  .bp3-editable-text-input::-moz-placeholder{
    color:rgba(92, 112, 128, 0.6);
    opacity:1; }
  .bp3-editable-text-input:-ms-input-placeholder{
    color:rgba(92, 112, 128, 0.6);
    opacity:1; }
  .bp3-editable-text-input::-ms-input-placeholder{
    color:rgba(92, 112, 128, 0.6);
    opacity:1; }
  .bp3-editable-text-input::placeholder{
    color:rgba(92, 112, 128, 0.6);
    opacity:1; }
  .bp3-editable-text-input:focus{
    outline:none; }
  .bp3-editable-text-input::-ms-clear{
    display:none; }

.bp3-editable-text-content{
  overflow:hidden;
  padding-right:2px;
  text-overflow:ellipsis;
  white-space:pre; }
  .bp3-editable-text-editing > .bp3-editable-text-content{
    left:0;
    position:absolute;
    visibility:hidden; }
  .bp3-editable-text-placeholder > .bp3-editable-text-content{
    color:rgba(92, 112, 128, 0.6); }
    .bp3-dark .bp3-editable-text-placeholder > .bp3-editable-text-content{
      color:rgba(167, 182, 194, 0.6); }

.bp3-editable-text.bp3-multiline{
  display:block; }
  .bp3-editable-text.bp3-multiline .bp3-editable-text-content{
    overflow:auto;
    white-space:pre-wrap;
    word-wrap:break-word; }
.bp3-divider{
  border-bottom:1px solid rgba(16, 22, 26, 0.15);
  border-right:1px solid rgba(16, 22, 26, 0.15);
  margin:5px; }
  .bp3-dark .bp3-divider{
    border-color:rgba(16, 22, 26, 0.4); }
.bp3-control-group{
  -webkit-transform:translateZ(0);
          transform:translateZ(0);
  display:-webkit-box;
  display:-ms-flexbox;
  display:flex;
  -webkit-box-orient:horizontal;
  -webkit-box-direction:normal;
      -ms-flex-direction:row;
          flex-direction:row;
  -webkit-box-align:stretch;
      -ms-flex-align:stretch;
          align-items:stretch; }
  .bp3-control-group > *{
    -webkit-box-flex:0;
        -ms-flex-positive:0;
            flex-grow:0;
    -ms-flex-negative:0;
        flex-shrink:0; }
  .bp3-control-group > .bp3-fill{
    -webkit-box-flex:1;
        -ms-flex-positive:1;
            flex-grow:1;
    -ms-flex-negative:1;
        flex-shrink:1; }
  .bp3-control-group .bp3-button,
  .bp3-control-group .bp3-html-select,
  .bp3-control-group .bp3-input,
  .bp3-control-group .bp3-select{
    position:relative; }
  .bp3-control-group .bp3-input{
    border-radius:inherit;
    z-index:2; }
    .bp3-control-group .bp3-input:focus{
      border-radius:3px;
      z-index:14; }
    .bp3-control-group .bp3-input[class*="bp3-intent"]{
      z-index:13; }
      .bp3-control-group .bp3-input[class*="bp3-intent"]:focus{
        z-index:15; }
    .bp3-control-group .bp3-input[readonly], .bp3-control-group .bp3-input:disabled, .bp3-control-group .bp3-input.bp3-disabled{
      z-index:1; }
  .bp3-control-group .bp3-input-group[class*="bp3-intent"] .bp3-input{
    z-index:13; }
    .bp3-control-group .bp3-input-group[class*="bp3-intent"] .bp3-input:focus{
      z-index:15; }
  .bp3-control-group .bp3-button,
  .bp3-control-group .bp3-html-select select,
  .bp3-control-group .bp3-select select{
    -webkit-transform:translateZ(0);
            transform:translateZ(0);
    border-radius:inherit;
    z-index:4; }
    .bp3-control-group .bp3-button:focus,
    .bp3-control-group .bp3-html-select select:focus,
    .bp3-control-group .bp3-select select:focus{
      z-index:5; }
    .bp3-control-group .bp3-button:hover,
    .bp3-control-group .bp3-html-select select:hover,
    .bp3-control-group .bp3-select select:hover{
      z-index:6; }
    .bp3-control-group .bp3-button:active,
    .bp3-control-group .bp3-html-select select:active,
    .bp3-control-group .bp3-select select:active{
      z-index:7; }
    .bp3-control-group .bp3-button[readonly], .bp3-control-group .bp3-button:disabled, .bp3-control-group .bp3-button.bp3-disabled,
    .bp3-control-group .bp3-html-select select[readonly],
    .bp3-control-group .bp3-html-select select:disabled,
    .bp3-control-group .bp3-html-select select.bp3-disabled,
    .bp3-control-group .bp3-select select[readonly],
    .bp3-control-group .bp3-select select:disabled,
    .bp3-control-group .bp3-select select.bp3-disabled{
      z-index:3; }
    .bp3-control-group .bp3-button[class*="bp3-intent"],
    .bp3-control-group .bp3-html-select select[class*="bp3-intent"],
    .bp3-control-group .bp3-select select[class*="bp3-intent"]{
      z-index:9; }
      .bp3-control-group .bp3-button[class*="bp3-intent"]:focus,
      .bp3-control-group .bp3-html-select select[class*="bp3-intent"]:focus,
      .bp3-control-group .bp3-select select[class*="bp3-intent"]:focus{
        z-index:10; }
      .bp3-control-group .bp3-button[class*="bp3-intent"]:hover,
      .bp3-control-group .bp3-html-select select[class*="bp3-intent"]:hover,
      .bp3-control-group .bp3-select select[class*="bp3-intent"]:hover{
        z-index:11; }
      .bp3-control-group .bp3-button[class*="bp3-intent"]:active,
      .bp3-control-group .bp3-html-select select[class*="bp3-intent"]:active,
      .bp3-control-group .bp3-select select[class*="bp3-intent"]:active{
        z-index:12; }
      .bp3-control-group .bp3-button[class*="bp3-intent"][readonly], .bp3-control-group .bp3-button[class*="bp3-intent"]:disabled, .bp3-control-group .bp3-button[class*="bp3-intent"].bp3-disabled,
      .bp3-control-group .bp3-html-select select[class*="bp3-intent"][readonly],
      .bp3-control-group .bp3-html-select select[class*="bp3-intent"]:disabled,
      .bp3-control-group .bp3-html-select select[class*="bp3-intent"].bp3-disabled,
      .bp3-control-group .bp3-select select[class*="bp3-intent"][readonly],
      .bp3-control-group .bp3-select select[class*="bp3-intent"]:disabled,
      .bp3-control-group .bp3-select select[class*="bp3-intent"].bp3-disabled{
        z-index:8; }
  .bp3-control-group .bp3-input-group > .bp3-icon,
  .bp3-control-group .bp3-input-group > .bp3-button,
  .bp3-control-group .bp3-input-group > .bp3-input-left-container,
  .bp3-control-group .bp3-input-group > .bp3-input-action{
    z-index:16; }
  .bp3-control-group .bp3-select::after,
  .bp3-control-group .bp3-html-select::after,
  .bp3-control-group .bp3-select > .bp3-icon,
  .bp3-control-group .bp3-html-select > .bp3-icon{
    z-index:17; }
  .bp3-control-group .bp3-select:focus-within{
    z-index:5; }
  .bp3-control-group:not(.bp3-vertical) > *:not(.bp3-divider){
    margin-right:-1px; }
  .bp3-control-group:not(.bp3-vertical) > .bp3-divider:not(:first-child){
    margin-left:6px; }
  .bp3-dark .bp3-control-group:not(.bp3-vertical) > *:not(.bp3-divider){
    margin-right:0; }
  .bp3-dark .bp3-control-group:not(.bp3-vertical) > .bp3-button + .bp3-button{
    margin-left:1px; }
  .bp3-control-group .bp3-popover-wrapper,
  .bp3-control-group .bp3-popover-target{
    border-radius:inherit; }
  .bp3-control-group > :first-child{
    border-radius:3px 0 0 3px; }
  .bp3-control-group > :last-child{
    border-radius:0 3px 3px 0;
    margin-right:0; }
  .bp3-control-group > :only-child{
    border-radius:3px;
    margin-right:0; }
  .bp3-control-group .bp3-input-group .bp3-button{
    border-radius:3px; }
  .bp3-control-group .bp3-numeric-input:not(:first-child) .bp3-input-group{
    border-bottom-left-radius:0;
    border-top-left-radius:0; }
  .bp3-control-group.bp3-fill{
    width:100%; }
  .bp3-control-group > .bp3-fill{
    -webkit-box-flex:1;
        -ms-flex:1 1 auto;
            flex:1 1 auto; }
  .bp3-control-group.bp3-fill > *:not(.bp3-fixed){
    -webkit-box-flex:1;
        -ms-flex:1 1 auto;
            flex:1 1 auto; }
  .bp3-control-group.bp3-vertical{
    -webkit-box-orient:vertical;
    -webkit-box-direction:normal;
        -ms-flex-direction:column;
            flex-direction:column; }
    .bp3-control-group.bp3-vertical > *{
      margin-top:-1px; }
    .bp3-control-group.bp3-vertical > :first-child{
      border-radius:3px 3px 0 0;
      margin-top:0; }
    .bp3-control-group.bp3-vertical > :last-child{
      border-radius:0 0 3px 3px; }
.bp3-control{
  cursor:pointer;
  display:block;
  margin-bottom:10px;
  position:relative;
  text-transform:none; }
  .bp3-control input:checked ~ .bp3-control-indicator{
    background-color:#137cbd;
    background-image:-webkit-gradient(linear, left top, left bottom, from(rgba(255, 255, 255, 0.1)), to(rgba(255, 255, 255, 0)));
    background-image:linear-gradient(to bottom, rgba(255, 255, 255, 0.1), rgba(255, 255, 255, 0));
    -webkit-box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.4), inset 0 -1px 0 rgba(16, 22, 26, 0.2);
            box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.4), inset 0 -1px 0 rgba(16, 22, 26, 0.2);
    color:#ffffff; }
  .bp3-control:hover input:checked ~ .bp3-control-indicator{
    background-color:#106ba3;
    -webkit-box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.4), inset 0 -1px 0 rgba(16, 22, 26, 0.2);
            box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.4), inset 0 -1px 0 rgba(16, 22, 26, 0.2); }
  .bp3-control input:not(:disabled):active:checked ~ .bp3-control-indicator{
    background:#0e5a8a;
    -webkit-box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.4), inset 0 1px 2px rgba(16, 22, 26, 0.2);
            box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.4), inset 0 1px 2px rgba(16, 22, 26, 0.2); }
  .bp3-control input:disabled:checked ~ .bp3-control-indicator{
    background:rgba(19, 124, 189, 0.5);
    -webkit-box-shadow:none;
            box-shadow:none; }
  .bp3-dark .bp3-control input:checked ~ .bp3-control-indicator{
    -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.4);
            box-shadow:0 0 0 1px rgba(16, 22, 26, 0.4); }
  .bp3-dark .bp3-control:hover input:checked ~ .bp3-control-indicator{
    background-color:#106ba3;
    -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.4);
            box-shadow:0 0 0 1px rgba(16, 22, 26, 0.4); }
  .bp3-dark .bp3-control input:not(:disabled):active:checked ~ .bp3-control-indicator{
    background-color:#0e5a8a;
    -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.4), inset 0 1px 2px rgba(16, 22, 26, 0.2);
            box-shadow:0 0 0 1px rgba(16, 22, 26, 0.4), inset 0 1px 2px rgba(16, 22, 26, 0.2); }
  .bp3-dark .bp3-control input:disabled:checked ~ .bp3-control-indicator{
    background:rgba(14, 90, 138, 0.5);
    -webkit-box-shadow:none;
            box-shadow:none; }
  .bp3-control:not(.bp3-align-right){
    padding-left:26px; }
    .bp3-control:not(.bp3-align-right) .bp3-control-indicator{
      margin-left:-26px; }
  .bp3-control.bp3-align-right{
    padding-right:26px; }
    .bp3-control.bp3-align-right .bp3-control-indicator{
      margin-right:-26px; }
  .bp3-control.bp3-disabled{
    color:rgba(92, 112, 128, 0.6);
    cursor:not-allowed; }
  .bp3-control.bp3-inline{
    display:inline-block;
    margin-right:20px; }
  .bp3-control input{
    left:0;
    opacity:0;
    position:absolute;
    top:0;
    z-index:-1; }
  .bp3-control .bp3-control-indicator{
    background-clip:padding-box;
    background-color:#f5f8fa;
    background-image:-webkit-gradient(linear, left top, left bottom, from(rgba(255, 255, 255, 0.8)), to(rgba(255, 255, 255, 0)));
    background-image:linear-gradient(to bottom, rgba(255, 255, 255, 0.8), rgba(255, 255, 255, 0));
    border:none;
    -webkit-box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.2), inset 0 -1px 0 rgba(16, 22, 26, 0.1);
            box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.2), inset 0 -1px 0 rgba(16, 22, 26, 0.1);
    cursor:pointer;
    display:inline-block;
    font-size:16px;
    height:1em;
    margin-right:10px;
    margin-top:-3px;
    position:relative;
    -webkit-user-select:none;
       -moz-user-select:none;
        -ms-user-select:none;
            user-select:none;
    vertical-align:middle;
    width:1em; }
    .bp3-control .bp3-control-indicator::before{
      content:"";
      display:block;
      height:1em;
      width:1em; }
  .bp3-control:hover .bp3-control-indicator{
    background-color:#ebf1f5; }
  .bp3-control input:not(:disabled):active ~ .bp3-control-indicator{
    background:#d8e1e8;
    -webkit-box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.2), inset 0 1px 2px rgba(16, 22, 26, 0.2);
            box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.2), inset 0 1px 2px rgba(16, 22, 26, 0.2); }
  .bp3-control input:disabled ~ .bp3-control-indicator{
    background:rgba(206, 217, 224, 0.5);
    -webkit-box-shadow:none;
            box-shadow:none;
    cursor:not-allowed; }
  .bp3-control input:focus ~ .bp3-control-indicator{
    outline:rgba(19, 124, 189, 0.6) auto 2px;
    outline-offset:2px;
    -moz-outline-radius:6px; }
  .bp3-control.bp3-align-right .bp3-control-indicator{
    float:right;
    margin-left:10px;
    margin-top:1px; }
  .bp3-control.bp3-large{
    font-size:16px; }
    .bp3-control.bp3-large:not(.bp3-align-right){
      padding-left:30px; }
      .bp3-control.bp3-large:not(.bp3-align-right) .bp3-control-indicator{
        margin-left:-30px; }
    .bp3-control.bp3-large.bp3-align-right{
      padding-right:30px; }
      .bp3-control.bp3-large.bp3-align-right .bp3-control-indicator{
        margin-right:-30px; }
    .bp3-control.bp3-large .bp3-control-indicator{
      font-size:20px; }
    .bp3-control.bp3-large.bp3-align-right .bp3-control-indicator{
      margin-top:0; }
  .bp3-control.bp3-checkbox input:indeterminate ~ .bp3-control-indicator{
    background-color:#137cbd;
    background-image:-webkit-gradient(linear, left top, left bottom, from(rgba(255, 255, 255, 0.1)), to(rgba(255, 255, 255, 0)));
    background-image:linear-gradient(to bottom, rgba(255, 255, 255, 0.1), rgba(255, 255, 255, 0));
    -webkit-box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.4), inset 0 -1px 0 rgba(16, 22, 26, 0.2);
            box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.4), inset 0 -1px 0 rgba(16, 22, 26, 0.2);
    color:#ffffff; }
  .bp3-control.bp3-checkbox:hover input:indeterminate ~ .bp3-control-indicator{
    background-color:#106ba3;
    -webkit-box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.4), inset 0 -1px 0 rgba(16, 22, 26, 0.2);
            box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.4), inset 0 -1px 0 rgba(16, 22, 26, 0.2); }
  .bp3-control.bp3-checkbox input:not(:disabled):active:indeterminate ~ .bp3-control-indicator{
    background:#0e5a8a;
    -webkit-box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.4), inset 0 1px 2px rgba(16, 22, 26, 0.2);
            box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.4), inset 0 1px 2px rgba(16, 22, 26, 0.2); }
  .bp3-control.bp3-checkbox input:disabled:indeterminate ~ .bp3-control-indicator{
    background:rgba(19, 124, 189, 0.5);
    -webkit-box-shadow:none;
            box-shadow:none; }
  .bp3-dark .bp3-control.bp3-checkbox input:indeterminate ~ .bp3-control-indicator{
    -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.4);
            box-shadow:0 0 0 1px rgba(16, 22, 26, 0.4); }
  .bp3-dark .bp3-control.bp3-checkbox:hover input:indeterminate ~ .bp3-control-indicator{
    background-color:#106ba3;
    -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.4);
            box-shadow:0 0 0 1px rgba(16, 22, 26, 0.4); }
  .bp3-dark .bp3-control.bp3-checkbox input:not(:disabled):active:indeterminate ~ .bp3-control-indicator{
    background-color:#0e5a8a;
    -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.4), inset 0 1px 2px rgba(16, 22, 26, 0.2);
            box-shadow:0 0 0 1px rgba(16, 22, 26, 0.4), inset 0 1px 2px rgba(16, 22, 26, 0.2); }
  .bp3-dark .bp3-control.bp3-checkbox input:disabled:indeterminate ~ .bp3-control-indicator{
    background:rgba(14, 90, 138, 0.5);
    -webkit-box-shadow:none;
            box-shadow:none; }
  .bp3-control.bp3-checkbox .bp3-control-indicator{
    border-radius:3px; }
  .bp3-control.bp3-checkbox input:checked ~ .bp3-control-indicator::before{
    background-image:url("data:image/svg+xml,%3csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16'%3e%3cpath fill-rule='evenodd' clip-rule='evenodd' d='M12 5c-.28 0-.53.11-.71.29L7 9.59l-2.29-2.3a1.003 1.003 0 00-1.42 1.42l3 3c.18.18.43.29.71.29s.53-.11.71-.29l5-5A1.003 1.003 0 0012 5z' fill='white'/%3e%3c/svg%3e"); }
  .bp3-control.bp3-checkbox input:indeterminate ~ .bp3-control-indicator::before{
    background-image:url("data:image/svg+xml,%3csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16'%3e%3cpath fill-rule='evenodd' clip-rule='evenodd' d='M11 7H5c-.55 0-1 .45-1 1s.45 1 1 1h6c.55 0 1-.45 1-1s-.45-1-1-1z' fill='white'/%3e%3c/svg%3e"); }
  .bp3-control.bp3-radio .bp3-control-indicator{
    border-radius:50%; }
  .bp3-control.bp3-radio input:checked ~ .bp3-control-indicator::before{
    background-image:radial-gradient(#ffffff, #ffffff 28%, transparent 32%); }
  .bp3-control.bp3-radio input:checked:disabled ~ .bp3-control-indicator::before{
    opacity:0.5; }
  .bp3-control.bp3-radio input:focus ~ .bp3-control-indicator{
    -moz-outline-radius:16px; }
  .bp3-control.bp3-switch input ~ .bp3-control-indicator{
    background:rgba(167, 182, 194, 0.5); }
  .bp3-control.bp3-switch:hover input ~ .bp3-control-indicator{
    background:rgba(115, 134, 148, 0.5); }
  .bp3-control.bp3-switch input:not(:disabled):active ~ .bp3-control-indicator{
    background:rgba(92, 112, 128, 0.5); }
  .bp3-control.bp3-switch input:disabled ~ .bp3-control-indicator{
    background:rgba(206, 217, 224, 0.5); }
    .bp3-control.bp3-switch input:disabled ~ .bp3-control-indicator::before{
      background:rgba(255, 255, 255, 0.8); }
  .bp3-control.bp3-switch input:checked ~ .bp3-control-indicator{
    background:#137cbd; }
  .bp3-control.bp3-switch:hover input:checked ~ .bp3-control-indicator{
    background:#106ba3; }
  .bp3-control.bp3-switch input:checked:not(:disabled):active ~ .bp3-control-indicator{
    background:#0e5a8a; }
  .bp3-control.bp3-switch input:checked:disabled ~ .bp3-control-indicator{
    background:rgba(19, 124, 189, 0.5); }
    .bp3-control.bp3-switch input:checked:disabled ~ .bp3-control-indicator::before{
      background:rgba(255, 255, 255, 0.8); }
  .bp3-control.bp3-switch:not(.bp3-align-right){
    padding-left:38px; }
    .bp3-control.bp3-switch:not(.bp3-align-right) .bp3-control-indicator{
      margin-left:-38px; }
  .bp3-control.bp3-switch.bp3-align-right{
    padding-right:38px; }
    .bp3-control.bp3-switch.bp3-align-right .bp3-control-indicator{
      margin-right:-38px; }
  .bp3-control.bp3-switch .bp3-control-indicator{
    border:none;
    border-radius:1.75em;
    -webkit-box-shadow:none !important;
            box-shadow:none !important;
    min-width:1.75em;
    -webkit-transition:background-color 100ms cubic-bezier(0.4, 1, 0.75, 0.9);
    transition:background-color 100ms cubic-bezier(0.4, 1, 0.75, 0.9);
    width:auto; }
    .bp3-control.bp3-switch .bp3-control-indicator::before{
      background:#ffffff;
      border-radius:50%;
      -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.2), 0 1px 1px rgba(16, 22, 26, 0.2);
              box-shadow:0 0 0 1px rgba(16, 22, 26, 0.2), 0 1px 1px rgba(16, 22, 26, 0.2);
      height:calc(1em - 4px);
      left:0;
      margin:2px;
      position:absolute;
      -webkit-transition:left 100ms cubic-bezier(0.4, 1, 0.75, 0.9);
      transition:left 100ms cubic-bezier(0.4, 1, 0.75, 0.9);
      width:calc(1em - 4px); }
  .bp3-control.bp3-switch input:checked ~ .bp3-control-indicator::before{
    left:calc(100% - 1em); }
  .bp3-control.bp3-switch.bp3-large:not(.bp3-align-right){
    padding-left:45px; }
    .bp3-control.bp3-switch.bp3-large:not(.bp3-align-right) .bp3-control-indicator{
      margin-left:-45px; }
  .bp3-control.bp3-switch.bp3-large.bp3-align-right{
    padding-right:45px; }
    .bp3-control.bp3-switch.bp3-large.bp3-align-right .bp3-control-indicator{
      margin-right:-45px; }
  .bp3-dark .bp3-control.bp3-switch input ~ .bp3-control-indicator{
    background:rgba(16, 22, 26, 0.5); }
  .bp3-dark .bp3-control.bp3-switch:hover input ~ .bp3-control-indicator{
    background:rgba(16, 22, 26, 0.7); }
  .bp3-dark .bp3-control.bp3-switch input:not(:disabled):active ~ .bp3-control-indicator{
    background:rgba(16, 22, 26, 0.9); }
  .bp3-dark .bp3-control.bp3-switch input:disabled ~ .bp3-control-indicator{
    background:rgba(57, 75, 89, 0.5); }
    .bp3-dark .bp3-control.bp3-switch input:disabled ~ .bp3-control-indicator::before{
      background:rgba(16, 22, 26, 0.4); }
  .bp3-dark .bp3-control.bp3-switch input:checked ~ .bp3-control-indicator{
    background:#137cbd; }
  .bp3-dark .bp3-control.bp3-switch:hover input:checked ~ .bp3-control-indicator{
    background:#106ba3; }
  .bp3-dark .bp3-control.bp3-switch input:checked:not(:disabled):active ~ .bp3-control-indicator{
    background:#0e5a8a; }
  .bp3-dark .bp3-control.bp3-switch input:checked:disabled ~ .bp3-control-indicator{
    background:rgba(14, 90, 138, 0.5); }
    .bp3-dark .bp3-control.bp3-switch input:checked:disabled ~ .bp3-control-indicator::before{
      background:rgba(16, 22, 26, 0.4); }
  .bp3-dark .bp3-control.bp3-switch .bp3-control-indicator::before{
    background:#394b59;
    -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.4);
            box-shadow:0 0 0 1px rgba(16, 22, 26, 0.4); }
  .bp3-dark .bp3-control.bp3-switch input:checked ~ .bp3-control-indicator::before{
    -webkit-box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.4);
            box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.4); }
  .bp3-control.bp3-switch .bp3-switch-inner-text{
    font-size:0.7em;
    text-align:center; }
  .bp3-control.bp3-switch .bp3-control-indicator-child:first-child{
    line-height:0;
    margin-left:0.5em;
    margin-right:1.2em;
    visibility:hidden; }
  .bp3-control.bp3-switch .bp3-control-indicator-child:last-child{
    line-height:1em;
    margin-left:1.2em;
    margin-right:0.5em;
    visibility:visible; }
  .bp3-control.bp3-switch input:checked ~ .bp3-control-indicator .bp3-control-indicator-child:first-child{
    line-height:1em;
    visibility:visible; }
  .bp3-control.bp3-switch input:checked ~ .bp3-control-indicator .bp3-control-indicator-child:last-child{
    line-height:0;
    visibility:hidden; }
  .bp3-dark .bp3-control{
    color:#f5f8fa; }
    .bp3-dark .bp3-control.bp3-disabled{
      color:rgba(167, 182, 194, 0.6); }
    .bp3-dark .bp3-control .bp3-control-indicator{
      background-color:#394b59;
      background-image:-webkit-gradient(linear, left top, left bottom, from(rgba(255, 255, 255, 0.05)), to(rgba(255, 255, 255, 0)));
      background-image:linear-gradient(to bottom, rgba(255, 255, 255, 0.05), rgba(255, 255, 255, 0));
      -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.4);
              box-shadow:0 0 0 1px rgba(16, 22, 26, 0.4); }
    .bp3-dark .bp3-control:hover .bp3-control-indicator{
      background-color:#30404d; }
    .bp3-dark .bp3-control input:not(:disabled):active ~ .bp3-control-indicator{
      background:#202b33;
      -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.6), inset 0 1px 2px rgba(16, 22, 26, 0.2);
              box-shadow:0 0 0 1px rgba(16, 22, 26, 0.6), inset 0 1px 2px rgba(16, 22, 26, 0.2); }
    .bp3-dark .bp3-control input:disabled ~ .bp3-control-indicator{
      background:rgba(57, 75, 89, 0.5);
      -webkit-box-shadow:none;
              box-shadow:none;
      cursor:not-allowed; }
    .bp3-dark .bp3-control.bp3-checkbox input:disabled:checked ~ .bp3-control-indicator, .bp3-dark .bp3-control.bp3-checkbox input:disabled:indeterminate ~ .bp3-control-indicator{
      color:rgba(167, 182, 194, 0.6); }
.bp3-file-input{
  cursor:pointer;
  display:inline-block;
  height:30px;
  position:relative; }
  .bp3-file-input input{
    margin:0;
    min-width:200px;
    opacity:0; }
    .bp3-file-input input:disabled + .bp3-file-upload-input,
    .bp3-file-input input.bp3-disabled + .bp3-file-upload-input{
      background:rgba(206, 217, 224, 0.5);
      -webkit-box-shadow:none;
              box-shadow:none;
      color:rgba(92, 112, 128, 0.6);
      cursor:not-allowed;
      resize:none; }
      .bp3-file-input input:disabled + .bp3-file-upload-input::after,
      .bp3-file-input input.bp3-disabled + .bp3-file-upload-input::after{
        background-color:rgba(206, 217, 224, 0.5);
        background-image:none;
        -webkit-box-shadow:none;
                box-shadow:none;
        color:rgba(92, 112, 128, 0.6);
        cursor:not-allowed;
        outline:none; }
        .bp3-file-input input:disabled + .bp3-file-upload-input::after.bp3-active, .bp3-file-input input:disabled + .bp3-file-upload-input::after.bp3-active:hover,
        .bp3-file-input input.bp3-disabled + .bp3-file-upload-input::after.bp3-active,
        .bp3-file-input input.bp3-disabled + .bp3-file-upload-input::after.bp3-active:hover{
          background:rgba(206, 217, 224, 0.7); }
      .bp3-dark .bp3-file-input input:disabled + .bp3-file-upload-input, .bp3-dark
      .bp3-file-input input.bp3-disabled + .bp3-file-upload-input{
        background:rgba(57, 75, 89, 0.5);
        -webkit-box-shadow:none;
                box-shadow:none;
        color:rgba(167, 182, 194, 0.6); }
        .bp3-dark .bp3-file-input input:disabled + .bp3-file-upload-input::after, .bp3-dark
        .bp3-file-input input.bp3-disabled + .bp3-file-upload-input::after{
          background-color:rgba(57, 75, 89, 0.5);
          background-image:none;
          -webkit-box-shadow:none;
                  box-shadow:none;
          color:rgba(167, 182, 194, 0.6); }
          .bp3-dark .bp3-file-input input:disabled + .bp3-file-upload-input::after.bp3-active, .bp3-dark
          .bp3-file-input input.bp3-disabled + .bp3-file-upload-input::after.bp3-active{
            background:rgba(57, 75, 89, 0.7); }
  .bp3-file-input.bp3-file-input-has-selection .bp3-file-upload-input{
    color:#182026; }
  .bp3-dark .bp3-file-input.bp3-file-input-has-selection .bp3-file-upload-input{
    color:#f5f8fa; }
  .bp3-file-input.bp3-fill{
    width:100%; }
  .bp3-file-input.bp3-large,
  .bp3-large .bp3-file-input{
    height:40px; }
  .bp3-file-input .bp3-file-upload-input-custom-text::after{
    content:attr(bp3-button-text); }

.bp3-file-upload-input{
  -webkit-appearance:none;
     -moz-appearance:none;
          appearance:none;
  background:#ffffff;
  border:none;
  border-radius:3px;
  -webkit-box-shadow:0 0 0 0 rgba(19, 124, 189, 0), 0 0 0 0 rgba(19, 124, 189, 0), inset 0 0 0 1px rgba(16, 22, 26, 0.15), inset 0 1px 1px rgba(16, 22, 26, 0.2);
          box-shadow:0 0 0 0 rgba(19, 124, 189, 0), 0 0 0 0 rgba(19, 124, 189, 0), inset 0 0 0 1px rgba(16, 22, 26, 0.15), inset 0 1px 1px rgba(16, 22, 26, 0.2);
  color:#182026;
  font-size:14px;
  font-weight:400;
  height:30px;
  line-height:30px;
  outline:none;
  padding:0 10px;
  -webkit-transition:-webkit-box-shadow 100ms cubic-bezier(0.4, 1, 0.75, 0.9);
  transition:-webkit-box-shadow 100ms cubic-bezier(0.4, 1, 0.75, 0.9);
  transition:box-shadow 100ms cubic-bezier(0.4, 1, 0.75, 0.9);
  transition:box-shadow 100ms cubic-bezier(0.4, 1, 0.75, 0.9), -webkit-box-shadow 100ms cubic-bezier(0.4, 1, 0.75, 0.9);
  vertical-align:middle;
  overflow:hidden;
  text-overflow:ellipsis;
  white-space:nowrap;
  word-wrap:normal;
  color:rgba(92, 112, 128, 0.6);
  left:0;
  padding-right:80px;
  position:absolute;
  right:0;
  top:0;
  -webkit-user-select:none;
     -moz-user-select:none;
      -ms-user-select:none;
          user-select:none; }
  .bp3-file-upload-input::-webkit-input-placeholder{
    color:rgba(92, 112, 128, 0.6);
    opacity:1; }
  .bp3-file-upload-input::-moz-placeholder{
    color:rgba(92, 112, 128, 0.6);
    opacity:1; }
  .bp3-file-upload-input:-ms-input-placeholder{
    color:rgba(92, 112, 128, 0.6);
    opacity:1; }
  .bp3-file-upload-input::-ms-input-placeholder{
    color:rgba(92, 112, 128, 0.6);
    opacity:1; }
  .bp3-file-upload-input::placeholder{
    color:rgba(92, 112, 128, 0.6);
    opacity:1; }
  .bp3-file-upload-input:focus, .bp3-file-upload-input.bp3-active{
    -webkit-box-shadow:0 0 0 1px #137cbd, 0 0 0 3px rgba(19, 124, 189, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.2);
            box-shadow:0 0 0 1px #137cbd, 0 0 0 3px rgba(19, 124, 189, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.2); }
  .bp3-file-upload-input[type="search"], .bp3-file-upload-input.bp3-round{
    border-radius:30px;
    -webkit-box-sizing:border-box;
            box-sizing:border-box;
    padding-left:10px; }
  .bp3-file-upload-input[readonly]{
    -webkit-box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.15);
            box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.15); }
  .bp3-file-upload-input:disabled, .bp3-file-upload-input.bp3-disabled{
    background:rgba(206, 217, 224, 0.5);
    -webkit-box-shadow:none;
            box-shadow:none;
    color:rgba(92, 112, 128, 0.6);
    cursor:not-allowed;
    resize:none; }
  .bp3-file-upload-input::after{
    background-color:#f5f8fa;
    background-image:-webkit-gradient(linear, left top, left bottom, from(rgba(255, 255, 255, 0.8)), to(rgba(255, 255, 255, 0)));
    background-image:linear-gradient(to bottom, rgba(255, 255, 255, 0.8), rgba(255, 255, 255, 0));
    -webkit-box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.2), inset 0 -1px 0 rgba(16, 22, 26, 0.1);
            box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.2), inset 0 -1px 0 rgba(16, 22, 26, 0.1);
    color:#182026;
    min-height:24px;
    min-width:24px;
    overflow:hidden;
    text-overflow:ellipsis;
    white-space:nowrap;
    word-wrap:normal;
    border-radius:3px;
    content:"Browse";
    line-height:24px;
    margin:3px;
    position:absolute;
    right:0;
    text-align:center;
    top:0;
    width:70px; }
    .bp3-file-upload-input::after:hover{
      background-clip:padding-box;
      background-color:#ebf1f5;
      -webkit-box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.2), inset 0 -1px 0 rgba(16, 22, 26, 0.1);
              box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.2), inset 0 -1px 0 rgba(16, 22, 26, 0.1); }
    .bp3-file-upload-input::after:active, .bp3-file-upload-input::after.bp3-active{
      background-color:#d8e1e8;
      background-image:none;
      -webkit-box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.2), inset 0 1px 2px rgba(16, 22, 26, 0.2);
              box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.2), inset 0 1px 2px rgba(16, 22, 26, 0.2); }
    .bp3-file-upload-input::after:disabled, .bp3-file-upload-input::after.bp3-disabled{
      background-color:rgba(206, 217, 224, 0.5);
      background-image:none;
      -webkit-box-shadow:none;
              box-shadow:none;
      color:rgba(92, 112, 128, 0.6);
      cursor:not-allowed;
      outline:none; }
      .bp3-file-upload-input::after:disabled.bp3-active, .bp3-file-upload-input::after:disabled.bp3-active:hover, .bp3-file-upload-input::after.bp3-disabled.bp3-active, .bp3-file-upload-input::after.bp3-disabled.bp3-active:hover{
        background:rgba(206, 217, 224, 0.7); }
  .bp3-file-upload-input:hover::after{
    background-clip:padding-box;
    background-color:#ebf1f5;
    -webkit-box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.2), inset 0 -1px 0 rgba(16, 22, 26, 0.1);
            box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.2), inset 0 -1px 0 rgba(16, 22, 26, 0.1); }
  .bp3-file-upload-input:active::after{
    background-color:#d8e1e8;
    background-image:none;
    -webkit-box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.2), inset 0 1px 2px rgba(16, 22, 26, 0.2);
            box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.2), inset 0 1px 2px rgba(16, 22, 26, 0.2); }
  .bp3-large .bp3-file-upload-input{
    font-size:16px;
    height:40px;
    line-height:40px;
    padding-right:95px; }
    .bp3-large .bp3-file-upload-input[type="search"], .bp3-large .bp3-file-upload-input.bp3-round{
      padding:0 15px; }
    .bp3-large .bp3-file-upload-input::after{
      min-height:30px;
      min-width:30px;
      line-height:30px;
      margin:5px;
      width:85px; }
  .bp3-dark .bp3-file-upload-input{
    background:rgba(16, 22, 26, 0.3);
    -webkit-box-shadow:0 0 0 0 rgba(19, 124, 189, 0), 0 0 0 0 rgba(19, 124, 189, 0), 0 0 0 0 rgba(19, 124, 189, 0), inset 0 0 0 1px rgba(16, 22, 26, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.4);
            box-shadow:0 0 0 0 rgba(19, 124, 189, 0), 0 0 0 0 rgba(19, 124, 189, 0), 0 0 0 0 rgba(19, 124, 189, 0), inset 0 0 0 1px rgba(16, 22, 26, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.4);
    color:#f5f8fa;
    color:rgba(167, 182, 194, 0.6); }
    .bp3-dark .bp3-file-upload-input::-webkit-input-placeholder{
      color:rgba(167, 182, 194, 0.6); }
    .bp3-dark .bp3-file-upload-input::-moz-placeholder{
      color:rgba(167, 182, 194, 0.6); }
    .bp3-dark .bp3-file-upload-input:-ms-input-placeholder{
      color:rgba(167, 182, 194, 0.6); }
    .bp3-dark .bp3-file-upload-input::-ms-input-placeholder{
      color:rgba(167, 182, 194, 0.6); }
    .bp3-dark .bp3-file-upload-input::placeholder{
      color:rgba(167, 182, 194, 0.6); }
    .bp3-dark .bp3-file-upload-input:focus{
      -webkit-box-shadow:0 0 0 1px #137cbd, 0 0 0 1px #137cbd, 0 0 0 3px rgba(19, 124, 189, 0.3), inset 0 0 0 1px rgba(16, 22, 26, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.4);
              box-shadow:0 0 0 1px #137cbd, 0 0 0 1px #137cbd, 0 0 0 3px rgba(19, 124, 189, 0.3), inset 0 0 0 1px rgba(16, 22, 26, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.4); }
    .bp3-dark .bp3-file-upload-input[readonly]{
      -webkit-box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.4);
              box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.4); }
    .bp3-dark .bp3-file-upload-input:disabled, .bp3-dark .bp3-file-upload-input.bp3-disabled{
      background:rgba(57, 75, 89, 0.5);
      -webkit-box-shadow:none;
              box-shadow:none;
      color:rgba(167, 182, 194, 0.6); }
    .bp3-dark .bp3-file-upload-input::after{
      background-color:#394b59;
      background-image:-webkit-gradient(linear, left top, left bottom, from(rgba(255, 255, 255, 0.05)), to(rgba(255, 255, 255, 0)));
      background-image:linear-gradient(to bottom, rgba(255, 255, 255, 0.05), rgba(255, 255, 255, 0));
      -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.4);
              box-shadow:0 0 0 1px rgba(16, 22, 26, 0.4);
      color:#f5f8fa; }
      .bp3-dark .bp3-file-upload-input::after:hover, .bp3-dark .bp3-file-upload-input::after:active, .bp3-dark .bp3-file-upload-input::after.bp3-active{
        color:#f5f8fa; }
      .bp3-dark .bp3-file-upload-input::after:hover{
        background-color:#30404d;
        -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.4);
                box-shadow:0 0 0 1px rgba(16, 22, 26, 0.4); }
      .bp3-dark .bp3-file-upload-input::after:active, .bp3-dark .bp3-file-upload-input::after.bp3-active{
        background-color:#202b33;
        background-image:none;
        -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.6), inset 0 1px 2px rgba(16, 22, 26, 0.2);
                box-shadow:0 0 0 1px rgba(16, 22, 26, 0.6), inset 0 1px 2px rgba(16, 22, 26, 0.2); }
      .bp3-dark .bp3-file-upload-input::after:disabled, .bp3-dark .bp3-file-upload-input::after.bp3-disabled{
        background-color:rgba(57, 75, 89, 0.5);
        background-image:none;
        -webkit-box-shadow:none;
                box-shadow:none;
        color:rgba(167, 182, 194, 0.6); }
        .bp3-dark .bp3-file-upload-input::after:disabled.bp3-active, .bp3-dark .bp3-file-upload-input::after.bp3-disabled.bp3-active{
          background:rgba(57, 75, 89, 0.7); }
      .bp3-dark .bp3-file-upload-input::after .bp3-button-spinner .bp3-spinner-head{
        background:rgba(16, 22, 26, 0.5);
        stroke:#8a9ba8; }
    .bp3-dark .bp3-file-upload-input:hover::after{
      background-color:#30404d;
      -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.4);
              box-shadow:0 0 0 1px rgba(16, 22, 26, 0.4); }
    .bp3-dark .bp3-file-upload-input:active::after{
      background-color:#202b33;
      background-image:none;
      -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.6), inset 0 1px 2px rgba(16, 22, 26, 0.2);
              box-shadow:0 0 0 1px rgba(16, 22, 26, 0.6), inset 0 1px 2px rgba(16, 22, 26, 0.2); }
.bp3-file-upload-input::after{
  -webkit-box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.2), inset 0 -1px 0 rgba(16, 22, 26, 0.1);
          box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.2), inset 0 -1px 0 rgba(16, 22, 26, 0.1); }
.bp3-form-group{
  display:-webkit-box;
  display:-ms-flexbox;
  display:flex;
  -webkit-box-orient:vertical;
  -webkit-box-direction:normal;
      -ms-flex-direction:column;
          flex-direction:column;
  margin:0 0 15px; }
  .bp3-form-group label.bp3-label{
    margin-bottom:5px; }
  .bp3-form-group .bp3-control{
    margin-top:7px; }
  .bp3-form-group .bp3-form-helper-text{
    color:#5c7080;
    font-size:12px;
    margin-top:5px; }
  .bp3-form-group.bp3-intent-primary .bp3-form-helper-text{
    color:#106ba3; }
  .bp3-form-group.bp3-intent-success .bp3-form-helper-text{
    color:#0d8050; }
  .bp3-form-group.bp3-intent-warning .bp3-form-helper-text{
    color:#bf7326; }
  .bp3-form-group.bp3-intent-danger .bp3-form-helper-text{
    color:#c23030; }
  .bp3-form-group.bp3-inline{
    -webkit-box-align:start;
        -ms-flex-align:start;
            align-items:flex-start;
    -webkit-box-orient:horizontal;
    -webkit-box-direction:normal;
        -ms-flex-direction:row;
            flex-direction:row; }
    .bp3-form-group.bp3-inline.bp3-large label.bp3-label{
      line-height:40px;
      margin:0 10px 0 0; }
    .bp3-form-group.bp3-inline label.bp3-label{
      line-height:30px;
      margin:0 10px 0 0; }
  .bp3-form-group.bp3-disabled .bp3-label,
  .bp3-form-group.bp3-disabled .bp3-text-muted,
  .bp3-form-group.bp3-disabled .bp3-form-helper-text{
    color:rgba(92, 112, 128, 0.6) !important; }
  .bp3-dark .bp3-form-group.bp3-intent-primary .bp3-form-helper-text{
    color:#48aff0; }
  .bp3-dark .bp3-form-group.bp3-intent-success .bp3-form-helper-text{
    color:#3dcc91; }
  .bp3-dark .bp3-form-group.bp3-intent-warning .bp3-form-helper-text{
    color:#ffb366; }
  .bp3-dark .bp3-form-group.bp3-intent-danger .bp3-form-helper-text{
    color:#ff7373; }
  .bp3-dark .bp3-form-group .bp3-form-helper-text{
    color:#a7b6c2; }
  .bp3-dark .bp3-form-group.bp3-disabled .bp3-label,
  .bp3-dark .bp3-form-group.bp3-disabled .bp3-text-muted,
  .bp3-dark .bp3-form-group.bp3-disabled .bp3-form-helper-text{
    color:rgba(167, 182, 194, 0.6) !important; }
.bp3-input-group{
  display:block;
  position:relative; }
  .bp3-input-group .bp3-input{
    position:relative;
    width:100%; }
    .bp3-input-group .bp3-input:not(:first-child){
      padding-left:30px; }
    .bp3-input-group .bp3-input:not(:last-child){
      padding-right:30px; }
  .bp3-input-group .bp3-input-action,
  .bp3-input-group > .bp3-input-left-container,
  .bp3-input-group > .bp3-button,
  .bp3-input-group > .bp3-icon{
    position:absolute;
    top:0; }
    .bp3-input-group .bp3-input-action:first-child,
    .bp3-input-group > .bp3-input-left-container:first-child,
    .bp3-input-group > .bp3-button:first-child,
    .bp3-input-group > .bp3-icon:first-child{
      left:0; }
    .bp3-input-group .bp3-input-action:last-child,
    .bp3-input-group > .bp3-input-left-container:last-child,
    .bp3-input-group > .bp3-button:last-child,
    .bp3-input-group > .bp3-icon:last-child{
      right:0; }
  .bp3-input-group .bp3-button{
    min-height:24px;
    min-width:24px;
    margin:3px;
    padding:0 7px; }
    .bp3-input-group .bp3-button:empty{
      padding:0; }
  .bp3-input-group > .bp3-input-left-container,
  .bp3-input-group > .bp3-icon{
    z-index:1; }
  .bp3-input-group > .bp3-input-left-container > .bp3-icon,
  .bp3-input-group > .bp3-icon{
    color:#5c7080; }
    .bp3-input-group > .bp3-input-left-container > .bp3-icon:empty,
    .bp3-input-group > .bp3-icon:empty{
      font-family:"Icons16", sans-serif;
      font-size:16px;
      font-style:normal;
      font-weight:400;
      line-height:1;
      -moz-osx-font-smoothing:grayscale;
      -webkit-font-smoothing:antialiased; }
  .bp3-input-group > .bp3-input-left-container > .bp3-icon,
  .bp3-input-group > .bp3-icon,
  .bp3-input-group .bp3-input-action > .bp3-spinner{
    margin:7px; }
  .bp3-input-group .bp3-tag{
    margin:5px; }
  .bp3-input-group .bp3-input:not(:focus) + .bp3-button.bp3-minimal:not(:hover):not(:focus),
  .bp3-input-group .bp3-input:not(:focus) + .bp3-input-action .bp3-button.bp3-minimal:not(:hover):not(:focus){
    color:#5c7080; }
    .bp3-dark .bp3-input-group .bp3-input:not(:focus) + .bp3-button.bp3-minimal:not(:hover):not(:focus), .bp3-dark
    .bp3-input-group .bp3-input:not(:focus) + .bp3-input-action .bp3-button.bp3-minimal:not(:hover):not(:focus){
      color:#a7b6c2; }
    .bp3-input-group .bp3-input:not(:focus) + .bp3-button.bp3-minimal:not(:hover):not(:focus) .bp3-icon, .bp3-input-group .bp3-input:not(:focus) + .bp3-button.bp3-minimal:not(:hover):not(:focus) .bp3-icon-standard, .bp3-input-group .bp3-input:not(:focus) + .bp3-button.bp3-minimal:not(:hover):not(:focus) .bp3-icon-large,
    .bp3-input-group .bp3-input:not(:focus) + .bp3-input-action .bp3-button.bp3-minimal:not(:hover):not(:focus) .bp3-icon,
    .bp3-input-group .bp3-input:not(:focus) + .bp3-input-action .bp3-button.bp3-minimal:not(:hover):not(:focus) .bp3-icon-standard,
    .bp3-input-group .bp3-input:not(:focus) + .bp3-input-action .bp3-button.bp3-minimal:not(:hover):not(:focus) .bp3-icon-large{
      color:#5c7080; }
  .bp3-input-group .bp3-input:not(:focus) + .bp3-button.bp3-minimal:disabled,
  .bp3-input-group .bp3-input:not(:focus) + .bp3-input-action .bp3-button.bp3-minimal:disabled{
    color:rgba(92, 112, 128, 0.6) !important; }
    .bp3-input-group .bp3-input:not(:focus) + .bp3-button.bp3-minimal:disabled .bp3-icon, .bp3-input-group .bp3-input:not(:focus) + .bp3-button.bp3-minimal:disabled .bp3-icon-standard, .bp3-input-group .bp3-input:not(:focus) + .bp3-button.bp3-minimal:disabled .bp3-icon-large,
    .bp3-input-group .bp3-input:not(:focus) + .bp3-input-action .bp3-button.bp3-minimal:disabled .bp3-icon,
    .bp3-input-group .bp3-input:not(:focus) + .bp3-input-action .bp3-button.bp3-minimal:disabled .bp3-icon-standard,
    .bp3-input-group .bp3-input:not(:focus) + .bp3-input-action .bp3-button.bp3-minimal:disabled .bp3-icon-large{
      color:rgba(92, 112, 128, 0.6) !important; }
  .bp3-input-group.bp3-disabled{
    cursor:not-allowed; }
    .bp3-input-group.bp3-disabled .bp3-icon{
      color:rgba(92, 112, 128, 0.6); }
  .bp3-input-group.bp3-large .bp3-button{
    min-height:30px;
    min-width:30px;
    margin:5px; }
  .bp3-input-group.bp3-large > .bp3-input-left-container > .bp3-icon,
  .bp3-input-group.bp3-large > .bp3-icon,
  .bp3-input-group.bp3-large .bp3-input-action > .bp3-spinner{
    margin:12px; }
  .bp3-input-group.bp3-large .bp3-input{
    font-size:16px;
    height:40px;
    line-height:40px; }
    .bp3-input-group.bp3-large .bp3-input[type="search"], .bp3-input-group.bp3-large .bp3-input.bp3-round{
      padding:0 15px; }
    .bp3-input-group.bp3-large .bp3-input:not(:first-child){
      padding-left:40px; }
    .bp3-input-group.bp3-large .bp3-input:not(:last-child){
      padding-right:40px; }
  .bp3-input-group.bp3-small .bp3-button{
    min-height:20px;
    min-width:20px;
    margin:2px; }
  .bp3-input-group.bp3-small .bp3-tag{
    min-height:20px;
    min-width:20px;
    margin:2px; }
  .bp3-input-group.bp3-small > .bp3-input-left-container > .bp3-icon,
  .bp3-input-group.bp3-small > .bp3-icon,
  .bp3-input-group.bp3-small .bp3-input-action > .bp3-spinner{
    margin:4px; }
  .bp3-input-group.bp3-small .bp3-input{
    font-size:12px;
    height:24px;
    line-height:24px;
    padding-left:8px;
    padding-right:8px; }
    .bp3-input-group.bp3-small .bp3-input[type="search"], .bp3-input-group.bp3-small .bp3-input.bp3-round{
      padding:0 12px; }
    .bp3-input-group.bp3-small .bp3-input:not(:first-child){
      padding-left:24px; }
    .bp3-input-group.bp3-small .bp3-input:not(:last-child){
      padding-right:24px; }
  .bp3-input-group.bp3-fill{
    -webkit-box-flex:1;
        -ms-flex:1 1 auto;
            flex:1 1 auto;
    width:100%; }
  .bp3-input-group.bp3-round .bp3-button,
  .bp3-input-group.bp3-round .bp3-input,
  .bp3-input-group.bp3-round .bp3-tag{
    border-radius:30px; }
  .bp3-dark .bp3-input-group .bp3-icon{
    color:#a7b6c2; }
  .bp3-dark .bp3-input-group.bp3-disabled .bp3-icon{
    color:rgba(167, 182, 194, 0.6); }
  .bp3-input-group.bp3-intent-primary .bp3-input{
    -webkit-box-shadow:0 0 0 0 rgba(19, 124, 189, 0), 0 0 0 0 rgba(19, 124, 189, 0), inset 0 0 0 1px #137cbd, inset 0 0 0 1px rgba(16, 22, 26, 0.15), inset 0 1px 1px rgba(16, 22, 26, 0.2);
            box-shadow:0 0 0 0 rgba(19, 124, 189, 0), 0 0 0 0 rgba(19, 124, 189, 0), inset 0 0 0 1px #137cbd, inset 0 0 0 1px rgba(16, 22, 26, 0.15), inset 0 1px 1px rgba(16, 22, 26, 0.2); }
    .bp3-input-group.bp3-intent-primary .bp3-input:focus{
      -webkit-box-shadow:0 0 0 1px #137cbd, 0 0 0 3px rgba(19, 124, 189, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.2);
              box-shadow:0 0 0 1px #137cbd, 0 0 0 3px rgba(19, 124, 189, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.2); }
    .bp3-input-group.bp3-intent-primary .bp3-input[readonly]{
      -webkit-box-shadow:inset 0 0 0 1px #137cbd;
              box-shadow:inset 0 0 0 1px #137cbd; }
    .bp3-input-group.bp3-intent-primary .bp3-input:disabled, .bp3-input-group.bp3-intent-primary .bp3-input.bp3-disabled{
      -webkit-box-shadow:none;
              box-shadow:none; }
  .bp3-input-group.bp3-intent-primary > .bp3-icon{
    color:#106ba3; }
    .bp3-dark .bp3-input-group.bp3-intent-primary > .bp3-icon{
      color:#48aff0; }
  .bp3-input-group.bp3-intent-success .bp3-input{
    -webkit-box-shadow:0 0 0 0 rgba(15, 153, 96, 0), 0 0 0 0 rgba(15, 153, 96, 0), inset 0 0 0 1px #0f9960, inset 0 0 0 1px rgba(16, 22, 26, 0.15), inset 0 1px 1px rgba(16, 22, 26, 0.2);
            box-shadow:0 0 0 0 rgba(15, 153, 96, 0), 0 0 0 0 rgba(15, 153, 96, 0), inset 0 0 0 1px #0f9960, inset 0 0 0 1px rgba(16, 22, 26, 0.15), inset 0 1px 1px rgba(16, 22, 26, 0.2); }
    .bp3-input-group.bp3-intent-success .bp3-input:focus{
      -webkit-box-shadow:0 0 0 1px #0f9960, 0 0 0 3px rgba(15, 153, 96, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.2);
              box-shadow:0 0 0 1px #0f9960, 0 0 0 3px rgba(15, 153, 96, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.2); }
    .bp3-input-group.bp3-intent-success .bp3-input[readonly]{
      -webkit-box-shadow:inset 0 0 0 1px #0f9960;
              box-shadow:inset 0 0 0 1px #0f9960; }
    .bp3-input-group.bp3-intent-success .bp3-input:disabled, .bp3-input-group.bp3-intent-success .bp3-input.bp3-disabled{
      -webkit-box-shadow:none;
              box-shadow:none; }
  .bp3-input-group.bp3-intent-success > .bp3-icon{
    color:#0d8050; }
    .bp3-dark .bp3-input-group.bp3-intent-success > .bp3-icon{
      color:#3dcc91; }
  .bp3-input-group.bp3-intent-warning .bp3-input{
    -webkit-box-shadow:0 0 0 0 rgba(217, 130, 43, 0), 0 0 0 0 rgba(217, 130, 43, 0), inset 0 0 0 1px #d9822b, inset 0 0 0 1px rgba(16, 22, 26, 0.15), inset 0 1px 1px rgba(16, 22, 26, 0.2);
            box-shadow:0 0 0 0 rgba(217, 130, 43, 0), 0 0 0 0 rgba(217, 130, 43, 0), inset 0 0 0 1px #d9822b, inset 0 0 0 1px rgba(16, 22, 26, 0.15), inset 0 1px 1px rgba(16, 22, 26, 0.2); }
    .bp3-input-group.bp3-intent-warning .bp3-input:focus{
      -webkit-box-shadow:0 0 0 1px #d9822b, 0 0 0 3px rgba(217, 130, 43, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.2);
              box-shadow:0 0 0 1px #d9822b, 0 0 0 3px rgba(217, 130, 43, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.2); }
    .bp3-input-group.bp3-intent-warning .bp3-input[readonly]{
      -webkit-box-shadow:inset 0 0 0 1px #d9822b;
              box-shadow:inset 0 0 0 1px #d9822b; }
    .bp3-input-group.bp3-intent-warning .bp3-input:disabled, .bp3-input-group.bp3-intent-warning .bp3-input.bp3-disabled{
      -webkit-box-shadow:none;
              box-shadow:none; }
  .bp3-input-group.bp3-intent-warning > .bp3-icon{
    color:#bf7326; }
    .bp3-dark .bp3-input-group.bp3-intent-warning > .bp3-icon{
      color:#ffb366; }
  .bp3-input-group.bp3-intent-danger .bp3-input{
    -webkit-box-shadow:0 0 0 0 rgba(219, 55, 55, 0), 0 0 0 0 rgba(219, 55, 55, 0), inset 0 0 0 1px #db3737, inset 0 0 0 1px rgba(16, 22, 26, 0.15), inset 0 1px 1px rgba(16, 22, 26, 0.2);
            box-shadow:0 0 0 0 rgba(219, 55, 55, 0), 0 0 0 0 rgba(219, 55, 55, 0), inset 0 0 0 1px #db3737, inset 0 0 0 1px rgba(16, 22, 26, 0.15), inset 0 1px 1px rgba(16, 22, 26, 0.2); }
    .bp3-input-group.bp3-intent-danger .bp3-input:focus{
      -webkit-box-shadow:0 0 0 1px #db3737, 0 0 0 3px rgba(219, 55, 55, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.2);
              box-shadow:0 0 0 1px #db3737, 0 0 0 3px rgba(219, 55, 55, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.2); }
    .bp3-input-group.bp3-intent-danger .bp3-input[readonly]{
      -webkit-box-shadow:inset 0 0 0 1px #db3737;
              box-shadow:inset 0 0 0 1px #db3737; }
    .bp3-input-group.bp3-intent-danger .bp3-input:disabled, .bp3-input-group.bp3-intent-danger .bp3-input.bp3-disabled{
      -webkit-box-shadow:none;
              box-shadow:none; }
  .bp3-input-group.bp3-intent-danger > .bp3-icon{
    color:#c23030; }
    .bp3-dark .bp3-input-group.bp3-intent-danger > .bp3-icon{
      color:#ff7373; }
.bp3-input{
  -webkit-appearance:none;
     -moz-appearance:none;
          appearance:none;
  background:#ffffff;
  border:none;
  border-radius:3px;
  -webkit-box-shadow:0 0 0 0 rgba(19, 124, 189, 0), 0 0 0 0 rgba(19, 124, 189, 0), inset 0 0 0 1px rgba(16, 22, 26, 0.15), inset 0 1px 1px rgba(16, 22, 26, 0.2);
          box-shadow:0 0 0 0 rgba(19, 124, 189, 0), 0 0 0 0 rgba(19, 124, 189, 0), inset 0 0 0 1px rgba(16, 22, 26, 0.15), inset 0 1px 1px rgba(16, 22, 26, 0.2);
  color:#182026;
  font-size:14px;
  font-weight:400;
  height:30px;
  line-height:30px;
  outline:none;
  padding:0 10px;
  -webkit-transition:-webkit-box-shadow 100ms cubic-bezier(0.4, 1, 0.75, 0.9);
  transition:-webkit-box-shadow 100ms cubic-bezier(0.4, 1, 0.75, 0.9);
  transition:box-shadow 100ms cubic-bezier(0.4, 1, 0.75, 0.9);
  transition:box-shadow 100ms cubic-bezier(0.4, 1, 0.75, 0.9), -webkit-box-shadow 100ms cubic-bezier(0.4, 1, 0.75, 0.9);
  vertical-align:middle; }
  .bp3-input::-webkit-input-placeholder{
    color:rgba(92, 112, 128, 0.6);
    opacity:1; }
  .bp3-input::-moz-placeholder{
    color:rgba(92, 112, 128, 0.6);
    opacity:1; }
  .bp3-input:-ms-input-placeholder{
    color:rgba(92, 112, 128, 0.6);
    opacity:1; }
  .bp3-input::-ms-input-placeholder{
    color:rgba(92, 112, 128, 0.6);
    opacity:1; }
  .bp3-input::placeholder{
    color:rgba(92, 112, 128, 0.6);
    opacity:1; }
  .bp3-input:focus, .bp3-input.bp3-active{
    -webkit-box-shadow:0 0 0 1px #137cbd, 0 0 0 3px rgba(19, 124, 189, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.2);
            box-shadow:0 0 0 1px #137cbd, 0 0 0 3px rgba(19, 124, 189, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.2); }
  .bp3-input[type="search"], .bp3-input.bp3-round{
    border-radius:30px;
    -webkit-box-sizing:border-box;
            box-sizing:border-box;
    padding-left:10px; }
  .bp3-input[readonly]{
    -webkit-box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.15);
            box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.15); }
  .bp3-input:disabled, .bp3-input.bp3-disabled{
    background:rgba(206, 217, 224, 0.5);
    -webkit-box-shadow:none;
            box-shadow:none;
    color:rgba(92, 112, 128, 0.6);
    cursor:not-allowed;
    resize:none; }
  .bp3-input.bp3-large{
    font-size:16px;
    height:40px;
    line-height:40px; }
    .bp3-input.bp3-large[type="search"], .bp3-input.bp3-large.bp3-round{
      padding:0 15px; }
  .bp3-input.bp3-small{
    font-size:12px;
    height:24px;
    line-height:24px;
    padding-left:8px;
    padding-right:8px; }
    .bp3-input.bp3-small[type="search"], .bp3-input.bp3-small.bp3-round{
      padding:0 12px; }
  .bp3-input.bp3-fill{
    -webkit-box-flex:1;
        -ms-flex:1 1 auto;
            flex:1 1 auto;
    width:100%; }
  .bp3-dark .bp3-input{
    background:rgba(16, 22, 26, 0.3);
    -webkit-box-shadow:0 0 0 0 rgba(19, 124, 189, 0), 0 0 0 0 rgba(19, 124, 189, 0), 0 0 0 0 rgba(19, 124, 189, 0), inset 0 0 0 1px rgba(16, 22, 26, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.4);
            box-shadow:0 0 0 0 rgba(19, 124, 189, 0), 0 0 0 0 rgba(19, 124, 189, 0), 0 0 0 0 rgba(19, 124, 189, 0), inset 0 0 0 1px rgba(16, 22, 26, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.4);
    color:#f5f8fa; }
    .bp3-dark .bp3-input::-webkit-input-placeholder{
      color:rgba(167, 182, 194, 0.6); }
    .bp3-dark .bp3-input::-moz-placeholder{
      color:rgba(167, 182, 194, 0.6); }
    .bp3-dark .bp3-input:-ms-input-placeholder{
      color:rgba(167, 182, 194, 0.6); }
    .bp3-dark .bp3-input::-ms-input-placeholder{
      color:rgba(167, 182, 194, 0.6); }
    .bp3-dark .bp3-input::placeholder{
      color:rgba(167, 182, 194, 0.6); }
    .bp3-dark .bp3-input:focus{
      -webkit-box-shadow:0 0 0 1px #137cbd, 0 0 0 1px #137cbd, 0 0 0 3px rgba(19, 124, 189, 0.3), inset 0 0 0 1px rgba(16, 22, 26, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.4);
              box-shadow:0 0 0 1px #137cbd, 0 0 0 1px #137cbd, 0 0 0 3px rgba(19, 124, 189, 0.3), inset 0 0 0 1px rgba(16, 22, 26, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.4); }
    .bp3-dark .bp3-input[readonly]{
      -webkit-box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.4);
              box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.4); }
    .bp3-dark .bp3-input:disabled, .bp3-dark .bp3-input.bp3-disabled{
      background:rgba(57, 75, 89, 0.5);
      -webkit-box-shadow:none;
              box-shadow:none;
      color:rgba(167, 182, 194, 0.6); }
  .bp3-input.bp3-intent-primary{
    -webkit-box-shadow:0 0 0 0 rgba(19, 124, 189, 0), 0 0 0 0 rgba(19, 124, 189, 0), inset 0 0 0 1px #137cbd, inset 0 0 0 1px rgba(16, 22, 26, 0.15), inset 0 1px 1px rgba(16, 22, 26, 0.2);
            box-shadow:0 0 0 0 rgba(19, 124, 189, 0), 0 0 0 0 rgba(19, 124, 189, 0), inset 0 0 0 1px #137cbd, inset 0 0 0 1px rgba(16, 22, 26, 0.15), inset 0 1px 1px rgba(16, 22, 26, 0.2); }
    .bp3-input.bp3-intent-primary:focus{
      -webkit-box-shadow:0 0 0 1px #137cbd, 0 0 0 3px rgba(19, 124, 189, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.2);
              box-shadow:0 0 0 1px #137cbd, 0 0 0 3px rgba(19, 124, 189, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.2); }
    .bp3-input.bp3-intent-primary[readonly]{
      -webkit-box-shadow:inset 0 0 0 1px #137cbd;
              box-shadow:inset 0 0 0 1px #137cbd; }
    .bp3-input.bp3-intent-primary:disabled, .bp3-input.bp3-intent-primary.bp3-disabled{
      -webkit-box-shadow:none;
              box-shadow:none; }
    .bp3-dark .bp3-input.bp3-intent-primary{
      -webkit-box-shadow:0 0 0 0 rgba(19, 124, 189, 0), 0 0 0 0 rgba(19, 124, 189, 0), 0 0 0 0 rgba(19, 124, 189, 0), inset 0 0 0 1px #137cbd, inset 0 0 0 1px rgba(16, 22, 26, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.4);
              box-shadow:0 0 0 0 rgba(19, 124, 189, 0), 0 0 0 0 rgba(19, 124, 189, 0), 0 0 0 0 rgba(19, 124, 189, 0), inset 0 0 0 1px #137cbd, inset 0 0 0 1px rgba(16, 22, 26, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.4); }
      .bp3-dark .bp3-input.bp3-intent-primary:focus{
        -webkit-box-shadow:0 0 0 1px #137cbd, 0 0 0 1px #137cbd, 0 0 0 3px rgba(19, 124, 189, 0.3), inset 0 0 0 1px rgba(16, 22, 26, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.4);
                box-shadow:0 0 0 1px #137cbd, 0 0 0 1px #137cbd, 0 0 0 3px rgba(19, 124, 189, 0.3), inset 0 0 0 1px rgba(16, 22, 26, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.4); }
      .bp3-dark .bp3-input.bp3-intent-primary[readonly]{
        -webkit-box-shadow:inset 0 0 0 1px #137cbd;
                box-shadow:inset 0 0 0 1px #137cbd; }
      .bp3-dark .bp3-input.bp3-intent-primary:disabled, .bp3-dark .bp3-input.bp3-intent-primary.bp3-disabled{
        -webkit-box-shadow:none;
                box-shadow:none; }
  .bp3-input.bp3-intent-success{
    -webkit-box-shadow:0 0 0 0 rgba(15, 153, 96, 0), 0 0 0 0 rgba(15, 153, 96, 0), inset 0 0 0 1px #0f9960, inset 0 0 0 1px rgba(16, 22, 26, 0.15), inset 0 1px 1px rgba(16, 22, 26, 0.2);
            box-shadow:0 0 0 0 rgba(15, 153, 96, 0), 0 0 0 0 rgba(15, 153, 96, 0), inset 0 0 0 1px #0f9960, inset 0 0 0 1px rgba(16, 22, 26, 0.15), inset 0 1px 1px rgba(16, 22, 26, 0.2); }
    .bp3-input.bp3-intent-success:focus{
      -webkit-box-shadow:0 0 0 1px #0f9960, 0 0 0 3px rgba(15, 153, 96, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.2);
              box-shadow:0 0 0 1px #0f9960, 0 0 0 3px rgba(15, 153, 96, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.2); }
    .bp3-input.bp3-intent-success[readonly]{
      -webkit-box-shadow:inset 0 0 0 1px #0f9960;
              box-shadow:inset 0 0 0 1px #0f9960; }
    .bp3-input.bp3-intent-success:disabled, .bp3-input.bp3-intent-success.bp3-disabled{
      -webkit-box-shadow:none;
              box-shadow:none; }
    .bp3-dark .bp3-input.bp3-intent-success{
      -webkit-box-shadow:0 0 0 0 rgba(15, 153, 96, 0), 0 0 0 0 rgba(15, 153, 96, 0), 0 0 0 0 rgba(15, 153, 96, 0), inset 0 0 0 1px #0f9960, inset 0 0 0 1px rgba(16, 22, 26, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.4);
              box-shadow:0 0 0 0 rgba(15, 153, 96, 0), 0 0 0 0 rgba(15, 153, 96, 0), 0 0 0 0 rgba(15, 153, 96, 0), inset 0 0 0 1px #0f9960, inset 0 0 0 1px rgba(16, 22, 26, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.4); }
      .bp3-dark .bp3-input.bp3-intent-success:focus{
        -webkit-box-shadow:0 0 0 1px #0f9960, 0 0 0 1px #0f9960, 0 0 0 3px rgba(15, 153, 96, 0.3), inset 0 0 0 1px rgba(16, 22, 26, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.4);
                box-shadow:0 0 0 1px #0f9960, 0 0 0 1px #0f9960, 0 0 0 3px rgba(15, 153, 96, 0.3), inset 0 0 0 1px rgba(16, 22, 26, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.4); }
      .bp3-dark .bp3-input.bp3-intent-success[readonly]{
        -webkit-box-shadow:inset 0 0 0 1px #0f9960;
                box-shadow:inset 0 0 0 1px #0f9960; }
      .bp3-dark .bp3-input.bp3-intent-success:disabled, .bp3-dark .bp3-input.bp3-intent-success.bp3-disabled{
        -webkit-box-shadow:none;
                box-shadow:none; }
  .bp3-input.bp3-intent-warning{
    -webkit-box-shadow:0 0 0 0 rgba(217, 130, 43, 0), 0 0 0 0 rgba(217, 130, 43, 0), inset 0 0 0 1px #d9822b, inset 0 0 0 1px rgba(16, 22, 26, 0.15), inset 0 1px 1px rgba(16, 22, 26, 0.2);
            box-shadow:0 0 0 0 rgba(217, 130, 43, 0), 0 0 0 0 rgba(217, 130, 43, 0), inset 0 0 0 1px #d9822b, inset 0 0 0 1px rgba(16, 22, 26, 0.15), inset 0 1px 1px rgba(16, 22, 26, 0.2); }
    .bp3-input.bp3-intent-warning:focus{
      -webkit-box-shadow:0 0 0 1px #d9822b, 0 0 0 3px rgba(217, 130, 43, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.2);
              box-shadow:0 0 0 1px #d9822b, 0 0 0 3px rgba(217, 130, 43, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.2); }
    .bp3-input.bp3-intent-warning[readonly]{
      -webkit-box-shadow:inset 0 0 0 1px #d9822b;
              box-shadow:inset 0 0 0 1px #d9822b; }
    .bp3-input.bp3-intent-warning:disabled, .bp3-input.bp3-intent-warning.bp3-disabled{
      -webkit-box-shadow:none;
              box-shadow:none; }
    .bp3-dark .bp3-input.bp3-intent-warning{
      -webkit-box-shadow:0 0 0 0 rgba(217, 130, 43, 0), 0 0 0 0 rgba(217, 130, 43, 0), 0 0 0 0 rgba(217, 130, 43, 0), inset 0 0 0 1px #d9822b, inset 0 0 0 1px rgba(16, 22, 26, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.4);
              box-shadow:0 0 0 0 rgba(217, 130, 43, 0), 0 0 0 0 rgba(217, 130, 43, 0), 0 0 0 0 rgba(217, 130, 43, 0), inset 0 0 0 1px #d9822b, inset 0 0 0 1px rgba(16, 22, 26, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.4); }
      .bp3-dark .bp3-input.bp3-intent-warning:focus{
        -webkit-box-shadow:0 0 0 1px #d9822b, 0 0 0 1px #d9822b, 0 0 0 3px rgba(217, 130, 43, 0.3), inset 0 0 0 1px rgba(16, 22, 26, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.4);
                box-shadow:0 0 0 1px #d9822b, 0 0 0 1px #d9822b, 0 0 0 3px rgba(217, 130, 43, 0.3), inset 0 0 0 1px rgba(16, 22, 26, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.4); }
      .bp3-dark .bp3-input.bp3-intent-warning[readonly]{
        -webkit-box-shadow:inset 0 0 0 1px #d9822b;
                box-shadow:inset 0 0 0 1px #d9822b; }
      .bp3-dark .bp3-input.bp3-intent-warning:disabled, .bp3-dark .bp3-input.bp3-intent-warning.bp3-disabled{
        -webkit-box-shadow:none;
                box-shadow:none; }
  .bp3-input.bp3-intent-danger{
    -webkit-box-shadow:0 0 0 0 rgba(219, 55, 55, 0), 0 0 0 0 rgba(219, 55, 55, 0), inset 0 0 0 1px #db3737, inset 0 0 0 1px rgba(16, 22, 26, 0.15), inset 0 1px 1px rgba(16, 22, 26, 0.2);
            box-shadow:0 0 0 0 rgba(219, 55, 55, 0), 0 0 0 0 rgba(219, 55, 55, 0), inset 0 0 0 1px #db3737, inset 0 0 0 1px rgba(16, 22, 26, 0.15), inset 0 1px 1px rgba(16, 22, 26, 0.2); }
    .bp3-input.bp3-intent-danger:focus{
      -webkit-box-shadow:0 0 0 1px #db3737, 0 0 0 3px rgba(219, 55, 55, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.2);
              box-shadow:0 0 0 1px #db3737, 0 0 0 3px rgba(219, 55, 55, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.2); }
    .bp3-input.bp3-intent-danger[readonly]{
      -webkit-box-shadow:inset 0 0 0 1px #db3737;
              box-shadow:inset 0 0 0 1px #db3737; }
    .bp3-input.bp3-intent-danger:disabled, .bp3-input.bp3-intent-danger.bp3-disabled{
      -webkit-box-shadow:none;
              box-shadow:none; }
    .bp3-dark .bp3-input.bp3-intent-danger{
      -webkit-box-shadow:0 0 0 0 rgba(219, 55, 55, 0), 0 0 0 0 rgba(219, 55, 55, 0), 0 0 0 0 rgba(219, 55, 55, 0), inset 0 0 0 1px #db3737, inset 0 0 0 1px rgba(16, 22, 26, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.4);
              box-shadow:0 0 0 0 rgba(219, 55, 55, 0), 0 0 0 0 rgba(219, 55, 55, 0), 0 0 0 0 rgba(219, 55, 55, 0), inset 0 0 0 1px #db3737, inset 0 0 0 1px rgba(16, 22, 26, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.4); }
      .bp3-dark .bp3-input.bp3-intent-danger:focus{
        -webkit-box-shadow:0 0 0 1px #db3737, 0 0 0 1px #db3737, 0 0 0 3px rgba(219, 55, 55, 0.3), inset 0 0 0 1px rgba(16, 22, 26, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.4);
                box-shadow:0 0 0 1px #db3737, 0 0 0 1px #db3737, 0 0 0 3px rgba(219, 55, 55, 0.3), inset 0 0 0 1px rgba(16, 22, 26, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.4); }
      .bp3-dark .bp3-input.bp3-intent-danger[readonly]{
        -webkit-box-shadow:inset 0 0 0 1px #db3737;
                box-shadow:inset 0 0 0 1px #db3737; }
      .bp3-dark .bp3-input.bp3-intent-danger:disabled, .bp3-dark .bp3-input.bp3-intent-danger.bp3-disabled{
        -webkit-box-shadow:none;
                box-shadow:none; }
  .bp3-input::-ms-clear{
    display:none; }
textarea.bp3-input{
  max-width:100%;
  padding:10px; }
  textarea.bp3-input, textarea.bp3-input.bp3-large, textarea.bp3-input.bp3-small{
    height:auto;
    line-height:inherit; }
  textarea.bp3-input.bp3-small{
    padding:8px; }
  .bp3-dark textarea.bp3-input{
    background:rgba(16, 22, 26, 0.3);
    -webkit-box-shadow:0 0 0 0 rgba(19, 124, 189, 0), 0 0 0 0 rgba(19, 124, 189, 0), 0 0 0 0 rgba(19, 124, 189, 0), inset 0 0 0 1px rgba(16, 22, 26, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.4);
            box-shadow:0 0 0 0 rgba(19, 124, 189, 0), 0 0 0 0 rgba(19, 124, 189, 0), 0 0 0 0 rgba(19, 124, 189, 0), inset 0 0 0 1px rgba(16, 22, 26, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.4);
    color:#f5f8fa; }
    .bp3-dark textarea.bp3-input::-webkit-input-placeholder{
      color:rgba(167, 182, 194, 0.6); }
    .bp3-dark textarea.bp3-input::-moz-placeholder{
      color:rgba(167, 182, 194, 0.6); }
    .bp3-dark textarea.bp3-input:-ms-input-placeholder{
      color:rgba(167, 182, 194, 0.6); }
    .bp3-dark textarea.bp3-input::-ms-input-placeholder{
      color:rgba(167, 182, 194, 0.6); }
    .bp3-dark textarea.bp3-input::placeholder{
      color:rgba(167, 182, 194, 0.6); }
    .bp3-dark textarea.bp3-input:focus{
      -webkit-box-shadow:0 0 0 1px #137cbd, 0 0 0 1px #137cbd, 0 0 0 3px rgba(19, 124, 189, 0.3), inset 0 0 0 1px rgba(16, 22, 26, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.4);
              box-shadow:0 0 0 1px #137cbd, 0 0 0 1px #137cbd, 0 0 0 3px rgba(19, 124, 189, 0.3), inset 0 0 0 1px rgba(16, 22, 26, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.4); }
    .bp3-dark textarea.bp3-input[readonly]{
      -webkit-box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.4);
              box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.4); }
    .bp3-dark textarea.bp3-input:disabled, .bp3-dark textarea.bp3-input.bp3-disabled{
      background:rgba(57, 75, 89, 0.5);
      -webkit-box-shadow:none;
              box-shadow:none;
      color:rgba(167, 182, 194, 0.6); }
label.bp3-label{
  display:block;
  margin-bottom:15px;
  margin-top:0; }
  label.bp3-label .bp3-html-select,
  label.bp3-label .bp3-input,
  label.bp3-label .bp3-select,
  label.bp3-label .bp3-slider,
  label.bp3-label .bp3-popover-wrapper{
    display:block;
    margin-top:5px;
    text-transform:none; }
  label.bp3-label .bp3-button-group{
    margin-top:5px; }
  label.bp3-label .bp3-select select,
  label.bp3-label .bp3-html-select select{
    font-weight:400;
    vertical-align:top;
    width:100%; }
  label.bp3-label.bp3-disabled,
  label.bp3-label.bp3-disabled .bp3-text-muted{
    color:rgba(92, 112, 128, 0.6); }
  label.bp3-label.bp3-inline{
    line-height:30px; }
    label.bp3-label.bp3-inline .bp3-html-select,
    label.bp3-label.bp3-inline .bp3-input,
    label.bp3-label.bp3-inline .bp3-input-group,
    label.bp3-label.bp3-inline .bp3-select,
    label.bp3-label.bp3-inline .bp3-popover-wrapper{
      display:inline-block;
      margin:0 0 0 5px;
      vertical-align:top; }
    label.bp3-label.bp3-inline .bp3-button-group{
      margin:0 0 0 5px; }
    label.bp3-label.bp3-inline .bp3-input-group .bp3-input{
      margin-left:0; }
    label.bp3-label.bp3-inline.bp3-large{
      line-height:40px; }
  label.bp3-label:not(.bp3-inline) .bp3-popover-target{
    display:block; }
  .bp3-dark label.bp3-label{
    color:#f5f8fa; }
    .bp3-dark label.bp3-label.bp3-disabled,
    .bp3-dark label.bp3-label.bp3-disabled .bp3-text-muted{
      color:rgba(167, 182, 194, 0.6); }
.bp3-numeric-input .bp3-button-group.bp3-vertical > .bp3-button{
  -webkit-box-flex:1;
      -ms-flex:1 1 14px;
          flex:1 1 14px;
  min-height:0;
  padding:0;
  width:30px; }
  .bp3-numeric-input .bp3-button-group.bp3-vertical > .bp3-button:first-child{
    border-radius:0 3px 0 0; }
  .bp3-numeric-input .bp3-button-group.bp3-vertical > .bp3-button:last-child{
    border-radius:0 0 3px 0; }

.bp3-numeric-input .bp3-button-group.bp3-vertical:first-child > .bp3-button:first-child{
  border-radius:3px 0 0 0; }

.bp3-numeric-input .bp3-button-group.bp3-vertical:first-child > .bp3-button:last-child{
  border-radius:0 0 0 3px; }

.bp3-numeric-input.bp3-large .bp3-button-group.bp3-vertical > .bp3-button{
  width:40px; }

form{
  display:block; }
.bp3-html-select select,
.bp3-select select{
  display:-webkit-inline-box;
  display:-ms-inline-flexbox;
  display:inline-flex;
  -webkit-box-orient:horizontal;
  -webkit-box-direction:normal;
      -ms-flex-direction:row;
          flex-direction:row;
  -webkit-box-align:center;
      -ms-flex-align:center;
          align-items:center;
  border:none;
  border-radius:3px;
  cursor:pointer;
  font-size:14px;
  -webkit-box-pack:center;
      -ms-flex-pack:center;
          justify-content:center;
  padding:5px 10px;
  text-align:left;
  vertical-align:middle;
  background-color:#f5f8fa;
  background-image:-webkit-gradient(linear, left top, left bottom, from(rgba(255, 255, 255, 0.8)), to(rgba(255, 255, 255, 0)));
  background-image:linear-gradient(to bottom, rgba(255, 255, 255, 0.8), rgba(255, 255, 255, 0));
  -webkit-box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.2), inset 0 -1px 0 rgba(16, 22, 26, 0.1);
          box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.2), inset 0 -1px 0 rgba(16, 22, 26, 0.1);
  color:#182026;
  -moz-appearance:none;
  -webkit-appearance:none;
  border-radius:3px;
  height:30px;
  padding:0 25px 0 10px;
  width:100%; }
  .bp3-html-select select > *, .bp3-select select > *{
    -webkit-box-flex:0;
        -ms-flex-positive:0;
            flex-grow:0;
    -ms-flex-negative:0;
        flex-shrink:0; }
  .bp3-html-select select > .bp3-fill, .bp3-select select > .bp3-fill{
    -webkit-box-flex:1;
        -ms-flex-positive:1;
            flex-grow:1;
    -ms-flex-negative:1;
        flex-shrink:1; }
  .bp3-html-select select::before,
  .bp3-select select::before, .bp3-html-select select > *, .bp3-select select > *{
    margin-right:7px; }
  .bp3-html-select select:empty::before,
  .bp3-select select:empty::before,
  .bp3-html-select select > :last-child,
  .bp3-select select > :last-child{
    margin-right:0; }
  .bp3-html-select select:hover,
  .bp3-select select:hover{
    background-clip:padding-box;
    background-color:#ebf1f5;
    -webkit-box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.2), inset 0 -1px 0 rgba(16, 22, 26, 0.1);
            box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.2), inset 0 -1px 0 rgba(16, 22, 26, 0.1); }
  .bp3-html-select select:active,
  .bp3-select select:active, .bp3-html-select select.bp3-active,
  .bp3-select select.bp3-active{
    background-color:#d8e1e8;
    background-image:none;
    -webkit-box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.2), inset 0 1px 2px rgba(16, 22, 26, 0.2);
            box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.2), inset 0 1px 2px rgba(16, 22, 26, 0.2); }
  .bp3-html-select select:disabled,
  .bp3-select select:disabled, .bp3-html-select select.bp3-disabled,
  .bp3-select select.bp3-disabled{
    background-color:rgba(206, 217, 224, 0.5);
    background-image:none;
    -webkit-box-shadow:none;
            box-shadow:none;
    color:rgba(92, 112, 128, 0.6);
    cursor:not-allowed;
    outline:none; }
    .bp3-html-select select:disabled.bp3-active,
    .bp3-select select:disabled.bp3-active, .bp3-html-select select:disabled.bp3-active:hover,
    .bp3-select select:disabled.bp3-active:hover, .bp3-html-select select.bp3-disabled.bp3-active,
    .bp3-select select.bp3-disabled.bp3-active, .bp3-html-select select.bp3-disabled.bp3-active:hover,
    .bp3-select select.bp3-disabled.bp3-active:hover{
      background:rgba(206, 217, 224, 0.7); }

.bp3-html-select.bp3-minimal select,
.bp3-select.bp3-minimal select{
  background:none;
  -webkit-box-shadow:none;
          box-shadow:none; }
  .bp3-html-select.bp3-minimal select:hover,
  .bp3-select.bp3-minimal select:hover{
    background:rgba(167, 182, 194, 0.3);
    -webkit-box-shadow:none;
            box-shadow:none;
    color:#182026;
    text-decoration:none; }
  .bp3-html-select.bp3-minimal select:active,
  .bp3-select.bp3-minimal select:active, .bp3-html-select.bp3-minimal select.bp3-active,
  .bp3-select.bp3-minimal select.bp3-active{
    background:rgba(115, 134, 148, 0.3);
    -webkit-box-shadow:none;
            box-shadow:none;
    color:#182026; }
  .bp3-html-select.bp3-minimal select:disabled,
  .bp3-select.bp3-minimal select:disabled, .bp3-html-select.bp3-minimal select:disabled:hover,
  .bp3-select.bp3-minimal select:disabled:hover, .bp3-html-select.bp3-minimal select.bp3-disabled,
  .bp3-select.bp3-minimal select.bp3-disabled, .bp3-html-select.bp3-minimal select.bp3-disabled:hover,
  .bp3-select.bp3-minimal select.bp3-disabled:hover{
    background:none;
    color:rgba(92, 112, 128, 0.6);
    cursor:not-allowed; }
    .bp3-html-select.bp3-minimal select:disabled.bp3-active,
    .bp3-select.bp3-minimal select:disabled.bp3-active, .bp3-html-select.bp3-minimal select:disabled:hover.bp3-active,
    .bp3-select.bp3-minimal select:disabled:hover.bp3-active, .bp3-html-select.bp3-minimal select.bp3-disabled.bp3-active,
    .bp3-select.bp3-minimal select.bp3-disabled.bp3-active, .bp3-html-select.bp3-minimal select.bp3-disabled:hover.bp3-active,
    .bp3-select.bp3-minimal select.bp3-disabled:hover.bp3-active{
      background:rgba(115, 134, 148, 0.3); }
  .bp3-dark .bp3-html-select.bp3-minimal select, .bp3-html-select.bp3-minimal .bp3-dark select,
  .bp3-dark .bp3-select.bp3-minimal select, .bp3-select.bp3-minimal .bp3-dark select{
    background:none;
    -webkit-box-shadow:none;
            box-shadow:none;
    color:inherit; }
    .bp3-dark .bp3-html-select.bp3-minimal select:hover, .bp3-html-select.bp3-minimal .bp3-dark select:hover,
    .bp3-dark .bp3-select.bp3-minimal select:hover, .bp3-select.bp3-minimal .bp3-dark select:hover, .bp3-dark .bp3-html-select.bp3-minimal select:active, .bp3-html-select.bp3-minimal .bp3-dark select:active,
    .bp3-dark .bp3-select.bp3-minimal select:active, .bp3-select.bp3-minimal .bp3-dark select:active, .bp3-dark .bp3-html-select.bp3-minimal select.bp3-active, .bp3-html-select.bp3-minimal .bp3-dark select.bp3-active,
    .bp3-dark .bp3-select.bp3-minimal select.bp3-active, .bp3-select.bp3-minimal .bp3-dark select.bp3-active{
      background:none;
      -webkit-box-shadow:none;
              box-shadow:none; }
    .bp3-dark .bp3-html-select.bp3-minimal select:hover, .bp3-html-select.bp3-minimal .bp3-dark select:hover,
    .bp3-dark .bp3-select.bp3-minimal select:hover, .bp3-select.bp3-minimal .bp3-dark select:hover{
      background:rgba(138, 155, 168, 0.15); }
    .bp3-dark .bp3-html-select.bp3-minimal select:active, .bp3-html-select.bp3-minimal .bp3-dark select:active,
    .bp3-dark .bp3-select.bp3-minimal select:active, .bp3-select.bp3-minimal .bp3-dark select:active, .bp3-dark .bp3-html-select.bp3-minimal select.bp3-active, .bp3-html-select.bp3-minimal .bp3-dark select.bp3-active,
    .bp3-dark .bp3-select.bp3-minimal select.bp3-active, .bp3-select.bp3-minimal .bp3-dark select.bp3-active{
      background:rgba(138, 155, 168, 0.3);
      color:#f5f8fa; }
    .bp3-dark .bp3-html-select.bp3-minimal select:disabled, .bp3-html-select.bp3-minimal .bp3-dark select:disabled,
    .bp3-dark .bp3-select.bp3-minimal select:disabled, .bp3-select.bp3-minimal .bp3-dark select:disabled, .bp3-dark .bp3-html-select.bp3-minimal select:disabled:hover, .bp3-html-select.bp3-minimal .bp3-dark select:disabled:hover,
    .bp3-dark .bp3-select.bp3-minimal select:disabled:hover, .bp3-select.bp3-minimal .bp3-dark select:disabled:hover, .bp3-dark .bp3-html-select.bp3-minimal select.bp3-disabled, .bp3-html-select.bp3-minimal .bp3-dark select.bp3-disabled,
    .bp3-dark .bp3-select.bp3-minimal select.bp3-disabled, .bp3-select.bp3-minimal .bp3-dark select.bp3-disabled, .bp3-dark .bp3-html-select.bp3-minimal select.bp3-disabled:hover, .bp3-html-select.bp3-minimal .bp3-dark select.bp3-disabled:hover,
    .bp3-dark .bp3-select.bp3-minimal select.bp3-disabled:hover, .bp3-select.bp3-minimal .bp3-dark select.bp3-disabled:hover{
      background:none;
      color:rgba(167, 182, 194, 0.6);
      cursor:not-allowed; }
      .bp3-dark .bp3-html-select.bp3-minimal select:disabled.bp3-active, .bp3-html-select.bp3-minimal .bp3-dark select:disabled.bp3-active,
      .bp3-dark .bp3-select.bp3-minimal select:disabled.bp3-active, .bp3-select.bp3-minimal .bp3-dark select:disabled.bp3-active, .bp3-dark .bp3-html-select.bp3-minimal select:disabled:hover.bp3-active, .bp3-html-select.bp3-minimal .bp3-dark select:disabled:hover.bp3-active,
      .bp3-dark .bp3-select.bp3-minimal select:disabled:hover.bp3-active, .bp3-select.bp3-minimal .bp3-dark select:disabled:hover.bp3-active, .bp3-dark .bp3-html-select.bp3-minimal select.bp3-disabled.bp3-active, .bp3-html-select.bp3-minimal .bp3-dark select.bp3-disabled.bp3-active,
      .bp3-dark .bp3-select.bp3-minimal select.bp3-disabled.bp3-active, .bp3-select.bp3-minimal .bp3-dark select.bp3-disabled.bp3-active, .bp3-dark .bp3-html-select.bp3-minimal select.bp3-disabled:hover.bp3-active, .bp3-html-select.bp3-minimal .bp3-dark select.bp3-disabled:hover.bp3-active,
      .bp3-dark .bp3-select.bp3-minimal select.bp3-disabled:hover.bp3-active, .bp3-select.bp3-minimal .bp3-dark select.bp3-disabled:hover.bp3-active{
        background:rgba(138, 155, 168, 0.3); }
  .bp3-html-select.bp3-minimal select.bp3-intent-primary,
  .bp3-select.bp3-minimal select.bp3-intent-primary{
    color:#106ba3; }
    .bp3-html-select.bp3-minimal select.bp3-intent-primary:hover,
    .bp3-select.bp3-minimal select.bp3-intent-primary:hover, .bp3-html-select.bp3-minimal select.bp3-intent-primary:active,
    .bp3-select.bp3-minimal select.bp3-intent-primary:active, .bp3-html-select.bp3-minimal select.bp3-intent-primary.bp3-active,
    .bp3-select.bp3-minimal select.bp3-intent-primary.bp3-active{
      background:none;
      -webkit-box-shadow:none;
              box-shadow:none;
      color:#106ba3; }
    .bp3-html-select.bp3-minimal select.bp3-intent-primary:hover,
    .bp3-select.bp3-minimal select.bp3-intent-primary:hover{
      background:rgba(19, 124, 189, 0.15);
      color:#106ba3; }
    .bp3-html-select.bp3-minimal select.bp3-intent-primary:active,
    .bp3-select.bp3-minimal select.bp3-intent-primary:active, .bp3-html-select.bp3-minimal select.bp3-intent-primary.bp3-active,
    .bp3-select.bp3-minimal select.bp3-intent-primary.bp3-active{
      background:rgba(19, 124, 189, 0.3);
      color:#106ba3; }
    .bp3-html-select.bp3-minimal select.bp3-intent-primary:disabled,
    .bp3-select.bp3-minimal select.bp3-intent-primary:disabled, .bp3-html-select.bp3-minimal select.bp3-intent-primary.bp3-disabled,
    .bp3-select.bp3-minimal select.bp3-intent-primary.bp3-disabled{
      background:none;
      color:rgba(16, 107, 163, 0.5); }
      .bp3-html-select.bp3-minimal select.bp3-intent-primary:disabled.bp3-active,
      .bp3-select.bp3-minimal select.bp3-intent-primary:disabled.bp3-active, .bp3-html-select.bp3-minimal select.bp3-intent-primary.bp3-disabled.bp3-active,
      .bp3-select.bp3-minimal select.bp3-intent-primary.bp3-disabled.bp3-active{
        background:rgba(19, 124, 189, 0.3); }
    .bp3-html-select.bp3-minimal select.bp3-intent-primary .bp3-button-spinner .bp3-spinner-head, .bp3-select.bp3-minimal select.bp3-intent-primary .bp3-button-spinner .bp3-spinner-head{
      stroke:#106ba3; }
    .bp3-dark .bp3-html-select.bp3-minimal select.bp3-intent-primary, .bp3-html-select.bp3-minimal .bp3-dark select.bp3-intent-primary,
    .bp3-dark .bp3-select.bp3-minimal select.bp3-intent-primary, .bp3-select.bp3-minimal .bp3-dark select.bp3-intent-primary{
      color:#48aff0; }
      .bp3-dark .bp3-html-select.bp3-minimal select.bp3-intent-primary:hover, .bp3-html-select.bp3-minimal .bp3-dark select.bp3-intent-primary:hover,
      .bp3-dark .bp3-select.bp3-minimal select.bp3-intent-primary:hover, .bp3-select.bp3-minimal .bp3-dark select.bp3-intent-primary:hover{
        background:rgba(19, 124, 189, 0.2);
        color:#48aff0; }
      .bp3-dark .bp3-html-select.bp3-minimal select.bp3-intent-primary:active, .bp3-html-select.bp3-minimal .bp3-dark select.bp3-intent-primary:active,
      .bp3-dark .bp3-select.bp3-minimal select.bp3-intent-primary:active, .bp3-select.bp3-minimal .bp3-dark select.bp3-intent-primary:active, .bp3-dark .bp3-html-select.bp3-minimal select.bp3-intent-primary.bp3-active, .bp3-html-select.bp3-minimal .bp3-dark select.bp3-intent-primary.bp3-active,
      .bp3-dark .bp3-select.bp3-minimal select.bp3-intent-primary.bp3-active, .bp3-select.bp3-minimal .bp3-dark select.bp3-intent-primary.bp3-active{
        background:rgba(19, 124, 189, 0.3);
        color:#48aff0; }
      .bp3-dark .bp3-html-select.bp3-minimal select.bp3-intent-primary:disabled, .bp3-html-select.bp3-minimal .bp3-dark select.bp3-intent-primary:disabled,
      .bp3-dark .bp3-select.bp3-minimal select.bp3-intent-primary:disabled, .bp3-select.bp3-minimal .bp3-dark select.bp3-intent-primary:disabled, .bp3-dark .bp3-html-select.bp3-minimal select.bp3-intent-primary.bp3-disabled, .bp3-html-select.bp3-minimal .bp3-dark select.bp3-intent-primary.bp3-disabled,
      .bp3-dark .bp3-select.bp3-minimal select.bp3-intent-primary.bp3-disabled, .bp3-select.bp3-minimal .bp3-dark select.bp3-intent-primary.bp3-disabled{
        background:none;
        color:rgba(72, 175, 240, 0.5); }
        .bp3-dark .bp3-html-select.bp3-minimal select.bp3-intent-primary:disabled.bp3-active, .bp3-html-select.bp3-minimal .bp3-dark select.bp3-intent-primary:disabled.bp3-active,
        .bp3-dark .bp3-select.bp3-minimal select.bp3-intent-primary:disabled.bp3-active, .bp3-select.bp3-minimal .bp3-dark select.bp3-intent-primary:disabled.bp3-active, .bp3-dark .bp3-html-select.bp3-minimal select.bp3-intent-primary.bp3-disabled.bp3-active, .bp3-html-select.bp3-minimal .bp3-dark select.bp3-intent-primary.bp3-disabled.bp3-active,
        .bp3-dark .bp3-select.bp3-minimal select.bp3-intent-primary.bp3-disabled.bp3-active, .bp3-select.bp3-minimal .bp3-dark select.bp3-intent-primary.bp3-disabled.bp3-active{
          background:rgba(19, 124, 189, 0.3); }
  .bp3-html-select.bp3-minimal select.bp3-intent-success,
  .bp3-select.bp3-minimal select.bp3-intent-success{
    color:#0d8050; }
    .bp3-html-select.bp3-minimal select.bp3-intent-success:hover,
    .bp3-select.bp3-minimal select.bp3-intent-success:hover, .bp3-html-select.bp3-minimal select.bp3-intent-success:active,
    .bp3-select.bp3-minimal select.bp3-intent-success:active, .bp3-html-select.bp3-minimal select.bp3-intent-success.bp3-active,
    .bp3-select.bp3-minimal select.bp3-intent-success.bp3-active{
      background:none;
      -webkit-box-shadow:none;
              box-shadow:none;
      color:#0d8050; }
    .bp3-html-select.bp3-minimal select.bp3-intent-success:hover,
    .bp3-select.bp3-minimal select.bp3-intent-success:hover{
      background:rgba(15, 153, 96, 0.15);
      color:#0d8050; }
    .bp3-html-select.bp3-minimal select.bp3-intent-success:active,
    .bp3-select.bp3-minimal select.bp3-intent-success:active, .bp3-html-select.bp3-minimal select.bp3-intent-success.bp3-active,
    .bp3-select.bp3-minimal select.bp3-intent-success.bp3-active{
      background:rgba(15, 153, 96, 0.3);
      color:#0d8050; }
    .bp3-html-select.bp3-minimal select.bp3-intent-success:disabled,
    .bp3-select.bp3-minimal select.bp3-intent-success:disabled, .bp3-html-select.bp3-minimal select.bp3-intent-success.bp3-disabled,
    .bp3-select.bp3-minimal select.bp3-intent-success.bp3-disabled{
      background:none;
      color:rgba(13, 128, 80, 0.5); }
      .bp3-html-select.bp3-minimal select.bp3-intent-success:disabled.bp3-active,
      .bp3-select.bp3-minimal select.bp3-intent-success:disabled.bp3-active, .bp3-html-select.bp3-minimal select.bp3-intent-success.bp3-disabled.bp3-active,
      .bp3-select.bp3-minimal select.bp3-intent-success.bp3-disabled.bp3-active{
        background:rgba(15, 153, 96, 0.3); }
    .bp3-html-select.bp3-minimal select.bp3-intent-success .bp3-button-spinner .bp3-spinner-head, .bp3-select.bp3-minimal select.bp3-intent-success .bp3-button-spinner .bp3-spinner-head{
      stroke:#0d8050; }
    .bp3-dark .bp3-html-select.bp3-minimal select.bp3-intent-success, .bp3-html-select.bp3-minimal .bp3-dark select.bp3-intent-success,
    .bp3-dark .bp3-select.bp3-minimal select.bp3-intent-success, .bp3-select.bp3-minimal .bp3-dark select.bp3-intent-success{
      color:#3dcc91; }
      .bp3-dark .bp3-html-select.bp3-minimal select.bp3-intent-success:hover, .bp3-html-select.bp3-minimal .bp3-dark select.bp3-intent-success:hover,
      .bp3-dark .bp3-select.bp3-minimal select.bp3-intent-success:hover, .bp3-select.bp3-minimal .bp3-dark select.bp3-intent-success:hover{
        background:rgba(15, 153, 96, 0.2);
        color:#3dcc91; }
      .bp3-dark .bp3-html-select.bp3-minimal select.bp3-intent-success:active, .bp3-html-select.bp3-minimal .bp3-dark select.bp3-intent-success:active,
      .bp3-dark .bp3-select.bp3-minimal select.bp3-intent-success:active, .bp3-select.bp3-minimal .bp3-dark select.bp3-intent-success:active, .bp3-dark .bp3-html-select.bp3-minimal select.bp3-intent-success.bp3-active, .bp3-html-select.bp3-minimal .bp3-dark select.bp3-intent-success.bp3-active,
      .bp3-dark .bp3-select.bp3-minimal select.bp3-intent-success.bp3-active, .bp3-select.bp3-minimal .bp3-dark select.bp3-intent-success.bp3-active{
        background:rgba(15, 153, 96, 0.3);
        color:#3dcc91; }
      .bp3-dark .bp3-html-select.bp3-minimal select.bp3-intent-success:disabled, .bp3-html-select.bp3-minimal .bp3-dark select.bp3-intent-success:disabled,
      .bp3-dark .bp3-select.bp3-minimal select.bp3-intent-success:disabled, .bp3-select.bp3-minimal .bp3-dark select.bp3-intent-success:disabled, .bp3-dark .bp3-html-select.bp3-minimal select.bp3-intent-success.bp3-disabled, .bp3-html-select.bp3-minimal .bp3-dark select.bp3-intent-success.bp3-disabled,
      .bp3-dark .bp3-select.bp3-minimal select.bp3-intent-success.bp3-disabled, .bp3-select.bp3-minimal .bp3-dark select.bp3-intent-success.bp3-disabled{
        background:none;
        color:rgba(61, 204, 145, 0.5); }
        .bp3-dark .bp3-html-select.bp3-minimal select.bp3-intent-success:disabled.bp3-active, .bp3-html-select.bp3-minimal .bp3-dark select.bp3-intent-success:disabled.bp3-active,
        .bp3-dark .bp3-select.bp3-minimal select.bp3-intent-success:disabled.bp3-active, .bp3-select.bp3-minimal .bp3-dark select.bp3-intent-success:disabled.bp3-active, .bp3-dark .bp3-html-select.bp3-minimal select.bp3-intent-success.bp3-disabled.bp3-active, .bp3-html-select.bp3-minimal .bp3-dark select.bp3-intent-success.bp3-disabled.bp3-active,
        .bp3-dark .bp3-select.bp3-minimal select.bp3-intent-success.bp3-disabled.bp3-active, .bp3-select.bp3-minimal .bp3-dark select.bp3-intent-success.bp3-disabled.bp3-active{
          background:rgba(15, 153, 96, 0.3); }
  .bp3-html-select.bp3-minimal select.bp3-intent-warning,
  .bp3-select.bp3-minimal select.bp3-intent-warning{
    color:#bf7326; }
    .bp3-html-select.bp3-minimal select.bp3-intent-warning:hover,
    .bp3-select.bp3-minimal select.bp3-intent-warning:hover, .bp3-html-select.bp3-minimal select.bp3-intent-warning:active,
    .bp3-select.bp3-minimal select.bp3-intent-warning:active, .bp3-html-select.bp3-minimal select.bp3-intent-warning.bp3-active,
    .bp3-select.bp3-minimal select.bp3-intent-warning.bp3-active{
      background:none;
      -webkit-box-shadow:none;
              box-shadow:none;
      color:#bf7326; }
    .bp3-html-select.bp3-minimal select.bp3-intent-warning:hover,
    .bp3-select.bp3-minimal select.bp3-intent-warning:hover{
      background:rgba(217, 130, 43, 0.15);
      color:#bf7326; }
    .bp3-html-select.bp3-minimal select.bp3-intent-warning:active,
    .bp3-select.bp3-minimal select.bp3-intent-warning:active, .bp3-html-select.bp3-minimal select.bp3-intent-warning.bp3-active,
    .bp3-select.bp3-minimal select.bp3-intent-warning.bp3-active{
      background:rgba(217, 130, 43, 0.3);
      color:#bf7326; }
    .bp3-html-select.bp3-minimal select.bp3-intent-warning:disabled,
    .bp3-select.bp3-minimal select.bp3-intent-warning:disabled, .bp3-html-select.bp3-minimal select.bp3-intent-warning.bp3-disabled,
    .bp3-select.bp3-minimal select.bp3-intent-warning.bp3-disabled{
      background:none;
      color:rgba(191, 115, 38, 0.5); }
      .bp3-html-select.bp3-minimal select.bp3-intent-warning:disabled.bp3-active,
      .bp3-select.bp3-minimal select.bp3-intent-warning:disabled.bp3-active, .bp3-html-select.bp3-minimal select.bp3-intent-warning.bp3-disabled.bp3-active,
      .bp3-select.bp3-minimal select.bp3-intent-warning.bp3-disabled.bp3-active{
        background:rgba(217, 130, 43, 0.3); }
    .bp3-html-select.bp3-minimal select.bp3-intent-warning .bp3-button-spinner .bp3-spinner-head, .bp3-select.bp3-minimal select.bp3-intent-warning .bp3-button-spinner .bp3-spinner-head{
      stroke:#bf7326; }
    .bp3-dark .bp3-html-select.bp3-minimal select.bp3-intent-warning, .bp3-html-select.bp3-minimal .bp3-dark select.bp3-intent-warning,
    .bp3-dark .bp3-select.bp3-minimal select.bp3-intent-warning, .bp3-select.bp3-minimal .bp3-dark select.bp3-intent-warning{
      color:#ffb366; }
      .bp3-dark .bp3-html-select.bp3-minimal select.bp3-intent-warning:hover, .bp3-html-select.bp3-minimal .bp3-dark select.bp3-intent-warning:hover,
      .bp3-dark .bp3-select.bp3-minimal select.bp3-intent-warning:hover, .bp3-select.bp3-minimal .bp3-dark select.bp3-intent-warning:hover{
        background:rgba(217, 130, 43, 0.2);
        color:#ffb366; }
      .bp3-dark .bp3-html-select.bp3-minimal select.bp3-intent-warning:active, .bp3-html-select.bp3-minimal .bp3-dark select.bp3-intent-warning:active,
      .bp3-dark .bp3-select.bp3-minimal select.bp3-intent-warning:active, .bp3-select.bp3-minimal .bp3-dark select.bp3-intent-warning:active, .bp3-dark .bp3-html-select.bp3-minimal select.bp3-intent-warning.bp3-active, .bp3-html-select.bp3-minimal .bp3-dark select.bp3-intent-warning.bp3-active,
      .bp3-dark .bp3-select.bp3-minimal select.bp3-intent-warning.bp3-active, .bp3-select.bp3-minimal .bp3-dark select.bp3-intent-warning.bp3-active{
        background:rgba(217, 130, 43, 0.3);
        color:#ffb366; }
      .bp3-dark .bp3-html-select.bp3-minimal select.bp3-intent-warning:disabled, .bp3-html-select.bp3-minimal .bp3-dark select.bp3-intent-warning:disabled,
      .bp3-dark .bp3-select.bp3-minimal select.bp3-intent-warning:disabled, .bp3-select.bp3-minimal .bp3-dark select.bp3-intent-warning:disabled, .bp3-dark .bp3-html-select.bp3-minimal select.bp3-intent-warning.bp3-disabled, .bp3-html-select.bp3-minimal .bp3-dark select.bp3-intent-warning.bp3-disabled,
      .bp3-dark .bp3-select.bp3-minimal select.bp3-intent-warning.bp3-disabled, .bp3-select.bp3-minimal .bp3-dark select.bp3-intent-warning.bp3-disabled{
        background:none;
        color:rgba(255, 179, 102, 0.5); }
        .bp3-dark .bp3-html-select.bp3-minimal select.bp3-intent-warning:disabled.bp3-active, .bp3-html-select.bp3-minimal .bp3-dark select.bp3-intent-warning:disabled.bp3-active,
        .bp3-dark .bp3-select.bp3-minimal select.bp3-intent-warning:disabled.bp3-active, .bp3-select.bp3-minimal .bp3-dark select.bp3-intent-warning:disabled.bp3-active, .bp3-dark .bp3-html-select.bp3-minimal select.bp3-intent-warning.bp3-disabled.bp3-active, .bp3-html-select.bp3-minimal .bp3-dark select.bp3-intent-warning.bp3-disabled.bp3-active,
        .bp3-dark .bp3-select.bp3-minimal select.bp3-intent-warning.bp3-disabled.bp3-active, .bp3-select.bp3-minimal .bp3-dark select.bp3-intent-warning.bp3-disabled.bp3-active{
          background:rgba(217, 130, 43, 0.3); }
  .bp3-html-select.bp3-minimal select.bp3-intent-danger,
  .bp3-select.bp3-minimal select.bp3-intent-danger{
    color:#c23030; }
    .bp3-html-select.bp3-minimal select.bp3-intent-danger:hover,
    .bp3-select.bp3-minimal select.bp3-intent-danger:hover, .bp3-html-select.bp3-minimal select.bp3-intent-danger:active,
    .bp3-select.bp3-minimal select.bp3-intent-danger:active, .bp3-html-select.bp3-minimal select.bp3-intent-danger.bp3-active,
    .bp3-select.bp3-minimal select.bp3-intent-danger.bp3-active{
      background:none;
      -webkit-box-shadow:none;
              box-shadow:none;
      color:#c23030; }
    .bp3-html-select.bp3-minimal select.bp3-intent-danger:hover,
    .bp3-select.bp3-minimal select.bp3-intent-danger:hover{
      background:rgba(219, 55, 55, 0.15);
      color:#c23030; }
    .bp3-html-select.bp3-minimal select.bp3-intent-danger:active,
    .bp3-select.bp3-minimal select.bp3-intent-danger:active, .bp3-html-select.bp3-minimal select.bp3-intent-danger.bp3-active,
    .bp3-select.bp3-minimal select.bp3-intent-danger.bp3-active{
      background:rgba(219, 55, 55, 0.3);
      color:#c23030; }
    .bp3-html-select.bp3-minimal select.bp3-intent-danger:disabled,
    .bp3-select.bp3-minimal select.bp3-intent-danger:disabled, .bp3-html-select.bp3-minimal select.bp3-intent-danger.bp3-disabled,
    .bp3-select.bp3-minimal select.bp3-intent-danger.bp3-disabled{
      background:none;
      color:rgba(194, 48, 48, 0.5); }
      .bp3-html-select.bp3-minimal select.bp3-intent-danger:disabled.bp3-active,
      .bp3-select.bp3-minimal select.bp3-intent-danger:disabled.bp3-active, .bp3-html-select.bp3-minimal select.bp3-intent-danger.bp3-disabled.bp3-active,
      .bp3-select.bp3-minimal select.bp3-intent-danger.bp3-disabled.bp3-active{
        background:rgba(219, 55, 55, 0.3); }
    .bp3-html-select.bp3-minimal select.bp3-intent-danger .bp3-button-spinner .bp3-spinner-head, .bp3-select.bp3-minimal select.bp3-intent-danger .bp3-button-spinner .bp3-spinner-head{
      stroke:#c23030; }
    .bp3-dark .bp3-html-select.bp3-minimal select.bp3-intent-danger, .bp3-html-select.bp3-minimal .bp3-dark select.bp3-intent-danger,
    .bp3-dark .bp3-select.bp3-minimal select.bp3-intent-danger, .bp3-select.bp3-minimal .bp3-dark select.bp3-intent-danger{
      color:#ff7373; }
      .bp3-dark .bp3-html-select.bp3-minimal select.bp3-intent-danger:hover, .bp3-html-select.bp3-minimal .bp3-dark select.bp3-intent-danger:hover,
      .bp3-dark .bp3-select.bp3-minimal select.bp3-intent-danger:hover, .bp3-select.bp3-minimal .bp3-dark select.bp3-intent-danger:hover{
        background:rgba(219, 55, 55, 0.2);
        color:#ff7373; }
      .bp3-dark .bp3-html-select.bp3-minimal select.bp3-intent-danger:active, .bp3-html-select.bp3-minimal .bp3-dark select.bp3-intent-danger:active,
      .bp3-dark .bp3-select.bp3-minimal select.bp3-intent-danger:active, .bp3-select.bp3-minimal .bp3-dark select.bp3-intent-danger:active, .bp3-dark .bp3-html-select.bp3-minimal select.bp3-intent-danger.bp3-active, .bp3-html-select.bp3-minimal .bp3-dark select.bp3-intent-danger.bp3-active,
      .bp3-dark .bp3-select.bp3-minimal select.bp3-intent-danger.bp3-active, .bp3-select.bp3-minimal .bp3-dark select.bp3-intent-danger.bp3-active{
        background:rgba(219, 55, 55, 0.3);
        color:#ff7373; }
      .bp3-dark .bp3-html-select.bp3-minimal select.bp3-intent-danger:disabled, .bp3-html-select.bp3-minimal .bp3-dark select.bp3-intent-danger:disabled,
      .bp3-dark .bp3-select.bp3-minimal select.bp3-intent-danger:disabled, .bp3-select.bp3-minimal .bp3-dark select.bp3-intent-danger:disabled, .bp3-dark .bp3-html-select.bp3-minimal select.bp3-intent-danger.bp3-disabled, .bp3-html-select.bp3-minimal .bp3-dark select.bp3-intent-danger.bp3-disabled,
      .bp3-dark .bp3-select.bp3-minimal select.bp3-intent-danger.bp3-disabled, .bp3-select.bp3-minimal .bp3-dark select.bp3-intent-danger.bp3-disabled{
        background:none;
        color:rgba(255, 115, 115, 0.5); }
        .bp3-dark .bp3-html-select.bp3-minimal select.bp3-intent-danger:disabled.bp3-active, .bp3-html-select.bp3-minimal .bp3-dark select.bp3-intent-danger:disabled.bp3-active,
        .bp3-dark .bp3-select.bp3-minimal select.bp3-intent-danger:disabled.bp3-active, .bp3-select.bp3-minimal .bp3-dark select.bp3-intent-danger:disabled.bp3-active, .bp3-dark .bp3-html-select.bp3-minimal select.bp3-intent-danger.bp3-disabled.bp3-active, .bp3-html-select.bp3-minimal .bp3-dark select.bp3-intent-danger.bp3-disabled.bp3-active,
        .bp3-dark .bp3-select.bp3-minimal select.bp3-intent-danger.bp3-disabled.bp3-active, .bp3-select.bp3-minimal .bp3-dark select.bp3-intent-danger.bp3-disabled.bp3-active{
          background:rgba(219, 55, 55, 0.3); }

.bp3-html-select.bp3-large select,
.bp3-select.bp3-large select{
  font-size:16px;
  height:40px;
  padding-right:35px; }

.bp3-dark .bp3-html-select select, .bp3-dark .bp3-select select{
  background-color:#394b59;
  background-image:-webkit-gradient(linear, left top, left bottom, from(rgba(255, 255, 255, 0.05)), to(rgba(255, 255, 255, 0)));
  background-image:linear-gradient(to bottom, rgba(255, 255, 255, 0.05), rgba(255, 255, 255, 0));
  -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.4);
          box-shadow:0 0 0 1px rgba(16, 22, 26, 0.4);
  color:#f5f8fa; }
  .bp3-dark .bp3-html-select select:hover, .bp3-dark .bp3-select select:hover, .bp3-dark .bp3-html-select select:active, .bp3-dark .bp3-select select:active, .bp3-dark .bp3-html-select select.bp3-active, .bp3-dark .bp3-select select.bp3-active{
    color:#f5f8fa; }
  .bp3-dark .bp3-html-select select:hover, .bp3-dark .bp3-select select:hover{
    background-color:#30404d;
    -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.4);
            box-shadow:0 0 0 1px rgba(16, 22, 26, 0.4); }
  .bp3-dark .bp3-html-select select:active, .bp3-dark .bp3-select select:active, .bp3-dark .bp3-html-select select.bp3-active, .bp3-dark .bp3-select select.bp3-active{
    background-color:#202b33;
    background-image:none;
    -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.6), inset 0 1px 2px rgba(16, 22, 26, 0.2);
            box-shadow:0 0 0 1px rgba(16, 22, 26, 0.6), inset 0 1px 2px rgba(16, 22, 26, 0.2); }
  .bp3-dark .bp3-html-select select:disabled, .bp3-dark .bp3-select select:disabled, .bp3-dark .bp3-html-select select.bp3-disabled, .bp3-dark .bp3-select select.bp3-disabled{
    background-color:rgba(57, 75, 89, 0.5);
    background-image:none;
    -webkit-box-shadow:none;
            box-shadow:none;
    color:rgba(167, 182, 194, 0.6); }
    .bp3-dark .bp3-html-select select:disabled.bp3-active, .bp3-dark .bp3-select select:disabled.bp3-active, .bp3-dark .bp3-html-select select.bp3-disabled.bp3-active, .bp3-dark .bp3-select select.bp3-disabled.bp3-active{
      background:rgba(57, 75, 89, 0.7); }
  .bp3-dark .bp3-html-select select .bp3-button-spinner .bp3-spinner-head, .bp3-dark .bp3-select select .bp3-button-spinner .bp3-spinner-head{
    background:rgba(16, 22, 26, 0.5);
    stroke:#8a9ba8; }

.bp3-html-select select:disabled,
.bp3-select select:disabled{
  background-color:rgba(206, 217, 224, 0.5);
  -webkit-box-shadow:none;
          box-shadow:none;
  color:rgba(92, 112, 128, 0.6);
  cursor:not-allowed; }

.bp3-html-select .bp3-icon,
.bp3-select .bp3-icon, .bp3-select::after{
  color:#5c7080;
  pointer-events:none;
  position:absolute;
  right:7px;
  top:7px; }
  .bp3-html-select .bp3-disabled.bp3-icon,
  .bp3-select .bp3-disabled.bp3-icon, .bp3-disabled.bp3-select::after{
    color:rgba(92, 112, 128, 0.6); }
.bp3-html-select,
.bp3-select{
  display:inline-block;
  letter-spacing:normal;
  position:relative;
  vertical-align:middle; }
  .bp3-html-select select::-ms-expand,
  .bp3-select select::-ms-expand{
    display:none; }
  .bp3-html-select .bp3-icon,
  .bp3-select .bp3-icon{
    color:#5c7080; }
    .bp3-html-select .bp3-icon:hover,
    .bp3-select .bp3-icon:hover{
      color:#182026; }
    .bp3-dark .bp3-html-select .bp3-icon, .bp3-dark
    .bp3-select .bp3-icon{
      color:#a7b6c2; }
      .bp3-dark .bp3-html-select .bp3-icon:hover, .bp3-dark
      .bp3-select .bp3-icon:hover{
        color:#f5f8fa; }
  .bp3-html-select.bp3-large::after,
  .bp3-html-select.bp3-large .bp3-icon,
  .bp3-select.bp3-large::after,
  .bp3-select.bp3-large .bp3-icon{
    right:12px;
    top:12px; }
  .bp3-html-select.bp3-fill,
  .bp3-html-select.bp3-fill select,
  .bp3-select.bp3-fill,
  .bp3-select.bp3-fill select{
    width:100%; }
  .bp3-dark .bp3-html-select option, .bp3-dark
  .bp3-select option{
    background-color:#30404d;
    color:#f5f8fa; }
  .bp3-dark .bp3-html-select option:disabled, .bp3-dark
  .bp3-select option:disabled{
    color:rgba(167, 182, 194, 0.6); }
  .bp3-dark .bp3-html-select::after, .bp3-dark
  .bp3-select::after{
    color:#a7b6c2; }

.bp3-select::after{
  font-family:"Icons16", sans-serif;
  font-size:16px;
  font-style:normal;
  font-weight:400;
  line-height:1;
  -moz-osx-font-smoothing:grayscale;
  -webkit-font-smoothing:antialiased;
  content:""; }
.bp3-running-text table, table.bp3-html-table{
  border-spacing:0;
  font-size:14px; }
  .bp3-running-text table th, table.bp3-html-table th,
  .bp3-running-text table td,
  table.bp3-html-table td{
    padding:11px;
    text-align:left;
    vertical-align:top; }
  .bp3-running-text table th, table.bp3-html-table th{
    color:#182026;
    font-weight:600; }
  
  .bp3-running-text table td,
  table.bp3-html-table td{
    color:#182026; }
  .bp3-running-text table tbody tr:first-child th, table.bp3-html-table tbody tr:first-child th,
  .bp3-running-text table tbody tr:first-child td,
  table.bp3-html-table tbody tr:first-child td,
  .bp3-running-text table tfoot tr:first-child th,
  table.bp3-html-table tfoot tr:first-child th,
  .bp3-running-text table tfoot tr:first-child td,
  table.bp3-html-table tfoot tr:first-child td{
    -webkit-box-shadow:inset 0 1px 0 0 rgba(16, 22, 26, 0.15);
            box-shadow:inset 0 1px 0 0 rgba(16, 22, 26, 0.15); }
  .bp3-dark .bp3-running-text table th, .bp3-running-text .bp3-dark table th, .bp3-dark table.bp3-html-table th{
    color:#f5f8fa; }
  .bp3-dark .bp3-running-text table td, .bp3-running-text .bp3-dark table td, .bp3-dark table.bp3-html-table td{
    color:#f5f8fa; }
  .bp3-dark .bp3-running-text table tbody tr:first-child th, .bp3-running-text .bp3-dark table tbody tr:first-child th, .bp3-dark table.bp3-html-table tbody tr:first-child th,
  .bp3-dark .bp3-running-text table tbody tr:first-child td,
  .bp3-running-text .bp3-dark table tbody tr:first-child td,
  .bp3-dark table.bp3-html-table tbody tr:first-child td,
  .bp3-dark .bp3-running-text table tfoot tr:first-child th,
  .bp3-running-text .bp3-dark table tfoot tr:first-child th,
  .bp3-dark table.bp3-html-table tfoot tr:first-child th,
  .bp3-dark .bp3-running-text table tfoot tr:first-child td,
  .bp3-running-text .bp3-dark table tfoot tr:first-child td,
  .bp3-dark table.bp3-html-table tfoot tr:first-child td{
    -webkit-box-shadow:inset 0 1px 0 0 rgba(255, 255, 255, 0.15);
            box-shadow:inset 0 1px 0 0 rgba(255, 255, 255, 0.15); }

table.bp3-html-table.bp3-html-table-condensed th,
table.bp3-html-table.bp3-html-table-condensed td, table.bp3-html-table.bp3-small th,
table.bp3-html-table.bp3-small td{
  padding-bottom:6px;
  padding-top:6px; }

table.bp3-html-table.bp3-html-table-striped tbody tr:nth-child(odd) td{
  background:rgba(191, 204, 214, 0.15); }

table.bp3-html-table.bp3-html-table-bordered th:not(:first-child){
  -webkit-box-shadow:inset 1px 0 0 0 rgba(16, 22, 26, 0.15);
          box-shadow:inset 1px 0 0 0 rgba(16, 22, 26, 0.15); }

table.bp3-html-table.bp3-html-table-bordered tbody tr td,
table.bp3-html-table.bp3-html-table-bordered tfoot tr td{
  -webkit-box-shadow:inset 0 1px 0 0 rgba(16, 22, 26, 0.15);
          box-shadow:inset 0 1px 0 0 rgba(16, 22, 26, 0.15); }
  table.bp3-html-table.bp3-html-table-bordered tbody tr td:not(:first-child),
  table.bp3-html-table.bp3-html-table-bordered tfoot tr td:not(:first-child){
    -webkit-box-shadow:inset 1px 1px 0 0 rgba(16, 22, 26, 0.15);
            box-shadow:inset 1px 1px 0 0 rgba(16, 22, 26, 0.15); }

table.bp3-html-table.bp3-html-table-bordered.bp3-html-table-striped tbody tr:not(:first-child) td{
  -webkit-box-shadow:none;
          box-shadow:none; }
  table.bp3-html-table.bp3-html-table-bordered.bp3-html-table-striped tbody tr:not(:first-child) td:not(:first-child){
    -webkit-box-shadow:inset 1px 0 0 0 rgba(16, 22, 26, 0.15);
            box-shadow:inset 1px 0 0 0 rgba(16, 22, 26, 0.15); }

table.bp3-html-table.bp3-interactive tbody tr:hover td{
  background-color:rgba(191, 204, 214, 0.3);
  cursor:pointer; }

table.bp3-html-table.bp3-interactive tbody tr:active td{
  background-color:rgba(191, 204, 214, 0.4); }

.bp3-dark table.bp3-html-table{ }
  .bp3-dark table.bp3-html-table.bp3-html-table-striped tbody tr:nth-child(odd) td{
    background:rgba(92, 112, 128, 0.15); }
  .bp3-dark table.bp3-html-table.bp3-html-table-bordered th:not(:first-child){
    -webkit-box-shadow:inset 1px 0 0 0 rgba(255, 255, 255, 0.15);
            box-shadow:inset 1px 0 0 0 rgba(255, 255, 255, 0.15); }
  .bp3-dark table.bp3-html-table.bp3-html-table-bordered tbody tr td,
  .bp3-dark table.bp3-html-table.bp3-html-table-bordered tfoot tr td{
    -webkit-box-shadow:inset 0 1px 0 0 rgba(255, 255, 255, 0.15);
            box-shadow:inset 0 1px 0 0 rgba(255, 255, 255, 0.15); }
    .bp3-dark table.bp3-html-table.bp3-html-table-bordered tbody tr td:not(:first-child),
    .bp3-dark table.bp3-html-table.bp3-html-table-bordered tfoot tr td:not(:first-child){
      -webkit-box-shadow:inset 1px 1px 0 0 rgba(255, 255, 255, 0.15);
              box-shadow:inset 1px 1px 0 0 rgba(255, 255, 255, 0.15); }
  .bp3-dark table.bp3-html-table.bp3-html-table-bordered.bp3-html-table-striped tbody tr:not(:first-child) td{
    -webkit-box-shadow:inset 1px 0 0 0 rgba(255, 255, 255, 0.15);
            box-shadow:inset 1px 0 0 0 rgba(255, 255, 255, 0.15); }
    .bp3-dark table.bp3-html-table.bp3-html-table-bordered.bp3-html-table-striped tbody tr:not(:first-child) td:first-child{
      -webkit-box-shadow:none;
              box-shadow:none; }
  .bp3-dark table.bp3-html-table.bp3-interactive tbody tr:hover td{
    background-color:rgba(92, 112, 128, 0.3);
    cursor:pointer; }
  .bp3-dark table.bp3-html-table.bp3-interactive tbody tr:active td{
    background-color:rgba(92, 112, 128, 0.4); }

.bp3-key-combo{
  display:-webkit-box;
  display:-ms-flexbox;
  display:flex;
  -webkit-box-orient:horizontal;
  -webkit-box-direction:normal;
      -ms-flex-direction:row;
          flex-direction:row;
  -webkit-box-align:center;
      -ms-flex-align:center;
          align-items:center; }
  .bp3-key-combo > *{
    -webkit-box-flex:0;
        -ms-flex-positive:0;
            flex-grow:0;
    -ms-flex-negative:0;
        flex-shrink:0; }
  .bp3-key-combo > .bp3-fill{
    -webkit-box-flex:1;
        -ms-flex-positive:1;
            flex-grow:1;
    -ms-flex-negative:1;
        flex-shrink:1; }
  .bp3-key-combo::before,
  .bp3-key-combo > *{
    margin-right:5px; }
  .bp3-key-combo:empty::before,
  .bp3-key-combo > :last-child{
    margin-right:0; }

.bp3-hotkey-dialog{
  padding-bottom:0;
  top:40px; }
  .bp3-hotkey-dialog .bp3-dialog-body{
    margin:0;
    padding:0; }
  .bp3-hotkey-dialog .bp3-hotkey-label{
    -webkit-box-flex:1;
        -ms-flex-positive:1;
            flex-grow:1; }

.bp3-hotkey-column{
  margin:auto;
  max-height:80vh;
  overflow-y:auto;
  padding:30px; }
  .bp3-hotkey-column .bp3-heading{
    margin-bottom:20px; }
    .bp3-hotkey-column .bp3-heading:not(:first-child){
      margin-top:40px; }

.bp3-hotkey{
  -webkit-box-align:center;
      -ms-flex-align:center;
          align-items:center;
  display:-webkit-box;
  display:-ms-flexbox;
  display:flex;
  -webkit-box-pack:justify;
      -ms-flex-pack:justify;
          justify-content:space-between;
  margin-left:0;
  margin-right:0; }
  .bp3-hotkey:not(:last-child){
    margin-bottom:10px; }
.bp3-icon{
  display:inline-block;
  -webkit-box-flex:0;
      -ms-flex:0 0 auto;
          flex:0 0 auto;
  vertical-align:text-bottom; }
  .bp3-icon:not(:empty)::before{
    content:"" !important;
    content:unset !important; }
  .bp3-icon > svg{
    display:block; }
    .bp3-icon > svg:not([fill]){
      fill:currentColor; }

.bp3-icon.bp3-intent-primary, .bp3-icon-standard.bp3-intent-primary, .bp3-icon-large.bp3-intent-primary{
  color:#106ba3; }
  .bp3-dark .bp3-icon.bp3-intent-primary, .bp3-dark .bp3-icon-standard.bp3-intent-primary, .bp3-dark .bp3-icon-large.bp3-intent-primary{
    color:#48aff0; }

.bp3-icon.bp3-intent-success, .bp3-icon-standard.bp3-intent-success, .bp3-icon-large.bp3-intent-success{
  color:#0d8050; }
  .bp3-dark .bp3-icon.bp3-intent-success, .bp3-dark .bp3-icon-standard.bp3-intent-success, .bp3-dark .bp3-icon-large.bp3-intent-success{
    color:#3dcc91; }

.bp3-icon.bp3-intent-warning, .bp3-icon-standard.bp3-intent-warning, .bp3-icon-large.bp3-intent-warning{
  color:#bf7326; }
  .bp3-dark .bp3-icon.bp3-intent-warning, .bp3-dark .bp3-icon-standard.bp3-intent-warning, .bp3-dark .bp3-icon-large.bp3-intent-warning{
    color:#ffb366; }

.bp3-icon.bp3-intent-danger, .bp3-icon-standard.bp3-intent-danger, .bp3-icon-large.bp3-intent-danger{
  color:#c23030; }
  .bp3-dark .bp3-icon.bp3-intent-danger, .bp3-dark .bp3-icon-standard.bp3-intent-danger, .bp3-dark .bp3-icon-large.bp3-intent-danger{
    color:#ff7373; }

span.bp3-icon-standard{
  font-family:"Icons16", sans-serif;
  font-size:16px;
  font-style:normal;
  font-weight:400;
  line-height:1;
  -moz-osx-font-smoothing:grayscale;
  -webkit-font-smoothing:antialiased;
  display:inline-block; }

span.bp3-icon-large{
  font-family:"Icons20", sans-serif;
  font-size:20px;
  font-style:normal;
  font-weight:400;
  line-height:1;
  -moz-osx-font-smoothing:grayscale;
  -webkit-font-smoothing:antialiased;
  display:inline-block; }

span.bp3-icon:empty{
  font-family:"Icons20";
  font-size:inherit;
  font-style:normal;
  font-weight:400;
  line-height:1; }
  span.bp3-icon:empty::before{
    -moz-osx-font-smoothing:grayscale;
    -webkit-font-smoothing:antialiased; }

.bp3-icon-add::before{
  content:""; }

.bp3-icon-add-column-left::before{
  content:""; }

.bp3-icon-add-column-right::before{
  content:""; }

.bp3-icon-add-row-bottom::before{
  content:""; }

.bp3-icon-add-row-top::before{
  content:""; }

.bp3-icon-add-to-artifact::before{
  content:""; }

.bp3-icon-add-to-folder::before{
  content:""; }

.bp3-icon-airplane::before{
  content:""; }

.bp3-icon-align-center::before{
  content:""; }

.bp3-icon-align-justify::before{
  content:""; }

.bp3-icon-align-left::before{
  content:""; }

.bp3-icon-align-right::before{
  content:""; }

.bp3-icon-alignment-bottom::before{
  content:""; }

.bp3-icon-alignment-horizontal-center::before{
  content:""; }

.bp3-icon-alignment-left::before{
  content:""; }

.bp3-icon-alignment-right::before{
  content:""; }

.bp3-icon-alignment-top::before{
  content:""; }

.bp3-icon-alignment-vertical-center::before{
  content:""; }

.bp3-icon-annotation::before{
  content:""; }

.bp3-icon-application::before{
  content:""; }

.bp3-icon-applications::before{
  content:""; }

.bp3-icon-archive::before{
  content:""; }

.bp3-icon-arrow-bottom-left::before{
  content:"↙"; }

.bp3-icon-arrow-bottom-right::before{
  content:"↘"; }

.bp3-icon-arrow-down::before{
  content:"↓"; }

.bp3-icon-arrow-left::before{
  content:"←"; }

.bp3-icon-arrow-right::before{
  content:"→"; }

.bp3-icon-arrow-top-left::before{
  content:"↖"; }

.bp3-icon-arrow-top-right::before{
  content:"↗"; }

.bp3-icon-arrow-up::before{
  content:"↑"; }

.bp3-icon-arrows-horizontal::before{
  content:"↔"; }

.bp3-icon-arrows-vertical::before{
  content:"↕"; }

.bp3-icon-asterisk::before{
  content:"*"; }

.bp3-icon-automatic-updates::before{
  content:""; }

.bp3-icon-badge::before{
  content:""; }

.bp3-icon-ban-circle::before{
  content:""; }

.bp3-icon-bank-account::before{
  content:""; }

.bp3-icon-barcode::before{
  content:""; }

.bp3-icon-blank::before{
  content:""; }

.bp3-icon-blocked-person::before{
  content:""; }

.bp3-icon-bold::before{
  content:""; }

.bp3-icon-book::before{
  content:""; }

.bp3-icon-bookmark::before{
  content:""; }

.bp3-icon-box::before{
  content:""; }

.bp3-icon-briefcase::before{
  content:""; }

.bp3-icon-bring-data::before{
  content:""; }

.bp3-icon-build::before{
  content:""; }

.bp3-icon-calculator::before{
  content:""; }

.bp3-icon-calendar::before{
  content:""; }

.bp3-icon-camera::before{
  content:""; }

.bp3-icon-caret-down::before{
  content:"⌄"; }

.bp3-icon-caret-left::before{
  content:"〈"; }

.bp3-icon-caret-right::before{
  content:"〉"; }

.bp3-icon-caret-up::before{
  content:"⌃"; }

.bp3-icon-cell-tower::before{
  content:""; }

.bp3-icon-changes::before{
  content:""; }

.bp3-icon-chart::before{
  content:""; }

.bp3-icon-chat::before{
  content:""; }

.bp3-icon-chevron-backward::before{
  content:""; }

.bp3-icon-chevron-down::before{
  content:""; }

.bp3-icon-chevron-forward::before{
  content:""; }

.bp3-icon-chevron-left::before{
  content:""; }

.bp3-icon-chevron-right::before{
  content:""; }

.bp3-icon-chevron-up::before{
  content:""; }

.bp3-icon-circle::before{
  content:""; }

.bp3-icon-circle-arrow-down::before{
  content:""; }

.bp3-icon-circle-arrow-left::before{
  content:""; }

.bp3-icon-circle-arrow-right::before{
  content:""; }

.bp3-icon-circle-arrow-up::before{
  content:""; }

.bp3-icon-citation::before{
  content:""; }

.bp3-icon-clean::before{
  content:""; }

.bp3-icon-clipboard::before{
  content:""; }

.bp3-icon-cloud::before{
  content:"☁"; }

.bp3-icon-cloud-download::before{
  content:""; }

.bp3-icon-cloud-upload::before{
  content:""; }

.bp3-icon-code::before{
  content:""; }

.bp3-icon-code-block::before{
  content:""; }

.bp3-icon-cog::before{
  content:""; }

.bp3-icon-collapse-all::before{
  content:""; }

.bp3-icon-column-layout::before{
  content:""; }

.bp3-icon-comment::before{
  content:""; }

.bp3-icon-comparison::before{
  content:""; }

.bp3-icon-compass::before{
  content:""; }

.bp3-icon-compressed::before{
  content:""; }

.bp3-icon-confirm::before{
  content:""; }

.bp3-icon-console::before{
  content:""; }

.bp3-icon-contrast::before{
  content:""; }

.bp3-icon-control::before{
  content:""; }

.bp3-icon-credit-card::before{
  content:""; }

.bp3-icon-cross::before{
  content:"✗"; }

.bp3-icon-crown::before{
  content:""; }

.bp3-icon-cube::before{
  content:""; }

.bp3-icon-cube-add::before{
  content:""; }

.bp3-icon-cube-remove::before{
  content:""; }

.bp3-icon-curved-range-chart::before{
  content:""; }

.bp3-icon-cut::before{
  content:""; }

.bp3-icon-dashboard::before{
  content:""; }

.bp3-icon-data-lineage::before{
  content:""; }

.bp3-icon-database::before{
  content:""; }

.bp3-icon-delete::before{
  content:""; }

.bp3-icon-delta::before{
  content:"Δ"; }

.bp3-icon-derive-column::before{
  content:""; }

.bp3-icon-desktop::before{
  content:""; }

.bp3-icon-diagnosis::before{
  content:""; }

.bp3-icon-diagram-tree::before{
  content:""; }

.bp3-icon-direction-left::before{
  content:""; }

.bp3-icon-direction-right::before{
  content:""; }

.bp3-icon-disable::before{
  content:""; }

.bp3-icon-document::before{
  content:""; }

.bp3-icon-document-open::before{
  content:""; }

.bp3-icon-document-share::before{
  content:""; }

.bp3-icon-dollar::before{
  content:"$"; }

.bp3-icon-dot::before{
  content:"•"; }

.bp3-icon-double-caret-horizontal::before{
  content:""; }

.bp3-icon-double-caret-vertical::before{
  content:""; }

.bp3-icon-double-chevron-down::before{
  content:""; }

.bp3-icon-double-chevron-left::before{
  content:""; }

.bp3-icon-double-chevron-right::before{
  content:""; }

.bp3-icon-double-chevron-up::before{
  content:""; }

.bp3-icon-doughnut-chart::before{
  content:""; }

.bp3-icon-download::before{
  content:""; }

.bp3-icon-drag-handle-horizontal::before{
  content:""; }

.bp3-icon-drag-handle-vertical::before{
  content:""; }

.bp3-icon-draw::before{
  content:""; }

.bp3-icon-drive-time::before{
  content:""; }

.bp3-icon-duplicate::before{
  content:""; }

.bp3-icon-edit::before{
  content:"✎"; }

.bp3-icon-eject::before{
  content:"⏏"; }

.bp3-icon-endorsed::before{
  content:""; }

.bp3-icon-envelope::before{
  content:"✉"; }

.bp3-icon-equals::before{
  content:""; }

.bp3-icon-eraser::before{
  content:""; }

.bp3-icon-error::before{
  content:""; }

.bp3-icon-euro::before{
  content:"€"; }

.bp3-icon-exchange::before{
  content:""; }

.bp3-icon-exclude-row::before{
  content:""; }

.bp3-icon-expand-all::before{
  content:""; }

.bp3-icon-export::before{
  content:""; }

.bp3-icon-eye-off::before{
  content:""; }

.bp3-icon-eye-on::before{
  content:""; }

.bp3-icon-eye-open::before{
  content:""; }

.bp3-icon-fast-backward::before{
  content:""; }

.bp3-icon-fast-forward::before{
  content:""; }

.bp3-icon-feed::before{
  content:""; }

.bp3-icon-feed-subscribed::before{
  content:""; }

.bp3-icon-film::before{
  content:""; }

.bp3-icon-filter::before{
  content:""; }

.bp3-icon-filter-keep::before{
  content:""; }

.bp3-icon-filter-list::before{
  content:""; }

.bp3-icon-filter-open::before{
  content:""; }

.bp3-icon-filter-remove::before{
  content:""; }

.bp3-icon-flag::before{
  content:"⚑"; }

.bp3-icon-flame::before{
  content:""; }

.bp3-icon-flash::before{
  content:""; }

.bp3-icon-floppy-disk::before{
  content:""; }

.bp3-icon-flow-branch::before{
  content:""; }

.bp3-icon-flow-end::before{
  content:""; }

.bp3-icon-flow-linear::before{
  content:""; }

.bp3-icon-flow-review::before{
  content:""; }

.bp3-icon-flow-review-branch::before{
  content:""; }

.bp3-icon-flows::before{
  content:""; }

.bp3-icon-folder-close::before{
  content:""; }

.bp3-icon-folder-new::before{
  content:""; }

.bp3-icon-folder-open::before{
  content:""; }

.bp3-icon-folder-shared::before{
  content:""; }

.bp3-icon-folder-shared-open::before{
  content:""; }

.bp3-icon-follower::before{
  content:""; }

.bp3-icon-following::before{
  content:""; }

.bp3-icon-font::before{
  content:""; }

.bp3-icon-fork::before{
  content:""; }

.bp3-icon-form::before{
  content:""; }

.bp3-icon-full-circle::before{
  content:""; }

.bp3-icon-full-stacked-chart::before{
  content:""; }

.bp3-icon-fullscreen::before{
  content:""; }

.bp3-icon-function::before{
  content:""; }

.bp3-icon-gantt-chart::before{
  content:""; }

.bp3-icon-geolocation::before{
  content:""; }

.bp3-icon-geosearch::before{
  content:""; }

.bp3-icon-git-branch::before{
  content:""; }

.bp3-icon-git-commit::before{
  content:""; }

.bp3-icon-git-merge::before{
  content:""; }

.bp3-icon-git-new-branch::before{
  content:""; }

.bp3-icon-git-pull::before{
  content:""; }

.bp3-icon-git-push::before{
  content:""; }

.bp3-icon-git-repo::before{
  content:""; }

.bp3-icon-glass::before{
  content:""; }

.bp3-icon-globe::before{
  content:""; }

.bp3-icon-globe-network::before{
  content:""; }

.bp3-icon-graph::before{
  content:""; }

.bp3-icon-graph-remove::before{
  content:""; }

.bp3-icon-greater-than::before{
  content:""; }

.bp3-icon-greater-than-or-equal-to::before{
  content:""; }

.bp3-icon-grid::before{
  content:""; }

.bp3-icon-grid-view::before{
  content:""; }

.bp3-icon-group-objects::before{
  content:""; }

.bp3-icon-grouped-bar-chart::before{
  content:""; }

.bp3-icon-hand::before{
  content:""; }

.bp3-icon-hand-down::before{
  content:""; }

.bp3-icon-hand-left::before{
  content:""; }

.bp3-icon-hand-right::before{
  content:""; }

.bp3-icon-hand-up::before{
  content:""; }

.bp3-icon-header::before{
  content:""; }

.bp3-icon-header-one::before{
  content:""; }

.bp3-icon-header-two::before{
  content:""; }

.bp3-icon-headset::before{
  content:""; }

.bp3-icon-heart::before{
  content:"♥"; }

.bp3-icon-heart-broken::before{
  content:""; }

.bp3-icon-heat-grid::before{
  content:""; }

.bp3-icon-heatmap::before{
  content:""; }

.bp3-icon-help::before{
  content:"?"; }

.bp3-icon-helper-management::before{
  content:""; }

.bp3-icon-highlight::before{
  content:""; }

.bp3-icon-history::before{
  content:""; }

.bp3-icon-home::before{
  content:"⌂"; }

.bp3-icon-horizontal-bar-chart::before{
  content:""; }

.bp3-icon-horizontal-bar-chart-asc::before{
  content:""; }

.bp3-icon-horizontal-bar-chart-desc::before{
  content:""; }

.bp3-icon-horizontal-distribution::before{
  content:""; }

.bp3-icon-id-number::before{
  content:""; }

.bp3-icon-image-rotate-left::before{
  content:""; }

.bp3-icon-image-rotate-right::before{
  content:""; }

.bp3-icon-import::before{
  content:""; }

.bp3-icon-inbox::before{
  content:""; }

.bp3-icon-inbox-filtered::before{
  content:""; }

.bp3-icon-inbox-geo::before{
  content:""; }

.bp3-icon-inbox-search::before{
  content:""; }

.bp3-icon-inbox-update::before{
  content:""; }

.bp3-icon-info-sign::before{
  content:"ℹ"; }

.bp3-icon-inheritance::before{
  content:""; }

.bp3-icon-inner-join::before{
  content:""; }

.bp3-icon-insert::before{
  content:""; }

.bp3-icon-intersection::before{
  content:""; }

.bp3-icon-ip-address::before{
  content:""; }

.bp3-icon-issue::before{
  content:""; }

.bp3-icon-issue-closed::before{
  content:""; }

.bp3-icon-issue-new::before{
  content:""; }

.bp3-icon-italic::before{
  content:""; }

.bp3-icon-join-table::before{
  content:""; }

.bp3-icon-key::before{
  content:""; }

.bp3-icon-key-backspace::before{
  content:""; }

.bp3-icon-key-command::before{
  content:""; }

.bp3-icon-key-control::before{
  content:""; }

.bp3-icon-key-delete::before{
  content:""; }

.bp3-icon-key-enter::before{
  content:""; }

.bp3-icon-key-escape::before{
  content:""; }

.bp3-icon-key-option::before{
  content:""; }

.bp3-icon-key-shift::before{
  content:""; }

.bp3-icon-key-tab::before{
  content:""; }

.bp3-icon-known-vehicle::before{
  content:""; }

.bp3-icon-lab-test::before{
  content:""; }

.bp3-icon-label::before{
  content:""; }

.bp3-icon-layer::before{
  content:""; }

.bp3-icon-layers::before{
  content:""; }

.bp3-icon-layout::before{
  content:""; }

.bp3-icon-layout-auto::before{
  content:""; }

.bp3-icon-layout-balloon::before{
  content:""; }

.bp3-icon-layout-circle::before{
  content:""; }

.bp3-icon-layout-grid::before{
  content:""; }

.bp3-icon-layout-group-by::before{
  content:""; }

.bp3-icon-layout-hierarchy::before{
  content:""; }

.bp3-icon-layout-linear::before{
  content:""; }

.bp3-icon-layout-skew-grid::before{
  content:""; }

.bp3-icon-layout-sorted-clusters::before{
  content:""; }

.bp3-icon-learning::before{
  content:""; }

.bp3-icon-left-join::before{
  content:""; }

.bp3-icon-less-than::before{
  content:""; }

.bp3-icon-less-than-or-equal-to::before{
  content:""; }

.bp3-icon-lifesaver::before{
  content:""; }

.bp3-icon-lightbulb::before{
  content:""; }

.bp3-icon-link::before{
  content:""; }

.bp3-icon-list::before{
  content:"☰"; }

.bp3-icon-list-columns::before{
  content:""; }

.bp3-icon-list-detail-view::before{
  content:""; }

.bp3-icon-locate::before{
  content:""; }

.bp3-icon-lock::before{
  content:""; }

.bp3-icon-log-in::before{
  content:""; }

.bp3-icon-log-out::before{
  content:""; }

.bp3-icon-manual::before{
  content:""; }

.bp3-icon-manually-entered-data::before{
  content:""; }

.bp3-icon-map::before{
  content:""; }

.bp3-icon-map-create::before{
  content:""; }

.bp3-icon-map-marker::before{
  content:""; }

.bp3-icon-maximize::before{
  content:""; }

.bp3-icon-media::before{
  content:""; }

.bp3-icon-menu::before{
  content:""; }

.bp3-icon-menu-closed::before{
  content:""; }

.bp3-icon-menu-open::before{
  content:""; }

.bp3-icon-merge-columns::before{
  content:""; }

.bp3-icon-merge-links::before{
  content:""; }

.bp3-icon-minimize::before{
  content:""; }

.bp3-icon-minus::before{
  content:"−"; }

.bp3-icon-mobile-phone::before{
  content:""; }

.bp3-icon-mobile-video::before{
  content:""; }

.bp3-icon-moon::before{
  content:""; }

.bp3-icon-more::before{
  content:""; }

.bp3-icon-mountain::before{
  content:""; }

.bp3-icon-move::before{
  content:""; }

.bp3-icon-mugshot::before{
  content:""; }

.bp3-icon-multi-select::before{
  content:""; }

.bp3-icon-music::before{
  content:""; }

.bp3-icon-new-drawing::before{
  content:""; }

.bp3-icon-new-grid-item::before{
  content:""; }

.bp3-icon-new-layer::before{
  content:""; }

.bp3-icon-new-layers::before{
  content:""; }

.bp3-icon-new-link::before{
  content:""; }

.bp3-icon-new-object::before{
  content:""; }

.bp3-icon-new-person::before{
  content:""; }

.bp3-icon-new-prescription::before{
  content:""; }

.bp3-icon-new-text-box::before{
  content:""; }

.bp3-icon-ninja::before{
  content:""; }

.bp3-icon-not-equal-to::before{
  content:""; }

.bp3-icon-notifications::before{
  content:""; }

.bp3-icon-notifications-updated::before{
  content:""; }

.bp3-icon-numbered-list::before{
  content:""; }

.bp3-icon-numerical::before{
  content:""; }

.bp3-icon-office::before{
  content:""; }

.bp3-icon-offline::before{
  content:""; }

.bp3-icon-oil-field::before{
  content:""; }

.bp3-icon-one-column::before{
  content:""; }

.bp3-icon-outdated::before{
  content:""; }

.bp3-icon-page-layout::before{
  content:""; }

.bp3-icon-panel-stats::before{
  content:""; }

.bp3-icon-panel-table::before{
  content:""; }

.bp3-icon-paperclip::before{
  content:""; }

.bp3-icon-paragraph::before{
  content:""; }

.bp3-icon-path::before{
  content:""; }

.bp3-icon-path-search::before{
  content:""; }

.bp3-icon-pause::before{
  content:""; }

.bp3-icon-people::before{
  content:""; }

.bp3-icon-percentage::before{
  content:""; }

.bp3-icon-person::before{
  content:""; }

.bp3-icon-phone::before{
  content:"☎"; }

.bp3-icon-pie-chart::before{
  content:""; }

.bp3-icon-pin::before{
  content:""; }

.bp3-icon-pivot::before{
  content:""; }

.bp3-icon-pivot-table::before{
  content:""; }

.bp3-icon-play::before{
  content:""; }

.bp3-icon-plus::before{
  content:"+"; }

.bp3-icon-polygon-filter::before{
  content:""; }

.bp3-icon-power::before{
  content:""; }

.bp3-icon-predictive-analysis::before{
  content:""; }

.bp3-icon-prescription::before{
  content:""; }

.bp3-icon-presentation::before{
  content:""; }

.bp3-icon-print::before{
  content:"⎙"; }

.bp3-icon-projects::before{
  content:""; }

.bp3-icon-properties::before{
  content:""; }

.bp3-icon-property::before{
  content:""; }

.bp3-icon-publish-function::before{
  content:""; }

.bp3-icon-pulse::before{
  content:""; }

.bp3-icon-random::before{
  content:""; }

.bp3-icon-record::before{
  content:""; }

.bp3-icon-redo::before{
  content:""; }

.bp3-icon-refresh::before{
  content:""; }

.bp3-icon-regression-chart::before{
  content:""; }

.bp3-icon-remove::before{
  content:""; }

.bp3-icon-remove-column::before{
  content:""; }

.bp3-icon-remove-column-left::before{
  content:""; }

.bp3-icon-remove-column-right::before{
  content:""; }

.bp3-icon-remove-row-bottom::before{
  content:""; }

.bp3-icon-remove-row-top::before{
  content:""; }

.bp3-icon-repeat::before{
  content:""; }

.bp3-icon-reset::before{
  content:""; }

.bp3-icon-resolve::before{
  content:""; }

.bp3-icon-rig::before{
  content:""; }

.bp3-icon-right-join::before{
  content:""; }

.bp3-icon-ring::before{
  content:""; }

.bp3-icon-rotate-document::before{
  content:""; }

.bp3-icon-rotate-page::before{
  content:""; }

.bp3-icon-satellite::before{
  content:""; }

.bp3-icon-saved::before{
  content:""; }

.bp3-icon-scatter-plot::before{
  content:""; }

.bp3-icon-search::before{
  content:""; }

.bp3-icon-search-around::before{
  content:""; }

.bp3-icon-search-template::before{
  content:""; }

.bp3-icon-search-text::before{
  content:""; }

.bp3-icon-segmented-control::before{
  content:""; }

.bp3-icon-select::before{
  content:""; }

.bp3-icon-selection::before{
  content:"⦿"; }

.bp3-icon-send-to::before{
  content:""; }

.bp3-icon-send-to-graph::before{
  content:""; }

.bp3-icon-send-to-map::before{
  content:""; }

.bp3-icon-series-add::before{
  content:""; }

.bp3-icon-series-configuration::before{
  content:""; }

.bp3-icon-series-derived::before{
  content:""; }

.bp3-icon-series-filtered::before{
  content:""; }

.bp3-icon-series-search::before{
  content:""; }

.bp3-icon-settings::before{
  content:""; }

.bp3-icon-share::before{
  content:""; }

.bp3-icon-shield::before{
  content:""; }

.bp3-icon-shop::before{
  content:""; }

.bp3-icon-shopping-cart::before{
  content:""; }

.bp3-icon-signal-search::before{
  content:""; }

.bp3-icon-sim-card::before{
  content:""; }

.bp3-icon-slash::before{
  content:""; }

.bp3-icon-small-cross::before{
  content:""; }

.bp3-icon-small-minus::before{
  content:""; }

.bp3-icon-small-plus::before{
  content:""; }

.bp3-icon-small-tick::before{
  content:""; }

.bp3-icon-snowflake::before{
  content:""; }

.bp3-icon-social-media::before{
  content:""; }

.bp3-icon-sort::before{
  content:""; }

.bp3-icon-sort-alphabetical::before{
  content:""; }

.bp3-icon-sort-alphabetical-desc::before{
  content:""; }

.bp3-icon-sort-asc::before{
  content:""; }

.bp3-icon-sort-desc::before{
  content:""; }

.bp3-icon-sort-numerical::before{
  content:""; }

.bp3-icon-sort-numerical-desc::before{
  content:""; }

.bp3-icon-split-columns::before{
  content:""; }

.bp3-icon-square::before{
  content:""; }

.bp3-icon-stacked-chart::before{
  content:""; }

.bp3-icon-star::before{
  content:"★"; }

.bp3-icon-star-empty::before{
  content:"☆"; }

.bp3-icon-step-backward::before{
  content:""; }

.bp3-icon-step-chart::before{
  content:""; }

.bp3-icon-step-forward::before{
  content:""; }

.bp3-icon-stop::before{
  content:""; }

.bp3-icon-stopwatch::before{
  content:""; }

.bp3-icon-strikethrough::before{
  content:""; }

.bp3-icon-style::before{
  content:""; }

.bp3-icon-swap-horizontal::before{
  content:""; }

.bp3-icon-swap-vertical::before{
  content:""; }

.bp3-icon-symbol-circle::before{
  content:""; }

.bp3-icon-symbol-cross::before{
  content:""; }

.bp3-icon-symbol-diamond::before{
  content:""; }

.bp3-icon-symbol-square::before{
  content:""; }

.bp3-icon-symbol-triangle-down::before{
  content:""; }

.bp3-icon-symbol-triangle-up::before{
  content:""; }

.bp3-icon-tag::before{
  content:""; }

.bp3-icon-take-action::before{
  content:""; }

.bp3-icon-taxi::before{
  content:""; }

.bp3-icon-text-highlight::before{
  content:""; }

.bp3-icon-th::before{
  content:""; }

.bp3-icon-th-derived::before{
  content:""; }

.bp3-icon-th-disconnect::before{
  content:""; }

.bp3-icon-th-filtered::before{
  content:""; }

.bp3-icon-th-list::before{
  content:""; }

.bp3-icon-thumbs-down::before{
  content:""; }

.bp3-icon-thumbs-up::before{
  content:""; }

.bp3-icon-tick::before{
  content:"✓"; }

.bp3-icon-tick-circle::before{
  content:""; }

.bp3-icon-time::before{
  content:"⏲"; }

.bp3-icon-timeline-area-chart::before{
  content:""; }

.bp3-icon-timeline-bar-chart::before{
  content:""; }

.bp3-icon-timeline-events::before{
  content:""; }

.bp3-icon-timeline-line-chart::before{
  content:""; }

.bp3-icon-tint::before{
  content:""; }

.bp3-icon-torch::before{
  content:""; }

.bp3-icon-tractor::before{
  content:""; }

.bp3-icon-train::before{
  content:""; }

.bp3-icon-translate::before{
  content:""; }

.bp3-icon-trash::before{
  content:""; }

.bp3-icon-tree::before{
  content:""; }

.bp3-icon-trending-down::before{
  content:""; }

.bp3-icon-trending-up::before{
  content:""; }

.bp3-icon-truck::before{
  content:""; }

.bp3-icon-two-columns::before{
  content:""; }

.bp3-icon-unarchive::before{
  content:""; }

.bp3-icon-underline::before{
  content:"⎁"; }

.bp3-icon-undo::before{
  content:"⎌"; }

.bp3-icon-ungroup-objects::before{
  content:""; }

.bp3-icon-unknown-vehicle::before{
  content:""; }

.bp3-icon-unlock::before{
  content:""; }

.bp3-icon-unpin::before{
  content:""; }

.bp3-icon-unresolve::before{
  content:""; }

.bp3-icon-updated::before{
  content:""; }

.bp3-icon-upload::before{
  content:""; }

.bp3-icon-user::before{
  content:""; }

.bp3-icon-variable::before{
  content:""; }

.bp3-icon-vertical-bar-chart-asc::before{
  content:""; }

.bp3-icon-vertical-bar-chart-desc::before{
  content:""; }

.bp3-icon-vertical-distribution::before{
  content:""; }

.bp3-icon-video::before{
  content:""; }

.bp3-icon-volume-down::before{
  content:""; }

.bp3-icon-volume-off::before{
  content:""; }

.bp3-icon-volume-up::before{
  content:""; }

.bp3-icon-walk::before{
  content:""; }

.bp3-icon-warning-sign::before{
  content:""; }

.bp3-icon-waterfall-chart::before{
  content:""; }

.bp3-icon-widget::before{
  content:""; }

.bp3-icon-widget-button::before{
  content:""; }

.bp3-icon-widget-footer::before{
  content:""; }

.bp3-icon-widget-header::before{
  content:""; }

.bp3-icon-wrench::before{
  content:""; }

.bp3-icon-zoom-in::before{
  content:""; }

.bp3-icon-zoom-out::before{
  content:""; }

.bp3-icon-zoom-to-fit::before{
  content:""; }
.bp3-submenu > .bp3-popover-wrapper{
  display:block; }

.bp3-submenu .bp3-popover-target{
  display:block; }
  .bp3-submenu .bp3-popover-target.bp3-popover-open > .bp3-menu-item{ }

.bp3-submenu.bp3-popover{
  -webkit-box-shadow:none;
          box-shadow:none;
  padding:0 5px; }
  .bp3-submenu.bp3-popover > .bp3-popover-content{
    -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.1), 0 2px 4px rgba(16, 22, 26, 0.2), 0 8px 24px rgba(16, 22, 26, 0.2);
            box-shadow:0 0 0 1px rgba(16, 22, 26, 0.1), 0 2px 4px rgba(16, 22, 26, 0.2), 0 8px 24px rgba(16, 22, 26, 0.2); }
  .bp3-dark .bp3-submenu.bp3-popover, .bp3-submenu.bp3-popover.bp3-dark{
    -webkit-box-shadow:none;
            box-shadow:none; }
    .bp3-dark .bp3-submenu.bp3-popover > .bp3-popover-content, .bp3-submenu.bp3-popover.bp3-dark > .bp3-popover-content{
      -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.2), 0 2px 4px rgba(16, 22, 26, 0.4), 0 8px 24px rgba(16, 22, 26, 0.4);
              box-shadow:0 0 0 1px rgba(16, 22, 26, 0.2), 0 2px 4px rgba(16, 22, 26, 0.4), 0 8px 24px rgba(16, 22, 26, 0.4); }
.bp3-menu{
  background:#ffffff;
  border-radius:3px;
  color:#182026;
  list-style:none;
  margin:0;
  min-width:180px;
  padding:5px;
  text-align:left; }

.bp3-menu-divider{
  border-top:1px solid rgba(16, 22, 26, 0.15);
  display:block;
  margin:5px; }
  .bp3-dark .bp3-menu-divider{
    border-top-color:rgba(255, 255, 255, 0.15); }

.bp3-menu-item{
  display:-webkit-box;
  display:-ms-flexbox;
  display:flex;
  -webkit-box-orient:horizontal;
  -webkit-box-direction:normal;
      -ms-flex-direction:row;
          flex-direction:row;
  -webkit-box-align:start;
      -ms-flex-align:start;
          align-items:flex-start;
  border-radius:2px;
  color:inherit;
  line-height:20px;
  padding:5px 7px;
  text-decoration:none;
  -webkit-user-select:none;
     -moz-user-select:none;
      -ms-user-select:none;
          user-select:none; }
  .bp3-menu-item > *{
    -webkit-box-flex:0;
        -ms-flex-positive:0;
            flex-grow:0;
    -ms-flex-negative:0;
        flex-shrink:0; }
  .bp3-menu-item > .bp3-fill{
    -webkit-box-flex:1;
        -ms-flex-positive:1;
            flex-grow:1;
    -ms-flex-negative:1;
        flex-shrink:1; }
  .bp3-menu-item::before,
  .bp3-menu-item > *{
    margin-right:7px; }
  .bp3-menu-item:empty::before,
  .bp3-menu-item > :last-child{
    margin-right:0; }
  .bp3-menu-item > .bp3-fill{
    word-break:break-word; }
  .bp3-menu-item:hover, .bp3-submenu .bp3-popover-target.bp3-popover-open > .bp3-menu-item{
    background-color:rgba(167, 182, 194, 0.3);
    cursor:pointer;
    text-decoration:none; }
  .bp3-menu-item.bp3-disabled{
    background-color:inherit;
    color:rgba(92, 112, 128, 0.6);
    cursor:not-allowed; }
  .bp3-dark .bp3-menu-item{
    color:inherit; }
    .bp3-dark .bp3-menu-item:hover, .bp3-dark .bp3-submenu .bp3-popover-target.bp3-popover-open > .bp3-menu-item, .bp3-submenu .bp3-dark .bp3-popover-target.bp3-popover-open > .bp3-menu-item{
      background-color:rgba(138, 155, 168, 0.15);
      color:inherit; }
    .bp3-dark .bp3-menu-item.bp3-disabled{
      background-color:inherit;
      color:rgba(167, 182, 194, 0.6); }
  .bp3-menu-item.bp3-intent-primary{
    color:#106ba3; }
    .bp3-menu-item.bp3-intent-primary .bp3-icon{
      color:inherit; }
    .bp3-menu-item.bp3-intent-primary::before, .bp3-menu-item.bp3-intent-primary::after,
    .bp3-menu-item.bp3-intent-primary .bp3-menu-item-label{
      color:#106ba3; }
    .bp3-menu-item.bp3-intent-primary:hover, .bp3-submenu .bp3-popover-target.bp3-popover-open > .bp3-intent-primary.bp3-menu-item, .bp3-menu-item.bp3-intent-primary.bp3-active{
      background-color:#137cbd; }
    .bp3-menu-item.bp3-intent-primary:active{
      background-color:#106ba3; }
    .bp3-menu-item.bp3-intent-primary:hover, .bp3-submenu .bp3-popover-target.bp3-popover-open > .bp3-intent-primary.bp3-menu-item, .bp3-menu-item.bp3-intent-primary:hover::before, .bp3-submenu .bp3-popover-target.bp3-popover-open > .bp3-intent-primary.bp3-menu-item::before, .bp3-menu-item.bp3-intent-primary:hover::after, .bp3-submenu .bp3-popover-target.bp3-popover-open > .bp3-intent-primary.bp3-menu-item::after,
    .bp3-menu-item.bp3-intent-primary:hover .bp3-menu-item-label,
    .bp3-submenu .bp3-popover-target.bp3-popover-open > .bp3-intent-primary.bp3-menu-item .bp3-menu-item-label, .bp3-menu-item.bp3-intent-primary:active, .bp3-menu-item.bp3-intent-primary:active::before, .bp3-menu-item.bp3-intent-primary:active::after,
    .bp3-menu-item.bp3-intent-primary:active .bp3-menu-item-label, .bp3-menu-item.bp3-intent-primary.bp3-active, .bp3-menu-item.bp3-intent-primary.bp3-active::before, .bp3-menu-item.bp3-intent-primary.bp3-active::after,
    .bp3-menu-item.bp3-intent-primary.bp3-active .bp3-menu-item-label{
      color:#ffffff; }
  .bp3-menu-item.bp3-intent-success{
    color:#0d8050; }
    .bp3-menu-item.bp3-intent-success .bp3-icon{
      color:inherit; }
    .bp3-menu-item.bp3-intent-success::before, .bp3-menu-item.bp3-intent-success::after,
    .bp3-menu-item.bp3-intent-success .bp3-menu-item-label{
      color:#0d8050; }
    .bp3-menu-item.bp3-intent-success:hover, .bp3-submenu .bp3-popover-target.bp3-popover-open > .bp3-intent-success.bp3-menu-item, .bp3-menu-item.bp3-intent-success.bp3-active{
      background-color:#0f9960; }
    .bp3-menu-item.bp3-intent-success:active{
      background-color:#0d8050; }
    .bp3-menu-item.bp3-intent-success:hover, .bp3-submenu .bp3-popover-target.bp3-popover-open > .bp3-intent-success.bp3-menu-item, .bp3-menu-item.bp3-intent-success:hover::before, .bp3-submenu .bp3-popover-target.bp3-popover-open > .bp3-intent-success.bp3-menu-item::before, .bp3-menu-item.bp3-intent-success:hover::after, .bp3-submenu .bp3-popover-target.bp3-popover-open > .bp3-intent-success.bp3-menu-item::after,
    .bp3-menu-item.bp3-intent-success:hover .bp3-menu-item-label,
    .bp3-submenu .bp3-popover-target.bp3-popover-open > .bp3-intent-success.bp3-menu-item .bp3-menu-item-label, .bp3-menu-item.bp3-intent-success:active, .bp3-menu-item.bp3-intent-success:active::before, .bp3-menu-item.bp3-intent-success:active::after,
    .bp3-menu-item.bp3-intent-success:active .bp3-menu-item-label, .bp3-menu-item.bp3-intent-success.bp3-active, .bp3-menu-item.bp3-intent-success.bp3-active::before, .bp3-menu-item.bp3-intent-success.bp3-active::after,
    .bp3-menu-item.bp3-intent-success.bp3-active .bp3-menu-item-label{
      color:#ffffff; }
  .bp3-menu-item.bp3-intent-warning{
    color:#bf7326; }
    .bp3-menu-item.bp3-intent-warning .bp3-icon{
      color:inherit; }
    .bp3-menu-item.bp3-intent-warning::before, .bp3-menu-item.bp3-intent-warning::after,
    .bp3-menu-item.bp3-intent-warning .bp3-menu-item-label{
      color:#bf7326; }
    .bp3-menu-item.bp3-intent-warning:hover, .bp3-submenu .bp3-popover-target.bp3-popover-open > .bp3-intent-warning.bp3-menu-item, .bp3-menu-item.bp3-intent-warning.bp3-active{
      background-color:#d9822b; }
    .bp3-menu-item.bp3-intent-warning:active{
      background-color:#bf7326; }
    .bp3-menu-item.bp3-intent-warning:hover, .bp3-submenu .bp3-popover-target.bp3-popover-open > .bp3-intent-warning.bp3-menu-item, .bp3-menu-item.bp3-intent-warning:hover::before, .bp3-submenu .bp3-popover-target.bp3-popover-open > .bp3-intent-warning.bp3-menu-item::before, .bp3-menu-item.bp3-intent-warning:hover::after, .bp3-submenu .bp3-popover-target.bp3-popover-open > .bp3-intent-warning.bp3-menu-item::after,
    .bp3-menu-item.bp3-intent-warning:hover .bp3-menu-item-label,
    .bp3-submenu .bp3-popover-target.bp3-popover-open > .bp3-intent-warning.bp3-menu-item .bp3-menu-item-label, .bp3-menu-item.bp3-intent-warning:active, .bp3-menu-item.bp3-intent-warning:active::before, .bp3-menu-item.bp3-intent-warning:active::after,
    .bp3-menu-item.bp3-intent-warning:active .bp3-menu-item-label, .bp3-menu-item.bp3-intent-warning.bp3-active, .bp3-menu-item.bp3-intent-warning.bp3-active::before, .bp3-menu-item.bp3-intent-warning.bp3-active::after,
    .bp3-menu-item.bp3-intent-warning.bp3-active .bp3-menu-item-label{
      color:#ffffff; }
  .bp3-menu-item.bp3-intent-danger{
    color:#c23030; }
    .bp3-menu-item.bp3-intent-danger .bp3-icon{
      color:inherit; }
    .bp3-menu-item.bp3-intent-danger::before, .bp3-menu-item.bp3-intent-danger::after,
    .bp3-menu-item.bp3-intent-danger .bp3-menu-item-label{
      color:#c23030; }
    .bp3-menu-item.bp3-intent-danger:hover, .bp3-submenu .bp3-popover-target.bp3-popover-open > .bp3-intent-danger.bp3-menu-item, .bp3-menu-item.bp3-intent-danger.bp3-active{
      background-color:#db3737; }
    .bp3-menu-item.bp3-intent-danger:active{
      background-color:#c23030; }
    .bp3-menu-item.bp3-intent-danger:hover, .bp3-submenu .bp3-popover-target.bp3-popover-open > .bp3-intent-danger.bp3-menu-item, .bp3-menu-item.bp3-intent-danger:hover::before, .bp3-submenu .bp3-popover-target.bp3-popover-open > .bp3-intent-danger.bp3-menu-item::before, .bp3-menu-item.bp3-intent-danger:hover::after, .bp3-submenu .bp3-popover-target.bp3-popover-open > .bp3-intent-danger.bp3-menu-item::after,
    .bp3-menu-item.bp3-intent-danger:hover .bp3-menu-item-label,
    .bp3-submenu .bp3-popover-target.bp3-popover-open > .bp3-intent-danger.bp3-menu-item .bp3-menu-item-label, .bp3-menu-item.bp3-intent-danger:active, .bp3-menu-item.bp3-intent-danger:active::before, .bp3-menu-item.bp3-intent-danger:active::after,
    .bp3-menu-item.bp3-intent-danger:active .bp3-menu-item-label, .bp3-menu-item.bp3-intent-danger.bp3-active, .bp3-menu-item.bp3-intent-danger.bp3-active::before, .bp3-menu-item.bp3-intent-danger.bp3-active::after,
    .bp3-menu-item.bp3-intent-danger.bp3-active .bp3-menu-item-label{
      color:#ffffff; }
  .bp3-menu-item::before{
    font-family:"Icons16", sans-serif;
    font-size:16px;
    font-style:normal;
    font-weight:400;
    line-height:1;
    -moz-osx-font-smoothing:grayscale;
    -webkit-font-smoothing:antialiased;
    margin-right:7px; }
  .bp3-menu-item::before,
  .bp3-menu-item > .bp3-icon{
    color:#5c7080;
    margin-top:2px; }
  .bp3-menu-item .bp3-menu-item-label{
    color:#5c7080; }
  .bp3-menu-item:hover, .bp3-submenu .bp3-popover-target.bp3-popover-open > .bp3-menu-item{
    color:inherit; }
  .bp3-menu-item.bp3-active, .bp3-menu-item:active{
    background-color:rgba(115, 134, 148, 0.3); }
  .bp3-menu-item.bp3-disabled{
    background-color:inherit !important;
    color:rgba(92, 112, 128, 0.6) !important;
    cursor:not-allowed !important;
    outline:none !important; }
    .bp3-menu-item.bp3-disabled::before,
    .bp3-menu-item.bp3-disabled > .bp3-icon,
    .bp3-menu-item.bp3-disabled .bp3-menu-item-label{
      color:rgba(92, 112, 128, 0.6) !important; }
  .bp3-large .bp3-menu-item{
    font-size:16px;
    line-height:22px;
    padding:9px 7px; }
    .bp3-large .bp3-menu-item .bp3-icon{
      margin-top:3px; }
    .bp3-large .bp3-menu-item::before{
      font-family:"Icons20", sans-serif;
      font-size:20px;
      font-style:normal;
      font-weight:400;
      line-height:1;
      -moz-osx-font-smoothing:grayscale;
      -webkit-font-smoothing:antialiased;
      margin-right:10px;
      margin-top:1px; }

button.bp3-menu-item{
  background:none;
  border:none;
  text-align:left;
  width:100%; }
.bp3-menu-header{
  border-top:1px solid rgba(16, 22, 26, 0.15);
  display:block;
  margin:5px;
  cursor:default;
  padding-left:2px; }
  .bp3-dark .bp3-menu-header{
    border-top-color:rgba(255, 255, 255, 0.15); }
  .bp3-menu-header:first-of-type{
    border-top:none; }
  .bp3-menu-header > h6{
    color:#182026;
    font-weight:600;
    overflow:hidden;
    text-overflow:ellipsis;
    white-space:nowrap;
    word-wrap:normal;
    line-height:17px;
    margin:0;
    padding:10px 7px 0 1px; }
    .bp3-dark .bp3-menu-header > h6{
      color:#f5f8fa; }
  .bp3-menu-header:first-of-type > h6{
    padding-top:0; }
  .bp3-large .bp3-menu-header > h6{
    font-size:18px;
    padding-bottom:5px;
    padding-top:15px; }
  .bp3-large .bp3-menu-header:first-of-type > h6{
    padding-top:0; }

.bp3-dark .bp3-menu{
  background:#30404d;
  color:#f5f8fa; }

.bp3-dark .bp3-menu-item{ }
  .bp3-dark .bp3-menu-item.bp3-intent-primary{
    color:#48aff0; }
    .bp3-dark .bp3-menu-item.bp3-intent-primary .bp3-icon{
      color:inherit; }
    .bp3-dark .bp3-menu-item.bp3-intent-primary::before, .bp3-dark .bp3-menu-item.bp3-intent-primary::after,
    .bp3-dark .bp3-menu-item.bp3-intent-primary .bp3-menu-item-label{
      color:#48aff0; }
    .bp3-dark .bp3-menu-item.bp3-intent-primary:hover, .bp3-dark .bp3-submenu .bp3-popover-target.bp3-popover-open > .bp3-intent-primary.bp3-menu-item, .bp3-submenu .bp3-dark .bp3-popover-target.bp3-popover-open > .bp3-intent-primary.bp3-menu-item, .bp3-dark .bp3-menu-item.bp3-intent-primary.bp3-active{
      background-color:#137cbd; }
    .bp3-dark .bp3-menu-item.bp3-intent-primary:active{
      background-color:#106ba3; }
    .bp3-dark .bp3-menu-item.bp3-intent-primary:hover, .bp3-dark .bp3-submenu .bp3-popover-target.bp3-popover-open > .bp3-intent-primary.bp3-menu-item, .bp3-submenu .bp3-dark .bp3-popover-target.bp3-popover-open > .bp3-intent-primary.bp3-menu-item, .bp3-dark .bp3-menu-item.bp3-intent-primary:hover::before, .bp3-dark .bp3-submenu .bp3-popover-target.bp3-popover-open > .bp3-intent-primary.bp3-menu-item::before, .bp3-submenu .bp3-dark .bp3-popover-target.bp3-popover-open > .bp3-intent-primary.bp3-menu-item::before, .bp3-dark .bp3-menu-item.bp3-intent-primary:hover::after, .bp3-dark .bp3-submenu .bp3-popover-target.bp3-popover-open > .bp3-intent-primary.bp3-menu-item::after, .bp3-submenu .bp3-dark .bp3-popover-target.bp3-popover-open > .bp3-intent-primary.bp3-menu-item::after,
    .bp3-dark .bp3-menu-item.bp3-intent-primary:hover .bp3-menu-item-label,
    .bp3-dark .bp3-submenu .bp3-popover-target.bp3-popover-open > .bp3-intent-primary.bp3-menu-item .bp3-menu-item-label,
    .bp3-submenu .bp3-dark .bp3-popover-target.bp3-popover-open > .bp3-intent-primary.bp3-menu-item .bp3-menu-item-label, .bp3-dark .bp3-menu-item.bp3-intent-primary:active, .bp3-dark .bp3-menu-item.bp3-intent-primary:active::before, .bp3-dark .bp3-menu-item.bp3-intent-primary:active::after,
    .bp3-dark .bp3-menu-item.bp3-intent-primary:active .bp3-menu-item-label, .bp3-dark .bp3-menu-item.bp3-intent-primary.bp3-active, .bp3-dark .bp3-menu-item.bp3-intent-primary.bp3-active::before, .bp3-dark .bp3-menu-item.bp3-intent-primary.bp3-active::after,
    .bp3-dark .bp3-menu-item.bp3-intent-primary.bp3-active .bp3-menu-item-label{
      color:#ffffff; }
  .bp3-dark .bp3-menu-item.bp3-intent-success{
    color:#3dcc91; }
    .bp3-dark .bp3-menu-item.bp3-intent-success .bp3-icon{
      color:inherit; }
    .bp3-dark .bp3-menu-item.bp3-intent-success::before, .bp3-dark .bp3-menu-item.bp3-intent-success::after,
    .bp3-dark .bp3-menu-item.bp3-intent-success .bp3-menu-item-label{
      color:#3dcc91; }
    .bp3-dark .bp3-menu-item.bp3-intent-success:hover, .bp3-dark .bp3-submenu .bp3-popover-target.bp3-popover-open > .bp3-intent-success.bp3-menu-item, .bp3-submenu .bp3-dark .bp3-popover-target.bp3-popover-open > .bp3-intent-success.bp3-menu-item, .bp3-dark .bp3-menu-item.bp3-intent-success.bp3-active{
      background-color:#0f9960; }
    .bp3-dark .bp3-menu-item.bp3-intent-success:active{
      background-color:#0d8050; }
    .bp3-dark .bp3-menu-item.bp3-intent-success:hover, .bp3-dark .bp3-submenu .bp3-popover-target.bp3-popover-open > .bp3-intent-success.bp3-menu-item, .bp3-submenu .bp3-dark .bp3-popover-target.bp3-popover-open > .bp3-intent-success.bp3-menu-item, .bp3-dark .bp3-menu-item.bp3-intent-success:hover::before, .bp3-dark .bp3-submenu .bp3-popover-target.bp3-popover-open > .bp3-intent-success.bp3-menu-item::before, .bp3-submenu .bp3-dark .bp3-popover-target.bp3-popover-open > .bp3-intent-success.bp3-menu-item::before, .bp3-dark .bp3-menu-item.bp3-intent-success:hover::after, .bp3-dark .bp3-submenu .bp3-popover-target.bp3-popover-open > .bp3-intent-success.bp3-menu-item::after, .bp3-submenu .bp3-dark .bp3-popover-target.bp3-popover-open > .bp3-intent-success.bp3-menu-item::after,
    .bp3-dark .bp3-menu-item.bp3-intent-success:hover .bp3-menu-item-label,
    .bp3-dark .bp3-submenu .bp3-popover-target.bp3-popover-open > .bp3-intent-success.bp3-menu-item .bp3-menu-item-label,
    .bp3-submenu .bp3-dark .bp3-popover-target.bp3-popover-open > .bp3-intent-success.bp3-menu-item .bp3-menu-item-label, .bp3-dark .bp3-menu-item.bp3-intent-success:active, .bp3-dark .bp3-menu-item.bp3-intent-success:active::before, .bp3-dark .bp3-menu-item.bp3-intent-success:active::after,
    .bp3-dark .bp3-menu-item.bp3-intent-success:active .bp3-menu-item-label, .bp3-dark .bp3-menu-item.bp3-intent-success.bp3-active, .bp3-dark .bp3-menu-item.bp3-intent-success.bp3-active::before, .bp3-dark .bp3-menu-item.bp3-intent-success.bp3-active::after,
    .bp3-dark .bp3-menu-item.bp3-intent-success.bp3-active .bp3-menu-item-label{
      color:#ffffff; }
  .bp3-dark .bp3-menu-item.bp3-intent-warning{
    color:#ffb366; }
    .bp3-dark .bp3-menu-item.bp3-intent-warning .bp3-icon{
      color:inherit; }
    .bp3-dark .bp3-menu-item.bp3-intent-warning::before, .bp3-dark .bp3-menu-item.bp3-intent-warning::after,
    .bp3-dark .bp3-menu-item.bp3-intent-warning .bp3-menu-item-label{
      color:#ffb366; }
    .bp3-dark .bp3-menu-item.bp3-intent-warning:hover, .bp3-dark .bp3-submenu .bp3-popover-target.bp3-popover-open > .bp3-intent-warning.bp3-menu-item, .bp3-submenu .bp3-dark .bp3-popover-target.bp3-popover-open > .bp3-intent-warning.bp3-menu-item, .bp3-dark .bp3-menu-item.bp3-intent-warning.bp3-active{
      background-color:#d9822b; }
    .bp3-dark .bp3-menu-item.bp3-intent-warning:active{
      background-color:#bf7326; }
    .bp3-dark .bp3-menu-item.bp3-intent-warning:hover, .bp3-dark .bp3-submenu .bp3-popover-target.bp3-popover-open > .bp3-intent-warning.bp3-menu-item, .bp3-submenu .bp3-dark .bp3-popover-target.bp3-popover-open > .bp3-intent-warning.bp3-menu-item, .bp3-dark .bp3-menu-item.bp3-intent-warning:hover::before, .bp3-dark .bp3-submenu .bp3-popover-target.bp3-popover-open > .bp3-intent-warning.bp3-menu-item::before, .bp3-submenu .bp3-dark .bp3-popover-target.bp3-popover-open > .bp3-intent-warning.bp3-menu-item::before, .bp3-dark .bp3-menu-item.bp3-intent-warning:hover::after, .bp3-dark .bp3-submenu .bp3-popover-target.bp3-popover-open > .bp3-intent-warning.bp3-menu-item::after, .bp3-submenu .bp3-dark .bp3-popover-target.bp3-popover-open > .bp3-intent-warning.bp3-menu-item::after,
    .bp3-dark .bp3-menu-item.bp3-intent-warning:hover .bp3-menu-item-label,
    .bp3-dark .bp3-submenu .bp3-popover-target.bp3-popover-open > .bp3-intent-warning.bp3-menu-item .bp3-menu-item-label,
    .bp3-submenu .bp3-dark .bp3-popover-target.bp3-popover-open > .bp3-intent-warning.bp3-menu-item .bp3-menu-item-label, .bp3-dark .bp3-menu-item.bp3-intent-warning:active, .bp3-dark .bp3-menu-item.bp3-intent-warning:active::before, .bp3-dark .bp3-menu-item.bp3-intent-warning:active::after,
    .bp3-dark .bp3-menu-item.bp3-intent-warning:active .bp3-menu-item-label, .bp3-dark .bp3-menu-item.bp3-intent-warning.bp3-active, .bp3-dark .bp3-menu-item.bp3-intent-warning.bp3-active::before, .bp3-dark .bp3-menu-item.bp3-intent-warning.bp3-active::after,
    .bp3-dark .bp3-menu-item.bp3-intent-warning.bp3-active .bp3-menu-item-label{
      color:#ffffff; }
  .bp3-dark .bp3-menu-item.bp3-intent-danger{
    color:#ff7373; }
    .bp3-dark .bp3-menu-item.bp3-intent-danger .bp3-icon{
      color:inherit; }
    .bp3-dark .bp3-menu-item.bp3-intent-danger::before, .bp3-dark .bp3-menu-item.bp3-intent-danger::after,
    .bp3-dark .bp3-menu-item.bp3-intent-danger .bp3-menu-item-label{
      color:#ff7373; }
    .bp3-dark .bp3-menu-item.bp3-intent-danger:hover, .bp3-dark .bp3-submenu .bp3-popover-target.bp3-popover-open > .bp3-intent-danger.bp3-menu-item, .bp3-submenu .bp3-dark .bp3-popover-target.bp3-popover-open > .bp3-intent-danger.bp3-menu-item, .bp3-dark .bp3-menu-item.bp3-intent-danger.bp3-active{
      background-color:#db3737; }
    .bp3-dark .bp3-menu-item.bp3-intent-danger:active{
      background-color:#c23030; }
    .bp3-dark .bp3-menu-item.bp3-intent-danger:hover, .bp3-dark .bp3-submenu .bp3-popover-target.bp3-popover-open > .bp3-intent-danger.bp3-menu-item, .bp3-submenu .bp3-dark .bp3-popover-target.bp3-popover-open > .bp3-intent-danger.bp3-menu-item, .bp3-dark .bp3-menu-item.bp3-intent-danger:hover::before, .bp3-dark .bp3-submenu .bp3-popover-target.bp3-popover-open > .bp3-intent-danger.bp3-menu-item::before, .bp3-submenu .bp3-dark .bp3-popover-target.bp3-popover-open > .bp3-intent-danger.bp3-menu-item::before, .bp3-dark .bp3-menu-item.bp3-intent-danger:hover::after, .bp3-dark .bp3-submenu .bp3-popover-target.bp3-popover-open > .bp3-intent-danger.bp3-menu-item::after, .bp3-submenu .bp3-dark .bp3-popover-target.bp3-popover-open > .bp3-intent-danger.bp3-menu-item::after,
    .bp3-dark .bp3-menu-item.bp3-intent-danger:hover .bp3-menu-item-label,
    .bp3-dark .bp3-submenu .bp3-popover-target.bp3-popover-open > .bp3-intent-danger.bp3-menu-item .bp3-menu-item-label,
    .bp3-submenu .bp3-dark .bp3-popover-target.bp3-popover-open > .bp3-intent-danger.bp3-menu-item .bp3-menu-item-label, .bp3-dark .bp3-menu-item.bp3-intent-danger:active, .bp3-dark .bp3-menu-item.bp3-intent-danger:active::before, .bp3-dark .bp3-menu-item.bp3-intent-danger:active::after,
    .bp3-dark .bp3-menu-item.bp3-intent-danger:active .bp3-menu-item-label, .bp3-dark .bp3-menu-item.bp3-intent-danger.bp3-active, .bp3-dark .bp3-menu-item.bp3-intent-danger.bp3-active::before, .bp3-dark .bp3-menu-item.bp3-intent-danger.bp3-active::after,
    .bp3-dark .bp3-menu-item.bp3-intent-danger.bp3-active .bp3-menu-item-label{
      color:#ffffff; }
  .bp3-dark .bp3-menu-item::before,
  .bp3-dark .bp3-menu-item > .bp3-icon{
    color:#a7b6c2; }
  .bp3-dark .bp3-menu-item .bp3-menu-item-label{
    color:#a7b6c2; }
  .bp3-dark .bp3-menu-item.bp3-active, .bp3-dark .bp3-menu-item:active{
    background-color:rgba(138, 155, 168, 0.3); }
  .bp3-dark .bp3-menu-item.bp3-disabled{
    color:rgba(167, 182, 194, 0.6) !important; }
    .bp3-dark .bp3-menu-item.bp3-disabled::before,
    .bp3-dark .bp3-menu-item.bp3-disabled > .bp3-icon,
    .bp3-dark .bp3-menu-item.bp3-disabled .bp3-menu-item-label{
      color:rgba(167, 182, 194, 0.6) !important; }

.bp3-dark .bp3-menu-divider,
.bp3-dark .bp3-menu-header{
  border-color:rgba(255, 255, 255, 0.15); }

.bp3-dark .bp3-menu-header > h6{
  color:#f5f8fa; }

.bp3-label .bp3-menu{
  margin-top:5px; }
.bp3-navbar{
  background-color:#ffffff;
  -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.1), 0 0 0 rgba(16, 22, 26, 0), 0 1px 1px rgba(16, 22, 26, 0.2);
          box-shadow:0 0 0 1px rgba(16, 22, 26, 0.1), 0 0 0 rgba(16, 22, 26, 0), 0 1px 1px rgba(16, 22, 26, 0.2);
  height:50px;
  padding:0 15px;
  position:relative;
  width:100%;
  z-index:10; }
  .bp3-navbar.bp3-dark,
  .bp3-dark .bp3-navbar{
    background-color:#394b59; }
  .bp3-navbar.bp3-dark{
    -webkit-box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.2), 0 0 0 rgba(16, 22, 26, 0), 0 1px 1px rgba(16, 22, 26, 0.4);
            box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.2), 0 0 0 rgba(16, 22, 26, 0), 0 1px 1px rgba(16, 22, 26, 0.4); }
  .bp3-dark .bp3-navbar{
    -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.2), 0 0 0 rgba(16, 22, 26, 0), 0 1px 1px rgba(16, 22, 26, 0.4);
            box-shadow:0 0 0 1px rgba(16, 22, 26, 0.2), 0 0 0 rgba(16, 22, 26, 0), 0 1px 1px rgba(16, 22, 26, 0.4); }
  .bp3-navbar.bp3-fixed-top{
    left:0;
    position:fixed;
    right:0;
    top:0; }

.bp3-navbar-heading{
  font-size:16px;
  margin-right:15px; }

.bp3-navbar-group{
  -webkit-box-align:center;
      -ms-flex-align:center;
          align-items:center;
  display:-webkit-box;
  display:-ms-flexbox;
  display:flex;
  height:50px; }
  .bp3-navbar-group.bp3-align-left{
    float:left; }
  .bp3-navbar-group.bp3-align-right{
    float:right; }

.bp3-navbar-divider{
  border-left:1px solid rgba(16, 22, 26, 0.15);
  height:20px;
  margin:0 10px; }
  .bp3-dark .bp3-navbar-divider{
    border-left-color:rgba(255, 255, 255, 0.15); }
.bp3-non-ideal-state{
  display:-webkit-box;
  display:-ms-flexbox;
  display:flex;
  -webkit-box-orient:vertical;
  -webkit-box-direction:normal;
      -ms-flex-direction:column;
          flex-direction:column;
  -webkit-box-align:center;
      -ms-flex-align:center;
          align-items:center;
  height:100%;
  -webkit-box-pack:center;
      -ms-flex-pack:center;
          justify-content:center;
  text-align:center;
  width:100%; }
  .bp3-non-ideal-state > *{
    -webkit-box-flex:0;
        -ms-flex-positive:0;
            flex-grow:0;
    -ms-flex-negative:0;
        flex-shrink:0; }
  .bp3-non-ideal-state > .bp3-fill{
    -webkit-box-flex:1;
        -ms-flex-positive:1;
            flex-grow:1;
    -ms-flex-negative:1;
        flex-shrink:1; }
  .bp3-non-ideal-state::before,
  .bp3-non-ideal-state > *{
    margin-bottom:20px; }
  .bp3-non-ideal-state:empty::before,
  .bp3-non-ideal-state > :last-child{
    margin-bottom:0; }
  .bp3-non-ideal-state > *{
    max-width:400px; }

.bp3-non-ideal-state-visual{
  color:rgba(92, 112, 128, 0.6);
  font-size:60px; }
  .bp3-dark .bp3-non-ideal-state-visual{
    color:rgba(167, 182, 194, 0.6); }

.bp3-overflow-list{
  display:-webkit-box;
  display:-ms-flexbox;
  display:flex;
  -ms-flex-wrap:nowrap;
      flex-wrap:nowrap;
  min-width:0; }

.bp3-overflow-list-spacer{
  -ms-flex-negative:1;
      flex-shrink:1;
  width:1px; }

body.bp3-overlay-open{
  overflow:hidden; }

.bp3-overlay{
  bottom:0;
  left:0;
  position:static;
  right:0;
  top:0;
  z-index:20; }
  .bp3-overlay:not(.bp3-overlay-open){
    pointer-events:none; }
  .bp3-overlay.bp3-overlay-container{
    overflow:hidden;
    position:fixed; }
    .bp3-overlay.bp3-overlay-container.bp3-overlay-inline{
      position:absolute; }
  .bp3-overlay.bp3-overlay-scroll-container{
    overflow:auto;
    position:fixed; }
    .bp3-overlay.bp3-overlay-scroll-container.bp3-overlay-inline{
      position:absolute; }
  .bp3-overlay.bp3-overlay-inline{
    display:inline;
    overflow:visible; }

.bp3-overlay-content{
  position:fixed;
  z-index:20; }
  .bp3-overlay-inline .bp3-overlay-content,
  .bp3-overlay-scroll-container .bp3-overlay-content{
    position:absolute; }

.bp3-overlay-backdrop{
  bottom:0;
  left:0;
  position:fixed;
  right:0;
  top:0;
  opacity:1;
  background-color:rgba(16, 22, 26, 0.7);
  overflow:auto;
  -webkit-user-select:none;
     -moz-user-select:none;
      -ms-user-select:none;
          user-select:none;
  z-index:20; }
  .bp3-overlay-backdrop.bp3-overlay-enter, .bp3-overlay-backdrop.bp3-overlay-appear{
    opacity:0; }
  .bp3-overlay-backdrop.bp3-overlay-enter-active, .bp3-overlay-backdrop.bp3-overlay-appear-active{
    opacity:1;
    -webkit-transition-delay:0;
            transition-delay:0;
    -webkit-transition-duration:200ms;
            transition-duration:200ms;
    -webkit-transition-property:opacity;
    transition-property:opacity;
    -webkit-transition-timing-function:cubic-bezier(0.4, 1, 0.75, 0.9);
            transition-timing-function:cubic-bezier(0.4, 1, 0.75, 0.9); }
  .bp3-overlay-backdrop.bp3-overlay-exit{
    opacity:1; }
  .bp3-overlay-backdrop.bp3-overlay-exit-active{
    opacity:0;
    -webkit-transition-delay:0;
            transition-delay:0;
    -webkit-transition-duration:200ms;
            transition-duration:200ms;
    -webkit-transition-property:opacity;
    transition-property:opacity;
    -webkit-transition-timing-function:cubic-bezier(0.4, 1, 0.75, 0.9);
            transition-timing-function:cubic-bezier(0.4, 1, 0.75, 0.9); }
  .bp3-overlay-backdrop:focus{
    outline:none; }
  .bp3-overlay-inline .bp3-overlay-backdrop{
    position:absolute; }
.bp3-panel-stack{
  overflow:hidden;
  position:relative; }

.bp3-panel-stack-header{
  -webkit-box-align:center;
      -ms-flex-align:center;
          align-items:center;
  -webkit-box-shadow:0 1px rgba(16, 22, 26, 0.15);
          box-shadow:0 1px rgba(16, 22, 26, 0.15);
  display:-webkit-box;
  display:-ms-flexbox;
  display:flex;
  -ms-flex-negative:0;
      flex-shrink:0;
  height:30px;
  z-index:1; }
  .bp3-dark .bp3-panel-stack-header{
    -webkit-box-shadow:0 1px rgba(255, 255, 255, 0.15);
            box-shadow:0 1px rgba(255, 255, 255, 0.15); }
  .bp3-panel-stack-header > span{
    -webkit-box-align:stretch;
        -ms-flex-align:stretch;
            align-items:stretch;
    display:-webkit-box;
    display:-ms-flexbox;
    display:flex;
    -webkit-box-flex:1;
        -ms-flex:1;
            flex:1; }
  .bp3-panel-stack-header .bp3-heading{
    margin:0 5px; }

.bp3-button.bp3-panel-stack-header-back{
  margin-left:5px;
  padding-left:0;
  white-space:nowrap; }
  .bp3-button.bp3-panel-stack-header-back .bp3-icon{
    margin:0 2px; }

.bp3-panel-stack-view{
  bottom:0;
  left:0;
  position:absolute;
  right:0;
  top:0;
  background-color:#ffffff;
  border-right:1px solid rgba(16, 22, 26, 0.15);
  display:-webkit-box;
  display:-ms-flexbox;
  display:flex;
  -webkit-box-orient:vertical;
  -webkit-box-direction:normal;
      -ms-flex-direction:column;
          flex-direction:column;
  margin-right:-1px;
  overflow-y:auto;
  z-index:1; }
  .bp3-dark .bp3-panel-stack-view{
    background-color:#30404d; }
  .bp3-panel-stack-view:nth-last-child(n + 4){
    display:none; }

.bp3-panel-stack-push .bp3-panel-stack-enter, .bp3-panel-stack-push .bp3-panel-stack-appear{
  -webkit-transform:translateX(100%);
          transform:translateX(100%);
  opacity:0; }

.bp3-panel-stack-push .bp3-panel-stack-enter-active, .bp3-panel-stack-push .bp3-panel-stack-appear-active{
  -webkit-transform:translate(0%);
          transform:translate(0%);
  opacity:1;
  -webkit-transition-delay:0;
          transition-delay:0;
  -webkit-transition-duration:400ms;
          transition-duration:400ms;
  -webkit-transition-property:opacity, -webkit-transform;
  transition-property:opacity, -webkit-transform;
  transition-property:transform, opacity;
  transition-property:transform, opacity, -webkit-transform;
  -webkit-transition-timing-function:ease;
          transition-timing-function:ease; }

.bp3-panel-stack-push .bp3-panel-stack-exit{
  -webkit-transform:translate(0%);
          transform:translate(0%);
  opacity:1; }

.bp3-panel-stack-push .bp3-panel-stack-exit-active{
  -webkit-transform:translateX(-50%);
          transform:translateX(-50%);
  opacity:0;
  -webkit-transition-delay:0;
          transition-delay:0;
  -webkit-transition-duration:400ms;
          transition-duration:400ms;
  -webkit-transition-property:opacity, -webkit-transform;
  transition-property:opacity, -webkit-transform;
  transition-property:transform, opacity;
  transition-property:transform, opacity, -webkit-transform;
  -webkit-transition-timing-function:ease;
          transition-timing-function:ease; }

.bp3-panel-stack-pop .bp3-panel-stack-enter, .bp3-panel-stack-pop .bp3-panel-stack-appear{
  -webkit-transform:translateX(-50%);
          transform:translateX(-50%);
  opacity:0; }

.bp3-panel-stack-pop .bp3-panel-stack-enter-active, .bp3-panel-stack-pop .bp3-panel-stack-appear-active{
  -webkit-transform:translate(0%);
          transform:translate(0%);
  opacity:1;
  -webkit-transition-delay:0;
          transition-delay:0;
  -webkit-transition-duration:400ms;
          transition-duration:400ms;
  -webkit-transition-property:opacity, -webkit-transform;
  transition-property:opacity, -webkit-transform;
  transition-property:transform, opacity;
  transition-property:transform, opacity, -webkit-transform;
  -webkit-transition-timing-function:ease;
          transition-timing-function:ease; }

.bp3-panel-stack-pop .bp3-panel-stack-exit{
  -webkit-transform:translate(0%);
          transform:translate(0%);
  opacity:1; }

.bp3-panel-stack-pop .bp3-panel-stack-exit-active{
  -webkit-transform:translateX(100%);
          transform:translateX(100%);
  opacity:0;
  -webkit-transition-delay:0;
          transition-delay:0;
  -webkit-transition-duration:400ms;
          transition-duration:400ms;
  -webkit-transition-property:opacity, -webkit-transform;
  transition-property:opacity, -webkit-transform;
  transition-property:transform, opacity;
  transition-property:transform, opacity, -webkit-transform;
  -webkit-transition-timing-function:ease;
          transition-timing-function:ease; }
.bp3-panel-stack2{
  overflow:hidden;
  position:relative; }

.bp3-panel-stack2-header{
  -webkit-box-align:center;
      -ms-flex-align:center;
          align-items:center;
  -webkit-box-shadow:0 1px rgba(16, 22, 26, 0.15);
          box-shadow:0 1px rgba(16, 22, 26, 0.15);
  display:-webkit-box;
  display:-ms-flexbox;
  display:flex;
  -ms-flex-negative:0;
      flex-shrink:0;
  height:30px;
  z-index:1; }
  .bp3-dark .bp3-panel-stack2-header{
    -webkit-box-shadow:0 1px rgba(255, 255, 255, 0.15);
            box-shadow:0 1px rgba(255, 255, 255, 0.15); }
  .bp3-panel-stack2-header > span{
    -webkit-box-align:stretch;
        -ms-flex-align:stretch;
            align-items:stretch;
    display:-webkit-box;
    display:-ms-flexbox;
    display:flex;
    -webkit-box-flex:1;
        -ms-flex:1;
            flex:1; }
  .bp3-panel-stack2-header .bp3-heading{
    margin:0 5px; }

.bp3-button.bp3-panel-stack2-header-back{
  margin-left:5px;
  padding-left:0;
  white-space:nowrap; }
  .bp3-button.bp3-panel-stack2-header-back .bp3-icon{
    margin:0 2px; }

.bp3-panel-stack2-view{
  bottom:0;
  left:0;
  position:absolute;
  right:0;
  top:0;
  background-color:#ffffff;
  border-right:1px solid rgba(16, 22, 26, 0.15);
  display:-webkit-box;
  display:-ms-flexbox;
  display:flex;
  -webkit-box-orient:vertical;
  -webkit-box-direction:normal;
      -ms-flex-direction:column;
          flex-direction:column;
  margin-right:-1px;
  overflow-y:auto;
  z-index:1; }
  .bp3-dark .bp3-panel-stack2-view{
    background-color:#30404d; }
  .bp3-panel-stack2-view:nth-last-child(n + 4){
    display:none; }

.bp3-panel-stack2-push .bp3-panel-stack2-enter, .bp3-panel-stack2-push .bp3-panel-stack2-appear{
  -webkit-transform:translateX(100%);
          transform:translateX(100%);
  opacity:0; }

.bp3-panel-stack2-push .bp3-panel-stack2-enter-active, .bp3-panel-stack2-push .bp3-panel-stack2-appear-active{
  -webkit-transform:translate(0%);
          transform:translate(0%);
  opacity:1;
  -webkit-transition-delay:0;
          transition-delay:0;
  -webkit-transition-duration:400ms;
          transition-duration:400ms;
  -webkit-transition-property:opacity, -webkit-transform;
  transition-property:opacity, -webkit-transform;
  transition-property:transform, opacity;
  transition-property:transform, opacity, -webkit-transform;
  -webkit-transition-timing-function:ease;
          transition-timing-function:ease; }

.bp3-panel-stack2-push .bp3-panel-stack2-exit{
  -webkit-transform:translate(0%);
          transform:translate(0%);
  opacity:1; }

.bp3-panel-stack2-push .bp3-panel-stack2-exit-active{
  -webkit-transform:translateX(-50%);
          transform:translateX(-50%);
  opacity:0;
  -webkit-transition-delay:0;
          transition-delay:0;
  -webkit-transition-duration:400ms;
          transition-duration:400ms;
  -webkit-transition-property:opacity, -webkit-transform;
  transition-property:opacity, -webkit-transform;
  transition-property:transform, opacity;
  transition-property:transform, opacity, -webkit-transform;
  -webkit-transition-timing-function:ease;
          transition-timing-function:ease; }

.bp3-panel-stack2-pop .bp3-panel-stack2-enter, .bp3-panel-stack2-pop .bp3-panel-stack2-appear{
  -webkit-transform:translateX(-50%);
          transform:translateX(-50%);
  opacity:0; }

.bp3-panel-stack2-pop .bp3-panel-stack2-enter-active, .bp3-panel-stack2-pop .bp3-panel-stack2-appear-active{
  -webkit-transform:translate(0%);
          transform:translate(0%);
  opacity:1;
  -webkit-transition-delay:0;
          transition-delay:0;
  -webkit-transition-duration:400ms;
          transition-duration:400ms;
  -webkit-transition-property:opacity, -webkit-transform;
  transition-property:opacity, -webkit-transform;
  transition-property:transform, opacity;
  transition-property:transform, opacity, -webkit-transform;
  -webkit-transition-timing-function:ease;
          transition-timing-function:ease; }

.bp3-panel-stack2-pop .bp3-panel-stack2-exit{
  -webkit-transform:translate(0%);
          transform:translate(0%);
  opacity:1; }

.bp3-panel-stack2-pop .bp3-panel-stack2-exit-active{
  -webkit-transform:translateX(100%);
          transform:translateX(100%);
  opacity:0;
  -webkit-transition-delay:0;
          transition-delay:0;
  -webkit-transition-duration:400ms;
          transition-duration:400ms;
  -webkit-transition-property:opacity, -webkit-transform;
  transition-property:opacity, -webkit-transform;
  transition-property:transform, opacity;
  transition-property:transform, opacity, -webkit-transform;
  -webkit-transition-timing-function:ease;
          transition-timing-function:ease; }
.bp3-popover{
  -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.1), 0 2px 4px rgba(16, 22, 26, 0.2), 0 8px 24px rgba(16, 22, 26, 0.2);
          box-shadow:0 0 0 1px rgba(16, 22, 26, 0.1), 0 2px 4px rgba(16, 22, 26, 0.2), 0 8px 24px rgba(16, 22, 26, 0.2);
  -webkit-transform:scale(1);
          transform:scale(1);
  border-radius:3px;
  display:inline-block;
  z-index:20; }
  .bp3-popover .bp3-popover-arrow{
    height:30px;
    position:absolute;
    width:30px; }
    .bp3-popover .bp3-popover-arrow::before{
      height:20px;
      margin:5px;
      width:20px; }
  .bp3-tether-element-attached-bottom.bp3-tether-target-attached-top > .bp3-popover{
    margin-bottom:17px;
    margin-top:-17px; }
    .bp3-tether-element-attached-bottom.bp3-tether-target-attached-top > .bp3-popover > .bp3-popover-arrow{
      bottom:-11px; }
      .bp3-tether-element-attached-bottom.bp3-tether-target-attached-top > .bp3-popover > .bp3-popover-arrow svg{
        -webkit-transform:rotate(-90deg);
                transform:rotate(-90deg); }
  .bp3-tether-element-attached-left.bp3-tether-target-attached-right > .bp3-popover{
    margin-left:17px; }
    .bp3-tether-element-attached-left.bp3-tether-target-attached-right > .bp3-popover > .bp3-popover-arrow{
      left:-11px; }
      .bp3-tether-element-attached-left.bp3-tether-target-attached-right > .bp3-popover > .bp3-popover-arrow svg{
        -webkit-transform:rotate(0);
                transform:rotate(0); }
  .bp3-tether-element-attached-top.bp3-tether-target-attached-bottom > .bp3-popover{
    margin-top:17px; }
    .bp3-tether-element-attached-top.bp3-tether-target-attached-bottom > .bp3-popover > .bp3-popover-arrow{
      top:-11px; }
      .bp3-tether-element-attached-top.bp3-tether-target-attached-bottom > .bp3-popover > .bp3-popover-arrow svg{
        -webkit-transform:rotate(90deg);
                transform:rotate(90deg); }
  .bp3-tether-element-attached-right.bp3-tether-target-attached-left > .bp3-popover{
    margin-left:-17px;
    margin-right:17px; }
    .bp3-tether-element-attached-right.bp3-tether-target-attached-left > .bp3-popover > .bp3-popover-arrow{
      right:-11px; }
      .bp3-tether-element-attached-right.bp3-tether-target-attached-left > .bp3-popover > .bp3-popover-arrow svg{
        -webkit-transform:rotate(180deg);
                transform:rotate(180deg); }
  .bp3-tether-element-attached-middle > .bp3-popover > .bp3-popover-arrow{
    top:50%;
    -webkit-transform:translateY(-50%);
            transform:translateY(-50%); }
  .bp3-tether-element-attached-center > .bp3-popover > .bp3-popover-arrow{
    right:50%;
    -webkit-transform:translateX(50%);
            transform:translateX(50%); }
  .bp3-tether-element-attached-top.bp3-tether-target-attached-top > .bp3-popover > .bp3-popover-arrow{
    top:-0.3934px; }
  .bp3-tether-element-attached-right.bp3-tether-target-attached-right > .bp3-popover > .bp3-popover-arrow{
    right:-0.3934px; }
  .bp3-tether-element-attached-left.bp3-tether-target-attached-left > .bp3-popover > .bp3-popover-arrow{
    left:-0.3934px; }
  .bp3-tether-element-attached-bottom.bp3-tether-target-attached-bottom > .bp3-popover > .bp3-popover-arrow{
    bottom:-0.3934px; }
  .bp3-tether-element-attached-top.bp3-tether-element-attached-left > .bp3-popover{
    -webkit-transform-origin:top left;
            transform-origin:top left; }
  .bp3-tether-element-attached-top.bp3-tether-element-attached-center > .bp3-popover{
    -webkit-transform-origin:top center;
            transform-origin:top center; }
  .bp3-tether-element-attached-top.bp3-tether-element-attached-right > .bp3-popover{
    -webkit-transform-origin:top right;
            transform-origin:top right; }
  .bp3-tether-element-attached-middle.bp3-tether-element-attached-left > .bp3-popover{
    -webkit-transform-origin:center left;
            transform-origin:center left; }
  .bp3-tether-element-attached-middle.bp3-tether-element-attached-center > .bp3-popover{
    -webkit-transform-origin:center center;
            transform-origin:center center; }
  .bp3-tether-element-attached-middle.bp3-tether-element-attached-right > .bp3-popover{
    -webkit-transform-origin:center right;
            transform-origin:center right; }
  .bp3-tether-element-attached-bottom.bp3-tether-element-attached-left > .bp3-popover{
    -webkit-transform-origin:bottom left;
            transform-origin:bottom left; }
  .bp3-tether-element-attached-bottom.bp3-tether-element-attached-center > .bp3-popover{
    -webkit-transform-origin:bottom center;
            transform-origin:bottom center; }
  .bp3-tether-element-attached-bottom.bp3-tether-element-attached-right > .bp3-popover{
    -webkit-transform-origin:bottom right;
            transform-origin:bottom right; }
  .bp3-popover .bp3-popover-content{
    background:#ffffff;
    color:inherit; }
  .bp3-popover .bp3-popover-arrow::before{
    -webkit-box-shadow:1px 1px 6px rgba(16, 22, 26, 0.2);
            box-shadow:1px 1px 6px rgba(16, 22, 26, 0.2); }
  .bp3-popover .bp3-popover-arrow-border{
    fill:#10161a;
    fill-opacity:0.1; }
  .bp3-popover .bp3-popover-arrow-fill{
    fill:#ffffff; }
  .bp3-popover-enter > .bp3-popover, .bp3-popover-appear > .bp3-popover{
    -webkit-transform:scale(0.3);
            transform:scale(0.3); }
  .bp3-popover-enter-active > .bp3-popover, .bp3-popover-appear-active > .bp3-popover{
    -webkit-transform:scale(1);
            transform:scale(1);
    -webkit-transition-delay:0;
            transition-delay:0;
    -webkit-transition-duration:300ms;
            transition-duration:300ms;
    -webkit-transition-property:-webkit-transform;
    transition-property:-webkit-transform;
    transition-property:transform;
    transition-property:transform, -webkit-transform;
    -webkit-transition-timing-function:cubic-bezier(0.54, 1.12, 0.38, 1.11);
            transition-timing-function:cubic-bezier(0.54, 1.12, 0.38, 1.11); }
  .bp3-popover-exit > .bp3-popover{
    -webkit-transform:scale(1);
            transform:scale(1); }
  .bp3-popover-exit-active > .bp3-popover{
    -webkit-transform:scale(0.3);
            transform:scale(0.3);
    -webkit-transition-delay:0;
            transition-delay:0;
    -webkit-transition-duration:300ms;
            transition-duration:300ms;
    -webkit-transition-property:-webkit-transform;
    transition-property:-webkit-transform;
    transition-property:transform;
    transition-property:transform, -webkit-transform;
    -webkit-transition-timing-function:cubic-bezier(0.54, 1.12, 0.38, 1.11);
            transition-timing-function:cubic-bezier(0.54, 1.12, 0.38, 1.11); }
  .bp3-popover .bp3-popover-content{
    border-radius:3px;
    position:relative; }
  .bp3-popover.bp3-popover-content-sizing .bp3-popover-content{
    max-width:350px;
    padding:20px; }
  .bp3-popover-target + .bp3-overlay .bp3-popover.bp3-popover-content-sizing{
    width:350px; }
  .bp3-popover.bp3-minimal{
    margin:0 !important; }
    .bp3-popover.bp3-minimal .bp3-popover-arrow{
      display:none; }
    .bp3-popover.bp3-minimal.bp3-popover{
      -webkit-transform:scale(1);
              transform:scale(1); }
      .bp3-popover-enter > .bp3-popover.bp3-minimal.bp3-popover, .bp3-popover-appear > .bp3-popover.bp3-minimal.bp3-popover{
        -webkit-transform:scale(1);
                transform:scale(1); }
      .bp3-popover-enter-active > .bp3-popover.bp3-minimal.bp3-popover, .bp3-popover-appear-active > .bp3-popover.bp3-minimal.bp3-popover{
        -webkit-transform:scale(1);
                transform:scale(1);
        -webkit-transition-delay:0;
                transition-delay:0;
        -webkit-transition-duration:100ms;
                transition-duration:100ms;
        -webkit-transition-property:-webkit-transform;
        transition-property:-webkit-transform;
        transition-property:transform;
        transition-property:transform, -webkit-transform;
        -webkit-transition-timing-function:cubic-bezier(0.4, 1, 0.75, 0.9);
                transition-timing-function:cubic-bezier(0.4, 1, 0.75, 0.9); }
      .bp3-popover-exit > .bp3-popover.bp3-minimal.bp3-popover{
        -webkit-transform:scale(1);
                transform:scale(1); }
      .bp3-popover-exit-active > .bp3-popover.bp3-minimal.bp3-popover{
        -webkit-transform:scale(1);
                transform:scale(1);
        -webkit-transition-delay:0;
                transition-delay:0;
        -webkit-transition-duration:100ms;
                transition-duration:100ms;
        -webkit-transition-property:-webkit-transform;
        transition-property:-webkit-transform;
        transition-property:transform;
        transition-property:transform, -webkit-transform;
        -webkit-transition-timing-function:cubic-bezier(0.4, 1, 0.75, 0.9);
                transition-timing-function:cubic-bezier(0.4, 1, 0.75, 0.9); }
  .bp3-popover.bp3-dark,
  .bp3-dark .bp3-popover{
    -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.2), 0 2px 4px rgba(16, 22, 26, 0.4), 0 8px 24px rgba(16, 22, 26, 0.4);
            box-shadow:0 0 0 1px rgba(16, 22, 26, 0.2), 0 2px 4px rgba(16, 22, 26, 0.4), 0 8px 24px rgba(16, 22, 26, 0.4); }
    .bp3-popover.bp3-dark .bp3-popover-content,
    .bp3-dark .bp3-popover .bp3-popover-content{
      background:#30404d;
      color:inherit; }
    .bp3-popover.bp3-dark .bp3-popover-arrow::before,
    .bp3-dark .bp3-popover .bp3-popover-arrow::before{
      -webkit-box-shadow:1px 1px 6px rgba(16, 22, 26, 0.4);
              box-shadow:1px 1px 6px rgba(16, 22, 26, 0.4); }
    .bp3-popover.bp3-dark .bp3-popover-arrow-border,
    .bp3-dark .bp3-popover .bp3-popover-arrow-border{
      fill:#10161a;
      fill-opacity:0.2; }
    .bp3-popover.bp3-dark .bp3-popover-arrow-fill,
    .bp3-dark .bp3-popover .bp3-popover-arrow-fill{
      fill:#30404d; }

.bp3-popover-arrow::before{
  border-radius:2px;
  content:"";
  display:block;
  position:absolute;
  -webkit-transform:rotate(45deg);
          transform:rotate(45deg); }

.bp3-tether-pinned .bp3-popover-arrow{
  display:none; }

.bp3-popover-backdrop{
  background:rgba(255, 255, 255, 0); }

.bp3-transition-container{
  opacity:1;
  display:-webkit-box;
  display:-ms-flexbox;
  display:flex;
  z-index:20; }
  .bp3-transition-container.bp3-popover-enter, .bp3-transition-container.bp3-popover-appear{
    opacity:0; }
  .bp3-transition-container.bp3-popover-enter-active, .bp3-transition-container.bp3-popover-appear-active{
    opacity:1;
    -webkit-transition-delay:0;
            transition-delay:0;
    -webkit-transition-duration:100ms;
            transition-duration:100ms;
    -webkit-transition-property:opacity;
    transition-property:opacity;
    -webkit-transition-timing-function:cubic-bezier(0.4, 1, 0.75, 0.9);
            transition-timing-function:cubic-bezier(0.4, 1, 0.75, 0.9); }
  .bp3-transition-container.bp3-popover-exit{
    opacity:1; }
  .bp3-transition-container.bp3-popover-exit-active{
    opacity:0;
    -webkit-transition-delay:0;
            transition-delay:0;
    -webkit-transition-duration:100ms;
            transition-duration:100ms;
    -webkit-transition-property:opacity;
    transition-property:opacity;
    -webkit-transition-timing-function:cubic-bezier(0.4, 1, 0.75, 0.9);
            transition-timing-function:cubic-bezier(0.4, 1, 0.75, 0.9); }
  .bp3-transition-container:focus{
    outline:none; }
  .bp3-transition-container.bp3-popover-leave .bp3-popover-content{
    pointer-events:none; }
  .bp3-transition-container[data-x-out-of-boundaries]{
    display:none; }

span.bp3-popover-target{
  display:inline-block; }

.bp3-popover-wrapper.bp3-fill{
  width:100%; }

.bp3-portal{
  left:0;
  position:absolute;
  right:0;
  top:0; }
@-webkit-keyframes linear-progress-bar-stripes{
  from{
    background-position:0 0; }
  to{
    background-position:30px 0; } }
@keyframes linear-progress-bar-stripes{
  from{
    background-position:0 0; }
  to{
    background-position:30px 0; } }

.bp3-progress-bar{
  background:rgba(92, 112, 128, 0.2);
  border-radius:40px;
  display:block;
  height:8px;
  overflow:hidden;
  position:relative;
  width:100%; }
  .bp3-progress-bar .bp3-progress-meter{
    background:linear-gradient(-45deg, rgba(255, 255, 255, 0.2) 25%, transparent 25%, transparent 50%, rgba(255, 255, 255, 0.2) 50%, rgba(255, 255, 255, 0.2) 75%, transparent 75%);
    background-color:rgba(92, 112, 128, 0.8);
    background-size:30px 30px;
    border-radius:40px;
    height:100%;
    position:absolute;
    -webkit-transition:width 200ms cubic-bezier(0.4, 1, 0.75, 0.9);
    transition:width 200ms cubic-bezier(0.4, 1, 0.75, 0.9);
    width:100%; }
  .bp3-progress-bar:not(.bp3-no-animation):not(.bp3-no-stripes) .bp3-progress-meter{
    animation:linear-progress-bar-stripes 300ms linear infinite reverse; }
  .bp3-progress-bar.bp3-no-stripes .bp3-progress-meter{
    background-image:none; }

.bp3-dark .bp3-progress-bar{
  background:rgba(16, 22, 26, 0.5); }
  .bp3-dark .bp3-progress-bar .bp3-progress-meter{
    background-color:#8a9ba8; }

.bp3-progress-bar.bp3-intent-primary .bp3-progress-meter{
  background-color:#137cbd; }

.bp3-progress-bar.bp3-intent-success .bp3-progress-meter{
  background-color:#0f9960; }

.bp3-progress-bar.bp3-intent-warning .bp3-progress-meter{
  background-color:#d9822b; }

.bp3-progress-bar.bp3-intent-danger .bp3-progress-meter{
  background-color:#db3737; }
@-webkit-keyframes skeleton-glow{
  from{
    background:rgba(206, 217, 224, 0.2);
    border-color:rgba(206, 217, 224, 0.2); }
  to{
    background:rgba(92, 112, 128, 0.2);
    border-color:rgba(92, 112, 128, 0.2); } }
@keyframes skeleton-glow{
  from{
    background:rgba(206, 217, 224, 0.2);
    border-color:rgba(206, 217, 224, 0.2); }
  to{
    background:rgba(92, 112, 128, 0.2);
    border-color:rgba(92, 112, 128, 0.2); } }
.bp3-skeleton{
  -webkit-animation:1000ms linear infinite alternate skeleton-glow;
          animation:1000ms linear infinite alternate skeleton-glow;
  background:rgba(206, 217, 224, 0.2);
  background-clip:padding-box !important;
  border-color:rgba(206, 217, 224, 0.2) !important;
  border-radius:2px;
  -webkit-box-shadow:none !important;
          box-shadow:none !important;
  color:transparent !important;
  cursor:default;
  pointer-events:none;
  -webkit-user-select:none;
     -moz-user-select:none;
      -ms-user-select:none;
          user-select:none; }
  .bp3-skeleton::before, .bp3-skeleton::after,
  .bp3-skeleton *{
    visibility:hidden !important; }
.bp3-slider{
  height:40px;
  min-width:150px;
  width:100%;
  cursor:default;
  outline:none;
  position:relative;
  -webkit-user-select:none;
     -moz-user-select:none;
      -ms-user-select:none;
          user-select:none; }
  .bp3-slider:hover{
    cursor:pointer; }
  .bp3-slider:active{
    cursor:-webkit-grabbing;
    cursor:grabbing; }
  .bp3-slider.bp3-disabled{
    cursor:not-allowed;
    opacity:0.5; }
  .bp3-slider.bp3-slider-unlabeled{
    height:16px; }

.bp3-slider-track,
.bp3-slider-progress{
  height:6px;
  left:0;
  right:0;
  top:5px;
  position:absolute; }

.bp3-slider-track{
  border-radius:3px;
  overflow:hidden; }

.bp3-slider-progress{
  background:rgba(92, 112, 128, 0.2); }
  .bp3-dark .bp3-slider-progress{
    background:rgba(16, 22, 26, 0.5); }
  .bp3-slider-progress.bp3-intent-primary{
    background-color:#137cbd; }
  .bp3-slider-progress.bp3-intent-success{
    background-color:#0f9960; }
  .bp3-slider-progress.bp3-intent-warning{
    background-color:#d9822b; }
  .bp3-slider-progress.bp3-intent-danger{
    background-color:#db3737; }

.bp3-slider-handle{
  background-color:#f5f8fa;
  background-image:-webkit-gradient(linear, left top, left bottom, from(rgba(255, 255, 255, 0.8)), to(rgba(255, 255, 255, 0)));
  background-image:linear-gradient(to bottom, rgba(255, 255, 255, 0.8), rgba(255, 255, 255, 0));
  -webkit-box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.2), inset 0 -1px 0 rgba(16, 22, 26, 0.1);
          box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.2), inset 0 -1px 0 rgba(16, 22, 26, 0.1);
  color:#182026;
  border-radius:3px;
  -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.2), 0 1px 1px rgba(16, 22, 26, 0.2);
          box-shadow:0 0 0 1px rgba(16, 22, 26, 0.2), 0 1px 1px rgba(16, 22, 26, 0.2);
  cursor:pointer;
  height:16px;
  left:0;
  position:absolute;
  top:0;
  width:16px; }
  .bp3-slider-handle:hover{
    background-clip:padding-box;
    background-color:#ebf1f5;
    -webkit-box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.2), inset 0 -1px 0 rgba(16, 22, 26, 0.1);
            box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.2), inset 0 -1px 0 rgba(16, 22, 26, 0.1); }
  .bp3-slider-handle:active, .bp3-slider-handle.bp3-active{
    background-color:#d8e1e8;
    background-image:none;
    -webkit-box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.2), inset 0 1px 2px rgba(16, 22, 26, 0.2);
            box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.2), inset 0 1px 2px rgba(16, 22, 26, 0.2); }
  .bp3-slider-handle:disabled, .bp3-slider-handle.bp3-disabled{
    background-color:rgba(206, 217, 224, 0.5);
    background-image:none;
    -webkit-box-shadow:none;
            box-shadow:none;
    color:rgba(92, 112, 128, 0.6);
    cursor:not-allowed;
    outline:none; }
    .bp3-slider-handle:disabled.bp3-active, .bp3-slider-handle:disabled.bp3-active:hover, .bp3-slider-handle.bp3-disabled.bp3-active, .bp3-slider-handle.bp3-disabled.bp3-active:hover{
      background:rgba(206, 217, 224, 0.7); }
  .bp3-slider-handle:focus{
    z-index:1; }
  .bp3-slider-handle:hover{
    background-clip:padding-box;
    background-color:#ebf1f5;
    -webkit-box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.2), inset 0 -1px 0 rgba(16, 22, 26, 0.1);
            box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.2), inset 0 -1px 0 rgba(16, 22, 26, 0.1);
    -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.2), 0 1px 1px rgba(16, 22, 26, 0.2);
            box-shadow:0 0 0 1px rgba(16, 22, 26, 0.2), 0 1px 1px rgba(16, 22, 26, 0.2);
    cursor:-webkit-grab;
    cursor:grab;
    z-index:2; }
  .bp3-slider-handle.bp3-active{
    background-color:#d8e1e8;
    background-image:none;
    -webkit-box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.2), inset 0 1px 2px rgba(16, 22, 26, 0.2);
            box-shadow:inset 0 0 0 1px rgba(16, 22, 26, 0.2), inset 0 1px 2px rgba(16, 22, 26, 0.2);
    -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.2), inset 0 1px 1px rgba(16, 22, 26, 0.1);
            box-shadow:0 0 0 1px rgba(16, 22, 26, 0.2), inset 0 1px 1px rgba(16, 22, 26, 0.1);
    cursor:-webkit-grabbing;
    cursor:grabbing; }
  .bp3-disabled .bp3-slider-handle{
    background:#bfccd6;
    -webkit-box-shadow:none;
            box-shadow:none;
    pointer-events:none; }
  .bp3-dark .bp3-slider-handle{
    background-color:#394b59;
    background-image:-webkit-gradient(linear, left top, left bottom, from(rgba(255, 255, 255, 0.05)), to(rgba(255, 255, 255, 0)));
    background-image:linear-gradient(to bottom, rgba(255, 255, 255, 0.05), rgba(255, 255, 255, 0));
    -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.4);
            box-shadow:0 0 0 1px rgba(16, 22, 26, 0.4);
    color:#f5f8fa; }
    .bp3-dark .bp3-slider-handle:hover, .bp3-dark .bp3-slider-handle:active, .bp3-dark .bp3-slider-handle.bp3-active{
      color:#f5f8fa; }
    .bp3-dark .bp3-slider-handle:hover{
      background-color:#30404d;
      -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.4);
              box-shadow:0 0 0 1px rgba(16, 22, 26, 0.4); }
    .bp3-dark .bp3-slider-handle:active, .bp3-dark .bp3-slider-handle.bp3-active{
      background-color:#202b33;
      background-image:none;
      -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.6), inset 0 1px 2px rgba(16, 22, 26, 0.2);
              box-shadow:0 0 0 1px rgba(16, 22, 26, 0.6), inset 0 1px 2px rgba(16, 22, 26, 0.2); }
    .bp3-dark .bp3-slider-handle:disabled, .bp3-dark .bp3-slider-handle.bp3-disabled{
      background-color:rgba(57, 75, 89, 0.5);
      background-image:none;
      -webkit-box-shadow:none;
              box-shadow:none;
      color:rgba(167, 182, 194, 0.6); }
      .bp3-dark .bp3-slider-handle:disabled.bp3-active, .bp3-dark .bp3-slider-handle.bp3-disabled.bp3-active{
        background:rgba(57, 75, 89, 0.7); }
    .bp3-dark .bp3-slider-handle .bp3-button-spinner .bp3-spinner-head{
      background:rgba(16, 22, 26, 0.5);
      stroke:#8a9ba8; }
    .bp3-dark .bp3-slider-handle, .bp3-dark .bp3-slider-handle:hover{
      background-color:#394b59; }
    .bp3-dark .bp3-slider-handle.bp3-active{
      background-color:#293742; }
  .bp3-dark .bp3-disabled .bp3-slider-handle{
    background:#5c7080;
    border-color:#5c7080;
    -webkit-box-shadow:none;
            box-shadow:none; }
  .bp3-slider-handle .bp3-slider-label{
    background:#394b59;
    border-radius:3px;
    -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.1), 0 2px 4px rgba(16, 22, 26, 0.2), 0 8px 24px rgba(16, 22, 26, 0.2);
            box-shadow:0 0 0 1px rgba(16, 22, 26, 0.1), 0 2px 4px rgba(16, 22, 26, 0.2), 0 8px 24px rgba(16, 22, 26, 0.2);
    color:#f5f8fa;
    margin-left:8px; }
    .bp3-dark .bp3-slider-handle .bp3-slider-label{
      background:#e1e8ed;
      -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.2), 0 2px 4px rgba(16, 22, 26, 0.4), 0 8px 24px rgba(16, 22, 26, 0.4);
              box-shadow:0 0 0 1px rgba(16, 22, 26, 0.2), 0 2px 4px rgba(16, 22, 26, 0.4), 0 8px 24px rgba(16, 22, 26, 0.4);
      color:#394b59; }
    .bp3-disabled .bp3-slider-handle .bp3-slider-label{
      -webkit-box-shadow:none;
              box-shadow:none; }
  .bp3-slider-handle.bp3-start, .bp3-slider-handle.bp3-end{
    width:8px; }
  .bp3-slider-handle.bp3-start{
    border-bottom-right-radius:0;
    border-top-right-radius:0; }
  .bp3-slider-handle.bp3-end{
    border-bottom-left-radius:0;
    border-top-left-radius:0;
    margin-left:8px; }
    .bp3-slider-handle.bp3-end .bp3-slider-label{
      margin-left:0; }

.bp3-slider-label{
  -webkit-transform:translate(-50%, 20px);
          transform:translate(-50%, 20px);
  display:inline-block;
  font-size:12px;
  line-height:1;
  padding:2px 5px;
  position:absolute;
  vertical-align:top; }

.bp3-slider.bp3-vertical{
  height:150px;
  min-width:40px;
  width:40px; }
  .bp3-slider.bp3-vertical .bp3-slider-track,
  .bp3-slider.bp3-vertical .bp3-slider-progress{
    bottom:0;
    height:auto;
    left:5px;
    top:0;
    width:6px; }
  .bp3-slider.bp3-vertical .bp3-slider-progress{
    top:auto; }
  .bp3-slider.bp3-vertical .bp3-slider-label{
    -webkit-transform:translate(20px, 50%);
            transform:translate(20px, 50%); }
  .bp3-slider.bp3-vertical .bp3-slider-handle{
    top:auto; }
    .bp3-slider.bp3-vertical .bp3-slider-handle .bp3-slider-label{
      margin-left:0;
      margin-top:-8px; }
    .bp3-slider.bp3-vertical .bp3-slider-handle.bp3-end, .bp3-slider.bp3-vertical .bp3-slider-handle.bp3-start{
      height:8px;
      margin-left:0;
      width:16px; }
    .bp3-slider.bp3-vertical .bp3-slider-handle.bp3-start{
      border-bottom-right-radius:3px;
      border-top-left-radius:0; }
      .bp3-slider.bp3-vertical .bp3-slider-handle.bp3-start .bp3-slider-label{
        -webkit-transform:translate(20px);
                transform:translate(20px); }
    .bp3-slider.bp3-vertical .bp3-slider-handle.bp3-end{
      border-bottom-left-radius:0;
      border-bottom-right-radius:0;
      border-top-left-radius:3px;
      margin-bottom:8px; }

@-webkit-keyframes pt-spinner-animation{
  from{
    -webkit-transform:rotate(0deg);
            transform:rotate(0deg); }
  to{
    -webkit-transform:rotate(360deg);
            transform:rotate(360deg); } }

@keyframes pt-spinner-animation{
  from{
    -webkit-transform:rotate(0deg);
            transform:rotate(0deg); }
  to{
    -webkit-transform:rotate(360deg);
            transform:rotate(360deg); } }

.bp3-spinner{
  -webkit-box-align:center;
      -ms-flex-align:center;
          align-items:center;
  display:-webkit-box;
  display:-ms-flexbox;
  display:flex;
  -webkit-box-pack:center;
      -ms-flex-pack:center;
          justify-content:center;
  overflow:visible;
  vertical-align:middle; }
  .bp3-spinner svg{
    display:block; }
  .bp3-spinner path{
    fill-opacity:0; }
  .bp3-spinner .bp3-spinner-head{
    stroke:rgba(92, 112, 128, 0.8);
    stroke-linecap:round;
    -webkit-transform-origin:center;
            transform-origin:center;
    -webkit-transition:stroke-dashoffset 200ms cubic-bezier(0.4, 1, 0.75, 0.9);
    transition:stroke-dashoffset 200ms cubic-bezier(0.4, 1, 0.75, 0.9); }
  .bp3-spinner .bp3-spinner-track{
    stroke:rgba(92, 112, 128, 0.2); }

.bp3-spinner-animation{
  -webkit-animation:pt-spinner-animation 500ms linear infinite;
          animation:pt-spinner-animation 500ms linear infinite; }
  .bp3-no-spin > .bp3-spinner-animation{
    -webkit-animation:none;
            animation:none; }

.bp3-dark .bp3-spinner .bp3-spinner-head{
  stroke:#8a9ba8; }

.bp3-dark .bp3-spinner .bp3-spinner-track{
  stroke:rgba(16, 22, 26, 0.5); }

.bp3-spinner.bp3-intent-primary .bp3-spinner-head{
  stroke:#137cbd; }

.bp3-spinner.bp3-intent-success .bp3-spinner-head{
  stroke:#0f9960; }

.bp3-spinner.bp3-intent-warning .bp3-spinner-head{
  stroke:#d9822b; }

.bp3-spinner.bp3-intent-danger .bp3-spinner-head{
  stroke:#db3737; }
.bp3-tabs.bp3-vertical{
  display:-webkit-box;
  display:-ms-flexbox;
  display:flex; }
  .bp3-tabs.bp3-vertical > .bp3-tab-list{
    -webkit-box-align:start;
        -ms-flex-align:start;
            align-items:flex-start;
    -webkit-box-orient:vertical;
    -webkit-box-direction:normal;
        -ms-flex-direction:column;
            flex-direction:column; }
    .bp3-tabs.bp3-vertical > .bp3-tab-list .bp3-tab{
      border-radius:3px;
      padding:0 10px;
      width:100%; }
      .bp3-tabs.bp3-vertical > .bp3-tab-list .bp3-tab[aria-selected="true"]{
        background-color:rgba(19, 124, 189, 0.2);
        -webkit-box-shadow:none;
                box-shadow:none; }
    .bp3-tabs.bp3-vertical > .bp3-tab-list .bp3-tab-indicator-wrapper .bp3-tab-indicator{
      background-color:rgba(19, 124, 189, 0.2);
      border-radius:3px;
      bottom:0;
      height:auto;
      left:0;
      right:0;
      top:0; }
  .bp3-tabs.bp3-vertical > .bp3-tab-panel{
    margin-top:0;
    padding-left:20px; }

.bp3-tab-list{
  -webkit-box-align:end;
      -ms-flex-align:end;
          align-items:flex-end;
  border:none;
  display:-webkit-box;
  display:-ms-flexbox;
  display:flex;
  -webkit-box-flex:0;
      -ms-flex:0 0 auto;
          flex:0 0 auto;
  list-style:none;
  margin:0;
  padding:0;
  position:relative; }
  .bp3-tab-list > *:not(:last-child){
    margin-right:20px; }

.bp3-tab{
  overflow:hidden;
  text-overflow:ellipsis;
  white-space:nowrap;
  word-wrap:normal;
  color:#182026;
  cursor:pointer;
  -webkit-box-flex:0;
      -ms-flex:0 0 auto;
          flex:0 0 auto;
  font-size:14px;
  line-height:30px;
  max-width:100%;
  position:relative;
  vertical-align:top; }
  .bp3-tab a{
    color:inherit;
    display:block;
    text-decoration:none; }
  .bp3-tab-indicator-wrapper ~ .bp3-tab{
    background-color:transparent !important;
    -webkit-box-shadow:none !important;
            box-shadow:none !important; }
  .bp3-tab[aria-disabled="true"]{
    color:rgba(92, 112, 128, 0.6);
    cursor:not-allowed; }
  .bp3-tab[aria-selected="true"]{
    border-radius:0;
    -webkit-box-shadow:inset 0 -3px 0 #106ba3;
            box-shadow:inset 0 -3px 0 #106ba3; }
  .bp3-tab[aria-selected="true"], .bp3-tab:not([aria-disabled="true"]):hover{
    color:#106ba3; }
  .bp3-tab:focus{
    -moz-outline-radius:0; }
  .bp3-large > .bp3-tab{
    font-size:16px;
    line-height:40px; }

.bp3-tab-panel{
  margin-top:20px; }
  .bp3-tab-panel[aria-hidden="true"]{
    display:none; }

.bp3-tab-indicator-wrapper{
  left:0;
  pointer-events:none;
  position:absolute;
  top:0;
  -webkit-transform:translateX(0), translateY(0);
          transform:translateX(0), translateY(0);
  -webkit-transition:height, width, -webkit-transform;
  transition:height, width, -webkit-transform;
  transition:height, transform, width;
  transition:height, transform, width, -webkit-transform;
  -webkit-transition-duration:200ms;
          transition-duration:200ms;
  -webkit-transition-timing-function:cubic-bezier(0.4, 1, 0.75, 0.9);
          transition-timing-function:cubic-bezier(0.4, 1, 0.75, 0.9); }
  .bp3-tab-indicator-wrapper .bp3-tab-indicator{
    background-color:#106ba3;
    bottom:0;
    height:3px;
    left:0;
    position:absolute;
    right:0; }
  .bp3-tab-indicator-wrapper.bp3-no-animation{
    -webkit-transition:none;
    transition:none; }

.bp3-dark .bp3-tab{
  color:#f5f8fa; }
  .bp3-dark .bp3-tab[aria-disabled="true"]{
    color:rgba(167, 182, 194, 0.6); }
  .bp3-dark .bp3-tab[aria-selected="true"]{
    -webkit-box-shadow:inset 0 -3px 0 #48aff0;
            box-shadow:inset 0 -3px 0 #48aff0; }
  .bp3-dark .bp3-tab[aria-selected="true"], .bp3-dark .bp3-tab:not([aria-disabled="true"]):hover{
    color:#48aff0; }

.bp3-dark .bp3-tab-indicator{
  background-color:#48aff0; }

.bp3-flex-expander{
  -webkit-box-flex:1;
      -ms-flex:1 1;
          flex:1 1; }
.bp3-tag{
  display:-webkit-inline-box;
  display:-ms-inline-flexbox;
  display:inline-flex;
  -webkit-box-orient:horizontal;
  -webkit-box-direction:normal;
      -ms-flex-direction:row;
          flex-direction:row;
  -webkit-box-align:center;
      -ms-flex-align:center;
          align-items:center;
  background-color:#5c7080;
  border:none;
  border-radius:3px;
  -webkit-box-shadow:none;
          box-shadow:none;
  color:#f5f8fa;
  font-size:12px;
  line-height:16px;
  max-width:100%;
  min-height:20px;
  min-width:20px;
  padding:2px 6px;
  position:relative; }
  .bp3-tag.bp3-interactive{
    cursor:pointer; }
    .bp3-tag.bp3-interactive:hover{
      background-color:rgba(92, 112, 128, 0.85); }
    .bp3-tag.bp3-interactive.bp3-active, .bp3-tag.bp3-interactive:active{
      background-color:rgba(92, 112, 128, 0.7); }
  .bp3-tag > *{
    -webkit-box-flex:0;
        -ms-flex-positive:0;
            flex-grow:0;
    -ms-flex-negative:0;
        flex-shrink:0; }
  .bp3-tag > .bp3-fill{
    -webkit-box-flex:1;
        -ms-flex-positive:1;
            flex-grow:1;
    -ms-flex-negative:1;
        flex-shrink:1; }
  .bp3-tag::before,
  .bp3-tag > *{
    margin-right:4px; }
  .bp3-tag:empty::before,
  .bp3-tag > :last-child{
    margin-right:0; }
  .bp3-tag:focus{
    outline:rgba(19, 124, 189, 0.6) auto 2px;
    outline-offset:0;
    -moz-outline-radius:6px; }
  .bp3-tag.bp3-round{
    border-radius:30px;
    padding-left:8px;
    padding-right:8px; }
  .bp3-dark .bp3-tag{
    background-color:#bfccd6;
    color:#182026; }
    .bp3-dark .bp3-tag.bp3-interactive{
      cursor:pointer; }
      .bp3-dark .bp3-tag.bp3-interactive:hover{
        background-color:rgba(191, 204, 214, 0.85); }
      .bp3-dark .bp3-tag.bp3-interactive.bp3-active, .bp3-dark .bp3-tag.bp3-interactive:active{
        background-color:rgba(191, 204, 214, 0.7); }
    .bp3-dark .bp3-tag > .bp3-icon, .bp3-dark .bp3-tag .bp3-icon-standard, .bp3-dark .bp3-tag .bp3-icon-large{
      fill:currentColor; }
  .bp3-tag > .bp3-icon, .bp3-tag .bp3-icon-standard, .bp3-tag .bp3-icon-large{
    fill:#ffffff; }
  .bp3-tag.bp3-large,
  .bp3-large .bp3-tag{
    font-size:14px;
    line-height:20px;
    min-height:30px;
    min-width:30px;
    padding:5px 10px; }
    .bp3-tag.bp3-large::before,
    .bp3-tag.bp3-large > *,
    .bp3-large .bp3-tag::before,
    .bp3-large .bp3-tag > *{
      margin-right:7px; }
    .bp3-tag.bp3-large:empty::before,
    .bp3-tag.bp3-large > :last-child,
    .bp3-large .bp3-tag:empty::before,
    .bp3-large .bp3-tag > :last-child{
      margin-right:0; }
    .bp3-tag.bp3-large.bp3-round,
    .bp3-large .bp3-tag.bp3-round{
      padding-left:12px;
      padding-right:12px; }
  .bp3-tag.bp3-intent-primary{
    background:#137cbd;
    color:#ffffff; }
    .bp3-tag.bp3-intent-primary.bp3-interactive{
      cursor:pointer; }
      .bp3-tag.bp3-intent-primary.bp3-interactive:hover{
        background-color:rgba(19, 124, 189, 0.85); }
      .bp3-tag.bp3-intent-primary.bp3-interactive.bp3-active, .bp3-tag.bp3-intent-primary.bp3-interactive:active{
        background-color:rgba(19, 124, 189, 0.7); }
  .bp3-tag.bp3-intent-success{
    background:#0f9960;
    color:#ffffff; }
    .bp3-tag.bp3-intent-success.bp3-interactive{
      cursor:pointer; }
      .bp3-tag.bp3-intent-success.bp3-interactive:hover{
        background-color:rgba(15, 153, 96, 0.85); }
      .bp3-tag.bp3-intent-success.bp3-interactive.bp3-active, .bp3-tag.bp3-intent-success.bp3-interactive:active{
        background-color:rgba(15, 153, 96, 0.7); }
  .bp3-tag.bp3-intent-warning{
    background:#d9822b;
    color:#ffffff; }
    .bp3-tag.bp3-intent-warning.bp3-interactive{
      cursor:pointer; }
      .bp3-tag.bp3-intent-warning.bp3-interactive:hover{
        background-color:rgba(217, 130, 43, 0.85); }
      .bp3-tag.bp3-intent-warning.bp3-interactive.bp3-active, .bp3-tag.bp3-intent-warning.bp3-interactive:active{
        background-color:rgba(217, 130, 43, 0.7); }
  .bp3-tag.bp3-intent-danger{
    background:#db3737;
    color:#ffffff; }
    .bp3-tag.bp3-intent-danger.bp3-interactive{
      cursor:pointer; }
      .bp3-tag.bp3-intent-danger.bp3-interactive:hover{
        background-color:rgba(219, 55, 55, 0.85); }
      .bp3-tag.bp3-intent-danger.bp3-interactive.bp3-active, .bp3-tag.bp3-intent-danger.bp3-interactive:active{
        background-color:rgba(219, 55, 55, 0.7); }
  .bp3-tag.bp3-fill{
    display:-webkit-box;
    display:-ms-flexbox;
    display:flex;
    width:100%; }
  .bp3-tag.bp3-minimal > .bp3-icon, .bp3-tag.bp3-minimal .bp3-icon-standard, .bp3-tag.bp3-minimal .bp3-icon-large{
    fill:#5c7080; }
  .bp3-tag.bp3-minimal:not([class*="bp3-intent-"]){
    background-color:rgba(138, 155, 168, 0.2);
    color:#182026; }
    .bp3-tag.bp3-minimal:not([class*="bp3-intent-"]).bp3-interactive{
      cursor:pointer; }
      .bp3-tag.bp3-minimal:not([class*="bp3-intent-"]).bp3-interactive:hover{
        background-color:rgba(92, 112, 128, 0.3); }
      .bp3-tag.bp3-minimal:not([class*="bp3-intent-"]).bp3-interactive.bp3-active, .bp3-tag.bp3-minimal:not([class*="bp3-intent-"]).bp3-interactive:active{
        background-color:rgba(92, 112, 128, 0.4); }
    .bp3-dark .bp3-tag.bp3-minimal:not([class*="bp3-intent-"]){
      color:#f5f8fa; }
      .bp3-dark .bp3-tag.bp3-minimal:not([class*="bp3-intent-"]).bp3-interactive{
        cursor:pointer; }
        .bp3-dark .bp3-tag.bp3-minimal:not([class*="bp3-intent-"]).bp3-interactive:hover{
          background-color:rgba(191, 204, 214, 0.3); }
        .bp3-dark .bp3-tag.bp3-minimal:not([class*="bp3-intent-"]).bp3-interactive.bp3-active, .bp3-dark .bp3-tag.bp3-minimal:not([class*="bp3-intent-"]).bp3-interactive:active{
          background-color:rgba(191, 204, 214, 0.4); }
      .bp3-dark .bp3-tag.bp3-minimal:not([class*="bp3-intent-"]) > .bp3-icon, .bp3-dark .bp3-tag.bp3-minimal:not([class*="bp3-intent-"]) .bp3-icon-standard, .bp3-dark .bp3-tag.bp3-minimal:not([class*="bp3-intent-"]) .bp3-icon-large{
        fill:#a7b6c2; }
  .bp3-tag.bp3-minimal.bp3-intent-primary{
    background-color:rgba(19, 124, 189, 0.15);
    color:#106ba3; }
    .bp3-tag.bp3-minimal.bp3-intent-primary.bp3-interactive{
      cursor:pointer; }
      .bp3-tag.bp3-minimal.bp3-intent-primary.bp3-interactive:hover{
        background-color:rgba(19, 124, 189, 0.25); }
      .bp3-tag.bp3-minimal.bp3-intent-primary.bp3-interactive.bp3-active, .bp3-tag.bp3-minimal.bp3-intent-primary.bp3-interactive:active{
        background-color:rgba(19, 124, 189, 0.35); }
    .bp3-tag.bp3-minimal.bp3-intent-primary > .bp3-icon, .bp3-tag.bp3-minimal.bp3-intent-primary .bp3-icon-standard, .bp3-tag.bp3-minimal.bp3-intent-primary .bp3-icon-large{
      fill:#137cbd; }
    .bp3-dark .bp3-tag.bp3-minimal.bp3-intent-primary{
      background-color:rgba(19, 124, 189, 0.25);
      color:#48aff0; }
      .bp3-dark .bp3-tag.bp3-minimal.bp3-intent-primary.bp3-interactive{
        cursor:pointer; }
        .bp3-dark .bp3-tag.bp3-minimal.bp3-intent-primary.bp3-interactive:hover{
          background-color:rgba(19, 124, 189, 0.35); }
        .bp3-dark .bp3-tag.bp3-minimal.bp3-intent-primary.bp3-interactive.bp3-active, .bp3-dark .bp3-tag.bp3-minimal.bp3-intent-primary.bp3-interactive:active{
          background-color:rgba(19, 124, 189, 0.45); }
  .bp3-tag.bp3-minimal.bp3-intent-success{
    background-color:rgba(15, 153, 96, 0.15);
    color:#0d8050; }
    .bp3-tag.bp3-minimal.bp3-intent-success.bp3-interactive{
      cursor:pointer; }
      .bp3-tag.bp3-minimal.bp3-intent-success.bp3-interactive:hover{
        background-color:rgba(15, 153, 96, 0.25); }
      .bp3-tag.bp3-minimal.bp3-intent-success.bp3-interactive.bp3-active, .bp3-tag.bp3-minimal.bp3-intent-success.bp3-interactive:active{
        background-color:rgba(15, 153, 96, 0.35); }
    .bp3-tag.bp3-minimal.bp3-intent-success > .bp3-icon, .bp3-tag.bp3-minimal.bp3-intent-success .bp3-icon-standard, .bp3-tag.bp3-minimal.bp3-intent-success .bp3-icon-large{
      fill:#0f9960; }
    .bp3-dark .bp3-tag.bp3-minimal.bp3-intent-success{
      background-color:rgba(15, 153, 96, 0.25);
      color:#3dcc91; }
      .bp3-dark .bp3-tag.bp3-minimal.bp3-intent-success.bp3-interactive{
        cursor:pointer; }
        .bp3-dark .bp3-tag.bp3-minimal.bp3-intent-success.bp3-interactive:hover{
          background-color:rgba(15, 153, 96, 0.35); }
        .bp3-dark .bp3-tag.bp3-minimal.bp3-intent-success.bp3-interactive.bp3-active, .bp3-dark .bp3-tag.bp3-minimal.bp3-intent-success.bp3-interactive:active{
          background-color:rgba(15, 153, 96, 0.45); }
  .bp3-tag.bp3-minimal.bp3-intent-warning{
    background-color:rgba(217, 130, 43, 0.15);
    color:#bf7326; }
    .bp3-tag.bp3-minimal.bp3-intent-warning.bp3-interactive{
      cursor:pointer; }
      .bp3-tag.bp3-minimal.bp3-intent-warning.bp3-interactive:hover{
        background-color:rgba(217, 130, 43, 0.25); }
      .bp3-tag.bp3-minimal.bp3-intent-warning.bp3-interactive.bp3-active, .bp3-tag.bp3-minimal.bp3-intent-warning.bp3-interactive:active{
        background-color:rgba(217, 130, 43, 0.35); }
    .bp3-tag.bp3-minimal.bp3-intent-warning > .bp3-icon, .bp3-tag.bp3-minimal.bp3-intent-warning .bp3-icon-standard, .bp3-tag.bp3-minimal.bp3-intent-warning .bp3-icon-large{
      fill:#d9822b; }
    .bp3-dark .bp3-tag.bp3-minimal.bp3-intent-warning{
      background-color:rgba(217, 130, 43, 0.25);
      color:#ffb366; }
      .bp3-dark .bp3-tag.bp3-minimal.bp3-intent-warning.bp3-interactive{
        cursor:pointer; }
        .bp3-dark .bp3-tag.bp3-minimal.bp3-intent-warning.bp3-interactive:hover{
          background-color:rgba(217, 130, 43, 0.35); }
        .bp3-dark .bp3-tag.bp3-minimal.bp3-intent-warning.bp3-interactive.bp3-active, .bp3-dark .bp3-tag.bp3-minimal.bp3-intent-warning.bp3-interactive:active{
          background-color:rgba(217, 130, 43, 0.45); }
  .bp3-tag.bp3-minimal.bp3-intent-danger{
    background-color:rgba(219, 55, 55, 0.15);
    color:#c23030; }
    .bp3-tag.bp3-minimal.bp3-intent-danger.bp3-interactive{
      cursor:pointer; }
      .bp3-tag.bp3-minimal.bp3-intent-danger.bp3-interactive:hover{
        background-color:rgba(219, 55, 55, 0.25); }
      .bp3-tag.bp3-minimal.bp3-intent-danger.bp3-interactive.bp3-active, .bp3-tag.bp3-minimal.bp3-intent-danger.bp3-interactive:active{
        background-color:rgba(219, 55, 55, 0.35); }
    .bp3-tag.bp3-minimal.bp3-intent-danger > .bp3-icon, .bp3-tag.bp3-minimal.bp3-intent-danger .bp3-icon-standard, .bp3-tag.bp3-minimal.bp3-intent-danger .bp3-icon-large{
      fill:#db3737; }
    .bp3-dark .bp3-tag.bp3-minimal.bp3-intent-danger{
      background-color:rgba(219, 55, 55, 0.25);
      color:#ff7373; }
      .bp3-dark .bp3-tag.bp3-minimal.bp3-intent-danger.bp3-interactive{
        cursor:pointer; }
        .bp3-dark .bp3-tag.bp3-minimal.bp3-intent-danger.bp3-interactive:hover{
          background-color:rgba(219, 55, 55, 0.35); }
        .bp3-dark .bp3-tag.bp3-minimal.bp3-intent-danger.bp3-interactive.bp3-active, .bp3-dark .bp3-tag.bp3-minimal.bp3-intent-danger.bp3-interactive:active{
          background-color:rgba(219, 55, 55, 0.45); }

.bp3-tag-remove{
  background:none;
  border:none;
  color:inherit;
  cursor:pointer;
  display:-webkit-box;
  display:-ms-flexbox;
  display:flex;
  margin-bottom:-2px;
  margin-right:-6px !important;
  margin-top:-2px;
  opacity:0.5;
  padding:2px;
  padding-left:0; }
  .bp3-tag-remove:hover{
    background:none;
    opacity:0.8;
    text-decoration:none; }
  .bp3-tag-remove:active{
    opacity:1; }
  .bp3-tag-remove:empty::before{
    font-family:"Icons16", sans-serif;
    font-size:16px;
    font-style:normal;
    font-weight:400;
    line-height:1;
    -moz-osx-font-smoothing:grayscale;
    -webkit-font-smoothing:antialiased;
    content:""; }
  .bp3-large .bp3-tag-remove{
    margin-right:-10px !important;
    padding:0 5px 0 0; }
    .bp3-large .bp3-tag-remove:empty::before{
      font-family:"Icons20", sans-serif;
      font-size:20px;
      font-style:normal;
      font-weight:400;
      line-height:1; }
.bp3-tag-input{
  display:-webkit-box;
  display:-ms-flexbox;
  display:flex;
  -webkit-box-orient:horizontal;
  -webkit-box-direction:normal;
      -ms-flex-direction:row;
          flex-direction:row;
  -webkit-box-align:start;
      -ms-flex-align:start;
          align-items:flex-start;
  cursor:text;
  height:auto;
  line-height:inherit;
  min-height:30px;
  padding-left:5px;
  padding-right:0; }
  .bp3-tag-input > *{
    -webkit-box-flex:0;
        -ms-flex-positive:0;
            flex-grow:0;
    -ms-flex-negative:0;
        flex-shrink:0; }
  .bp3-tag-input > .bp3-tag-input-values{
    -webkit-box-flex:1;
        -ms-flex-positive:1;
            flex-grow:1;
    -ms-flex-negative:1;
        flex-shrink:1; }
  .bp3-tag-input .bp3-tag-input-icon{
    color:#5c7080;
    margin-left:2px;
    margin-right:7px;
    margin-top:7px; }
  .bp3-tag-input .bp3-tag-input-values{
    display:-webkit-box;
    display:-ms-flexbox;
    display:flex;
    -webkit-box-orient:horizontal;
    -webkit-box-direction:normal;
        -ms-flex-direction:row;
            flex-direction:row;
    -webkit-box-align:center;
        -ms-flex-align:center;
            align-items:center;
    -ms-flex-item-align:stretch;
        align-self:stretch;
    -ms-flex-wrap:wrap;
        flex-wrap:wrap;
    margin-right:7px;
    margin-top:5px;
    min-width:0; }
    .bp3-tag-input .bp3-tag-input-values > *{
      -webkit-box-flex:0;
          -ms-flex-positive:0;
              flex-grow:0;
      -ms-flex-negative:0;
          flex-shrink:0; }
    .bp3-tag-input .bp3-tag-input-values > .bp3-fill{
      -webkit-box-flex:1;
          -ms-flex-positive:1;
              flex-grow:1;
      -ms-flex-negative:1;
          flex-shrink:1; }
    .bp3-tag-input .bp3-tag-input-values::before,
    .bp3-tag-input .bp3-tag-input-values > *{
      margin-right:5px; }
    .bp3-tag-input .bp3-tag-input-values:empty::before,
    .bp3-tag-input .bp3-tag-input-values > :last-child{
      margin-right:0; }
    .bp3-tag-input .bp3-tag-input-values:first-child .bp3-input-ghost:first-child{
      padding-left:5px; }
    .bp3-tag-input .bp3-tag-input-values > *{
      margin-bottom:5px; }
  .bp3-tag-input .bp3-tag{
    overflow-wrap:break-word; }
    .bp3-tag-input .bp3-tag.bp3-active{
      outline:rgba(19, 124, 189, 0.6) auto 2px;
      outline-offset:0;
      -moz-outline-radius:6px; }
  .bp3-tag-input .bp3-input-ghost{
    -webkit-box-flex:1;
        -ms-flex:1 1 auto;
            flex:1 1 auto;
    line-height:20px;
    width:80px; }
    .bp3-tag-input .bp3-input-ghost:disabled, .bp3-tag-input .bp3-input-ghost.bp3-disabled{
      cursor:not-allowed; }
  .bp3-tag-input .bp3-button,
  .bp3-tag-input .bp3-spinner{
    margin:3px;
    margin-left:0; }
  .bp3-tag-input .bp3-button{
    min-height:24px;
    min-width:24px;
    padding:0 7px; }
  .bp3-tag-input.bp3-large{
    height:auto;
    min-height:40px; }
    .bp3-tag-input.bp3-large::before,
    .bp3-tag-input.bp3-large > *{
      margin-right:10px; }
    .bp3-tag-input.bp3-large:empty::before,
    .bp3-tag-input.bp3-large > :last-child{
      margin-right:0; }
    .bp3-tag-input.bp3-large .bp3-tag-input-icon{
      margin-left:5px;
      margin-top:10px; }
    .bp3-tag-input.bp3-large .bp3-input-ghost{
      line-height:30px; }
    .bp3-tag-input.bp3-large .bp3-button{
      min-height:30px;
      min-width:30px;
      padding:5px 10px;
      margin:5px;
      margin-left:0; }
    .bp3-tag-input.bp3-large .bp3-spinner{
      margin:8px;
      margin-left:0; }
  .bp3-tag-input.bp3-active{
    background-color:#ffffff;
    -webkit-box-shadow:0 0 0 1px #137cbd, 0 0 0 3px rgba(19, 124, 189, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.2);
            box-shadow:0 0 0 1px #137cbd, 0 0 0 3px rgba(19, 124, 189, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.2); }
    .bp3-tag-input.bp3-active.bp3-intent-primary{
      -webkit-box-shadow:0 0 0 1px #106ba3, 0 0 0 3px rgba(16, 107, 163, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.2);
              box-shadow:0 0 0 1px #106ba3, 0 0 0 3px rgba(16, 107, 163, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.2); }
    .bp3-tag-input.bp3-active.bp3-intent-success{
      -webkit-box-shadow:0 0 0 1px #0d8050, 0 0 0 3px rgba(13, 128, 80, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.2);
              box-shadow:0 0 0 1px #0d8050, 0 0 0 3px rgba(13, 128, 80, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.2); }
    .bp3-tag-input.bp3-active.bp3-intent-warning{
      -webkit-box-shadow:0 0 0 1px #bf7326, 0 0 0 3px rgba(191, 115, 38, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.2);
              box-shadow:0 0 0 1px #bf7326, 0 0 0 3px rgba(191, 115, 38, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.2); }
    .bp3-tag-input.bp3-active.bp3-intent-danger{
      -webkit-box-shadow:0 0 0 1px #c23030, 0 0 0 3px rgba(194, 48, 48, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.2);
              box-shadow:0 0 0 1px #c23030, 0 0 0 3px rgba(194, 48, 48, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.2); }
  .bp3-dark .bp3-tag-input .bp3-tag-input-icon, .bp3-tag-input.bp3-dark .bp3-tag-input-icon{
    color:#a7b6c2; }
  .bp3-dark .bp3-tag-input .bp3-input-ghost, .bp3-tag-input.bp3-dark .bp3-input-ghost{
    color:#f5f8fa; }
    .bp3-dark .bp3-tag-input .bp3-input-ghost::-webkit-input-placeholder, .bp3-tag-input.bp3-dark .bp3-input-ghost::-webkit-input-placeholder{
      color:rgba(167, 182, 194, 0.6); }
    .bp3-dark .bp3-tag-input .bp3-input-ghost::-moz-placeholder, .bp3-tag-input.bp3-dark .bp3-input-ghost::-moz-placeholder{
      color:rgba(167, 182, 194, 0.6); }
    .bp3-dark .bp3-tag-input .bp3-input-ghost:-ms-input-placeholder, .bp3-tag-input.bp3-dark .bp3-input-ghost:-ms-input-placeholder{
      color:rgba(167, 182, 194, 0.6); }
    .bp3-dark .bp3-tag-input .bp3-input-ghost::-ms-input-placeholder, .bp3-tag-input.bp3-dark .bp3-input-ghost::-ms-input-placeholder{
      color:rgba(167, 182, 194, 0.6); }
    .bp3-dark .bp3-tag-input .bp3-input-ghost::placeholder, .bp3-tag-input.bp3-dark .bp3-input-ghost::placeholder{
      color:rgba(167, 182, 194, 0.6); }
  .bp3-dark .bp3-tag-input.bp3-active, .bp3-tag-input.bp3-dark.bp3-active{
    background-color:rgba(16, 22, 26, 0.3);
    -webkit-box-shadow:0 0 0 1px #137cbd, 0 0 0 1px #137cbd, 0 0 0 3px rgba(19, 124, 189, 0.3), inset 0 0 0 1px rgba(16, 22, 26, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.4);
            box-shadow:0 0 0 1px #137cbd, 0 0 0 1px #137cbd, 0 0 0 3px rgba(19, 124, 189, 0.3), inset 0 0 0 1px rgba(16, 22, 26, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.4); }
    .bp3-dark .bp3-tag-input.bp3-active.bp3-intent-primary, .bp3-tag-input.bp3-dark.bp3-active.bp3-intent-primary{
      -webkit-box-shadow:0 0 0 1px #106ba3, 0 0 0 3px rgba(16, 107, 163, 0.3), inset 0 0 0 1px rgba(16, 22, 26, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.4);
              box-shadow:0 0 0 1px #106ba3, 0 0 0 3px rgba(16, 107, 163, 0.3), inset 0 0 0 1px rgba(16, 22, 26, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.4); }
    .bp3-dark .bp3-tag-input.bp3-active.bp3-intent-success, .bp3-tag-input.bp3-dark.bp3-active.bp3-intent-success{
      -webkit-box-shadow:0 0 0 1px #0d8050, 0 0 0 3px rgba(13, 128, 80, 0.3), inset 0 0 0 1px rgba(16, 22, 26, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.4);
              box-shadow:0 0 0 1px #0d8050, 0 0 0 3px rgba(13, 128, 80, 0.3), inset 0 0 0 1px rgba(16, 22, 26, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.4); }
    .bp3-dark .bp3-tag-input.bp3-active.bp3-intent-warning, .bp3-tag-input.bp3-dark.bp3-active.bp3-intent-warning{
      -webkit-box-shadow:0 0 0 1px #bf7326, 0 0 0 3px rgba(191, 115, 38, 0.3), inset 0 0 0 1px rgba(16, 22, 26, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.4);
              box-shadow:0 0 0 1px #bf7326, 0 0 0 3px rgba(191, 115, 38, 0.3), inset 0 0 0 1px rgba(16, 22, 26, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.4); }
    .bp3-dark .bp3-tag-input.bp3-active.bp3-intent-danger, .bp3-tag-input.bp3-dark.bp3-active.bp3-intent-danger{
      -webkit-box-shadow:0 0 0 1px #c23030, 0 0 0 3px rgba(194, 48, 48, 0.3), inset 0 0 0 1px rgba(16, 22, 26, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.4);
              box-shadow:0 0 0 1px #c23030, 0 0 0 3px rgba(194, 48, 48, 0.3), inset 0 0 0 1px rgba(16, 22, 26, 0.3), inset 0 1px 1px rgba(16, 22, 26, 0.4); }

.bp3-input-ghost{
  background:none;
  border:none;
  -webkit-box-shadow:none;
          box-shadow:none;
  padding:0; }
  .bp3-input-ghost::-webkit-input-placeholder{
    color:rgba(92, 112, 128, 0.6);
    opacity:1; }
  .bp3-input-ghost::-moz-placeholder{
    color:rgba(92, 112, 128, 0.6);
    opacity:1; }
  .bp3-input-ghost:-ms-input-placeholder{
    color:rgba(92, 112, 128, 0.6);
    opacity:1; }
  .bp3-input-ghost::-ms-input-placeholder{
    color:rgba(92, 112, 128, 0.6);
    opacity:1; }
  .bp3-input-ghost::placeholder{
    color:rgba(92, 112, 128, 0.6);
    opacity:1; }
  .bp3-input-ghost:focus{
    outline:none !important; }
.bp3-toast{
  -webkit-box-align:start;
      -ms-flex-align:start;
          align-items:flex-start;
  background-color:#ffffff;
  border-radius:3px;
  -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.1), 0 2px 4px rgba(16, 22, 26, 0.2), 0 8px 24px rgba(16, 22, 26, 0.2);
          box-shadow:0 0 0 1px rgba(16, 22, 26, 0.1), 0 2px 4px rgba(16, 22, 26, 0.2), 0 8px 24px rgba(16, 22, 26, 0.2);
  display:-webkit-box;
  display:-ms-flexbox;
  display:flex;
  margin:20px 0 0;
  max-width:500px;
  min-width:300px;
  pointer-events:all;
  position:relative !important; }
  .bp3-toast.bp3-toast-enter, .bp3-toast.bp3-toast-appear{
    -webkit-transform:translateY(-40px);
            transform:translateY(-40px); }
  .bp3-toast.bp3-toast-enter-active, .bp3-toast.bp3-toast-appear-active{
    -webkit-transform:translateY(0);
            transform:translateY(0);
    -webkit-transition-delay:0;
            transition-delay:0;
    -webkit-transition-duration:300ms;
            transition-duration:300ms;
    -webkit-transition-property:-webkit-transform;
    transition-property:-webkit-transform;
    transition-property:transform;
    transition-property:transform, -webkit-transform;
    -webkit-transition-timing-function:cubic-bezier(0.54, 1.12, 0.38, 1.11);
            transition-timing-function:cubic-bezier(0.54, 1.12, 0.38, 1.11); }
  .bp3-toast.bp3-toast-enter ~ .bp3-toast, .bp3-toast.bp3-toast-appear ~ .bp3-toast{
    -webkit-transform:translateY(-40px);
            transform:translateY(-40px); }
  .bp3-toast.bp3-toast-enter-active ~ .bp3-toast, .bp3-toast.bp3-toast-appear-active ~ .bp3-toast{
    -webkit-transform:translateY(0);
            transform:translateY(0);
    -webkit-transition-delay:0;
            transition-delay:0;
    -webkit-transition-duration:300ms;
            transition-duration:300ms;
    -webkit-transition-property:-webkit-transform;
    transition-property:-webkit-transform;
    transition-property:transform;
    transition-property:transform, -webkit-transform;
    -webkit-transition-timing-function:cubic-bezier(0.54, 1.12, 0.38, 1.11);
            transition-timing-function:cubic-bezier(0.54, 1.12, 0.38, 1.11); }
  .bp3-toast.bp3-toast-exit{
    opacity:1;
    -webkit-filter:blur(0);
            filter:blur(0); }
  .bp3-toast.bp3-toast-exit-active{
    opacity:0;
    -webkit-filter:blur(10px);
            filter:blur(10px);
    -webkit-transition-delay:0;
            transition-delay:0;
    -webkit-transition-duration:300ms;
            transition-duration:300ms;
    -webkit-transition-property:opacity, -webkit-filter;
    transition-property:opacity, -webkit-filter;
    transition-property:opacity, filter;
    transition-property:opacity, filter, -webkit-filter;
    -webkit-transition-timing-function:cubic-bezier(0.4, 1, 0.75, 0.9);
            transition-timing-function:cubic-bezier(0.4, 1, 0.75, 0.9); }
  .bp3-toast.bp3-toast-exit ~ .bp3-toast{
    -webkit-transform:translateY(0);
            transform:translateY(0); }
  .bp3-toast.bp3-toast-exit-active ~ .bp3-toast{
    -webkit-transform:translateY(-40px);
            transform:translateY(-40px);
    -webkit-transition-delay:50ms;
            transition-delay:50ms;
    -webkit-transition-duration:100ms;
            transition-duration:100ms;
    -webkit-transition-property:-webkit-transform;
    transition-property:-webkit-transform;
    transition-property:transform;
    transition-property:transform, -webkit-transform;
    -webkit-transition-timing-function:cubic-bezier(0.4, 1, 0.75, 0.9);
            transition-timing-function:cubic-bezier(0.4, 1, 0.75, 0.9); }
  .bp3-toast .bp3-button-group{
    -webkit-box-flex:0;
        -ms-flex:0 0 auto;
            flex:0 0 auto;
    padding:5px;
    padding-left:0; }
  .bp3-toast > .bp3-icon{
    color:#5c7080;
    margin:12px;
    margin-right:0; }
  .bp3-toast.bp3-dark,
  .bp3-dark .bp3-toast{
    background-color:#394b59;
    -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.2), 0 2px 4px rgba(16, 22, 26, 0.4), 0 8px 24px rgba(16, 22, 26, 0.4);
            box-shadow:0 0 0 1px rgba(16, 22, 26, 0.2), 0 2px 4px rgba(16, 22, 26, 0.4), 0 8px 24px rgba(16, 22, 26, 0.4); }
    .bp3-toast.bp3-dark > .bp3-icon,
    .bp3-dark .bp3-toast > .bp3-icon{
      color:#a7b6c2; }
  .bp3-toast[class*="bp3-intent-"] a{
    color:rgba(255, 255, 255, 0.7); }
    .bp3-toast[class*="bp3-intent-"] a:hover{
      color:#ffffff; }
  .bp3-toast[class*="bp3-intent-"] > .bp3-icon{
    color:#ffffff; }
  .bp3-toast[class*="bp3-intent-"] .bp3-button, .bp3-toast[class*="bp3-intent-"] .bp3-button::before,
  .bp3-toast[class*="bp3-intent-"] .bp3-button .bp3-icon, .bp3-toast[class*="bp3-intent-"] .bp3-button:active{
    color:rgba(255, 255, 255, 0.7) !important; }
  .bp3-toast[class*="bp3-intent-"] .bp3-button:focus{
    outline-color:rgba(255, 255, 255, 0.5); }
  .bp3-toast[class*="bp3-intent-"] .bp3-button:hover{
    background-color:rgba(255, 255, 255, 0.15) !important;
    color:#ffffff !important; }
  .bp3-toast[class*="bp3-intent-"] .bp3-button:active{
    background-color:rgba(255, 255, 255, 0.3) !important;
    color:#ffffff !important; }
  .bp3-toast[class*="bp3-intent-"] .bp3-button::after{
    background:rgba(255, 255, 255, 0.3) !important; }
  .bp3-toast.bp3-intent-primary{
    background-color:#137cbd;
    color:#ffffff; }
  .bp3-toast.bp3-intent-success{
    background-color:#0f9960;
    color:#ffffff; }
  .bp3-toast.bp3-intent-warning{
    background-color:#d9822b;
    color:#ffffff; }
  .bp3-toast.bp3-intent-danger{
    background-color:#db3737;
    color:#ffffff; }

.bp3-toast-message{
  -webkit-box-flex:1;
      -ms-flex:1 1 auto;
          flex:1 1 auto;
  padding:11px;
  word-break:break-word; }

.bp3-toast-container{
  -webkit-box-align:center;
      -ms-flex-align:center;
          align-items:center;
  display:-webkit-box !important;
  display:-ms-flexbox !important;
  display:flex !important;
  -webkit-box-orient:vertical;
  -webkit-box-direction:normal;
      -ms-flex-direction:column;
          flex-direction:column;
  left:0;
  overflow:hidden;
  padding:0 20px 20px;
  pointer-events:none;
  right:0;
  z-index:40; }
  .bp3-toast-container.bp3-toast-container-in-portal{
    position:fixed; }
  .bp3-toast-container.bp3-toast-container-inline{
    position:absolute; }
  .bp3-toast-container.bp3-toast-container-top{
    top:0; }
  .bp3-toast-container.bp3-toast-container-bottom{
    bottom:0;
    -webkit-box-orient:vertical;
    -webkit-box-direction:reverse;
        -ms-flex-direction:column-reverse;
            flex-direction:column-reverse;
    top:auto; }
  .bp3-toast-container.bp3-toast-container-left{
    -webkit-box-align:start;
        -ms-flex-align:start;
            align-items:flex-start; }
  .bp3-toast-container.bp3-toast-container-right{
    -webkit-box-align:end;
        -ms-flex-align:end;
            align-items:flex-end; }

.bp3-toast-container-bottom .bp3-toast.bp3-toast-enter:not(.bp3-toast-enter-active),
.bp3-toast-container-bottom .bp3-toast.bp3-toast-enter:not(.bp3-toast-enter-active) ~ .bp3-toast, .bp3-toast-container-bottom .bp3-toast.bp3-toast-appear:not(.bp3-toast-appear-active),
.bp3-toast-container-bottom .bp3-toast.bp3-toast-appear:not(.bp3-toast-appear-active) ~ .bp3-toast,
.bp3-toast-container-bottom .bp3-toast.bp3-toast-exit-active ~ .bp3-toast,
.bp3-toast-container-bottom .bp3-toast.bp3-toast-leave-active ~ .bp3-toast{
  -webkit-transform:translateY(60px);
          transform:translateY(60px); }
.bp3-tooltip{
  -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.1), 0 2px 4px rgba(16, 22, 26, 0.2), 0 8px 24px rgba(16, 22, 26, 0.2);
          box-shadow:0 0 0 1px rgba(16, 22, 26, 0.1), 0 2px 4px rgba(16, 22, 26, 0.2), 0 8px 24px rgba(16, 22, 26, 0.2);
  -webkit-transform:scale(1);
          transform:scale(1); }
  .bp3-tooltip .bp3-popover-arrow{
    height:22px;
    position:absolute;
    width:22px; }
    .bp3-tooltip .bp3-popover-arrow::before{
      height:14px;
      margin:4px;
      width:14px; }
  .bp3-tether-element-attached-bottom.bp3-tether-target-attached-top > .bp3-tooltip{
    margin-bottom:11px;
    margin-top:-11px; }
    .bp3-tether-element-attached-bottom.bp3-tether-target-attached-top > .bp3-tooltip > .bp3-popover-arrow{
      bottom:-8px; }
      .bp3-tether-element-attached-bottom.bp3-tether-target-attached-top > .bp3-tooltip > .bp3-popover-arrow svg{
        -webkit-transform:rotate(-90deg);
                transform:rotate(-90deg); }
  .bp3-tether-element-attached-left.bp3-tether-target-attached-right > .bp3-tooltip{
    margin-left:11px; }
    .bp3-tether-element-attached-left.bp3-tether-target-attached-right > .bp3-tooltip > .bp3-popover-arrow{
      left:-8px; }
      .bp3-tether-element-attached-left.bp3-tether-target-attached-right > .bp3-tooltip > .bp3-popover-arrow svg{
        -webkit-transform:rotate(0);
                transform:rotate(0); }
  .bp3-tether-element-attached-top.bp3-tether-target-attached-bottom > .bp3-tooltip{
    margin-top:11px; }
    .bp3-tether-element-attached-top.bp3-tether-target-attached-bottom > .bp3-tooltip > .bp3-popover-arrow{
      top:-8px; }
      .bp3-tether-element-attached-top.bp3-tether-target-attached-bottom > .bp3-tooltip > .bp3-popover-arrow svg{
        -webkit-transform:rotate(90deg);
                transform:rotate(90deg); }
  .bp3-tether-element-attached-right.bp3-tether-target-attached-left > .bp3-tooltip{
    margin-left:-11px;
    margin-right:11px; }
    .bp3-tether-element-attached-right.bp3-tether-target-attached-left > .bp3-tooltip > .bp3-popover-arrow{
      right:-8px; }
      .bp3-tether-element-attached-right.bp3-tether-target-attached-left > .bp3-tooltip > .bp3-popover-arrow svg{
        -webkit-transform:rotate(180deg);
                transform:rotate(180deg); }
  .bp3-tether-element-attached-middle > .bp3-tooltip > .bp3-popover-arrow{
    top:50%;
    -webkit-transform:translateY(-50%);
            transform:translateY(-50%); }
  .bp3-tether-element-attached-center > .bp3-tooltip > .bp3-popover-arrow{
    right:50%;
    -webkit-transform:translateX(50%);
            transform:translateX(50%); }
  .bp3-tether-element-attached-top.bp3-tether-target-attached-top > .bp3-tooltip > .bp3-popover-arrow{
    top:-0.22183px; }
  .bp3-tether-element-attached-right.bp3-tether-target-attached-right > .bp3-tooltip > .bp3-popover-arrow{
    right:-0.22183px; }
  .bp3-tether-element-attached-left.bp3-tether-target-attached-left > .bp3-tooltip > .bp3-popover-arrow{
    left:-0.22183px; }
  .bp3-tether-element-attached-bottom.bp3-tether-target-attached-bottom > .bp3-tooltip > .bp3-popover-arrow{
    bottom:-0.22183px; }
  .bp3-tether-element-attached-top.bp3-tether-element-attached-left > .bp3-tooltip{
    -webkit-transform-origin:top left;
            transform-origin:top left; }
  .bp3-tether-element-attached-top.bp3-tether-element-attached-center > .bp3-tooltip{
    -webkit-transform-origin:top center;
            transform-origin:top center; }
  .bp3-tether-element-attached-top.bp3-tether-element-attached-right > .bp3-tooltip{
    -webkit-transform-origin:top right;
            transform-origin:top right; }
  .bp3-tether-element-attached-middle.bp3-tether-element-attached-left > .bp3-tooltip{
    -webkit-transform-origin:center left;
            transform-origin:center left; }
  .bp3-tether-element-attached-middle.bp3-tether-element-attached-center > .bp3-tooltip{
    -webkit-transform-origin:center center;
            transform-origin:center center; }
  .bp3-tether-element-attached-middle.bp3-tether-element-attached-right > .bp3-tooltip{
    -webkit-transform-origin:center right;
            transform-origin:center right; }
  .bp3-tether-element-attached-bottom.bp3-tether-element-attached-left > .bp3-tooltip{
    -webkit-transform-origin:bottom left;
            transform-origin:bottom left; }
  .bp3-tether-element-attached-bottom.bp3-tether-element-attached-center > .bp3-tooltip{
    -webkit-transform-origin:bottom center;
            transform-origin:bottom center; }
  .bp3-tether-element-attached-bottom.bp3-tether-element-attached-right > .bp3-tooltip{
    -webkit-transform-origin:bottom right;
            transform-origin:bottom right; }
  .bp3-tooltip .bp3-popover-content{
    background:#394b59;
    color:#f5f8fa; }
  .bp3-tooltip .bp3-popover-arrow::before{
    -webkit-box-shadow:1px 1px 6px rgba(16, 22, 26, 0.2);
            box-shadow:1px 1px 6px rgba(16, 22, 26, 0.2); }
  .bp3-tooltip .bp3-popover-arrow-border{
    fill:#10161a;
    fill-opacity:0.1; }
  .bp3-tooltip .bp3-popover-arrow-fill{
    fill:#394b59; }
  .bp3-popover-enter > .bp3-tooltip, .bp3-popover-appear > .bp3-tooltip{
    -webkit-transform:scale(0.8);
            transform:scale(0.8); }
  .bp3-popover-enter-active > .bp3-tooltip, .bp3-popover-appear-active > .bp3-tooltip{
    -webkit-transform:scale(1);
            transform:scale(1);
    -webkit-transition-delay:0;
            transition-delay:0;
    -webkit-transition-duration:100ms;
            transition-duration:100ms;
    -webkit-transition-property:-webkit-transform;
    transition-property:-webkit-transform;
    transition-property:transform;
    transition-property:transform, -webkit-transform;
    -webkit-transition-timing-function:cubic-bezier(0.4, 1, 0.75, 0.9);
            transition-timing-function:cubic-bezier(0.4, 1, 0.75, 0.9); }
  .bp3-popover-exit > .bp3-tooltip{
    -webkit-transform:scale(1);
            transform:scale(1); }
  .bp3-popover-exit-active > .bp3-tooltip{
    -webkit-transform:scale(0.8);
            transform:scale(0.8);
    -webkit-transition-delay:0;
            transition-delay:0;
    -webkit-transition-duration:100ms;
            transition-duration:100ms;
    -webkit-transition-property:-webkit-transform;
    transition-property:-webkit-transform;
    transition-property:transform;
    transition-property:transform, -webkit-transform;
    -webkit-transition-timing-function:cubic-bezier(0.4, 1, 0.75, 0.9);
            transition-timing-function:cubic-bezier(0.4, 1, 0.75, 0.9); }
  .bp3-tooltip .bp3-popover-content{
    padding:10px 12px; }
  .bp3-tooltip.bp3-dark,
  .bp3-dark .bp3-tooltip{
    -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.2), 0 2px 4px rgba(16, 22, 26, 0.4), 0 8px 24px rgba(16, 22, 26, 0.4);
            box-shadow:0 0 0 1px rgba(16, 22, 26, 0.2), 0 2px 4px rgba(16, 22, 26, 0.4), 0 8px 24px rgba(16, 22, 26, 0.4); }
    .bp3-tooltip.bp3-dark .bp3-popover-content,
    .bp3-dark .bp3-tooltip .bp3-popover-content{
      background:#e1e8ed;
      color:#394b59; }
    .bp3-tooltip.bp3-dark .bp3-popover-arrow::before,
    .bp3-dark .bp3-tooltip .bp3-popover-arrow::before{
      -webkit-box-shadow:1px 1px 6px rgba(16, 22, 26, 0.4);
              box-shadow:1px 1px 6px rgba(16, 22, 26, 0.4); }
    .bp3-tooltip.bp3-dark .bp3-popover-arrow-border,
    .bp3-dark .bp3-tooltip .bp3-popover-arrow-border{
      fill:#10161a;
      fill-opacity:0.2; }
    .bp3-tooltip.bp3-dark .bp3-popover-arrow-fill,
    .bp3-dark .bp3-tooltip .bp3-popover-arrow-fill{
      fill:#e1e8ed; }
  .bp3-tooltip.bp3-intent-primary .bp3-popover-content{
    background:#137cbd;
    color:#ffffff; }
  .bp3-tooltip.bp3-intent-primary .bp3-popover-arrow-fill{
    fill:#137cbd; }
  .bp3-tooltip.bp3-intent-success .bp3-popover-content{
    background:#0f9960;
    color:#ffffff; }
  .bp3-tooltip.bp3-intent-success .bp3-popover-arrow-fill{
    fill:#0f9960; }
  .bp3-tooltip.bp3-intent-warning .bp3-popover-content{
    background:#d9822b;
    color:#ffffff; }
  .bp3-tooltip.bp3-intent-warning .bp3-popover-arrow-fill{
    fill:#d9822b; }
  .bp3-tooltip.bp3-intent-danger .bp3-popover-content{
    background:#db3737;
    color:#ffffff; }
  .bp3-tooltip.bp3-intent-danger .bp3-popover-arrow-fill{
    fill:#db3737; }

.bp3-tooltip-indicator{
  border-bottom:dotted 1px;
  cursor:help; }
.bp3-tree .bp3-icon, .bp3-tree .bp3-icon-standard, .bp3-tree .bp3-icon-large{
  color:#5c7080; }
  .bp3-tree .bp3-icon.bp3-intent-primary, .bp3-tree .bp3-icon-standard.bp3-intent-primary, .bp3-tree .bp3-icon-large.bp3-intent-primary{
    color:#137cbd; }
  .bp3-tree .bp3-icon.bp3-intent-success, .bp3-tree .bp3-icon-standard.bp3-intent-success, .bp3-tree .bp3-icon-large.bp3-intent-success{
    color:#0f9960; }
  .bp3-tree .bp3-icon.bp3-intent-warning, .bp3-tree .bp3-icon-standard.bp3-intent-warning, .bp3-tree .bp3-icon-large.bp3-intent-warning{
    color:#d9822b; }
  .bp3-tree .bp3-icon.bp3-intent-danger, .bp3-tree .bp3-icon-standard.bp3-intent-danger, .bp3-tree .bp3-icon-large.bp3-intent-danger{
    color:#db3737; }

.bp3-tree-node-list{
  list-style:none;
  margin:0;
  padding-left:0; }

.bp3-tree-root{
  background-color:transparent;
  cursor:default;
  padding-left:0;
  position:relative; }

.bp3-tree-node-content-0{
  padding-left:0px; }

.bp3-tree-node-content-1{
  padding-left:23px; }

.bp3-tree-node-content-2{
  padding-left:46px; }

.bp3-tree-node-content-3{
  padding-left:69px; }

.bp3-tree-node-content-4{
  padding-left:92px; }

.bp3-tree-node-content-5{
  padding-left:115px; }

.bp3-tree-node-content-6{
  padding-left:138px; }

.bp3-tree-node-content-7{
  padding-left:161px; }

.bp3-tree-node-content-8{
  padding-left:184px; }

.bp3-tree-node-content-9{
  padding-left:207px; }

.bp3-tree-node-content-10{
  padding-left:230px; }

.bp3-tree-node-content-11{
  padding-left:253px; }

.bp3-tree-node-content-12{
  padding-left:276px; }

.bp3-tree-node-content-13{
  padding-left:299px; }

.bp3-tree-node-content-14{
  padding-left:322px; }

.bp3-tree-node-content-15{
  padding-left:345px; }

.bp3-tree-node-content-16{
  padding-left:368px; }

.bp3-tree-node-content-17{
  padding-left:391px; }

.bp3-tree-node-content-18{
  padding-left:414px; }

.bp3-tree-node-content-19{
  padding-left:437px; }

.bp3-tree-node-content-20{
  padding-left:460px; }

.bp3-tree-node-content{
  -webkit-box-align:center;
      -ms-flex-align:center;
          align-items:center;
  display:-webkit-box;
  display:-ms-flexbox;
  display:flex;
  height:30px;
  padding-right:5px;
  width:100%; }
  .bp3-tree-node-content:hover{
    background-color:rgba(191, 204, 214, 0.4); }

.bp3-tree-node-caret,
.bp3-tree-node-caret-none{
  min-width:30px; }

.bp3-tree-node-caret{
  color:#5c7080;
  cursor:pointer;
  padding:7px;
  -webkit-transform:rotate(0deg);
          transform:rotate(0deg);
  -webkit-transition:-webkit-transform 200ms cubic-bezier(0.4, 1, 0.75, 0.9);
  transition:-webkit-transform 200ms cubic-bezier(0.4, 1, 0.75, 0.9);
  transition:transform 200ms cubic-bezier(0.4, 1, 0.75, 0.9);
  transition:transform 200ms cubic-bezier(0.4, 1, 0.75, 0.9), -webkit-transform 200ms cubic-bezier(0.4, 1, 0.75, 0.9); }
  .bp3-tree-node-caret:hover{
    color:#182026; }
  .bp3-dark .bp3-tree-node-caret{
    color:#a7b6c2; }
    .bp3-dark .bp3-tree-node-caret:hover{
      color:#f5f8fa; }
  .bp3-tree-node-caret.bp3-tree-node-caret-open{
    -webkit-transform:rotate(90deg);
            transform:rotate(90deg); }
  .bp3-tree-node-caret.bp3-icon-standard::before{
    content:""; }

.bp3-tree-node-icon{
  margin-right:7px;
  position:relative; }

.bp3-tree-node-label{
  overflow:hidden;
  text-overflow:ellipsis;
  white-space:nowrap;
  word-wrap:normal;
  -webkit-box-flex:1;
      -ms-flex:1 1 auto;
          flex:1 1 auto;
  position:relative;
  -webkit-user-select:none;
     -moz-user-select:none;
      -ms-user-select:none;
          user-select:none; }
  .bp3-tree-node-label span{
    display:inline; }

.bp3-tree-node-secondary-label{
  padding:0 5px;
  -webkit-user-select:none;
     -moz-user-select:none;
      -ms-user-select:none;
          user-select:none; }
  .bp3-tree-node-secondary-label .bp3-popover-wrapper,
  .bp3-tree-node-secondary-label .bp3-popover-target{
    -webkit-box-align:center;
        -ms-flex-align:center;
            align-items:center;
    display:-webkit-box;
    display:-ms-flexbox;
    display:flex; }

.bp3-tree-node.bp3-disabled .bp3-tree-node-content{
  background-color:inherit;
  color:rgba(92, 112, 128, 0.6);
  cursor:not-allowed; }

.bp3-tree-node.bp3-disabled .bp3-tree-node-caret,
.bp3-tree-node.bp3-disabled .bp3-tree-node-icon{
  color:rgba(92, 112, 128, 0.6);
  cursor:not-allowed; }

.bp3-tree-node.bp3-tree-node-selected > .bp3-tree-node-content{
  background-color:#137cbd; }
  .bp3-tree-node.bp3-tree-node-selected > .bp3-tree-node-content,
  .bp3-tree-node.bp3-tree-node-selected > .bp3-tree-node-content .bp3-icon, .bp3-tree-node.bp3-tree-node-selected > .bp3-tree-node-content .bp3-icon-standard, .bp3-tree-node.bp3-tree-node-selected > .bp3-tree-node-content .bp3-icon-large{
    color:#ffffff; }
  .bp3-tree-node.bp3-tree-node-selected > .bp3-tree-node-content .bp3-tree-node-caret::before{
    color:rgba(255, 255, 255, 0.7); }
  .bp3-tree-node.bp3-tree-node-selected > .bp3-tree-node-content .bp3-tree-node-caret:hover::before{
    color:#ffffff; }

.bp3-dark .bp3-tree-node-content:hover{
  background-color:rgba(92, 112, 128, 0.3); }

.bp3-dark .bp3-tree .bp3-icon, .bp3-dark .bp3-tree .bp3-icon-standard, .bp3-dark .bp3-tree .bp3-icon-large{
  color:#a7b6c2; }
  .bp3-dark .bp3-tree .bp3-icon.bp3-intent-primary, .bp3-dark .bp3-tree .bp3-icon-standard.bp3-intent-primary, .bp3-dark .bp3-tree .bp3-icon-large.bp3-intent-primary{
    color:#137cbd; }
  .bp3-dark .bp3-tree .bp3-icon.bp3-intent-success, .bp3-dark .bp3-tree .bp3-icon-standard.bp3-intent-success, .bp3-dark .bp3-tree .bp3-icon-large.bp3-intent-success{
    color:#0f9960; }
  .bp3-dark .bp3-tree .bp3-icon.bp3-intent-warning, .bp3-dark .bp3-tree .bp3-icon-standard.bp3-intent-warning, .bp3-dark .bp3-tree .bp3-icon-large.bp3-intent-warning{
    color:#d9822b; }
  .bp3-dark .bp3-tree .bp3-icon.bp3-intent-danger, .bp3-dark .bp3-tree .bp3-icon-standard.bp3-intent-danger, .bp3-dark .bp3-tree .bp3-icon-large.bp3-intent-danger{
    color:#db3737; }

.bp3-dark .bp3-tree-node.bp3-tree-node-selected > .bp3-tree-node-content{
  background-color:#137cbd; }
.bp3-omnibar{
  -webkit-filter:blur(0);
          filter:blur(0);
  opacity:1;
  background-color:#ffffff;
  border-radius:3px;
  -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.1), 0 4px 8px rgba(16, 22, 26, 0.2), 0 18px 46px 6px rgba(16, 22, 26, 0.2);
          box-shadow:0 0 0 1px rgba(16, 22, 26, 0.1), 0 4px 8px rgba(16, 22, 26, 0.2), 0 18px 46px 6px rgba(16, 22, 26, 0.2);
  left:calc(50% - 250px);
  top:20vh;
  width:500px;
  z-index:21; }
  .bp3-omnibar.bp3-overlay-enter, .bp3-omnibar.bp3-overlay-appear{
    -webkit-filter:blur(20px);
            filter:blur(20px);
    opacity:0.2; }
  .bp3-omnibar.bp3-overlay-enter-active, .bp3-omnibar.bp3-overlay-appear-active{
    -webkit-filter:blur(0);
            filter:blur(0);
    opacity:1;
    -webkit-transition-delay:0;
            transition-delay:0;
    -webkit-transition-duration:200ms;
            transition-duration:200ms;
    -webkit-transition-property:opacity, -webkit-filter;
    transition-property:opacity, -webkit-filter;
    transition-property:filter, opacity;
    transition-property:filter, opacity, -webkit-filter;
    -webkit-transition-timing-function:cubic-bezier(0.4, 1, 0.75, 0.9);
            transition-timing-function:cubic-bezier(0.4, 1, 0.75, 0.9); }
  .bp3-omnibar.bp3-overlay-exit{
    -webkit-filter:blur(0);
            filter:blur(0);
    opacity:1; }
  .bp3-omnibar.bp3-overlay-exit-active{
    -webkit-filter:blur(20px);
            filter:blur(20px);
    opacity:0.2;
    -webkit-transition-delay:0;
            transition-delay:0;
    -webkit-transition-duration:200ms;
            transition-duration:200ms;
    -webkit-transition-property:opacity, -webkit-filter;
    transition-property:opacity, -webkit-filter;
    transition-property:filter, opacity;
    transition-property:filter, opacity, -webkit-filter;
    -webkit-transition-timing-function:cubic-bezier(0.4, 1, 0.75, 0.9);
            transition-timing-function:cubic-bezier(0.4, 1, 0.75, 0.9); }
  .bp3-omnibar .bp3-input{
    background-color:transparent;
    border-radius:0; }
    .bp3-omnibar .bp3-input, .bp3-omnibar .bp3-input:focus{
      -webkit-box-shadow:none;
              box-shadow:none; }
  .bp3-omnibar .bp3-menu{
    background-color:transparent;
    border-radius:0;
    -webkit-box-shadow:inset 0 1px 0 rgba(16, 22, 26, 0.15);
            box-shadow:inset 0 1px 0 rgba(16, 22, 26, 0.15);
    max-height:calc(60vh - 40px);
    overflow:auto; }
    .bp3-omnibar .bp3-menu:empty{
      display:none; }
  .bp3-dark .bp3-omnibar, .bp3-omnibar.bp3-dark{
    background-color:#30404d;
    -webkit-box-shadow:0 0 0 1px rgba(16, 22, 26, 0.2), 0 4px 8px rgba(16, 22, 26, 0.4), 0 18px 46px 6px rgba(16, 22, 26, 0.4);
            box-shadow:0 0 0 1px rgba(16, 22, 26, 0.2), 0 4px 8px rgba(16, 22, 26, 0.4), 0 18px 46px 6px rgba(16, 22, 26, 0.4); }

.bp3-omnibar-overlay .bp3-overlay-backdrop{
  background-color:rgba(16, 22, 26, 0.2); }

.bp3-select-popover .bp3-popover-content{
  padding:5px; }

.bp3-select-popover .bp3-input-group{
  margin-bottom:0; }

.bp3-select-popover .bp3-menu{
  max-height:300px;
  max-width:400px;
  overflow:auto;
  padding:0; }
  .bp3-select-popover .bp3-menu:not(:first-child){
    padding-top:5px; }

.bp3-multi-select{
  min-width:150px; }

.bp3-multi-select-popover .bp3-menu{
  max-height:300px;
  max-width:400px;
  overflow:auto; }

.bp3-select-popover .bp3-popover-content{
  padding:5px; }

.bp3-select-popover .bp3-input-group{
  margin-bottom:0; }

.bp3-select-popover .bp3-menu{
  max-height:300px;
  max-width:400px;
  overflow:auto;
  padding:0; }
  .bp3-select-popover .bp3-menu:not(:first-child){
    padding-top:5px; }
/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

/* This file was auto-generated by ensureUiComponents() in @jupyterlab/buildutils */

/**
 * (DEPRECATED) Support for consuming icons as CSS background images
 */

/* Icons urls */

:root {
  --jp-icon-add: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDI0IDI0Ij4KICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiM2MTYxNjEiPgogICAgPHBhdGggZD0iTTE5IDEzaC02djZoLTJ2LTZINXYtMmg2VjVoMnY2aDZ2MnoiLz4KICA8L2c+Cjwvc3ZnPgo=);
  --jp-icon-bug: url(data:image/svg+xml;base64,PHN2ZyB2aWV3Qm94PSIwIDAgMjQgMjQiIHdpZHRoPSIxNiIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICA8ZyBjbGFzcz0ianAtaWNvbjMganAtaWNvbi1zZWxlY3RhYmxlIiBmaWxsPSIjNjE2MTYxIj4KICAgIDxwYXRoIGQ9Ik0yMCA4aC0yLjgxYy0uNDUtLjc4LTEuMDctMS40NS0xLjgyLTEuOTZMMTcgNC40MSAxNS41OSAzbC0yLjE3IDIuMTdDMTIuOTYgNS4wNiAxMi40OSA1IDEyIDVjLS40OSAwLS45Ni4wNi0xLjQxLjE3TDguNDEgMyA3IDQuNDFsMS42MiAxLjYzQzcuODggNi41NSA3LjI2IDcuMjIgNi44MSA4SDR2MmgyLjA5Yy0uMDUuMzMtLjA5LjY2LS4wOSAxdjFINHYyaDJ2MWMwIC4zNC4wNC42Ny4wOSAxSDR2MmgyLjgxYzEuMDQgMS43OSAyLjk3IDMgNS4xOSAzczQuMTUtMS4yMSA1LjE5LTNIMjB2LTJoLTIuMDljLjA1LS4zMy4wOS0uNjYuMDktMXYtMWgydi0yaC0ydi0xYzAtLjM0LS4wNC0uNjctLjA5LTFIMjBWOHptLTYgOGgtNHYtMmg0djJ6bTAtNGgtNHYtMmg0djJ6Ii8+CiAgPC9nPgo8L3N2Zz4K);
  --jp-icon-build: url(data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMTYiIHZpZXdCb3g9IjAgMCAyNCAyNCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiM2MTYxNjEiPgogICAgPHBhdGggZD0iTTE0LjkgMTcuNDVDMTYuMjUgMTcuNDUgMTcuMzUgMTYuMzUgMTcuMzUgMTVDMTcuMzUgMTMuNjUgMTYuMjUgMTIuNTUgMTQuOSAxMi41NUMxMy41NCAxMi41NSAxMi40NSAxMy42NSAxMi40NSAxNUMxMi40NSAxNi4zNSAxMy41NCAxNy40NSAxNC45IDE3LjQ1Wk0yMC4xIDE1LjY4TDIxLjU4IDE2Ljg0QzIxLjcxIDE2Ljk1IDIxLjc1IDE3LjEzIDIxLjY2IDE3LjI5TDIwLjI2IDE5LjcxQzIwLjE3IDE5Ljg2IDIwIDE5LjkyIDE5LjgzIDE5Ljg2TDE4LjA5IDE5LjE2QzE3LjczIDE5LjQ0IDE3LjMzIDE5LjY3IDE2LjkxIDE5Ljg1TDE2LjY0IDIxLjdDMTYuNjIgMjEuODcgMTYuNDcgMjIgMTYuMyAyMkgxMy41QzEzLjMyIDIyIDEzLjE4IDIxLjg3IDEzLjE1IDIxLjdMMTIuODkgMTkuODVDMTIuNDYgMTkuNjcgMTIuMDcgMTkuNDQgMTEuNzEgMTkuMTZMOS45NjAwMiAxOS44NkM5LjgxMDAyIDE5LjkyIDkuNjIwMDIgMTkuODYgOS41NDAwMiAxOS43MUw4LjE0MDAyIDE3LjI5QzguMDUwMDIgMTcuMTMgOC4wOTAwMiAxNi45NSA4LjIyMDAyIDE2Ljg0TDkuNzAwMDIgMTUuNjhMOS42NTAwMSAxNUw5LjcwMDAyIDE0LjMxTDguMjIwMDIgMTMuMTZDOC4wOTAwMiAxMy4wNSA4LjA1MDAyIDEyLjg2IDguMTQwMDIgMTIuNzFMOS41NDAwMiAxMC4yOUM5LjYyMDAyIDEwLjEzIDkuODEwMDIgMTAuMDcgOS45NjAwMiAxMC4xM0wxMS43MSAxMC44NEMxMi4wNyAxMC41NiAxMi40NiAxMC4zMiAxMi44OSAxMC4xNUwxMy4xNSA4LjI4OTk4QzEzLjE4IDguMTI5OTggMTMuMzIgNy45OTk5OCAxMy41IDcuOTk5OThIMTYuM0MxNi40NyA3Ljk5OTk4IDE2LjYyIDguMTI5OTggMTYuNjQgOC4yODk5OEwxNi45MSAxMC4xNUMxNy4zMyAxMC4zMiAxNy43MyAxMC41NiAxOC4wOSAxMC44NEwxOS44MyAxMC4xM0MyMCAxMC4wNyAyMC4xNyAxMC4xMyAyMC4yNiAxMC4yOUwyMS42NiAxMi43MUMyMS43NSAxMi44NiAyMS43MSAxMy4wNSAyMS41OCAxMy4xNkwyMC4xIDE0LjMxTDIwLjE1IDE1TDIwLjEgMTUuNjhaIi8+CiAgICA8cGF0aCBkPSJNNy4zMjk2NiA3LjQ0NDU0QzguMDgzMSA3LjAwOTU0IDguMzM5MzIgNi4wNTMzMiA3LjkwNDMyIDUuMjk5ODhDNy40NjkzMiA0LjU0NjQzIDYuNTA4MSA0LjI4MTU2IDUuNzU0NjYgNC43MTY1NkM1LjM5MTc2IDQuOTI2MDggNS4xMjY5NSA1LjI3MTE4IDUuMDE4NDkgNS42NzU5NEM0LjkxMDA0IDYuMDgwNzEgNC45NjY4MiA2LjUxMTk4IDUuMTc2MzQgNi44NzQ4OEM1LjYxMTM0IDcuNjI4MzIgNi41NzYyMiA3Ljg3OTU0IDcuMzI5NjYgNy40NDQ1NFpNOS42NTcxOCA0Ljc5NTkzTDEwLjg2NzIgNC45NTE3OUMxMC45NjI4IDQuOTc3NDEgMTEuMDQwMiA1LjA3MTMzIDExLjAzODIgNS4xODc5M0wxMS4wMzg4IDYuOTg4OTNDMTEuMDQ1NSA3LjEwMDU0IDEwLjk2MTYgNy4xOTUxOCAxMC44NTUgNy4yMTA1NEw5LjY2MDAxIDcuMzgwODNMOS4yMzkxNSA4LjEzMTg4TDkuNjY5NjEgOS4yNTc0NUM5LjcwNzI5IDkuMzYyNzEgOS42NjkzNCA5LjQ3Njk5IDkuNTc0MDggOS41MzE5OUw4LjAxNTIzIDEwLjQzMkM3LjkxMTMxIDEwLjQ5MiA3Ljc5MzM3IDEwLjQ2NzcgNy43MjEwNSAxMC4zODI0TDYuOTg3NDggOS40MzE4OEw2LjEwOTMxIDkuNDMwODNMNS4zNDcwNCAxMC4zOTA1QzUuMjg5MDkgMTAuNDcwMiA1LjE3MzgzIDEwLjQ5MDUgNS4wNzE4NyAxMC40MzM5TDMuNTEyNDUgOS41MzI5M0MzLjQxMDQ5IDkuNDc2MzMgMy4zNzY0NyA5LjM1NzQxIDMuNDEwNzUgOS4yNTY3OUwzLjg2MzQ3IDguMTQwOTNMMy42MTc0OSA3Ljc3NDg4TDMuNDIzNDcgNy4zNzg4M0wyLjIzMDc1IDcuMjEyOTdDMi4xMjY0NyA3LjE5MjM1IDIuMDQwNDkgNy4xMDM0MiAyLjA0MjQ1IDYuOTg2ODJMMi4wNDE4NyA1LjE4NTgyQzIuMDQzODMgNS4wNjkyMiAyLjExOTA5IDQuOTc5NTggMi4yMTcwNCA0Ljk2OTIyTDMuNDIwNjUgNC43OTM5M0wzLjg2NzQ5IDQuMDI3ODhMMy40MTEwNSAyLjkxNzMxQzMuMzczMzcgMi44MTIwNCAzLjQxMTMxIDIuNjk3NzYgMy41MTUyMyAyLjYzNzc2TDUuMDc0MDggMS43Mzc3NkM1LjE2OTM0IDEuNjgyNzYgNS4yODcyOSAxLjcwNzA0IDUuMzU5NjEgMS43OTIzMUw2LjExOTE1IDIuNzI3ODhMNi45ODAwMSAyLjczODkzTDcuNzI0OTYgMS43ODkyMkM3Ljc5MTU2IDEuNzA0NTggNy45MTU0OCAxLjY3OTIyIDguMDA4NzkgMS43NDA4Mkw5LjU2ODIxIDIuNjQxODJDOS42NzAxNyAyLjY5ODQyIDkuNzEyODUgMi44MTIzNCA5LjY4NzIzIDIuOTA3OTdMOS4yMTcxOCA0LjAzMzgzTDkuNDYzMTYgNC4zOTk4OEw5LjY1NzE4IDQuNzk1OTNaIi8+CiAgPC9nPgo8L3N2Zz4K);
  --jp-icon-caret-down-empty-thin: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDIwIDIwIj4KCTxnIGNsYXNzPSJqcC1pY29uMyIgZmlsbD0iIzYxNjE2MSIgc2hhcGUtcmVuZGVyaW5nPSJnZW9tZXRyaWNQcmVjaXNpb24iPgoJCTxwb2x5Z29uIGNsYXNzPSJzdDEiIHBvaW50cz0iOS45LDEzLjYgMy42LDcuNCA0LjQsNi42IDkuOSwxMi4yIDE1LjQsNi43IDE2LjEsNy40ICIvPgoJPC9nPgo8L3N2Zz4K);
  --jp-icon-caret-down-empty: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDE4IDE4Ij4KICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiM2MTYxNjEiIHNoYXBlLXJlbmRlcmluZz0iZ2VvbWV0cmljUHJlY2lzaW9uIj4KICAgIDxwYXRoIGQ9Ik01LjIsNS45TDksOS43bDMuOC0zLjhsMS4yLDEuMmwtNC45LDVsLTQuOS01TDUuMiw1Ljl6Ii8+CiAgPC9nPgo8L3N2Zz4K);
  --jp-icon-caret-down: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDE4IDE4Ij4KICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiM2MTYxNjEiIHNoYXBlLXJlbmRlcmluZz0iZ2VvbWV0cmljUHJlY2lzaW9uIj4KICAgIDxwYXRoIGQ9Ik01LjIsNy41TDksMTEuMmwzLjgtMy44SDUuMnoiLz4KICA8L2c+Cjwvc3ZnPgo=);
  --jp-icon-caret-left: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDE4IDE4Ij4KCTxnIGNsYXNzPSJqcC1pY29uMyIgZmlsbD0iIzYxNjE2MSIgc2hhcGUtcmVuZGVyaW5nPSJnZW9tZXRyaWNQcmVjaXNpb24iPgoJCTxwYXRoIGQ9Ik0xMC44LDEyLjhMNy4xLDlsMy44LTMuOGwwLDcuNkgxMC44eiIvPgogIDwvZz4KPC9zdmc+Cg==);
  --jp-icon-caret-right: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDE4IDE4Ij4KICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiM2MTYxNjEiIHNoYXBlLXJlbmRlcmluZz0iZ2VvbWV0cmljUHJlY2lzaW9uIj4KICAgIDxwYXRoIGQ9Ik03LjIsNS4yTDEwLjksOWwtMy44LDMuOFY1LjJINy4yeiIvPgogIDwvZz4KPC9zdmc+Cg==);
  --jp-icon-caret-up-empty-thin: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDIwIDIwIj4KCTxnIGNsYXNzPSJqcC1pY29uMyIgZmlsbD0iIzYxNjE2MSIgc2hhcGUtcmVuZGVyaW5nPSJnZW9tZXRyaWNQcmVjaXNpb24iPgoJCTxwb2x5Z29uIGNsYXNzPSJzdDEiIHBvaW50cz0iMTUuNCwxMy4zIDkuOSw3LjcgNC40LDEzLjIgMy42LDEyLjUgOS45LDYuMyAxNi4xLDEyLjYgIi8+Cgk8L2c+Cjwvc3ZnPgo=);
  --jp-icon-caret-up: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDE4IDE4Ij4KCTxnIGNsYXNzPSJqcC1pY29uMyIgZmlsbD0iIzYxNjE2MSIgc2hhcGUtcmVuZGVyaW5nPSJnZW9tZXRyaWNQcmVjaXNpb24iPgoJCTxwYXRoIGQ9Ik01LjIsMTAuNUw5LDYuOGwzLjgsMy44SDUuMnoiLz4KICA8L2c+Cjwvc3ZnPgo=);
  --jp-icon-case-sensitive: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDIwIDIwIj4KICA8ZyBjbGFzcz0ianAtaWNvbjIiIGZpbGw9IiM0MTQxNDEiPgogICAgPHJlY3QgeD0iMiIgeT0iMiIgd2lkdGg9IjE2IiBoZWlnaHQ9IjE2Ii8+CiAgPC9nPgogIDxnIGNsYXNzPSJqcC1pY29uLWFjY2VudDIiIGZpbGw9IiNGRkYiPgogICAgPHBhdGggZD0iTTcuNiw4aDAuOWwzLjUsOGgtMS4xTDEwLDE0SDZsLTAuOSwySDRMNy42LDh6IE04LDkuMUw2LjQsMTNoMy4yTDgsOS4xeiIvPgogICAgPHBhdGggZD0iTTE2LjYsOS44Yy0wLjIsMC4xLTAuNCwwLjEtMC43LDAuMWMtMC4yLDAtMC40LTAuMS0wLjYtMC4yYy0wLjEtMC4xLTAuMi0wLjQtMC4yLTAuNyBjLTAuMywwLjMtMC42LDAuNS0wLjksMC43Yy0wLjMsMC4xLTAuNywwLjItMS4xLDAuMmMtMC4zLDAtMC41LDAtMC43LTAuMWMtMC4yLTAuMS0wLjQtMC4yLTAuNi0wLjNjLTAuMi0wLjEtMC4zLTAuMy0wLjQtMC41IGMtMC4xLTAuMi0wLjEtMC40LTAuMS0wLjdjMC0wLjMsMC4xLTAuNiwwLjItMC44YzAuMS0wLjIsMC4zLTAuNCwwLjQtMC41QzEyLDcsMTIuMiw2LjksMTIuNSw2LjhjMC4yLTAuMSwwLjUtMC4xLDAuNy0wLjIgYzAuMy0wLjEsMC41LTAuMSwwLjctMC4xYzAuMiwwLDAuNC0wLjEsMC42LTAuMWMwLjIsMCwwLjMtMC4xLDAuNC0wLjJjMC4xLTAuMSwwLjItMC4yLDAuMi0wLjRjMC0xLTEuMS0xLTEuMy0xIGMtMC40LDAtMS40LDAtMS40LDEuMmgtMC45YzAtMC40LDAuMS0wLjcsMC4yLTFjMC4xLTAuMiwwLjMtMC40LDAuNS0wLjZjMC4yLTAuMiwwLjUtMC4zLDAuOC0wLjNDMTMuMyw0LDEzLjYsNCwxMy45LDQgYzAuMywwLDAuNSwwLDAuOCwwLjFjMC4zLDAsMC41LDAuMSwwLjcsMC4yYzAuMiwwLjEsMC40LDAuMywwLjUsMC41QzE2LDUsMTYsNS4yLDE2LDUuNnYyLjljMCwwLjIsMCwwLjQsMCwwLjUgYzAsMC4xLDAuMSwwLjIsMC4zLDAuMmMwLjEsMCwwLjIsMCwwLjMsMFY5Ljh6IE0xNS4yLDYuOWMtMS4yLDAuNi0zLjEsMC4yLTMuMSwxLjRjMCwxLjQsMy4xLDEsMy4xLTAuNVY2Ljl6Ii8+CiAgPC9nPgo8L3N2Zz4K);
  --jp-icon-check: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDI0IDI0Ij4KICA8ZyBjbGFzcz0ianAtaWNvbjMganAtaWNvbi1zZWxlY3RhYmxlIiBmaWxsPSIjNjE2MTYxIj4KICAgIDxwYXRoIGQ9Ik05IDE2LjE3TDQuODMgMTJsLTEuNDIgMS40MUw5IDE5IDIxIDdsLTEuNDEtMS40MXoiLz4KICA8L2c+Cjwvc3ZnPgo=);
  --jp-icon-circle-empty: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDI0IDI0Ij4KICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiM2MTYxNjEiPgogICAgPHBhdGggZD0iTTEyIDJDNi40NyAyIDIgNi40NyAyIDEyczQuNDcgMTAgMTAgMTAgMTAtNC40NyAxMC0xMFMxNy41MyAyIDEyIDJ6bTAgMThjLTQuNDEgMC04LTMuNTktOC04czMuNTktOCA4LTggOCAzLjU5IDggOC0zLjU5IDgtOCA4eiIvPgogIDwvZz4KPC9zdmc+Cg==);
  --jp-icon-circle: url(data:image/svg+xml;base64,PHN2ZyB2aWV3Qm94PSIwIDAgMTggMTgiIHdpZHRoPSIxNiIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiM2MTYxNjEiPgogICAgPGNpcmNsZSBjeD0iOSIgY3k9IjkiIHI9IjgiLz4KICA8L2c+Cjwvc3ZnPgo=);
  --jp-icon-clear: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDI0IDI0Ij4KICA8bWFzayBpZD0iZG9udXRIb2xlIj4KICAgIDxyZWN0IHdpZHRoPSIyNCIgaGVpZ2h0PSIyNCIgZmlsbD0id2hpdGUiIC8+CiAgICA8Y2lyY2xlIGN4PSIxMiIgY3k9IjEyIiByPSI4IiBmaWxsPSJibGFjayIvPgogIDwvbWFzaz4KCiAgPGcgY2xhc3M9ImpwLWljb24zIiBmaWxsPSIjNjE2MTYxIj4KICAgIDxyZWN0IGhlaWdodD0iMTgiIHdpZHRoPSIyIiB4PSIxMSIgeT0iMyIgdHJhbnNmb3JtPSJyb3RhdGUoMzE1LCAxMiwgMTIpIi8+CiAgICA8Y2lyY2xlIGN4PSIxMiIgY3k9IjEyIiByPSIxMCIgbWFzaz0idXJsKCNkb251dEhvbGUpIi8+CiAgPC9nPgo8L3N2Zz4K);
  --jp-icon-close: url(data:image/svg+xml;base64,PHN2ZyB2aWV3Qm94PSIwIDAgMjQgMjQiIHdpZHRoPSIxNiIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICA8ZyBjbGFzcz0ianAtaWNvbi1ub25lIGpwLWljb24tc2VsZWN0YWJsZS1pbnZlcnNlIGpwLWljb24zLWhvdmVyIiBmaWxsPSJub25lIj4KICAgIDxjaXJjbGUgY3g9IjEyIiBjeT0iMTIiIHI9IjExIi8+CiAgPC9nPgoKICA8ZyBjbGFzcz0ianAtaWNvbjMganAtaWNvbi1zZWxlY3RhYmxlIGpwLWljb24tYWNjZW50Mi1ob3ZlciIgZmlsbD0iIzYxNjE2MSI+CiAgICA8cGF0aCBkPSJNMTkgNi40MUwxNy41OSA1IDEyIDEwLjU5IDYuNDEgNSA1IDYuNDEgMTAuNTkgMTIgNSAxNy41OSA2LjQxIDE5IDEyIDEzLjQxIDE3LjU5IDE5IDE5IDE3LjU5IDEzLjQxIDEyeiIvPgogIDwvZz4KCiAgPGcgY2xhc3M9ImpwLWljb24tbm9uZSBqcC1pY29uLWJ1c3kiIGZpbGw9Im5vbmUiPgogICAgPGNpcmNsZSBjeD0iMTIiIGN5PSIxMiIgcj0iNyIvPgogIDwvZz4KPC9zdmc+Cg==);
  --jp-icon-code: url(data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMjIiIGhlaWdodD0iMjIiIHZpZXdCb3g9IjAgMCAyOCAyOCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KCTxnIGNsYXNzPSJqcC1pY29uMyIgZmlsbD0iIzYxNjE2MSI+CgkJPHBhdGggZD0iTTExLjQgMTguNkw2LjggMTRMMTEuNCA5LjRMMTAgOEw0IDE0TDEwIDIwTDExLjQgMTguNlpNMTYuNiAxOC42TDIxLjIgMTRMMTYuNiA5LjRMMTggOEwyNCAxNEwxOCAyMEwxNi42IDE4LjZWMTguNloiLz4KCTwvZz4KPC9zdmc+Cg==);
  --jp-icon-console: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDIwMCAyMDAiPgogIDxnIGNsYXNzPSJqcC1pY29uLWJyYW5kMSBqcC1pY29uLXNlbGVjdGFibGUiIGZpbGw9IiMwMjg4RDEiPgogICAgPHBhdGggZD0iTTIwIDE5LjhoMTYwdjE1OS45SDIweiIvPgogIDwvZz4KICA8ZyBjbGFzcz0ianAtaWNvbi1zZWxlY3RhYmxlLWludmVyc2UiIGZpbGw9IiNmZmYiPgogICAgPHBhdGggZD0iTTEwNSAxMjcuM2g0MHYxMi44aC00MHpNNTEuMSA3N0w3NCA5OS45bC0yMy4zIDIzLjMgMTAuNSAxMC41IDIzLjMtMjMuM0w5NSA5OS45IDg0LjUgODkuNCA2MS42IDY2LjV6Ii8+CiAgPC9nPgo8L3N2Zz4K);
  --jp-icon-copy: url(data:image/svg+xml;base64,PHN2ZyB2aWV3Qm94PSIwIDAgMTggMTgiIHdpZHRoPSIxNiIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiM2MTYxNjEiPgogICAgPHBhdGggZD0iTTExLjksMUgzLjJDMi40LDEsMS43LDEuNywxLjcsMi41djEwLjJoMS41VjIuNWg4LjdWMXogTTE0LjEsMy45aC04Yy0wLjgsMC0xLjUsMC43LTEuNSwxLjV2MTAuMmMwLDAuOCwwLjcsMS41LDEuNSwxLjVoOCBjMC44LDAsMS41LTAuNywxLjUtMS41VjUuNEMxNS41LDQuNiwxNC45LDMuOSwxNC4xLDMuOXogTTE0LjEsMTUuNWgtOFY1LjRoOFYxNS41eiIvPgogIDwvZz4KPC9zdmc+Cg==);
  --jp-icon-copyright: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIGVuYWJsZS1iYWNrZ3JvdW5kPSJuZXcgMCAwIDI0IDI0IiBoZWlnaHQ9IjI0IiB2aWV3Qm94PSIwIDAgMjQgMjQiIHdpZHRoPSIyNCI+CiAgPGcgY2xhc3M9ImpwLWljb24zIiBmaWxsPSIjNjE2MTYxIj4KICAgIDxwYXRoIGQ9Ik0xMS44OCw5LjE0YzEuMjgsMC4wNiwxLjYxLDEuMTUsMS42MywxLjY2aDEuNzljLTAuMDgtMS45OC0xLjQ5LTMuMTktMy40NS0zLjE5QzkuNjQsNy42MSw4LDksOCwxMi4xNCBjMCwxLjk0LDAuOTMsNC4yNCwzLjg0LDQuMjRjMi4yMiwwLDMuNDEtMS42NSwzLjQ0LTIuOTVoLTEuNzljLTAuMDMsMC41OS0wLjQ1LDEuMzgtMS42MywxLjQ0QzEwLjU1LDE0LjgzLDEwLDEzLjgxLDEwLDEyLjE0IEMxMCw5LjI1LDExLjI4LDkuMTYsMTEuODgsOS4xNHogTTEyLDJDNi40OCwyLDIsNi40OCwyLDEyczQuNDgsMTAsMTAsMTBzMTAtNC40OCwxMC0xMFMxNy41MiwyLDEyLDJ6IE0xMiwyMGMtNC40MSwwLTgtMy41OS04LTggczMuNTktOCw4LThzOCwzLjU5LDgsOFMxNi40MSwyMCwxMiwyMHoiLz4KICA8L2c+Cjwvc3ZnPgo=);
  --jp-icon-cut: url(data:image/svg+xml;base64,PHN2ZyB2aWV3Qm94PSIwIDAgMjQgMjQiIHdpZHRoPSIxNiIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiM2MTYxNjEiPgogICAgPHBhdGggZD0iTTkuNjQgNy42NGMuMjMtLjUuMzYtMS4wNS4zNi0xLjY0IDAtMi4yMS0xLjc5LTQtNC00UzIgMy43OSAyIDZzMS43OSA0IDQgNGMuNTkgMCAxLjE0LS4xMyAxLjY0LS4zNkwxMCAxMmwtMi4zNiAyLjM2QzcuMTQgMTQuMTMgNi41OSAxNCA2IDE0Yy0yLjIxIDAtNCAxLjc5LTQgNHMxLjc5IDQgNCA0IDQtMS43OSA0LTRjMC0uNTktLjEzLTEuMTQtLjM2LTEuNjRMMTIgMTRsNyA3aDN2LTFMOS42NCA3LjY0ek02IDhjLTEuMSAwLTItLjg5LTItMnMuOS0yIDItMiAyIC44OSAyIDItLjkgMi0yIDJ6bTAgMTJjLTEuMSAwLTItLjg5LTItMnMuOS0yIDItMiAyIC44OSAyIDItLjkgMi0yIDJ6bTYtNy41Yy0uMjggMC0uNS0uMjItLjUtLjVzLjIyLS41LjUtLjUuNS4yMi41LjUtLjIyLjUtLjUuNXpNMTkgM2wtNiA2IDIgMiA3LTdWM3oiLz4KICA8L2c+Cjwvc3ZnPgo=);
  --jp-icon-download: url(data:image/svg+xml;base64,PHN2ZyB2aWV3Qm94PSIwIDAgMjQgMjQiIHdpZHRoPSIxNiIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiM2MTYxNjEiPgogICAgPHBhdGggZD0iTTE5IDloLTRWM0g5djZINWw3IDcgNy03ek01IDE4djJoMTR2LTJINXoiLz4KICA8L2c+Cjwvc3ZnPgo=);
  --jp-icon-edit: url(data:image/svg+xml;base64,PHN2ZyB2aWV3Qm94PSIwIDAgMjQgMjQiIHdpZHRoPSIxNiIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiM2MTYxNjEiPgogICAgPHBhdGggZD0iTTMgMTcuMjVWMjFoMy43NUwxNy44MSA5Ljk0bC0zLjc1LTMuNzVMMyAxNy4yNXpNMjAuNzEgNy4wNGMuMzktLjM5LjM5LTEuMDIgMC0xLjQxbC0yLjM0LTIuMzRjLS4zOS0uMzktMS4wMi0uMzktMS40MSAwbC0xLjgzIDEuODMgMy43NSAzLjc1IDEuODMtMS44M3oiLz4KICA8L2c+Cjwvc3ZnPgo=);
  --jp-icon-ellipses: url(data:image/svg+xml;base64,PHN2ZyB2aWV3Qm94PSIwIDAgMjQgMjQiIHdpZHRoPSIxNiIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiM2MTYxNjEiPgogICAgPGNpcmNsZSBjeD0iNSIgY3k9IjEyIiByPSIyIi8+CiAgICA8Y2lyY2xlIGN4PSIxMiIgY3k9IjEyIiByPSIyIi8+CiAgICA8Y2lyY2xlIGN4PSIxOSIgY3k9IjEyIiByPSIyIi8+CiAgPC9nPgo8L3N2Zz4K);
  --jp-icon-extension: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDI0IDI0Ij4KICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiM2MTYxNjEiPgogICAgPHBhdGggZD0iTTIwLjUgMTFIMTlWN2MwLTEuMS0uOS0yLTItMmgtNFYzLjVDMTMgMi4xMiAxMS44OCAxIDEwLjUgMVM4IDIuMTIgOCAzLjVWNUg0Yy0xLjEgMC0xLjk5LjktMS45OSAydjMuOEgzLjVjMS40OSAwIDIuNyAxLjIxIDIuNyAyLjdzLTEuMjEgMi43LTIuNyAyLjdIMlYyMGMwIDEuMS45IDIgMiAyaDMuOHYtMS41YzAtMS40OSAxLjIxLTIuNyAyLjctMi43IDEuNDkgMCAyLjcgMS4yMSAyLjcgMi43VjIySDE3YzEuMSAwIDItLjkgMi0ydi00aDEuNWMxLjM4IDAgMi41LTEuMTIgMi41LTIuNVMyMS44OCAxMSAyMC41IDExeiIvPgogIDwvZz4KPC9zdmc+Cg==);
  --jp-icon-fast-forward: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIyNCIgaGVpZ2h0PSIyNCIgdmlld0JveD0iMCAwIDI0IDI0Ij4KICAgIDxnIGNsYXNzPSJqcC1pY29uMyIgZmlsbD0iIzYxNjE2MSI+CiAgICAgICAgPHBhdGggZD0iTTQgMThsOC41LTZMNCA2djEyem05LTEydjEybDguNS02TDEzIDZ6Ii8+CiAgICA8L2c+Cjwvc3ZnPgo=);
  --jp-icon-file-upload: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDI0IDI0Ij4KICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiM2MTYxNjEiPgogICAgPHBhdGggZD0iTTkgMTZoNnYtNmg0bC03LTctNyA3aDR6bS00IDJoMTR2Mkg1eiIvPgogIDwvZz4KPC9zdmc+Cg==);
  --jp-icon-file: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDIyIDIyIj4KICA8cGF0aCBjbGFzcz0ianAtaWNvbjMganAtaWNvbi1zZWxlY3RhYmxlIiBmaWxsPSIjNjE2MTYxIiBkPSJNMTkuMyA4LjJsLTUuNS01LjVjLS4zLS4zLS43LS41LTEuMi0uNUgzLjljLS44LjEtMS42LjktMS42IDEuOHYxNC4xYzAgLjkuNyAxLjYgMS42IDEuNmgxNC4yYy45IDAgMS42LS43IDEuNi0xLjZWOS40Yy4xLS41LS4xLS45LS40LTEuMnptLTUuOC0zLjNsMy40IDMuNmgtMy40VjQuOXptMy45IDEyLjdINC43Yy0uMSAwLS4yIDAtLjItLjJWNC43YzAtLjIuMS0uMy4yLS4zaDcuMnY0LjRzMCAuOC4zIDEuMWMuMy4zIDEuMS4zIDEuMS4zaDQuM3Y3LjJzLS4xLjItLjIuMnoiLz4KPC9zdmc+Cg==);
  --jp-icon-filter-list: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDI0IDI0Ij4KICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiM2MTYxNjEiPgogICAgPHBhdGggZD0iTTEwIDE4aDR2LTJoLTR2MnpNMyA2djJoMThWNkgzem0zIDdoMTJ2LTJINnYyeiIvPgogIDwvZz4KPC9zdmc+Cg==);
  --jp-icon-folder: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDI0IDI0Ij4KICA8cGF0aCBjbGFzcz0ianAtaWNvbjMganAtaWNvbi1zZWxlY3RhYmxlIiBmaWxsPSIjNjE2MTYxIiBkPSJNMTAgNEg0Yy0xLjEgMC0xLjk5LjktMS45OSAyTDIgMThjMCAxLjEuOSAyIDIgMmgxNmMxLjEgMCAyLS45IDItMlY4YzAtMS4xLS45LTItMi0yaC04bC0yLTJ6Ii8+Cjwvc3ZnPgo=);
  --jp-icon-html5: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDUxMiA1MTIiPgogIDxwYXRoIGNsYXNzPSJqcC1pY29uMCBqcC1pY29uLXNlbGVjdGFibGUiIGZpbGw9IiMwMDAiIGQ9Ik0xMDguNCAwaDIzdjIyLjhoMjEuMlYwaDIzdjY5aC0yM1Y0NmgtMjF2MjNoLTIzLjJNMjA2IDIzaC0yMC4zVjBoNjMuN3YyM0gyMjl2NDZoLTIzbTUzLjUtNjloMjQuMWwxNC44IDI0LjNMMzEzLjIgMGgyNC4xdjY5aC0yM1YzNC44bC0xNi4xIDI0LjgtMTYuMS0yNC44VjY5aC0yMi42bTg5LjItNjloMjN2NDYuMmgzMi42VjY5aC01NS42Ii8+CiAgPHBhdGggY2xhc3M9ImpwLWljb24tc2VsZWN0YWJsZSIgZmlsbD0iI2U0NGQyNiIgZD0iTTEwNy42IDQ3MWwtMzMtMzcwLjRoMzYyLjhsLTMzIDM3MC4yTDI1NS43IDUxMiIvPgogIDxwYXRoIGNsYXNzPSJqcC1pY29uLXNlbGVjdGFibGUiIGZpbGw9IiNmMTY1MjkiIGQ9Ik0yNTYgNDgwLjVWMTMxaDE0OC4zTDM3NiA0NDciLz4KICA8cGF0aCBjbGFzcz0ianAtaWNvbi1zZWxlY3RhYmxlLWludmVyc2UiIGZpbGw9IiNlYmViZWIiIGQ9Ik0xNDIgMTc2LjNoMTE0djQ1LjRoLTY0LjJsNC4yIDQ2LjVoNjB2NDUuM0gxNTQuNG0yIDIyLjhIMjAybDMuMiAzNi4zIDUwLjggMTMuNnY0Ny40bC05My4yLTI2Ii8+CiAgPHBhdGggY2xhc3M9ImpwLWljb24tc2VsZWN0YWJsZS1pbnZlcnNlIiBmaWxsPSIjZmZmIiBkPSJNMzY5LjYgMTc2LjNIMjU1Ljh2NDUuNGgxMDkuNm0tNC4xIDQ2LjVIMjU1Ljh2NDUuNGg1NmwtNS4zIDU5LTUwLjcgMTMuNnY0Ny4ybDkzLTI1LjgiLz4KPC9zdmc+Cg==);
  --jp-icon-image: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDIyIDIyIj4KICA8cGF0aCBjbGFzcz0ianAtaWNvbi1icmFuZDQganAtaWNvbi1zZWxlY3RhYmxlLWludmVyc2UiIGZpbGw9IiNGRkYiIGQ9Ik0yLjIgMi4yaDE3LjV2MTcuNUgyLjJ6Ii8+CiAgPHBhdGggY2xhc3M9ImpwLWljb24tYnJhbmQwIGpwLWljb24tc2VsZWN0YWJsZSIgZmlsbD0iIzNGNTFCNSIgZD0iTTIuMiAyLjJ2MTcuNWgxNy41bC4xLTE3LjVIMi4yem0xMi4xIDIuMmMxLjIgMCAyLjIgMSAyLjIgMi4ycy0xIDIuMi0yLjIgMi4yLTIuMi0xLTIuMi0yLjIgMS0yLjIgMi4yLTIuMnpNNC40IDE3LjZsMy4zLTguOCAzLjMgNi42IDIuMi0zLjIgNC40IDUuNEg0LjR6Ii8+Cjwvc3ZnPgo=);
  --jp-icon-inspector: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDI0IDI0Ij4KICA8cGF0aCBjbGFzcz0ianAtaWNvbjMganAtaWNvbi1zZWxlY3RhYmxlIiBmaWxsPSIjNjE2MTYxIiBkPSJNMjAgNEg0Yy0xLjEgMC0xLjk5LjktMS45OSAyTDIgMThjMCAxLjEuOSAyIDIgMmgxNmMxLjEgMCAyLS45IDItMlY2YzAtMS4xLS45LTItMi0yem0tNSAxNEg0di00aDExdjR6bTAtNUg0VjloMTF2NHptNSA1aC00VjloNHY5eiIvPgo8L3N2Zz4K);
  --jp-icon-json: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDIyIDIyIj4KICA8ZyBjbGFzcz0ianAtaWNvbi13YXJuMSBqcC1pY29uLXNlbGVjdGFibGUiIGZpbGw9IiNGOUE4MjUiPgogICAgPHBhdGggZD0iTTIwLjIgMTEuOGMtMS42IDAtMS43LjUtMS43IDEgMCAuNC4xLjkuMSAxLjMuMS41LjEuOS4xIDEuMyAwIDEuNy0xLjQgMi4zLTMuNSAyLjNoLS45di0xLjloLjVjMS4xIDAgMS40IDAgMS40LS44IDAtLjMgMC0uNi0uMS0xIDAtLjQtLjEtLjgtLjEtMS4yIDAtMS4zIDAtMS44IDEuMy0yLTEuMy0uMi0xLjMtLjctMS4zLTIgMC0uNC4xLS44LjEtMS4yLjEtLjQuMS0uNy4xLTEgMC0uOC0uNC0uNy0xLjQtLjhoLS41VjQuMWguOWMyLjIgMCAzLjUuNyAzLjUgMi4zIDAgLjQtLjEuOS0uMSAxLjMtLjEuNS0uMS45LS4xIDEuMyAwIC41LjIgMSAxLjcgMXYxLjh6TTEuOCAxMC4xYzEuNiAwIDEuNy0uNSAxLjctMSAwLS40LS4xLS45LS4xLTEuMy0uMS0uNS0uMS0uOS0uMS0xLjMgMC0xLjYgMS40LTIuMyAzLjUtMi4zaC45djEuOWgtLjVjLTEgMC0xLjQgMC0xLjQuOCAwIC4zIDAgLjYuMSAxIDAgLjIuMS42LjEgMSAwIDEuMyAwIDEuOC0xLjMgMkM2IDExLjIgNiAxMS43IDYgMTNjMCAuNC0uMS44LS4xIDEuMi0uMS4zLS4xLjctLjEgMSAwIC44LjMuOCAxLjQuOGguNXYxLjloLS45Yy0yLjEgMC0zLjUtLjYtMy41LTIuMyAwLS40LjEtLjkuMS0xLjMuMS0uNS4xLS45LjEtMS4zIDAtLjUtLjItMS0xLjctMXYtMS45eiIvPgogICAgPGNpcmNsZSBjeD0iMTEiIGN5PSIxMy44IiByPSIyLjEiLz4KICAgIDxjaXJjbGUgY3g9IjExIiBjeT0iOC4yIiByPSIyLjEiLz4KICA8L2c+Cjwvc3ZnPgo=);
  --jp-icon-julia: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDMyNSAzMDAiPgogIDxnIGNsYXNzPSJqcC1icmFuZDAganAtaWNvbi1zZWxlY3RhYmxlIiBmaWxsPSIjY2IzYzMzIj4KICAgIDxwYXRoIGQ9Ik0gMTUwLjg5ODQzOCAyMjUgQyAxNTAuODk4NDM4IDI2Ni40MjE4NzUgMTE3LjMyMDMxMiAzMDAgNzUuODk4NDM4IDMwMCBDIDM0LjQ3NjU2MiAzMDAgMC44OTg0MzggMjY2LjQyMTg3NSAwLjg5ODQzOCAyMjUgQyAwLjg5ODQzOCAxODMuNTc4MTI1IDM0LjQ3NjU2MiAxNTAgNzUuODk4NDM4IDE1MCBDIDExNy4zMjAzMTIgMTUwIDE1MC44OTg0MzggMTgzLjU3ODEyNSAxNTAuODk4NDM4IDIyNSIvPgogIDwvZz4KICA8ZyBjbGFzcz0ianAtYnJhbmQwIGpwLWljb24tc2VsZWN0YWJsZSIgZmlsbD0iIzM4OTgyNiI+CiAgICA8cGF0aCBkPSJNIDIzNy41IDc1IEMgMjM3LjUgMTE2LjQyMTg3NSAyMDMuOTIxODc1IDE1MCAxNjIuNSAxNTAgQyAxMjEuMDc4MTI1IDE1MCA4Ny41IDExNi40MjE4NzUgODcuNSA3NSBDIDg3LjUgMzMuNTc4MTI1IDEyMS4wNzgxMjUgMCAxNjIuNSAwIEMgMjAzLjkyMTg3NSAwIDIzNy41IDMzLjU3ODEyNSAyMzcuNSA3NSIvPgogIDwvZz4KICA8ZyBjbGFzcz0ianAtYnJhbmQwIGpwLWljb24tc2VsZWN0YWJsZSIgZmlsbD0iIzk1NThiMiI+CiAgICA8cGF0aCBkPSJNIDMyNC4xMDE1NjIgMjI1IEMgMzI0LjEwMTU2MiAyNjYuNDIxODc1IDI5MC41MjM0MzggMzAwIDI0OS4xMDE1NjIgMzAwIEMgMjA3LjY3OTY4OCAzMDAgMTc0LjEwMTU2MiAyNjYuNDIxODc1IDE3NC4xMDE1NjIgMjI1IEMgMTc0LjEwMTU2MiAxODMuNTc4MTI1IDIwNy42Nzk2ODggMTUwIDI0OS4xMDE1NjIgMTUwIEMgMjkwLjUyMzQzOCAxNTAgMzI0LjEwMTU2MiAxODMuNTc4MTI1IDMyNC4xMDE1NjIgMjI1Ii8+CiAgPC9nPgo8L3N2Zz4K);
  --jp-icon-jupyter-favicon: url(data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMTUyIiBoZWlnaHQ9IjE2NSIgdmlld0JveD0iMCAwIDE1MiAxNjUiIHZlcnNpb249IjEuMSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICA8ZyBjbGFzcz0ianAtaWNvbi13YXJuMCIgZmlsbD0iI0YzNzcyNiI+CiAgICA8cGF0aCB0cmFuc2Zvcm09InRyYW5zbGF0ZSgwLjA3ODk0NywgMTEwLjU4MjkyNykiIGQ9Ik03NS45NDIyODQyLDI5LjU4MDQ1NjEgQzQzLjMwMjM5NDcsMjkuNTgwNDU2MSAxNC43OTY3ODMyLDE3LjY1MzQ2MzQgMCwwIEM1LjUxMDgzMjExLDE1Ljg0MDY4MjkgMTUuNzgxNTM4OSwyOS41NjY3NzMyIDI5LjM5MDQ5NDcsMzkuMjc4NDE3MSBDNDIuOTk5Nyw0OC45ODk4NTM3IDU5LjI3MzcsNTQuMjA2NzgwNSA3NS45NjA1Nzg5LDU0LjIwNjc4MDUgQzkyLjY0NzQ1NzksNTQuMjA2NzgwNSAxMDguOTIxNDU4LDQ4Ljk4OTg1MzcgMTIyLjUzMDY2MywzOS4yNzg0MTcxIEMxMzYuMTM5NDUzLDI5LjU2Njc3MzIgMTQ2LjQxMDI4NCwxNS44NDA2ODI5IDE1MS45MjExNTgsMCBDMTM3LjA4Nzg2OCwxNy42NTM0NjM0IDEwOC41ODI1ODksMjkuNTgwNDU2MSA3NS45NDIyODQyLDI5LjU4MDQ1NjEgTDc1Ljk0MjI4NDIsMjkuNTgwNDU2MSBaIiAvPgogICAgPHBhdGggdHJhbnNmb3JtPSJ0cmFuc2xhdGUoMC4wMzczNjgsIDAuNzA0ODc4KSIgZD0iTTc1Ljk3ODQ1NzksMjQuNjI2NDA3MyBDMTA4LjYxODc2MywyNC42MjY0MDczIDEzNy4xMjQ0NTgsMzYuNTUzNDQxNSAxNTEuOTIxMTU4LDU0LjIwNjc4MDUgQzE0Ni40MTAyODQsMzguMzY2MjIyIDEzNi4xMzk0NTMsMjQuNjQwMTMxNyAxMjIuNTMwNjYzLDE0LjkyODQ4NzggQzEwOC45MjE0NTgsNS4yMTY4NDM5IDkyLjY0NzQ1NzksMCA3NS45NjA1Nzg5LDAgQzU5LjI3MzcsMCA0Mi45OTk3LDUuMjE2ODQzOSAyOS4zOTA0OTQ3LDE0LjkyODQ4NzggQzE1Ljc4MTUzODksMjQuNjQwMTMxNyA1LjUxMDgzMjExLDM4LjM2NjIyMiAwLDU0LjIwNjc4MDUgQzE0LjgzMzA4MTYsMzYuNTg5OTI5MyA0My4zMzg1Njg0LDI0LjYyNjQwNzMgNzUuOTc4NDU3OSwyNC42MjY0MDczIEw3NS45Nzg0NTc5LDI0LjYyNjQwNzMgWiIgLz4KICA8L2c+Cjwvc3ZnPgo=);
  --jp-icon-jupyter: url(data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMzkiIGhlaWdodD0iNTEiIHZpZXdCb3g9IjAgMCAzOSA1MSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICA8ZyB0cmFuc2Zvcm09InRyYW5zbGF0ZSgtMTYzOCAtMjI4MSkiPgogICAgPGcgY2xhc3M9ImpwLWljb24td2FybjAiIGZpbGw9IiNGMzc3MjYiPgogICAgICA8cGF0aCB0cmFuc2Zvcm09InRyYW5zbGF0ZSgxNjM5Ljc0IDIzMTEuOTgpIiBkPSJNIDE4LjI2NDYgNy4xMzQxMUMgMTAuNDE0NSA3LjEzNDExIDMuNTU4NzIgNC4yNTc2IDAgMEMgMS4zMjUzOSAzLjgyMDQgMy43OTU1NiA3LjEzMDgxIDcuMDY4NiA5LjQ3MzAzQyAxMC4zNDE3IDExLjgxNTIgMTQuMjU1NyAxMy4wNzM0IDE4LjI2OSAxMy4wNzM0QyAyMi4yODIzIDEzLjA3MzQgMjYuMTk2MyAxMS44MTUyIDI5LjQ2OTQgOS40NzMwM0MgMzIuNzQyNCA3LjEzMDgxIDM1LjIxMjYgMy44MjA0IDM2LjUzOCAwQyAzMi45NzA1IDQuMjU3NiAyNi4xMTQ4IDcuMTM0MTEgMTguMjY0NiA3LjEzNDExWiIvPgogICAgICA8cGF0aCB0cmFuc2Zvcm09InRyYW5zbGF0ZSgxNjM5LjczIDIyODUuNDgpIiBkPSJNIDE4LjI3MzMgNS45MzkzMUMgMjYuMTIzNSA1LjkzOTMxIDMyLjk3OTMgOC44MTU4MyAzNi41MzggMTMuMDczNEMgMzUuMjEyNiA5LjI1MzAzIDMyLjc0MjQgNS45NDI2MiAyOS40Njk0IDMuNjAwNEMgMjYuMTk2MyAxLjI1ODE4IDIyLjI4MjMgMCAxOC4yNjkgMEMgMTQuMjU1NyAwIDEwLjM0MTcgMS4yNTgxOCA3LjA2ODYgMy42MDA0QyAzLjc5NTU2IDUuOTQyNjIgMS4zMjUzOSA5LjI1MzAzIDAgMTMuMDczNEMgMy41Njc0NSA4LjgyNDYzIDEwLjQyMzIgNS45MzkzMSAxOC4yNzMzIDUuOTM5MzFaIi8+CiAgICA8L2c+CiAgICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiM2MTYxNjEiPgogICAgICA8cGF0aCB0cmFuc2Zvcm09InRyYW5zbGF0ZSgxNjY5LjMgMjI4MS4zMSkiIGQ9Ik0gNS44OTM1MyAyLjg0NEMgNS45MTg4OSAzLjQzMTY1IDUuNzcwODUgNC4wMTM2NyA1LjQ2ODE1IDQuNTE2NDVDIDUuMTY1NDUgNS4wMTkyMiA0LjcyMTY4IDUuNDIwMTUgNC4xOTI5OSA1LjY2ODUxQyAzLjY2NDMgNS45MTY4OCAzLjA3NDQ0IDYuMDAxNTEgMi40OTgwNSA1LjkxMTcxQyAxLjkyMTY2IDUuODIxOSAxLjM4NDYzIDUuNTYxNyAwLjk1NDg5OCA1LjE2NDAxQyAwLjUyNTE3IDQuNzY2MzMgMC4yMjIwNTYgNC4yNDkwMyAwLjA4MzkwMzcgMy42Nzc1N0MgLTAuMDU0MjQ4MyAzLjEwNjExIC0wLjAyMTIzIDIuNTA2MTcgMC4xNzg3ODEgMS45NTM2NEMgMC4zNzg3OTMgMS40MDExIDAuNzM2ODA5IDAuOTIwODE3IDEuMjA3NTQgMC41NzM1MzhDIDEuNjc4MjYgMC4yMjYyNTkgMi4yNDA1NSAwLjAyNzU5MTkgMi44MjMyNiAwLjAwMjY3MjI5QyAzLjYwMzg5IC0wLjAzMDcxMTUgNC4zNjU3MyAwLjI0OTc4OSA0Ljk0MTQyIDAuNzgyNTUxQyA1LjUxNzExIDEuMzE1MzEgNS44NTk1NiAyLjA1Njc2IDUuODkzNTMgMi44NDRaIi8+CiAgICAgIDxwYXRoIHRyYW5zZm9ybT0idHJhbnNsYXRlKDE2MzkuOCAyMzIzLjgxKSIgZD0iTSA3LjQyNzg5IDMuNTgzMzhDIDcuNDYwMDggNC4zMjQzIDcuMjczNTUgNS4wNTgxOSA2Ljg5MTkzIDUuNjkyMTNDIDYuNTEwMzEgNi4zMjYwNyA1Ljk1MDc1IDYuODMxNTYgNS4yODQxMSA3LjE0NDZDIDQuNjE3NDcgNy40NTc2MyAzLjg3MzcxIDcuNTY0MTQgMy4xNDcwMiA3LjQ1MDYzQyAyLjQyMDMyIDcuMzM3MTIgMS43NDMzNiA3LjAwODcgMS4yMDE4NCA2LjUwNjk1QyAwLjY2MDMyOCA2LjAwNTIgMC4yNzg2MSA1LjM1MjY4IDAuMTA1MDE3IDQuNjMyMDJDIC0wLjA2ODU3NTcgMy45MTEzNSAtMC4wMjYyMzYxIDMuMTU0OTQgMC4yMjY2NzUgMi40NTg1NkMgMC40Nzk1ODcgMS43NjIxNyAwLjkzMTY5NyAxLjE1NzEzIDEuNTI1NzYgMC43MjAwMzNDIDIuMTE5ODMgMC4yODI5MzUgMi44MjkxNCAwLjAzMzQzOTUgMy41NjM4OSAwLjAwMzEzMzQ0QyA0LjU0NjY3IC0wLjAzNzQwMzMgNS41MDUyOSAwLjMxNjcwNiA2LjIyOTYxIDAuOTg3ODM1QyA2Ljk1MzkzIDEuNjU4OTYgNy4zODQ4NCAyLjU5MjM1IDcuNDI3ODkgMy41ODMzOEwgNy40Mjc4OSAzLjU4MzM4WiIvPgogICAgICA8cGF0aCB0cmFuc2Zvcm09InRyYW5zbGF0ZSgxNjM4LjM2IDIyODYuMDYpIiBkPSJNIDIuMjc0NzEgNC4zOTYyOUMgMS44NDM2MyA0LjQxNTA4IDEuNDE2NzEgNC4zMDQ0NSAxLjA0Nzk5IDQuMDc4NDNDIDAuNjc5MjY4IDMuODUyNCAwLjM4NTMyOCAzLjUyMTE0IDAuMjAzMzcxIDMuMTI2NTZDIDAuMDIxNDEzNiAyLjczMTk4IC0wLjA0MDM3OTggMi4yOTE4MyAwLjAyNTgxMTYgMS44NjE4MUMgMC4wOTIwMDMxIDEuNDMxOCAwLjI4MzIwNCAxLjAzMTI2IDAuNTc1MjEzIDAuNzEwODgzQyAwLjg2NzIyMiAwLjM5MDUxIDEuMjQ2OTEgMC4xNjQ3MDggMS42NjYyMiAwLjA2MjA1OTJDIDIuMDg1NTMgLTAuMDQwNTg5NyAyLjUyNTYxIC0wLjAxNTQ3MTQgMi45MzA3NiAwLjEzNDIzNUMgMy4zMzU5MSAwLjI4Mzk0MSAzLjY4NzkyIDAuNTUxNTA1IDMuOTQyMjIgMC45MDMwNkMgNC4xOTY1MiAxLjI1NDYyIDQuMzQxNjkgMS42NzQzNiA0LjM1OTM1IDIuMTA5MTZDIDQuMzgyOTkgMi42OTEwNyA0LjE3Njc4IDMuMjU4NjkgMy43ODU5NyAzLjY4NzQ2QyAzLjM5NTE2IDQuMTE2MjQgMi44NTE2NiA0LjM3MTE2IDIuMjc0NzEgNC4zOTYyOUwgMi4yNzQ3MSA0LjM5NjI5WiIvPgogICAgPC9nPgogIDwvZz4+Cjwvc3ZnPgo=);
  --jp-icon-jupyterlab-wordmark: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIyMDAiIHZpZXdCb3g9IjAgMCAxODYwLjggNDc1Ij4KICA8ZyBjbGFzcz0ianAtaWNvbjIiIGZpbGw9IiM0RTRFNEUiIHRyYW5zZm9ybT0idHJhbnNsYXRlKDQ4MC4xMzY0MDEsIDY0LjI3MTQ5MykiPgogICAgPGcgdHJhbnNmb3JtPSJ0cmFuc2xhdGUoMC4wMDAwMDAsIDU4Ljg3NTU2NikiPgogICAgICA8ZyB0cmFuc2Zvcm09InRyYW5zbGF0ZSgwLjA4NzYwMywgMC4xNDAyOTQpIj4KICAgICAgICA8cGF0aCBkPSJNLTQyNi45LDE2OS44YzAsNDguNy0zLjcsNjQuNy0xMy42LDc2LjRjLTEwLjgsMTAtMjUsMTUuNS0zOS43LDE1LjVsMy43LDI5IGMyMi44LDAuMyw0NC44LTcuOSw2MS45LTIzLjFjMTcuOC0xOC41LDI0LTQ0LjEsMjQtODMuM1YwSC00Mjd2MTcwLjFMLTQyNi45LDE2OS44TC00MjYuOSwxNjkuOHoiLz4KICAgICAgPC9nPgogICAgPC9nPgogICAgPGcgdHJhbnNmb3JtPSJ0cmFuc2xhdGUoMTU1LjA0NTI5NiwgNTYuODM3MTA0KSI+CiAgICAgIDxnIHRyYW5zZm9ybT0idHJhbnNsYXRlKDEuNTYyNDUzLCAxLjc5OTg0MikiPgogICAgICAgIDxwYXRoIGQ9Ik0tMzEyLDE0OGMwLDIxLDAsMzkuNSwxLjcsNTUuNGgtMzEuOGwtMi4xLTMzLjNoLTAuOGMtNi43LDExLjYtMTYuNCwyMS4zLTI4LDI3LjkgYy0xMS42LDYuNi0yNC44LDEwLTM4LjIsOS44Yy0zMS40LDAtNjktMTcuNy02OS04OVYwaDM2LjR2MTEyLjdjMCwzOC43LDExLjYsNjQuNyw0NC42LDY0LjdjMTAuMy0wLjIsMjAuNC0zLjUsMjguOS05LjQgYzguNS01LjksMTUuMS0xNC4zLDE4LjktMjMuOWMyLjItNi4xLDMuMy0xMi41LDMuMy0xOC45VjAuMmgzNi40VjE0OEgtMzEyTC0zMTIsMTQ4eiIvPgogICAgICA8L2c+CiAgICA8L2c+CiAgICA8ZyB0cmFuc2Zvcm09InRyYW5zbGF0ZSgzOTAuMDEzMzIyLCA1My40Nzk2MzgpIj4KICAgICAgPGcgdHJhbnNmb3JtPSJ0cmFuc2xhdGUoMS43MDY0NTgsIDAuMjMxNDI1KSI+CiAgICAgICAgPHBhdGggZD0iTS00NzguNiw3MS40YzAtMjYtMC44LTQ3LTEuNy02Ni43aDMyLjdsMS43LDM0LjhoMC44YzcuMS0xMi41LDE3LjUtMjIuOCwzMC4xLTI5LjcgYzEyLjUtNywyNi43LTEwLjMsNDEtOS44YzQ4LjMsMCw4NC43LDQxLjcsODQuNywxMDMuM2MwLDczLjEtNDMuNywxMDkuMi05MSwxMDkuMmMtMTIuMSwwLjUtMjQuMi0yLjItMzUtNy44IGMtMTAuOC01LjYtMTkuOS0xMy45LTI2LjYtMjQuMmgtMC44VjI5MWgtMzZ2LTIyMEwtNDc4LjYsNzEuNEwtNDc4LjYsNzEuNHogTS00NDIuNiwxMjUuNmMwLjEsNS4xLDAuNiwxMC4xLDEuNywxNS4xIGMzLDEyLjMsOS45LDIzLjMsMTkuOCwzMS4xYzkuOSw3LjgsMjIuMSwxMi4xLDM0LjcsMTIuMWMzOC41LDAsNjAuNy0zMS45LDYwLjctNzguNWMwLTQwLjctMjEuMS03NS42LTU5LjUtNzUuNiBjLTEyLjksMC40LTI1LjMsNS4xLTM1LjMsMTMuNGMtOS45LDguMy0xNi45LDE5LjctMTkuNiwzMi40Yy0xLjUsNC45LTIuMywxMC0yLjUsMTUuMVYxMjUuNkwtNDQyLjYsMTI1LjZMLTQ0Mi42LDEyNS42eiIvPgogICAgICA8L2c+CiAgICA8L2c+CiAgICA8ZyB0cmFuc2Zvcm09InRyYW5zbGF0ZSg2MDYuNzQwNzI2LCA1Ni44MzcxMDQpIj4KICAgICAgPGcgdHJhbnNmb3JtPSJ0cmFuc2xhdGUoMC43NTEyMjYsIDEuOTg5Mjk5KSI+CiAgICAgICAgPHBhdGggZD0iTS00NDAuOCwwbDQzLjcsMTIwLjFjNC41LDEzLjQsOS41LDI5LjQsMTIuOCw0MS43aDAuOGMzLjctMTIuMiw3LjktMjcuNywxMi44LTQyLjQgbDM5LjctMTE5LjJoMzguNUwtMzQ2LjksMTQ1Yy0yNiw2OS43LTQzLjcsMTA1LjQtNjguNiwxMjcuMmMtMTIuNSwxMS43LTI3LjksMjAtNDQuNiwyMy45bC05LjEtMzEuMSBjMTEuNy0zLjksMjIuNS0xMC4xLDMxLjgtMTguMWMxMy4yLTExLjEsMjMuNy0yNS4yLDMwLjYtNDEuMmMxLjUtMi44LDIuNS01LjcsMi45LTguOGMtMC4zLTMuMy0xLjItNi42LTIuNS05LjdMLTQ4MC4yLDAuMSBoMzkuN0wtNDQwLjgsMEwtNDQwLjgsMHoiLz4KICAgICAgPC9nPgogICAgPC9nPgogICAgPGcgdHJhbnNmb3JtPSJ0cmFuc2xhdGUoODIyLjc0ODEwNCwgMC4wMDAwMDApIj4KICAgICAgPGcgdHJhbnNmb3JtPSJ0cmFuc2xhdGUoMS40NjQwNTAsIDAuMzc4OTE0KSI+CiAgICAgICAgPHBhdGggZD0iTS00MTMuNywwdjU4LjNoNTJ2MjguMmgtNTJWMTk2YzAsMjUsNywzOS41LDI3LjMsMzkuNWM3LjEsMC4xLDE0LjItMC43LDIxLjEtMi41IGwxLjcsMjcuN2MtMTAuMywzLjctMjEuMyw1LjQtMzIuMiw1Yy03LjMsMC40LTE0LjYtMC43LTIxLjMtMy40Yy02LjgtMi43LTEyLjktNi44LTE3LjktMTIuMWMtMTAuMy0xMC45LTE0LjEtMjktMTQuMS01Mi45IFY4Ni41aC0zMVY1OC4zaDMxVjkuNkwtNDEzLjcsMEwtNDEzLjcsMHoiLz4KICAgICAgPC9nPgogICAgPC9nPgogICAgPGcgdHJhbnNmb3JtPSJ0cmFuc2xhdGUoOTc0LjQzMzI4NiwgNTMuNDc5NjM4KSI+CiAgICAgIDxnIHRyYW5zZm9ybT0idHJhbnNsYXRlKDAuOTkwMDM0LCAwLjYxMDMzOSkiPgogICAgICAgIDxwYXRoIGQ9Ik0tNDQ1LjgsMTEzYzAuOCw1MCwzMi4yLDcwLjYsNjguNiw3MC42YzE5LDAuNiwzNy45LTMsNTUuMy0xMC41bDYuMiwyNi40IGMtMjAuOSw4LjktNDMuNSwxMy4xLTY2LjIsMTIuNmMtNjEuNSwwLTk4LjMtNDEuMi05OC4zLTEwMi41Qy00ODAuMiw0OC4yLTQ0NC43LDAtMzg2LjUsMGM2NS4yLDAsODIuNyw1OC4zLDgyLjcsOTUuNyBjLTAuMSw1LjgtMC41LDExLjUtMS4yLDE3LjJoLTE0MC42SC00NDUuOEwtNDQ1LjgsMTEzeiBNLTMzOS4yLDg2LjZjMC40LTIzLjUtOS41LTYwLjEtNTAuNC02MC4xIGMtMzYuOCwwLTUyLjgsMzQuNC01NS43LDYwLjFILTMzOS4yTC0zMzkuMiw4Ni42TC0zMzkuMiw4Ni42eiIvPgogICAgICA8L2c+CiAgICA8L2c+CiAgICA8ZyB0cmFuc2Zvcm09InRyYW5zbGF0ZSgxMjAxLjk2MTA1OCwgNTMuNDc5NjM4KSI+CiAgICAgIDxnIHRyYW5zZm9ybT0idHJhbnNsYXRlKDEuMTc5NjQwLCAwLjcwNTA2OCkiPgogICAgICAgIDxwYXRoIGQ9Ik0tNDc4LjYsNjhjMC0yMy45LTAuNC00NC41LTEuNy02My40aDMxLjhsMS4yLDM5LjloMS43YzkuMS0yNy4zLDMxLTQ0LjUsNTUuMy00NC41IGMzLjUtMC4xLDcsMC40LDEwLjMsMS4ydjM0LjhjLTQuMS0wLjktOC4yLTEuMy0xMi40LTEuMmMtMjUuNiwwLTQzLjcsMTkuNy00OC43LDQ3LjRjLTEsNS43LTEuNiwxMS41LTEuNywxNy4ydjEwOC4zaC0zNlY2OCBMLTQ3OC42LDY4eiIvPgogICAgICA8L2c+CiAgICA8L2c+CiAgPC9nPgoKICA8ZyBjbGFzcz0ianAtaWNvbi13YXJuMCIgZmlsbD0iI0YzNzcyNiI+CiAgICA8cGF0aCBkPSJNMTM1Mi4zLDMyNi4yaDM3VjI4aC0zN1YzMjYuMnogTTE2MDQuOCwzMjYuMmMtMi41LTEzLjktMy40LTMxLjEtMy40LTQ4Ljd2LTc2IGMwLTQwLjctMTUuMS04My4xLTc3LjMtODMuMWMtMjUuNiwwLTUwLDcuMS02Ni44LDE4LjFsOC40LDI0LjRjMTQuMy05LjIsMzQtMTUuMSw1My0xNS4xYzQxLjYsMCw0Ni4yLDMwLjIsNDYuMiw0N3Y0LjIgYy03OC42LTAuNC0xMjIuMywyNi41LTEyMi4zLDc1LjZjMCwyOS40LDIxLDU4LjQsNjIuMiw1OC40YzI5LDAsNTAuOS0xNC4zLDYyLjItMzAuMmgxLjNsMi45LDI1LjZIMTYwNC44eiBNMTU2NS43LDI1Ny43IGMwLDMuOC0wLjgsOC0yLjEsMTEuOGMtNS45LDE3LjItMjIuNywzNC00OS4yLDM0Yy0xOC45LDAtMzQuOS0xMS4zLTM0LjktMzUuM2MwLTM5LjUsNDUuOC00Ni42LDg2LjItNDUuOFYyNTcuN3ogTTE2OTguNSwzMjYuMiBsMS43LTMzLjZoMS4zYzE1LjEsMjYuOSwzOC43LDM4LjIsNjguMSwzOC4yYzQ1LjQsMCw5MS4yLTM2LjEsOTEuMi0xMDguOGMwLjQtNjEuNy0zNS4zLTEwMy43LTg1LjctMTAzLjcgYy0zMi44LDAtNTYuMywxNC43LTY5LjMsMzcuNGgtMC44VjI4aC0zNi42djI0NS43YzAsMTguMS0wLjgsMzguNi0xLjcsNTIuNUgxNjk4LjV6IE0xNzA0LjgsMjA4LjJjMC01LjksMS4zLTEwLjksMi4xLTE1LjEgYzcuNi0yOC4xLDMxLjEtNDUuNCw1Ni4zLTQ1LjRjMzkuNSwwLDYwLjUsMzQuOSw2MC41LDc1LjZjMCw0Ni42LTIzLjEsNzguMS02MS44LDc4LjFjLTI2LjksMC00OC4zLTE3LjYtNTUuNS00My4zIGMtMC44LTQuMi0xLjctOC44LTEuNy0xMy40VjIwOC4yeiIvPgogIDwvZz4KPC9zdmc+Cg==);
  --jp-icon-kernel: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDI0IDI0Ij4KICAgIDxwYXRoIGNsYXNzPSJqcC1pY29uMiIgZmlsbD0iIzYxNjE2MSIgZD0iTTE1IDlIOXY2aDZWOXptLTIgNGgtMnYtMmgydjJ6bTgtMlY5aC0yVjdjMC0xLjEtLjktMi0yLTJoLTJWM2gtMnYyaC0yVjNIOXYySDdjLTEuMSAwLTIgLjktMiAydjJIM3YyaDJ2MkgzdjJoMnYyYzAgMS4xLjkgMiAyIDJoMnYyaDJ2LTJoMnYyaDJ2LTJoMmMxLjEgMCAyLS45IDItMnYtMmgydi0yaC0ydi0yaDJ6bS00IDZIN1Y3aDEwdjEweiIvPgo8L3N2Zz4K);
  --jp-icon-keyboard: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDI0IDI0Ij4KICA8cGF0aCBjbGFzcz0ianAtaWNvbjMganAtaWNvbi1zZWxlY3RhYmxlIiBmaWxsPSIjNjE2MTYxIiBkPSJNMjAgNUg0Yy0xLjEgMC0xLjk5LjktMS45OSAyTDIgMTdjMCAxLjEuOSAyIDIgMmgxNmMxLjEgMCAyLS45IDItMlY3YzAtMS4xLS45LTItMi0yem0tOSAzaDJ2MmgtMlY4em0wIDNoMnYyaC0ydi0yek04IDhoMnYySDhWOHptMCAzaDJ2Mkg4di0yem0tMSAySDV2LTJoMnYyem0wLTNINVY4aDJ2MnptOSA3SDh2LTJoOHYyem0wLTRoLTJ2LTJoMnYyem0wLTNoLTJWOGgydjJ6bTMgM2gtMnYtMmgydjJ6bTAtM2gtMlY4aDJ2MnoiLz4KPC9zdmc+Cg==);
  --jp-icon-launcher: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDI0IDI0Ij4KICA8cGF0aCBjbGFzcz0ianAtaWNvbjMganAtaWNvbi1zZWxlY3RhYmxlIiBmaWxsPSIjNjE2MTYxIiBkPSJNMTkgMTlINVY1aDdWM0g1YTIgMiAwIDAwLTIgMnYxNGEyIDIgMCAwMDIgMmgxNGMxLjEgMCAyLS45IDItMnYtN2gtMnY3ek0xNCAzdjJoMy41OWwtOS44MyA5LjgzIDEuNDEgMS40MUwxOSA2LjQxVjEwaDJWM2gtN3oiLz4KPC9zdmc+Cg==);
  --jp-icon-line-form: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDI0IDI0Ij4KICAgIDxwYXRoIGZpbGw9IndoaXRlIiBkPSJNNS44OCA0LjEyTDEzLjc2IDEybC03Ljg4IDcuODhMOCAyMmwxMC0xMEw4IDJ6Ii8+Cjwvc3ZnPgo=);
  --jp-icon-link: url(data:image/svg+xml;base64,PHN2ZyB2aWV3Qm94PSIwIDAgMjQgMjQiIHdpZHRoPSIxNiIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiM2MTYxNjEiPgogICAgPHBhdGggZD0iTTMuOSAxMmMwLTEuNzEgMS4zOS0zLjEgMy4xLTMuMWg0VjdIN2MtMi43NiAwLTUgMi4yNC01IDVzMi4yNCA1IDUgNWg0di0xLjlIN2MtMS43MSAwLTMuMS0xLjM5LTMuMS0zLjF6TTggMTNoOHYtMkg4djJ6bTktNmgtNHYxLjloNGMxLjcxIDAgMy4xIDEuMzkgMy4xIDMuMXMtMS4zOSAzLjEtMy4xIDMuMWgtNFYxN2g0YzIuNzYgMCA1LTIuMjQgNS01cy0yLjI0LTUtNS01eiIvPgogIDwvZz4KPC9zdmc+Cg==);
  --jp-icon-list: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDI0IDI0Ij4KICAgIDxwYXRoIGNsYXNzPSJqcC1pY29uMiBqcC1pY29uLXNlbGVjdGFibGUiIGZpbGw9IiM2MTYxNjEiIGQ9Ik0xOSA1djE0SDVWNWgxNG0xLjEtMkgzLjljLS41IDAtLjkuNC0uOS45djE2LjJjMCAuNC40LjkuOS45aDE2LjJjLjQgMCAuOS0uNS45LS45VjMuOWMwLS41LS41LS45LS45LS45ek0xMSA3aDZ2MmgtNlY3em0wIDRoNnYyaC02di0yem0wIDRoNnYyaC02ek03IDdoMnYySDd6bTAgNGgydjJIN3ptMCA0aDJ2Mkg3eiIvPgo8L3N2Zz4=);
  --jp-icon-listings-info: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA1MC45NzggNTAuOTc4IiBzdHlsZT0iZW5hYmxlLWJhY2tncm91bmQ6bmV3IDAgMCA1MC45NzggNTAuOTc4OyIgeG1sOnNwYWNlPSJwcmVzZXJ2ZSI+Cgk8Zz4KCQk8cGF0aCBzdHlsZT0iZmlsbDojMDEwMDAyOyIgZD0iTTQzLjUyLDcuNDU4QzM4LjcxMSwyLjY0OCwzMi4zMDcsMCwyNS40ODksMEMxOC42NywwLDEyLjI2NiwyLjY0OCw3LjQ1OCw3LjQ1OAoJCQljLTkuOTQzLDkuOTQxLTkuOTQzLDI2LjExOSwwLDM2LjA2MmM0LjgwOSw0LjgwOSwxMS4yMTIsNy40NTYsMTguMDMxLDcuNDU4YzAsMCwwLjAwMSwwLDAuMDAyLDAKCQkJYzYuODE2LDAsMTMuMjIxLTIuNjQ4LDE4LjAyOS03LjQ1OGM0LjgwOS00LjgwOSw3LjQ1Ny0xMS4yMTIsNy40NTctMTguMDNDNTAuOTc3LDE4LjY3LDQ4LjMyOCwxMi4yNjYsNDMuNTIsNy40NTh6CgkJCSBNNDIuMTA2LDQyLjEwNWMtNC40MzIsNC40MzEtMTAuMzMyLDYuODcyLTE2LjYxNSw2Ljg3MmgtMC4wMDJjLTYuMjg1LTAuMDAxLTEyLjE4Ny0yLjQ0MS0xNi42MTctNi44NzIKCQkJYy05LjE2Mi05LjE2My05LjE2Mi0yNC4wNzEsMC0zMy4yMzNDMTMuMzAzLDQuNDQsMTkuMjA0LDIsMjUuNDg5LDJjNi4yODQsMCwxMi4xODYsMi40NCwxNi42MTcsNi44NzIKCQkJYzQuNDMxLDQuNDMxLDYuODcxLDEwLjMzMiw2Ljg3MSwxNi42MTdDNDguOTc3LDMxLjc3Miw0Ni41MzYsMzcuNjc1LDQyLjEwNiw0Mi4xMDV6Ii8+CgkJPHBhdGggc3R5bGU9ImZpbGw6IzAxMDAwMjsiIGQ9Ik0yMy41NzgsMzIuMjE4Yy0wLjAyMy0xLjczNCwwLjE0My0zLjA1OSwwLjQ5Ni0zLjk3MmMwLjM1My0wLjkxMywxLjExLTEuOTk3LDIuMjcyLTMuMjUzCgkJCWMwLjQ2OC0wLjUzNiwwLjkyMy0xLjA2MiwxLjM2Ny0xLjU3NWMwLjYyNi0wLjc1MywxLjEwNC0xLjQ3OCwxLjQzNi0yLjE3NWMwLjMzMS0wLjcwNywwLjQ5NS0xLjU0MSwwLjQ5NS0yLjUKCQkJYzAtMS4wOTYtMC4yNi0yLjA4OC0wLjc3OS0yLjk3OWMtMC41NjUtMC44NzktMS41MDEtMS4zMzYtMi44MDYtMS4zNjljLTEuODAyLDAuMDU3LTIuOTg1LDAuNjY3LTMuNTUsMS44MzIKCQkJYy0wLjMwMSwwLjUzNS0wLjUwMywxLjE0MS0wLjYwNywxLjgxNGMtMC4xMzksMC43MDctMC4yMDcsMS40MzItMC4yMDcsMi4xNzRoLTIuOTM3Yy0wLjA5MS0yLjIwOCwwLjQwNy00LjExNCwxLjQ5My01LjcxOQoJCQljMS4wNjItMS42NCwyLjg1NS0yLjQ4MSw1LjM3OC0yLjUyN2MyLjE2LDAuMDIzLDMuODc0LDAuNjA4LDUuMTQxLDEuNzU4YzEuMjc4LDEuMTYsMS45MjksMi43NjQsMS45NSw0LjgxMQoJCQljMCwxLjE0Mi0wLjEzNywyLjExMS0wLjQxLDIuOTExYy0wLjMwOSwwLjg0NS0wLjczMSwxLjU5My0xLjI2OCwyLjI0M2MtMC40OTIsMC42NS0xLjA2OCwxLjMxOC0xLjczLDIuMDAyCgkJCWMtMC42NSwwLjY5Ny0xLjMxMywxLjQ3OS0xLjk4NywyLjM0NmMtMC4yMzksMC4zNzctMC40MjksMC43NzctMC41NjUsMS4xOTljLTAuMTYsMC45NTktMC4yMTcsMS45NTEtMC4xNzEsMi45NzkKCQkJQzI2LjU4OSwzMi4yMTgsMjMuNTc4LDMyLjIxOCwyMy41NzgsMzIuMjE4eiBNMjMuNTc4LDM4LjIydi0zLjQ4NGgzLjA3NnYzLjQ4NEgyMy41Nzh6Ii8+Cgk8L2c+Cjwvc3ZnPgo=);
  --jp-icon-markdown: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDIyIDIyIj4KICA8cGF0aCBjbGFzcz0ianAtaWNvbi1jb250cmFzdDAganAtaWNvbi1zZWxlY3RhYmxlIiBmaWxsPSIjN0IxRkEyIiBkPSJNNSAxNC45aDEybC02LjEgNnptOS40LTYuOGMwLTEuMy0uMS0yLjktLjEtNC41LS40IDEuNC0uOSAyLjktMS4zIDQuM2wtMS4zIDQuM2gtMkw4LjUgNy45Yy0uNC0xLjMtLjctMi45LTEtNC4zLS4xIDEuNi0uMSAzLjItLjIgNC42TDcgMTIuNEg0LjhsLjctMTFoMy4zTDEwIDVjLjQgMS4yLjcgMi43IDEgMy45LjMtMS4yLjctMi42IDEtMy45bDEuMi0zLjdoMy4zbC42IDExaC0yLjRsLS4zLTQuMnoiLz4KPC9zdmc+Cg==);
  --jp-icon-new-folder: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDI0IDI0Ij4KICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiM2MTYxNjEiPgogICAgPHBhdGggZD0iTTIwIDZoLThsLTItMkg0Yy0xLjExIDAtMS45OS44OS0xLjk5IDJMMiAxOGMwIDEuMTEuODkgMiAyIDJoMTZjMS4xMSAwIDItLjg5IDItMlY4YzAtMS4xMS0uODktMi0yLTJ6bS0xIDhoLTN2M2gtMnYtM2gtM3YtMmgzVjloMnYzaDN2MnoiLz4KICA8L2c+Cjwvc3ZnPgo=);
  --jp-icon-not-trusted: url(data:image/svg+xml;base64,PHN2ZyBmaWxsPSJub25lIiB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDI1IDI1Ij4KICAgIDxwYXRoIGNsYXNzPSJqcC1pY29uMiIgc3Ryb2tlPSIjMzMzMzMzIiBzdHJva2Utd2lkdGg9IjIiIHRyYW5zZm9ybT0idHJhbnNsYXRlKDMgMykiIGQ9Ik0xLjg2MDk0IDExLjQ0MDlDMC44MjY0NDggOC43NzAyNyAwLjg2Mzc3OSA2LjA1NzY0IDEuMjQ5MDcgNC4xOTkzMkMyLjQ4MjA2IDMuOTMzNDcgNC4wODA2OCAzLjQwMzQ3IDUuNjAxMDIgMi44NDQ5QzcuMjM1NDkgMi4yNDQ0IDguODU2NjYgMS41ODE1IDkuOTg3NiAxLjA5NTM5QzExLjA1OTcgMS41ODM0MSAxMi42MDk0IDIuMjQ0NCAxNC4yMTggMi44NDMzOUMxNS43NTAzIDMuNDEzOTQgMTcuMzk5NSAzLjk1MjU4IDE4Ljc1MzkgNC4yMTM4NUMxOS4xMzY0IDYuMDcxNzcgMTkuMTcwOSA4Ljc3NzIyIDE4LjEzOSAxMS40NDA5QzE3LjAzMDMgMTQuMzAzMiAxNC42NjY4IDE3LjE4NDQgOS45OTk5OSAxOC45MzU0QzUuMzMzMTkgMTcuMTg0NCAyLjk2OTY4IDE0LjMwMzIgMS44NjA5NCAxMS40NDA5WiIvPgogICAgPHBhdGggY2xhc3M9ImpwLWljb24yIiBzdHJva2U9IiMzMzMzMzMiIHN0cm9rZS13aWR0aD0iMiIgdHJhbnNmb3JtPSJ0cmFuc2xhdGUoOS4zMTU5MiA5LjMyMDMxKSIgZD0iTTcuMzY4NDIgMEwwIDcuMzY0NzkiLz4KICAgIDxwYXRoIGNsYXNzPSJqcC1pY29uMiIgc3Ryb2tlPSIjMzMzMzMzIiBzdHJva2Utd2lkdGg9IjIiIHRyYW5zZm9ybT0idHJhbnNsYXRlKDkuMzE1OTIgMTYuNjgzNikgc2NhbGUoMSAtMSkiIGQ9Ik03LjM2ODQyIDBMMCA3LjM2NDc5Ii8+Cjwvc3ZnPgo=);
  --jp-icon-notebook: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDIyIDIyIj4KICA8ZyBjbGFzcz0ianAtaWNvbi13YXJuMCBqcC1pY29uLXNlbGVjdGFibGUiIGZpbGw9IiNFRjZDMDAiPgogICAgPHBhdGggZD0iTTE4LjcgMy4zdjE1LjRIMy4zVjMuM2gxNS40bTEuNS0xLjVIMS44djE4LjNoMTguM2wuMS0xOC4zeiIvPgogICAgPHBhdGggZD0iTTE2LjUgMTYuNWwtNS40LTQuMy01LjYgNC4zdi0xMWgxMXoiLz4KICA8L2c+Cjwvc3ZnPgo=);
  --jp-icon-numbering: url(data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMjIiIGhlaWdodD0iMjIiIHZpZXdCb3g9IjAgMCAyOCAyOCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KCTxnIGNsYXNzPSJqcC1pY29uMyIgZmlsbD0iIzYxNjE2MSI+CgkJPHBhdGggZD0iTTQgMTlINlYxOS41SDVWMjAuNUg2VjIxSDRWMjJIN1YxOEg0VjE5Wk01IDEwSDZWNkg0VjdINVYxMFpNNCAxM0g1LjhMNCAxNS4xVjE2SDdWMTVINS4yTDcgMTIuOVYxMkg0VjEzWk05IDdWOUgyM1Y3SDlaTTkgMjFIMjNWMTlIOVYyMVpNOSAxNUgyM1YxM0g5VjE1WiIvPgoJPC9nPgo8L3N2Zz4K);
  --jp-icon-offline-bolt: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgd2lkdGg9IjE2Ij4KICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiM2MTYxNjEiPgogICAgPHBhdGggZD0iTTEyIDIuMDJjLTUuNTEgMC05Ljk4IDQuNDctOS45OCA5Ljk4czQuNDcgOS45OCA5Ljk4IDkuOTggOS45OC00LjQ3IDkuOTgtOS45OFMxNy41MSAyLjAyIDEyIDIuMDJ6TTExLjQ4IDIwdi02LjI2SDhMMTMgNHY2LjI2aDMuMzVMMTEuNDggMjB6Ii8+CiAgPC9nPgo8L3N2Zz4K);
  --jp-icon-palette: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDI0IDI0Ij4KICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiM2MTYxNjEiPgogICAgPHBhdGggZD0iTTE4IDEzVjIwSDRWNkg5LjAyQzkuMDcgNS4yOSA5LjI0IDQuNjIgOS41IDRINEMyLjkgNCAyIDQuOSAyIDZWMjBDMiAyMS4xIDIuOSAyMiA0IDIySDE4QzE5LjEgMjIgMjAgMjEuMSAyMCAyMFYxNUwxOCAxM1pNMTkuMyA4Ljg5QzE5Ljc0IDguMTkgMjAgNy4zOCAyMCA2LjVDMjAgNC4wMSAxNy45OSAyIDE1LjUgMkMxMy4wMSAyIDExIDQuMDEgMTEgNi41QzExIDguOTkgMTMuMDEgMTEgMTUuNDkgMTFDMTYuMzcgMTEgMTcuMTkgMTAuNzQgMTcuODggMTAuM0wyMSAxMy40MkwyMi40MiAxMkwxOS4zIDguODlaTTE1LjUgOUMxNC4xMiA5IDEzIDcuODggMTMgNi41QzEzIDUuMTIgMTQuMTIgNCAxNS41IDRDMTYuODggNCAxOCA1LjEyIDE4IDYuNUMxOCA3Ljg4IDE2Ljg4IDkgMTUuNSA5WiIvPgogICAgPHBhdGggZmlsbC1ydWxlPSJldmVub2RkIiBjbGlwLXJ1bGU9ImV2ZW5vZGQiIGQ9Ik00IDZIOS4wMTg5NEM5LjAwNjM5IDYuMTY1MDIgOSA2LjMzMTc2IDkgNi41QzkgOC44MTU3NyAxMC4yMTEgMTAuODQ4NyAxMi4wMzQzIDEySDlWMTRIMTZWMTIuOTgxMUMxNi41NzAzIDEyLjkzNzcgMTcuMTIgMTIuODIwNyAxNy42Mzk2IDEyLjYzOTZMMTggMTNWMjBINFY2Wk04IDhINlYxMEg4VjhaTTYgMTJIOFYxNEg2VjEyWk04IDE2SDZWMThIOFYxNlpNOSAxNkgxNlYxOEg5VjE2WiIvPgogIDwvZz4KPC9zdmc+Cg==);
  --jp-icon-paste: url(data:image/svg+xml;base64,PHN2ZyBoZWlnaHQ9IjI0IiB2aWV3Qm94PSIwIDAgMjQgMjQiIHdpZHRoPSIyNCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICAgIDxnIGNsYXNzPSJqcC1pY29uMyIgZmlsbD0iIzYxNjE2MSI+CiAgICAgICAgPHBhdGggZD0iTTE5IDJoLTQuMThDMTQuNC44NCAxMy4zIDAgMTIgMGMtMS4zIDAtMi40Ljg0LTIuODIgMkg1Yy0xLjEgMC0yIC45LTIgMnYxNmMwIDEuMS45IDIgMiAyaDE0YzEuMSAwIDItLjkgMi0yVjRjMC0xLjEtLjktMi0yLTJ6bS03IDBjLjU1IDAgMSAuNDUgMSAxcy0uNDUgMS0xIDEtMS0uNDUtMS0xIC40NS0xIDEtMXptNyAxOEg1VjRoMnYzaDEwVjRoMnYxNnoiLz4KICAgIDwvZz4KPC9zdmc+Cg==);
  --jp-icon-pdf: url(data:image/svg+xml;base64,PHN2ZwogICB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyMiAyMiIgd2lkdGg9IjE2Ij4KICAgIDxwYXRoIHRyYW5zZm9ybT0icm90YXRlKDQ1KSIgY2xhc3M9ImpwLWljb24tc2VsZWN0YWJsZSIgZmlsbD0iI0ZGMkEyQSIKICAgICAgIGQ9Im0gMjIuMzQ0MzY5LC0zLjAxNjM2NDIgaCA1LjYzODYwNCB2IDEuNTc5MjQzMyBoIC0zLjU0OTIyNyB2IDEuNTA4NjkyOTkgaCAzLjMzNzU3NiBWIDEuNjUwODE1NCBoIC0zLjMzNzU3NiB2IDMuNDM1MjYxMyBoIC0yLjA4OTM3NyB6IG0gLTcuMTM2NDQ0LDEuNTc5MjQzMyB2IDQuOTQzOTU0MyBoIDAuNzQ4OTIgcSAxLjI4MDc2MSwwIDEuOTUzNzAzLC0wLjYzNDk1MzUgMC42NzgzNjksLTAuNjM0OTUzNSAwLjY3ODM2OSwtMS44NDUxNjQxIDAsLTEuMjA0NzgzNTUgLTAuNjcyOTQyLC0xLjgzNDMxMDExIC0wLjY3Mjk0MiwtMC42Mjk1MjY1OSAtMS45NTkxMywtMC42Mjk1MjY1OSB6IG0gLTIuMDg5Mzc3LC0xLjU3OTI0MzMgaCAyLjIwMzM0MyBxIDEuODQ1MTY0LDAgMi43NDYwMzksMC4yNjU5MjA3IDAuOTA2MzAxLDAuMjYwNDkzNyAxLjU1MjEwOCwwLjg5MDAyMDMgMC41Njk4MywwLjU0ODEyMjMgMC44NDY2MDUsMS4yNjQ0ODAwNiAwLjI3Njc3NCwwLjcxNjM1NzgxIDAuMjc2Nzc0LDEuNjIyNjU4OTQgMCwwLjkxNzE1NTEgLTAuMjc2Nzc0LDEuNjM4OTM5OSAtMC4yNzY3NzUsMC43MTYzNTc4IC0wLjg0NjYwNSwxLjI2NDQ4IC0wLjY1MTIzNCwwLjYyOTUyNjYgLTEuNTYyOTYyLDAuODk1NDQ3MyAtMC45MTE3MjgsMC4yNjA0OTM3IC0yLjczNTE4NSwwLjI2MDQ5MzcgaCAtMi4yMDMzNDMgeiBtIC04LjE0NTg1NjUsMCBoIDMuNDY3ODIzIHEgMS41NDY2ODE2LDAgMi4zNzE1Nzg1LDAuNjg5MjIzIDAuODMwMzI0LDAuNjgzNzk2MSAwLjgzMDMyNCwxLjk1MzcwMzE0IDAsMS4yNzUzMzM5NyAtMC44MzAzMjQsMS45NjQ1NTcwNiBRIDkuOTg3MTk2MSwyLjI3NDkxNSA4LjQ0MDUxNDUsMi4yNzQ5MTUgSCA3LjA2MjA2ODQgViA1LjA4NjA3NjcgSCA0Ljk3MjY5MTUgWiBtIDIuMDg5Mzc2OSwxLjUxNDExOTkgdiAyLjI2MzAzOTQzIGggMS4xNTU5NDEgcSAwLjYwNzgxODgsMCAwLjkzODg2MjksLTAuMjkzMDU1NDcgMC4zMzEwNDQxLC0wLjI5ODQ4MjQxIDAuMzMxMDQ0MSwtMC44NDExNzc3MiAwLC0wLjU0MjY5NTMxIC0wLjMzMTA0NDEsLTAuODM1NzUwNzQgLTAuMzMxMDQ0MSwtMC4yOTMwNTU1IC0wLjkzODg2MjksLTAuMjkzMDU1NSB6IgovPgo8L3N2Zz4K);
  --jp-icon-python: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDIyIDIyIj4KICA8ZyBjbGFzcz0ianAtaWNvbi1icmFuZDAganAtaWNvbi1zZWxlY3RhYmxlIiBmaWxsPSIjMEQ0N0ExIj4KICAgIDxwYXRoIGQ9Ik0xMS4xIDYuOVY1LjhINi45YzAtLjUgMC0xLjMuMi0xLjYuNC0uNy44LTEuMSAxLjctMS40IDEuNy0uMyAyLjUtLjMgMy45LS4xIDEgLjEgMS45LjkgMS45IDEuOXY0LjJjMCAuNS0uOSAxLjYtMiAxLjZIOC44Yy0xLjUgMC0yLjQgMS40LTIuNCAyLjh2Mi4ySDQuN0MzLjUgMTUuMSAzIDE0IDMgMTMuMVY5Yy0uMS0xIC42LTIgMS44LTIgMS41LS4xIDYuMy0uMSA2LjMtLjF6Ii8+CiAgICA8cGF0aCBkPSJNMTAuOSAxNS4xdjEuMWg0LjJjMCAuNSAwIDEuMy0uMiAxLjYtLjQuNy0uOCAxLjEtMS43IDEuNC0xLjcuMy0yLjUuMy0zLjkuMS0xLS4xLTEuOS0uOS0xLjktMS45di00LjJjMC0uNS45LTEuNiAyLTEuNmgzLjhjMS41IDAgMi40LTEuNCAyLjQtMi44VjYuNmgxLjdDMTguNSA2LjkgMTkgOCAxOSA4LjlWMTNjMCAxLS43IDIuMS0xLjkgMi4xaC02LjJ6Ii8+CiAgPC9nPgo8L3N2Zz4K);
  --jp-icon-r-kernel: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDIyIDIyIj4KICA8cGF0aCBjbGFzcz0ianAtaWNvbi1jb250cmFzdDMganAtaWNvbi1zZWxlY3RhYmxlIiBmaWxsPSIjMjE5NkYzIiBkPSJNNC40IDIuNWMxLjItLjEgMi45LS4zIDQuOS0uMyAyLjUgMCA0LjEuNCA1LjIgMS4zIDEgLjcgMS41IDEuOSAxLjUgMy41IDAgMi0xLjQgMy41LTIuOSA0LjEgMS4yLjQgMS43IDEuNiAyLjIgMyAuNiAxLjkgMSAzLjkgMS4zIDQuNmgtMy44Yy0uMy0uNC0uOC0xLjctMS4yLTMuN3MtMS4yLTIuNi0yLjYtMi42aC0uOXY2LjRINC40VjIuNXptMy43IDYuOWgxLjRjMS45IDAgMi45LS45IDIuOS0yLjNzLTEtMi4zLTIuOC0yLjNjLS43IDAtMS4zIDAtMS42LjJ2NC41aC4xdi0uMXoiLz4KPC9zdmc+Cg==);
  --jp-icon-react: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMTUwIDE1MCA1NDEuOSAyOTUuMyI+CiAgPGcgY2xhc3M9ImpwLWljb24tYnJhbmQyIGpwLWljb24tc2VsZWN0YWJsZSIgZmlsbD0iIzYxREFGQiI+CiAgICA8cGF0aCBkPSJNNjY2LjMgMjk2LjVjMC0zMi41LTQwLjctNjMuMy0xMDMuMS04Mi40IDE0LjQtNjMuNiA4LTExNC4yLTIwLjItMTMwLjQtNi41LTMuOC0xNC4xLTUuNi0yMi40LTUuNnYyMi4zYzQuNiAwIDguMy45IDExLjQgMi42IDEzLjYgNy44IDE5LjUgMzcuNSAxNC45IDc1LjctMS4xIDkuNC0yLjkgMTkuMy01LjEgMjkuNC0xOS42LTQuOC00MS04LjUtNjMuNS0xMC45LTEzLjUtMTguNS0yNy41LTM1LjMtNDEuNi01MCAzMi42LTMwLjMgNjMuMi00Ni45IDg0LTQ2LjlWNzhjLTI3LjUgMC02My41IDE5LjYtOTkuOSA1My42LTM2LjQtMzMuOC03Mi40LTUzLjItOTkuOS01My4ydjIyLjNjMjAuNyAwIDUxLjQgMTYuNSA4NCA0Ni42LTE0IDE0LjctMjggMzEuNC00MS4zIDQ5LjktMjIuNiAyLjQtNDQgNi4xLTYzLjYgMTEtMi4zLTEwLTQtMTkuNy01LjItMjktNC43LTM4LjIgMS4xLTY3LjkgMTQuNi03NS44IDMtMS44IDYuOS0yLjYgMTEuNS0yLjZWNzguNWMtOC40IDAtMTYgMS44LTIyLjYgNS42LTI4LjEgMTYuMi0zNC40IDY2LjctMTkuOSAxMzAuMS02Mi4yIDE5LjItMTAyLjcgNDkuOS0xMDIuNyA4Mi4zIDAgMzIuNSA0MC43IDYzLjMgMTAzLjEgODIuNC0xNC40IDYzLjYtOCAxMTQuMiAyMC4yIDEzMC40IDYuNSAzLjggMTQuMSA1LjYgMjIuNSA1LjYgMjcuNSAwIDYzLjUtMTkuNiA5OS45LTUzLjYgMzYuNCAzMy44IDcyLjQgNTMuMiA5OS45IDUzLjIgOC40IDAgMTYtMS44IDIyLjYtNS42IDI4LjEtMTYuMiAzNC40LTY2LjcgMTkuOS0xMzAuMSA2Mi0xOS4xIDEwMi41LTQ5LjkgMTAyLjUtODIuM3ptLTEzMC4yLTY2LjdjLTMuNyAxMi45LTguMyAyNi4yLTEzLjUgMzkuNS00LjEtOC04LjQtMTYtMTMuMS0yNC00LjYtOC05LjUtMTUuOC0xNC40LTIzLjQgMTQuMiAyLjEgMjcuOSA0LjcgNDEgNy45em0tNDUuOCAxMDYuNWMtNy44IDEzLjUtMTUuOCAyNi4zLTI0LjEgMzguMi0xNC45IDEuMy0zMCAyLTQ1LjIgMi0xNS4xIDAtMzAuMi0uNy00NS0xLjktOC4zLTExLjktMTYuNC0yNC42LTI0LjItMzgtNy42LTEzLjEtMTQuNS0yNi40LTIwLjgtMzkuOCA2LjItMTMuNCAxMy4yLTI2LjggMjAuNy0zOS45IDcuOC0xMy41IDE1LjgtMjYuMyAyNC4xLTM4LjIgMTQuOS0xLjMgMzAtMiA0NS4yLTIgMTUuMSAwIDMwLjIuNyA0NSAxLjkgOC4zIDExLjkgMTYuNCAyNC42IDI0LjIgMzggNy42IDEzLjEgMTQuNSAyNi40IDIwLjggMzkuOC02LjMgMTMuNC0xMy4yIDI2LjgtMjAuNyAzOS45em0zMi4zLTEzYzUuNCAxMy40IDEwIDI2LjggMTMuOCAzOS44LTEzLjEgMy4yLTI2LjkgNS45LTQxLjIgOCA0LjktNy43IDkuOC0xNS42IDE0LjQtMjMuNyA0LjYtOCA4LjktMTYuMSAxMy0yNC4xek00MjEuMiA0MzBjLTkuMy05LjYtMTguNi0yMC4zLTI3LjgtMzIgOSAuNCAxOC4yLjcgMjcuNS43IDkuNCAwIDE4LjctLjIgMjcuOC0uNy05IDExLjctMTguMyAyMi40LTI3LjUgMzJ6bS03NC40LTU4LjljLTE0LjItMi4xLTI3LjktNC43LTQxLTcuOSAzLjctMTIuOSA4LjMtMjYuMiAxMy41LTM5LjUgNC4xIDggOC40IDE2IDEzLjEgMjQgNC43IDggOS41IDE1LjggMTQuNCAyMy40ek00MjAuNyAxNjNjOS4zIDkuNiAxOC42IDIwLjMgMjcuOCAzMi05LS40LTE4LjItLjctMjcuNS0uNy05LjQgMC0xOC43LjItMjcuOC43IDktMTEuNyAxOC4zLTIyLjQgMjcuNS0zMnptLTc0IDU4LjljLTQuOSA3LjctOS44IDE1LjYtMTQuNCAyMy43LTQuNiA4LTguOSAxNi0xMyAyNC01LjQtMTMuNC0xMC0yNi44LTEzLjgtMzkuOCAxMy4xLTMuMSAyNi45LTUuOCA0MS4yLTcuOXptLTkwLjUgMTI1LjJjLTM1LjQtMTUuMS01OC4zLTM0LjktNTguMy01MC42IDAtMTUuNyAyMi45LTM1LjYgNTguMy01MC42IDguNi0zLjcgMTgtNyAyNy43LTEwLjEgNS43IDE5LjYgMTMuMiA0MCAyMi41IDYwLjktOS4yIDIwLjgtMTYuNiA0MS4xLTIyLjIgNjAuNi05LjktMy4xLTE5LjMtNi41LTI4LTEwLjJ6TTMxMCA0OTBjLTEzLjYtNy44LTE5LjUtMzcuNS0xNC45LTc1LjcgMS4xLTkuNCAyLjktMTkuMyA1LjEtMjkuNCAxOS42IDQuOCA0MSA4LjUgNjMuNSAxMC45IDEzLjUgMTguNSAyNy41IDM1LjMgNDEuNiA1MC0zMi42IDMwLjMtNjMuMiA0Ni45LTg0IDQ2LjktNC41LS4xLTguMy0xLTExLjMtMi43em0yMzcuMi03Ni4yYzQuNyAzOC4yLTEuMSA2Ny45LTE0LjYgNzUuOC0zIDEuOC02LjkgMi42LTExLjUgMi42LTIwLjcgMC01MS40LTE2LjUtODQtNDYuNiAxNC0xNC43IDI4LTMxLjQgNDEuMy00OS45IDIyLjYtMi40IDQ0LTYuMSA2My42LTExIDIuMyAxMC4xIDQuMSAxOS44IDUuMiAyOS4xem0zOC41LTY2LjdjLTguNiAzLjctMTggNy0yNy43IDEwLjEtNS43LTE5LjYtMTMuMi00MC0yMi41LTYwLjkgOS4yLTIwLjggMTYuNi00MS4xIDIyLjItNjAuNiA5LjkgMy4xIDE5LjMgNi41IDI4LjEgMTAuMiAzNS40IDE1LjEgNTguMyAzNC45IDU4LjMgNTAuNi0uMSAxNS43LTIzIDM1LjYtNTguNCA1MC42ek0zMjAuOCA3OC40eiIvPgogICAgPGNpcmNsZSBjeD0iNDIwLjkiIGN5PSIyOTYuNSIgcj0iNDUuNyIvPgogIDwvZz4KPC9zdmc+Cg==);
  --jp-icon-redo: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIGhlaWdodD0iMjQiIHZpZXdCb3g9IjAgMCAyNCAyNCIgd2lkdGg9IjE2Ij4KICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiM2MTYxNjEiPgogICAgICA8cGF0aCBkPSJNMCAwaDI0djI0SDB6IiBmaWxsPSJub25lIi8+PHBhdGggZD0iTTE4LjQgMTAuNkMxNi41NSA4Ljk5IDE0LjE1IDggMTEuNSA4Yy00LjY1IDAtOC41OCAzLjAzLTkuOTYgNy4yMkwzLjkgMTZjMS4wNS0zLjE5IDQuMDUtNS41IDcuNi01LjUgMS45NSAwIDMuNzMuNzIgNS4xMiAxLjg4TDEzIDE2aDlWN2wtMy42IDMuNnoiLz4KICA8L2c+Cjwvc3ZnPgo=);
  --jp-icon-refresh: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDE4IDE4Ij4KICAgIDxnIGNsYXNzPSJqcC1pY29uMyIgZmlsbD0iIzYxNjE2MSI+CiAgICAgICAgPHBhdGggZD0iTTkgMTMuNWMtMi40OSAwLTQuNS0yLjAxLTQuNS00LjVTNi41MSA0LjUgOSA0LjVjMS4yNCAwIDIuMzYuNTIgMy4xNyAxLjMzTDEwIDhoNVYzbC0xLjc2IDEuNzZDMTIuMTUgMy42OCAxMC42NiAzIDkgMyA1LjY5IDMgMy4wMSA1LjY5IDMuMDEgOVM1LjY5IDE1IDkgMTVjMi45NyAwIDUuNDMtMi4xNiA1LjktNWgtMS41MmMtLjQ2IDItMi4yNCAzLjUtNC4zOCAzLjV6Ii8+CiAgICA8L2c+Cjwvc3ZnPgo=);
  --jp-icon-regex: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDIwIDIwIj4KICA8ZyBjbGFzcz0ianAtaWNvbjIiIGZpbGw9IiM0MTQxNDEiPgogICAgPHJlY3QgeD0iMiIgeT0iMiIgd2lkdGg9IjE2IiBoZWlnaHQ9IjE2Ii8+CiAgPC9nPgoKICA8ZyBjbGFzcz0ianAtaWNvbi1hY2NlbnQyIiBmaWxsPSIjRkZGIj4KICAgIDxjaXJjbGUgY2xhc3M9InN0MiIgY3g9IjUuNSIgY3k9IjE0LjUiIHI9IjEuNSIvPgogICAgPHJlY3QgeD0iMTIiIHk9IjQiIGNsYXNzPSJzdDIiIHdpZHRoPSIxIiBoZWlnaHQ9IjgiLz4KICAgIDxyZWN0IHg9IjguNSIgeT0iNy41IiB0cmFuc2Zvcm09Im1hdHJpeCgwLjg2NiAtMC41IDAuNSAwLjg2NiAtMi4zMjU1IDcuMzIxOSkiIGNsYXNzPSJzdDIiIHdpZHRoPSI4IiBoZWlnaHQ9IjEiLz4KICAgIDxyZWN0IHg9IjEyIiB5PSI0IiB0cmFuc2Zvcm09Im1hdHJpeCgwLjUgLTAuODY2IDAuODY2IDAuNSAtMC42Nzc5IDE0LjgyNTIpIiBjbGFzcz0ic3QyIiB3aWR0aD0iMSIgaGVpZ2h0PSI4Ii8+CiAgPC9nPgo8L3N2Zz4K);
  --jp-icon-run: url(data:image/svg+xml;base64,PHN2ZyBoZWlnaHQ9IjI0IiB2aWV3Qm94PSIwIDAgMjQgMjQiIHdpZHRoPSIyNCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICAgIDxnIGNsYXNzPSJqcC1pY29uMyIgZmlsbD0iIzYxNjE2MSI+CiAgICAgICAgPHBhdGggZD0iTTggNXYxNGwxMS03eiIvPgogICAgPC9nPgo8L3N2Zz4K);
  --jp-icon-running: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDUxMiA1MTIiPgogIDxnIGNsYXNzPSJqcC1pY29uMyIgZmlsbD0iIzYxNjE2MSI+CiAgICA8cGF0aCBkPSJNMjU2IDhDMTE5IDggOCAxMTkgOCAyNTZzMTExIDI0OCAyNDggMjQ4IDI0OC0xMTEgMjQ4LTI0OFMzOTMgOCAyNTYgOHptOTYgMzI4YzAgOC44LTcuMiAxNi0xNiAxNkgxNzZjLTguOCAwLTE2LTcuMi0xNi0xNlYxNzZjMC04LjggNy4yLTE2IDE2LTE2aDE2MGM4LjggMCAxNiA3LjIgMTYgMTZ2MTYweiIvPgogIDwvZz4KPC9zdmc+Cg==);
  --jp-icon-save: url(data:image/svg+xml;base64,PHN2ZyBoZWlnaHQ9IjI0IiB2aWV3Qm94PSIwIDAgMjQgMjQiIHdpZHRoPSIyNCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICAgIDxnIGNsYXNzPSJqcC1pY29uMyIgZmlsbD0iIzYxNjE2MSI+CiAgICAgICAgPHBhdGggZD0iTTE3IDNINWMtMS4xMSAwLTIgLjktMiAydjE0YzAgMS4xLjg5IDIgMiAyaDE0YzEuMSAwIDItLjkgMi0yVjdsLTQtNHptLTUgMTZjLTEuNjYgMC0zLTEuMzQtMy0zczEuMzQtMyAzLTMgMyAxLjM0IDMgMy0xLjM0IDMtMyAzem0zLTEwSDVWNWgxMHY0eiIvPgogICAgPC9nPgo8L3N2Zz4K);
  --jp-icon-search: url(data:image/svg+xml;base64,PHN2ZyB2aWV3Qm94PSIwIDAgMTggMTgiIHdpZHRoPSIxNiIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiM2MTYxNjEiPgogICAgPHBhdGggZD0iTTEyLjEsMTAuOWgtMC43bC0wLjItMC4yYzAuOC0wLjksMS4zLTIuMiwxLjMtMy41YzAtMy0yLjQtNS40LTUuNC01LjRTMS44LDQuMiwxLjgsNy4xczIuNCw1LjQsNS40LDUuNCBjMS4zLDAsMi41LTAuNSwzLjUtMS4zbDAuMiwwLjJ2MC43bDQuMSw0LjFsMS4yLTEuMkwxMi4xLDEwLjl6IE03LjEsMTAuOWMtMi4xLDAtMy43LTEuNy0zLjctMy43czEuNy0zLjcsMy43LTMuN3MzLjcsMS43LDMuNywzLjcgUzkuMiwxMC45LDcuMSwxMC45eiIvPgogIDwvZz4KPC9zdmc+Cg==);
  --jp-icon-settings: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDI0IDI0Ij4KICA8cGF0aCBjbGFzcz0ianAtaWNvbjMganAtaWNvbi1zZWxlY3RhYmxlIiBmaWxsPSIjNjE2MTYxIiBkPSJNMTkuNDMgMTIuOThjLjA0LS4zMi4wNy0uNjQuMDctLjk4cy0uMDMtLjY2LS4wNy0uOThsMi4xMS0xLjY1Yy4xOS0uMTUuMjQtLjQyLjEyLS42NGwtMi0zLjQ2Yy0uMTItLjIyLS4zOS0uMy0uNjEtLjIybC0yLjQ5IDFjLS41Mi0uNC0xLjA4LS43My0xLjY5LS45OGwtLjM4LTIuNjVBLjQ4OC40ODggMCAwMDE0IDJoLTRjLS4yNSAwLS40Ni4xOC0uNDkuNDJsLS4zOCAyLjY1Yy0uNjEuMjUtMS4xNy41OS0xLjY5Ljk4bC0yLjQ5LTFjLS4yMy0uMDktLjQ5IDAtLjYxLjIybC0yIDMuNDZjLS4xMy4yMi0uMDcuNDkuMTIuNjRsMi4xMSAxLjY1Yy0uMDQuMzItLjA3LjY1LS4wNy45OHMuMDMuNjYuMDcuOThsLTIuMTEgMS42NWMtLjE5LjE1LS4yNC40Mi0uMTIuNjRsMiAzLjQ2Yy4xMi4yMi4zOS4zLjYxLjIybDIuNDktMWMuNTIuNCAxLjA4LjczIDEuNjkuOThsLjM4IDIuNjVjLjAzLjI0LjI0LjQyLjQ5LjQyaDRjLjI1IDAgLjQ2LS4xOC40OS0uNDJsLjM4LTIuNjVjLjYxLS4yNSAxLjE3LS41OSAxLjY5LS45OGwyLjQ5IDFjLjIzLjA5LjQ5IDAgLjYxLS4yMmwyLTMuNDZjLjEyLS4yMi4wNy0uNDktLjEyLS42NGwtMi4xMS0xLjY1ek0xMiAxNS41Yy0xLjkzIDAtMy41LTEuNTctMy41LTMuNXMxLjU3LTMuNSAzLjUtMy41IDMuNSAxLjU3IDMuNSAzLjUtMS41NyAzLjUtMy41IDMuNXoiLz4KPC9zdmc+Cg==);
  --jp-icon-spreadsheet: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDIyIDIyIj4KICA8cGF0aCBjbGFzcz0ianAtaWNvbi1jb250cmFzdDEganAtaWNvbi1zZWxlY3RhYmxlIiBmaWxsPSIjNENBRjUwIiBkPSJNMi4yIDIuMnYxNy42aDE3LjZWMi4ySDIuMnptMTUuNCA3LjdoLTUuNVY0LjRoNS41djUuNXpNOS45IDQuNHY1LjVINC40VjQuNGg1LjV6bS01LjUgNy43aDUuNXY1LjVINC40di01LjV6bTcuNyA1LjV2LTUuNWg1LjV2NS41aC01LjV6Ii8+Cjwvc3ZnPgo=);
  --jp-icon-stop: url(data:image/svg+xml;base64,PHN2ZyBoZWlnaHQ9IjI0IiB2aWV3Qm94PSIwIDAgMjQgMjQiIHdpZHRoPSIyNCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICAgIDxnIGNsYXNzPSJqcC1pY29uMyIgZmlsbD0iIzYxNjE2MSI+CiAgICAgICAgPHBhdGggZD0iTTAgMGgyNHYyNEgweiIgZmlsbD0ibm9uZSIvPgogICAgICAgIDxwYXRoIGQ9Ik02IDZoMTJ2MTJINnoiLz4KICAgIDwvZz4KPC9zdmc+Cg==);
  --jp-icon-tab: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDI0IDI0Ij4KICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiM2MTYxNjEiPgogICAgPHBhdGggZD0iTTIxIDNIM2MtMS4xIDAtMiAuOS0yIDJ2MTRjMCAxLjEuOSAyIDIgMmgxOGMxLjEgMCAyLS45IDItMlY1YzAtMS4xLS45LTItMi0yem0wIDE2SDNWNWgxMHY0aDh2MTB6Ii8+CiAgPC9nPgo8L3N2Zz4K);
  --jp-icon-table-rows: url(data:image/svg+xml;base64,PHN2ZyBoZWlnaHQ9IjI0IiB2aWV3Qm94PSIwIDAgMjQgMjQiIHdpZHRoPSIyNCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICAgIDxnIGNsYXNzPSJqcC1pY29uMyIgZmlsbD0iIzYxNjE2MSI+CiAgICAgICAgPHBhdGggZD0iTTAgMGgyNHYyNEgweiIgZmlsbD0ibm9uZSIvPgogICAgICAgIDxwYXRoIGQ9Ik0yMSw4SDNWNGgxOFY4eiBNMjEsMTBIM3Y0aDE4VjEweiBNMjEsMTZIM3Y0aDE4VjE2eiIvPgogICAgPC9nPgo8L3N2Zz4=);
  --jp-icon-tag: url(data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMjgiIGhlaWdodD0iMjgiIHZpZXdCb3g9IjAgMCA0MyAyOCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KCTxnIGNsYXNzPSJqcC1pY29uMyIgZmlsbD0iIzYxNjE2MSI+CgkJPHBhdGggZD0iTTI4LjgzMzIgMTIuMzM0TDMyLjk5OTggMTYuNTAwN0wzNy4xNjY1IDEyLjMzNEgyOC44MzMyWiIvPgoJCTxwYXRoIGQ9Ik0xNi4yMDk1IDIxLjYxMDRDMTUuNjg3MyAyMi4xMjk5IDE0Ljg0NDMgMjIuMTI5OSAxNC4zMjQ4IDIxLjYxMDRMNi45ODI5IDE0LjcyNDVDNi41NzI0IDE0LjMzOTQgNi4wODMxMyAxMy42MDk4IDYuMDQ3ODYgMTMuMDQ4MkM1Ljk1MzQ3IDExLjUyODggNi4wMjAwMiA4LjYxOTQ0IDYuMDY2MjEgNy4wNzY5NUM2LjA4MjgxIDYuNTE0NzcgNi41NTU0OCA2LjA0MzQ3IDcuMTE4MDQgNi4wMzA1NUM5LjA4ODYzIDUuOTg0NzMgMTMuMjYzOCA1LjkzNTc5IDEzLjY1MTggNi4zMjQyNUwyMS43MzY5IDEzLjYzOUMyMi4yNTYgMTQuMTU4NSAyMS43ODUxIDE1LjQ3MjQgMjEuMjYyIDE1Ljk5NDZMMTYuMjA5NSAyMS42MTA0Wk05Ljc3NTg1IDguMjY1QzkuMzM1NTEgNy44MjU2NiA4LjYyMzUxIDcuODI1NjYgOC4xODI4IDguMjY1QzcuNzQzNDYgOC43MDU3MSA3Ljc0MzQ2IDkuNDE3MzMgOC4xODI4IDkuODU2NjdDOC42MjM4MiAxMC4yOTY0IDkuMzM1ODIgMTAuMjk2NCA5Ljc3NTg1IDkuODU2NjdDMTAuMjE1NiA5LjQxNzMzIDEwLjIxNTYgOC43MDUzMyA5Ljc3NTg1IDguMjY1WiIvPgoJPC9nPgo8L3N2Zz4K);
  --jp-icon-terminal: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDI0IDI0IiA+CiAgICA8cmVjdCBjbGFzcz0ianAtaWNvbjIganAtaWNvbi1zZWxlY3RhYmxlIiB3aWR0aD0iMjAiIGhlaWdodD0iMjAiIHRyYW5zZm9ybT0idHJhbnNsYXRlKDIgMikiIGZpbGw9IiMzMzMzMzMiLz4KICAgIDxwYXRoIGNsYXNzPSJqcC1pY29uLWFjY2VudDIganAtaWNvbi1zZWxlY3RhYmxlLWludmVyc2UiIGQ9Ik01LjA1NjY0IDguNzYxNzJDNS4wNTY2NCA4LjU5NzY2IDUuMDMxMjUgOC40NTMxMiA0Ljk4MDQ3IDguMzI4MTJDNC45MzM1OSA4LjE5OTIyIDQuODU1NDcgOC4wODIwMyA0Ljc0NjA5IDcuOTc2NTZDNC42NDA2MiA3Ljg3MTA5IDQuNSA3Ljc3NTM5IDQuMzI0MjIgNy42ODk0NUM0LjE1MjM0IDcuNTk5NjEgMy45NDMzNiA3LjUxMTcyIDMuNjk3MjcgNy40MjU3OEMzLjMwMjczIDcuMjg1MTYgMi45NDMzNiA3LjEzNjcyIDIuNjE5MTQgNi45ODA0N0MyLjI5NDkyIDYuODI0MjIgMi4wMTc1OCA2LjY0MjU4IDEuNzg3MTEgNi40MzU1NUMxLjU2MDU1IDYuMjI4NTIgMS4zODQ3NyA1Ljk4ODI4IDEuMjU5NzcgNS43MTQ4NEMxLjEzNDc3IDUuNDM3NSAxLjA3MjI3IDUuMTA5MzggMS4wNzIyNyA0LjczMDQ3QzEuMDcyMjcgNC4zOTg0NCAxLjEyODkxIDQuMDk1NyAxLjI0MjE5IDMuODIyMjdDMS4zNTU0NyAzLjU0NDkyIDEuNTE1NjIgMy4zMDQ2OSAxLjcyMjY2IDMuMTAxNTZDMS45Mjk2OSAyLjg5ODQ0IDIuMTc5NjkgMi43MzQzNyAyLjQ3MjY2IDIuNjA5MzhDMi43NjU2MiAyLjQ4NDM4IDMuMDkxOCAyLjQwNDMgMy40NTExNyAyLjM2OTE0VjEuMTA5MzhINC4zODg2N1YyLjM4MDg2QzQuNzQwMjMgMi40Mjc3MyA1LjA1NjY0IDIuNTIzNDQgNS4zMzc4OSAyLjY2Nzk3QzUuNjE5MTQgMi44MTI1IDUuODU3NDIgMy4wMDE5NSA2LjA1MjczIDMuMjM2MzNDNi4yNTE5NSAzLjQ2NjggNi40MDQzIDMuNzQwMjMgNi41MDk3NyA0LjA1NjY0QzYuNjE5MTQgNC4zNjkxNCA2LjY3MzgzIDQuNzIwNyA2LjY3MzgzIDUuMTExMzNINS4wNDQ5MkM1LjA0NDkyIDQuNjM4NjcgNC45Mzc1IDQuMjgxMjUgNC43MjI2NiA0LjAzOTA2QzQuNTA3ODEgMy43OTI5NyA0LjIxNjggMy42Njk5MiAzLjg0OTYxIDMuNjY5OTJDMy42NTAzOSAzLjY2OTkyIDMuNDc2NTYgMy42OTcyNyAzLjMyODEyIDMuNzUxOTVDMy4xODM1OSAzLjgwMjczIDMuMDY0NDUgMy44NzY5NSAyLjk3MDcgMy45NzQ2MUMyLjg3Njk1IDQuMDY4MzYgMi44MDY2NCA0LjE3OTY5IDIuNzU5NzcgNC4zMDg1OUMyLjcxNjggNC40Mzc1IDIuNjk1MzEgNC41NzgxMiAyLjY5NTMxIDQuNzMwNDdDMi42OTUzMSA0Ljg4MjgxIDIuNzE2OCA1LjAxOTUzIDIuNzU5NzcgNS4xNDA2MkMyLjgwNjY0IDUuMjU3ODEgMi44ODI4MSA1LjM2NzE5IDIuOTg4MjggNS40Njg3NUMzLjA5NzY2IDUuNTcwMzEgMy4yNDAyMyA1LjY2Nzk3IDMuNDE2MDIgNS43NjE3MkMzLjU5MTggNS44NTE1NiAzLjgxMDU1IDUuOTQzMzYgNC4wNzIyNyA2LjAzNzExQzQuNDY2OCA2LjE4NTU1IDQuODI0MjIgNi4zMzk4NCA1LjE0NDUzIDYuNUM1LjQ2NDg0IDYuNjU2MjUgNS43MzgyOCA2LjgzOTg0IDUuOTY0ODQgNy4wNTA3OEM2LjE5NTMxIDcuMjU3ODEgNi4zNzEwOSA3LjUgNi40OTIxOSA3Ljc3NzM0QzYuNjE3MTkgOC4wNTA3OCA2LjY3OTY5IDguMzc1IDYuNjc5NjkgOC43NUM2LjY3OTY5IDkuMDkzNzUgNi42MjMwNSA5LjQwNDMgNi41MDk3NyA5LjY4MTY0QzYuMzk2NDggOS45NTUwOCA2LjIzNDM4IDEwLjE5MTQgNi4wMjM0NCAxMC4zOTA2QzUuODEyNSAxMC41ODk4IDUuNTU4NTkgMTAuNzUgNS4yNjE3MiAxMC44NzExQzQuOTY0ODQgMTAuOTg4MyA0LjYzMjgxIDExLjA2NDUgNC4yNjU2MiAxMS4wOTk2VjEyLjI0OEgzLjMzMzk4VjExLjA5OTZDMy4wMDE5NSAxMS4wNjg0IDIuNjc5NjkgMTAuOTk2MSAyLjM2NzE5IDEwLjg4MjhDMi4wNTQ2OSAxMC43NjU2IDEuNzc3MzQgMTAuNTk3NyAxLjUzNTE2IDEwLjM3ODlDMS4yOTY4OCAxMC4xNjAyIDEuMTA1NDcgOS44ODQ3NyAwLjk2MDkzOCA5LjU1MjczQzAuODE2NDA2IDkuMjE2OCAwLjc0NDE0MSA4LjgxNDQ1IDAuNzQ0MTQxIDguMzQ1N0gyLjM3ODkxQzIuMzc4OTEgOC42MjY5NSAyLjQxOTkyIDguODYzMjggMi41MDE5NSA5LjA1NDY5QzIuNTgzOTggOS4yNDIxOSAyLjY4OTQ1IDkuMzkyNTggMi44MTgzNiA5LjUwNTg2QzIuOTUxMTcgOS42MTUyMyAzLjEwMTU2IDkuNjkzMzYgMy4yNjk1MyA5Ljc0MDIzQzMuNDM3NSA5Ljc4NzExIDMuNjA5MzggOS44MTA1NSAzLjc4NTE2IDkuODEwNTVDNC4yMDMxMiA5LjgxMDU1IDQuNTE5NTMgOS43MTI4OSA0LjczNDM4IDkuNTE3NThDNC45NDkyMiA5LjMyMjI3IDUuMDU2NjQgOS4wNzAzMSA1LjA1NjY0IDguNzYxNzJaTTEzLjQxOCAxMi4yNzE1SDguMDc0MjJWMTFIMTMuNDE4VjEyLjI3MTVaIiB0cmFuc2Zvcm09InRyYW5zbGF0ZSgzLjk1MjY0IDYpIiBmaWxsPSJ3aGl0ZSIvPgo8L3N2Zz4K);
  --jp-icon-text-editor: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDI0IDI0Ij4KICA8cGF0aCBjbGFzcz0ianAtaWNvbjMganAtaWNvbi1zZWxlY3RhYmxlIiBmaWxsPSIjNjE2MTYxIiBkPSJNMTUgMTVIM3YyaDEydi0yem0wLThIM3YyaDEyVjd6TTMgMTNoMTh2LTJIM3Yyem0wIDhoMTh2LTJIM3Yyek0zIDN2MmgxOFYzSDN6Ii8+Cjwvc3ZnPgo=);
  --jp-icon-toc: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIyNCIgaGVpZ2h0PSIyNCIgdmlld0JveD0iMCAwIDI0IDI0Ij4KICA8ZyBjbGFzcz0ianAtaWNvbjMganAtaWNvbi1zZWxlY3RhYmxlIiBmaWxsPSIjNjE2MTYxIj4KICAgIDxwYXRoIGQ9Ik03LDVIMjFWN0g3VjVNNywxM1YxMUgyMVYxM0g3TTQsNC41QTEuNSwxLjUgMCAwLDEgNS41LDZBMS41LDEuNSAwIDAsMSA0LDcuNUExLjUsMS41IDAgMCwxIDIuNSw2QTEuNSwxLjUgMCAwLDEgNCw0LjVNNCwxMC41QTEuNSwxLjUgMCAwLDEgNS41LDEyQTEuNSwxLjUgMCAwLDEgNCwxMy41QTEuNSwxLjUgMCAwLDEgMi41LDEyQTEuNSwxLjUgMCAwLDEgNCwxMC41TTcsMTlWMTdIMjFWMTlIN000LDE2LjVBMS41LDEuNSAwIDAsMSA1LjUsMThBMS41LDEuNSAwIDAsMSA0LDE5LjVBMS41LDEuNSAwIDAsMSAyLjUsMThBMS41LDEuNSAwIDAsMSA0LDE2LjVaIiAvPgogIDwvZz4KPC9zdmc+Cg==);
  --jp-icon-tree-view: url(data:image/svg+xml;base64,PHN2ZyBoZWlnaHQ9IjI0IiB2aWV3Qm94PSIwIDAgMjQgMjQiIHdpZHRoPSIyNCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICAgIDxnIGNsYXNzPSJqcC1pY29uMyIgZmlsbD0iIzYxNjE2MSI+CiAgICAgICAgPHBhdGggZD0iTTAgMGgyNHYyNEgweiIgZmlsbD0ibm9uZSIvPgogICAgICAgIDxwYXRoIGQ9Ik0yMiAxMVYzaC03djNIOVYzSDJ2OGg3VjhoMnYxMGg0djNoN3YtOGgtN3YzaC0yVjhoMnYzeiIvPgogICAgPC9nPgo8L3N2Zz4=);
  --jp-icon-trusted: url(data:image/svg+xml;base64,PHN2ZyBmaWxsPSJub25lIiB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDI0IDI1Ij4KICAgIDxwYXRoIGNsYXNzPSJqcC1pY29uMiIgc3Ryb2tlPSIjMzMzMzMzIiBzdHJva2Utd2lkdGg9IjIiIHRyYW5zZm9ybT0idHJhbnNsYXRlKDIgMykiIGQ9Ik0xLjg2MDk0IDExLjQ0MDlDMC44MjY0NDggOC43NzAyNyAwLjg2Mzc3OSA2LjA1NzY0IDEuMjQ5MDcgNC4xOTkzMkMyLjQ4MjA2IDMuOTMzNDcgNC4wODA2OCAzLjQwMzQ3IDUuNjAxMDIgMi44NDQ5QzcuMjM1NDkgMi4yNDQ0IDguODU2NjYgMS41ODE1IDkuOTg3NiAxLjA5NTM5QzExLjA1OTcgMS41ODM0MSAxMi42MDk0IDIuMjQ0NCAxNC4yMTggMi44NDMzOUMxNS43NTAzIDMuNDEzOTQgMTcuMzk5NSAzLjk1MjU4IDE4Ljc1MzkgNC4yMTM4NUMxOS4xMzY0IDYuMDcxNzcgMTkuMTcwOSA4Ljc3NzIyIDE4LjEzOSAxMS40NDA5QzE3LjAzMDMgMTQuMzAzMiAxNC42NjY4IDE3LjE4NDQgOS45OTk5OSAxOC45MzU0QzUuMzMzMiAxNy4xODQ0IDIuOTY5NjggMTQuMzAzMiAxLjg2MDk0IDExLjQ0MDlaIi8+CiAgICA8cGF0aCBjbGFzcz0ianAtaWNvbjIiIGZpbGw9IiMzMzMzMzMiIHN0cm9rZT0iIzMzMzMzMyIgdHJhbnNmb3JtPSJ0cmFuc2xhdGUoOCA5Ljg2NzE5KSIgZD0iTTIuODYwMTUgNC44NjUzNUwwLjcyNjU0OSAyLjk5OTU5TDAgMy42MzA0NUwyLjg2MDE1IDYuMTMxNTdMOCAwLjYzMDg3Mkw3LjI3ODU3IDBMMi44NjAxNSA0Ljg2NTM1WiIvPgo8L3N2Zz4K);
  --jp-icon-undo: url(data:image/svg+xml;base64,PHN2ZyB2aWV3Qm94PSIwIDAgMjQgMjQiIHdpZHRoPSIxNiIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICA8ZyBjbGFzcz0ianAtaWNvbjMiIGZpbGw9IiM2MTYxNjEiPgogICAgPHBhdGggZD0iTTEyLjUgOGMtMi42NSAwLTUuMDUuOTktNi45IDIuNkwyIDd2OWg5bC0zLjYyLTMuNjJjMS4zOS0xLjE2IDMuMTYtMS44OCA1LjEyLTEuODggMy41NCAwIDYuNTUgMi4zMSA3LjYgNS41bDIuMzctLjc4QzIxLjA4IDExLjAzIDE3LjE1IDggMTIuNSA4eiIvPgogIDwvZz4KPC9zdmc+Cg==);
  --jp-icon-vega: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDIyIDIyIj4KICA8ZyBjbGFzcz0ianAtaWNvbjEganAtaWNvbi1zZWxlY3RhYmxlIiBmaWxsPSIjMjEyMTIxIj4KICAgIDxwYXRoIGQ9Ik0xMC42IDUuNGwyLjItMy4ySDIuMnY3LjNsNC02LjZ6Ii8+CiAgICA8cGF0aCBkPSJNMTUuOCAyLjJsLTQuNCA2LjZMNyA2LjNsLTQuOCA4djUuNWgxNy42VjIuMmgtNHptLTcgMTUuNEg1LjV2LTQuNGgzLjN2NC40em00LjQgMEg5LjhWOS44aDMuNHY3Ljh6bTQuNCAwaC0zLjRWNi41aDMuNHYxMS4xeiIvPgogIDwvZz4KPC9zdmc+Cg==);
  --jp-icon-yaml: url(data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgdmlld0JveD0iMCAwIDIyIDIyIj4KICA8ZyBjbGFzcz0ianAtaWNvbi1jb250cmFzdDIganAtaWNvbi1zZWxlY3RhYmxlIiBmaWxsPSIjRDgxQjYwIj4KICAgIDxwYXRoIGQ9Ik03LjIgMTguNnYtNS40TDMgNS42aDMuM2wxLjQgMy4xYy4zLjkuNiAxLjYgMSAyLjUuMy0uOC42LTEuNiAxLTIuNWwxLjQtMy4xaDMuNGwtNC40IDcuNnY1LjVsLTIuOS0uMXoiLz4KICAgIDxjaXJjbGUgY2xhc3M9InN0MCIgY3g9IjE3LjYiIGN5PSIxNi41IiByPSIyLjEiLz4KICAgIDxjaXJjbGUgY2xhc3M9InN0MCIgY3g9IjE3LjYiIGN5PSIxMSIgcj0iMi4xIi8+CiAgPC9nPgo8L3N2Zz4K);
}

/* Icon CSS class declarations */

.jp-AddIcon {
  background-image: var(--jp-icon-add);
}
.jp-BugIcon {
  background-image: var(--jp-icon-bug);
}
.jp-BuildIcon {
  background-image: var(--jp-icon-build);
}
.jp-CaretDownEmptyIcon {
  background-image: var(--jp-icon-caret-down-empty);
}
.jp-CaretDownEmptyThinIcon {
  background-image: var(--jp-icon-caret-down-empty-thin);
}
.jp-CaretDownIcon {
  background-image: var(--jp-icon-caret-down);
}
.jp-CaretLeftIcon {
  background-image: var(--jp-icon-caret-left);
}
.jp-CaretRightIcon {
  background-image: var(--jp-icon-caret-right);
}
.jp-CaretUpEmptyThinIcon {
  background-image: var(--jp-icon-caret-up-empty-thin);
}
.jp-CaretUpIcon {
  background-image: var(--jp-icon-caret-up);
}
.jp-CaseSensitiveIcon {
  background-image: var(--jp-icon-case-sensitive);
}
.jp-CheckIcon {
  background-image: var(--jp-icon-check);
}
.jp-CircleEmptyIcon {
  background-image: var(--jp-icon-circle-empty);
}
.jp-CircleIcon {
  background-image: var(--jp-icon-circle);
}
.jp-ClearIcon {
  background-image: var(--jp-icon-clear);
}
.jp-CloseIcon {
  background-image: var(--jp-icon-close);
}
.jp-CodeIcon {
  background-image: var(--jp-icon-code);
}
.jp-ConsoleIcon {
  background-image: var(--jp-icon-console);
}
.jp-CopyIcon {
  background-image: var(--jp-icon-copy);
}
.jp-CopyrightIcon {
  background-image: var(--jp-icon-copyright);
}
.jp-CutIcon {
  background-image: var(--jp-icon-cut);
}
.jp-DownloadIcon {
  background-image: var(--jp-icon-download);
}
.jp-EditIcon {
  background-image: var(--jp-icon-edit);
}
.jp-EllipsesIcon {
  background-image: var(--jp-icon-ellipses);
}
.jp-ExtensionIcon {
  background-image: var(--jp-icon-extension);
}
.jp-FastForwardIcon {
  background-image: var(--jp-icon-fast-forward);
}
.jp-FileIcon {
  background-image: var(--jp-icon-file);
}
.jp-FileUploadIcon {
  background-image: var(--jp-icon-file-upload);
}
.jp-FilterListIcon {
  background-image: var(--jp-icon-filter-list);
}
.jp-FolderIcon {
  background-image: var(--jp-icon-folder);
}
.jp-Html5Icon {
  background-image: var(--jp-icon-html5);
}
.jp-ImageIcon {
  background-image: var(--jp-icon-image);
}
.jp-InspectorIcon {
  background-image: var(--jp-icon-inspector);
}
.jp-JsonIcon {
  background-image: var(--jp-icon-json);
}
.jp-JuliaIcon {
  background-image: var(--jp-icon-julia);
}
.jp-JupyterFaviconIcon {
  background-image: var(--jp-icon-jupyter-favicon);
}
.jp-JupyterIcon {
  background-image: var(--jp-icon-jupyter);
}
.jp-JupyterlabWordmarkIcon {
  background-image: var(--jp-icon-jupyterlab-wordmark);
}
.jp-KernelIcon {
  background-image: var(--jp-icon-kernel);
}
.jp-KeyboardIcon {
  background-image: var(--jp-icon-keyboard);
}
.jp-LauncherIcon {
  background-image: var(--jp-icon-launcher);
}
.jp-LineFormIcon {
  background-image: var(--jp-icon-line-form);
}
.jp-LinkIcon {
  background-image: var(--jp-icon-link);
}
.jp-ListIcon {
  background-image: var(--jp-icon-list);
}
.jp-ListingsInfoIcon {
  background-image: var(--jp-icon-listings-info);
}
.jp-MarkdownIcon {
  background-image: var(--jp-icon-markdown);
}
.jp-NewFolderIcon {
  background-image: var(--jp-icon-new-folder);
}
.jp-NotTrustedIcon {
  background-image: var(--jp-icon-not-trusted);
}
.jp-NotebookIcon {
  background-image: var(--jp-icon-notebook);
}
.jp-NumberingIcon {
  background-image: var(--jp-icon-numbering);
}
.jp-OfflineBoltIcon {
  background-image: var(--jp-icon-offline-bolt);
}
.jp-PaletteIcon {
  background-image: var(--jp-icon-palette);
}
.jp-PasteIcon {
  background-image: var(--jp-icon-paste);
}
.jp-PdfIcon {
  background-image: var(--jp-icon-pdf);
}
.jp-PythonIcon {
  background-image: var(--jp-icon-python);
}
.jp-RKernelIcon {
  background-image: var(--jp-icon-r-kernel);
}
.jp-ReactIcon {
  background-image: var(--jp-icon-react);
}
.jp-RedoIcon {
  background-image: var(--jp-icon-redo);
}
.jp-RefreshIcon {
  background-image: var(--jp-icon-refresh);
}
.jp-RegexIcon {
  background-image: var(--jp-icon-regex);
}
.jp-RunIcon {
  background-image: var(--jp-icon-run);
}
.jp-RunningIcon {
  background-image: var(--jp-icon-running);
}
.jp-SaveIcon {
  background-image: var(--jp-icon-save);
}
.jp-SearchIcon {
  background-image: var(--jp-icon-search);
}
.jp-SettingsIcon {
  background-image: var(--jp-icon-settings);
}
.jp-SpreadsheetIcon {
  background-image: var(--jp-icon-spreadsheet);
}
.jp-StopIcon {
  background-image: var(--jp-icon-stop);
}
.jp-TabIcon {
  background-image: var(--jp-icon-tab);
}
.jp-TableRowsIcon {
  background-image: var(--jp-icon-table-rows);
}
.jp-TagIcon {
  background-image: var(--jp-icon-tag);
}
.jp-TerminalIcon {
  background-image: var(--jp-icon-terminal);
}
.jp-TextEditorIcon {
  background-image: var(--jp-icon-text-editor);
}
.jp-TocIcon {
  background-image: var(--jp-icon-toc);
}
.jp-TreeViewIcon {
  background-image: var(--jp-icon-tree-view);
}
.jp-TrustedIcon {
  background-image: var(--jp-icon-trusted);
}
.jp-UndoIcon {
  background-image: var(--jp-icon-undo);
}
.jp-VegaIcon {
  background-image: var(--jp-icon-vega);
}
.jp-YamlIcon {
  background-image: var(--jp-icon-yaml);
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

/**
 * (DEPRECATED) Support for consuming icons as CSS background images
 */

.jp-Icon,
.jp-MaterialIcon {
  background-position: center;
  background-repeat: no-repeat;
  background-size: 16px;
  min-width: 16px;
  min-height: 16px;
}

.jp-Icon-cover {
  background-position: center;
  background-repeat: no-repeat;
  background-size: cover;
}

/**
 * (DEPRECATED) Support for specific CSS icon sizes
 */

.jp-Icon-16 {
  background-size: 16px;
  min-width: 16px;
  min-height: 16px;
}

.jp-Icon-18 {
  background-size: 18px;
  min-width: 18px;
  min-height: 18px;
}

.jp-Icon-20 {
  background-size: 20px;
  min-width: 20px;
  min-height: 20px;
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

/**
 * Support for icons as inline SVG HTMLElements
 */

/* recolor the primary elements of an icon */
.jp-icon0[fill] {
  fill: var(--jp-inverse-layout-color0);
}
.jp-icon1[fill] {
  fill: var(--jp-inverse-layout-color1);
}
.jp-icon2[fill] {
  fill: var(--jp-inverse-layout-color2);
}
.jp-icon3[fill] {
  fill: var(--jp-inverse-layout-color3);
}
.jp-icon4[fill] {
  fill: var(--jp-inverse-layout-color4);
}

.jp-icon0[stroke] {
  stroke: var(--jp-inverse-layout-color0);
}
.jp-icon1[stroke] {
  stroke: var(--jp-inverse-layout-color1);
}
.jp-icon2[stroke] {
  stroke: var(--jp-inverse-layout-color2);
}
.jp-icon3[stroke] {
  stroke: var(--jp-inverse-layout-color3);
}
.jp-icon4[stroke] {
  stroke: var(--jp-inverse-layout-color4);
}
/* recolor the accent elements of an icon */
.jp-icon-accent0[fill] {
  fill: var(--jp-layout-color0);
}
.jp-icon-accent1[fill] {
  fill: var(--jp-layout-color1);
}
.jp-icon-accent2[fill] {
  fill: var(--jp-layout-color2);
}
.jp-icon-accent3[fill] {
  fill: var(--jp-layout-color3);
}
.jp-icon-accent4[fill] {
  fill: var(--jp-layout-color4);
}

.jp-icon-accent0[stroke] {
  stroke: var(--jp-layout-color0);
}
.jp-icon-accent1[stroke] {
  stroke: var(--jp-layout-color1);
}
.jp-icon-accent2[stroke] {
  stroke: var(--jp-layout-color2);
}
.jp-icon-accent3[stroke] {
  stroke: var(--jp-layout-color3);
}
.jp-icon-accent4[stroke] {
  stroke: var(--jp-layout-color4);
}
/* set the color of an icon to transparent */
.jp-icon-none[fill] {
  fill: none;
}

.jp-icon-none[stroke] {
  stroke: none;
}
/* brand icon colors. Same for light and dark */
.jp-icon-brand0[fill] {
  fill: var(--jp-brand-color0);
}
.jp-icon-brand1[fill] {
  fill: var(--jp-brand-color1);
}
.jp-icon-brand2[fill] {
  fill: var(--jp-brand-color2);
}
.jp-icon-brand3[fill] {
  fill: var(--jp-brand-color3);
}
.jp-icon-brand4[fill] {
  fill: var(--jp-brand-color4);
}

.jp-icon-brand0[stroke] {
  stroke: var(--jp-brand-color0);
}
.jp-icon-brand1[stroke] {
  stroke: var(--jp-brand-color1);
}
.jp-icon-brand2[stroke] {
  stroke: var(--jp-brand-color2);
}
.jp-icon-brand3[stroke] {
  stroke: var(--jp-brand-color3);
}
.jp-icon-brand4[stroke] {
  stroke: var(--jp-brand-color4);
}
/* warn icon colors. Same for light and dark */
.jp-icon-warn0[fill] {
  fill: var(--jp-warn-color0);
}
.jp-icon-warn1[fill] {
  fill: var(--jp-warn-color1);
}
.jp-icon-warn2[fill] {
  fill: var(--jp-warn-color2);
}
.jp-icon-warn3[fill] {
  fill: var(--jp-warn-color3);
}

.jp-icon-warn0[stroke] {
  stroke: var(--jp-warn-color0);
}
.jp-icon-warn1[stroke] {
  stroke: var(--jp-warn-color1);
}
.jp-icon-warn2[stroke] {
  stroke: var(--jp-warn-color2);
}
.jp-icon-warn3[stroke] {
  stroke: var(--jp-warn-color3);
}
/* icon colors that contrast well with each other and most backgrounds */
.jp-icon-contrast0[fill] {
  fill: var(--jp-icon-contrast-color0);
}
.jp-icon-contrast1[fill] {
  fill: var(--jp-icon-contrast-color1);
}
.jp-icon-contrast2[fill] {
  fill: var(--jp-icon-contrast-color2);
}
.jp-icon-contrast3[fill] {
  fill: var(--jp-icon-contrast-color3);
}

.jp-icon-contrast0[stroke] {
  stroke: var(--jp-icon-contrast-color0);
}
.jp-icon-contrast1[stroke] {
  stroke: var(--jp-icon-contrast-color1);
}
.jp-icon-contrast2[stroke] {
  stroke: var(--jp-icon-contrast-color2);
}
.jp-icon-contrast3[stroke] {
  stroke: var(--jp-icon-contrast-color3);
}

/* CSS for icons in selected items in the settings editor */
#setting-editor .jp-PluginList .jp-mod-selected .jp-icon-selectable[fill] {
  fill: #fff;
}
#setting-editor
  .jp-PluginList
  .jp-mod-selected
  .jp-icon-selectable-inverse[fill] {
  fill: var(--jp-brand-color1);
}

/* CSS for icons in selected filebrowser listing items */
.jp-DirListing-item.jp-mod-selected .jp-icon-selectable[fill] {
  fill: #fff;
}
.jp-DirListing-item.jp-mod-selected .jp-icon-selectable-inverse[fill] {
  fill: var(--jp-brand-color1);
}

/* CSS for icons in selected tabs in the sidebar tab manager */
#tab-manager .lm-TabBar-tab.jp-mod-active .jp-icon-selectable[fill] {
  fill: #fff;
}

#tab-manager .lm-TabBar-tab.jp-mod-active .jp-icon-selectable-inverse[fill] {
  fill: var(--jp-brand-color1);
}
#tab-manager
  .lm-TabBar-tab.jp-mod-active
  .jp-icon-hover
  :hover
  .jp-icon-selectable[fill] {
  fill: var(--jp-brand-color1);
}

#tab-manager
  .lm-TabBar-tab.jp-mod-active
  .jp-icon-hover
  :hover
  .jp-icon-selectable-inverse[fill] {
  fill: #fff;
}

/**
 * TODO: come up with non css-hack solution for showing the busy icon on top
 *  of the close icon
 * CSS for complex behavior of close icon of tabs in the sidebar tab manager
 */
#tab-manager
  .lm-TabBar-tab.jp-mod-dirty
  > .lm-TabBar-tabCloseIcon
  > :not(:hover)
  > .jp-icon3[fill] {
  fill: none;
}
#tab-manager
  .lm-TabBar-tab.jp-mod-dirty
  > .lm-TabBar-tabCloseIcon
  > :not(:hover)
  > .jp-icon-busy[fill] {
  fill: var(--jp-inverse-layout-color3);
}

#tab-manager
  .lm-TabBar-tab.jp-mod-dirty.jp-mod-active
  > .lm-TabBar-tabCloseIcon
  > :not(:hover)
  > .jp-icon-busy[fill] {
  fill: #fff;
}

/**
* TODO: come up with non css-hack solution for showing the busy icon on top
*  of the close icon
* CSS for complex behavior of close icon of tabs in the main area tabbar
*/
.lm-DockPanel-tabBar
  .lm-TabBar-tab.lm-mod-closable.jp-mod-dirty
  > .lm-TabBar-tabCloseIcon
  > :not(:hover)
  > .jp-icon3[fill] {
  fill: none;
}
.lm-DockPanel-tabBar
  .lm-TabBar-tab.lm-mod-closable.jp-mod-dirty
  > .lm-TabBar-tabCloseIcon
  > :not(:hover)
  > .jp-icon-busy[fill] {
  fill: var(--jp-inverse-layout-color3);
}

/* CSS for icons in status bar */
#jp-main-statusbar .jp-mod-selected .jp-icon-selectable[fill] {
  fill: #fff;
}

#jp-main-statusbar .jp-mod-selected .jp-icon-selectable-inverse[fill] {
  fill: var(--jp-brand-color1);
}
/* special handling for splash icon CSS. While the theme CSS reloads during
   splash, the splash icon can loose theming. To prevent that, we set a
   default for its color variable */
:root {
  --jp-warn-color0: var(--md-orange-700);
}

/* not sure what to do with this one, used in filebrowser listing */
.jp-DragIcon {
  margin-right: 4px;
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

/**
 * Support for alt colors for icons as inline SVG HTMLElements
 */

/* alt recolor the primary elements of an icon */
.jp-icon-alt .jp-icon0[fill] {
  fill: var(--jp-layout-color0);
}
.jp-icon-alt .jp-icon1[fill] {
  fill: var(--jp-layout-color1);
}
.jp-icon-alt .jp-icon2[fill] {
  fill: var(--jp-layout-color2);
}
.jp-icon-alt .jp-icon3[fill] {
  fill: var(--jp-layout-color3);
}
.jp-icon-alt .jp-icon4[fill] {
  fill: var(--jp-layout-color4);
}

.jp-icon-alt .jp-icon0[stroke] {
  stroke: var(--jp-layout-color0);
}
.jp-icon-alt .jp-icon1[stroke] {
  stroke: var(--jp-layout-color1);
}
.jp-icon-alt .jp-icon2[stroke] {
  stroke: var(--jp-layout-color2);
}
.jp-icon-alt .jp-icon3[stroke] {
  stroke: var(--jp-layout-color3);
}
.jp-icon-alt .jp-icon4[stroke] {
  stroke: var(--jp-layout-color4);
}

/* alt recolor the accent elements of an icon */
.jp-icon-alt .jp-icon-accent0[fill] {
  fill: var(--jp-inverse-layout-color0);
}
.jp-icon-alt .jp-icon-accent1[fill] {
  fill: var(--jp-inverse-layout-color1);
}
.jp-icon-alt .jp-icon-accent2[fill] {
  fill: var(--jp-inverse-layout-color2);
}
.jp-icon-alt .jp-icon-accent3[fill] {
  fill: var(--jp-inverse-layout-color3);
}
.jp-icon-alt .jp-icon-accent4[fill] {
  fill: var(--jp-inverse-layout-color4);
}

.jp-icon-alt .jp-icon-accent0[stroke] {
  stroke: var(--jp-inverse-layout-color0);
}
.jp-icon-alt .jp-icon-accent1[stroke] {
  stroke: var(--jp-inverse-layout-color1);
}
.jp-icon-alt .jp-icon-accent2[stroke] {
  stroke: var(--jp-inverse-layout-color2);
}
.jp-icon-alt .jp-icon-accent3[stroke] {
  stroke: var(--jp-inverse-layout-color3);
}
.jp-icon-alt .jp-icon-accent4[stroke] {
  stroke: var(--jp-inverse-layout-color4);
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

.jp-icon-hoverShow:not(:hover) svg {
  display: none !important;
}

/**
 * Support for hover colors for icons as inline SVG HTMLElements
 */

/**
 * regular colors
 */

/* recolor the primary elements of an icon */
.jp-icon-hover :hover .jp-icon0-hover[fill] {
  fill: var(--jp-inverse-layout-color0);
}
.jp-icon-hover :hover .jp-icon1-hover[fill] {
  fill: var(--jp-inverse-layout-color1);
}
.jp-icon-hover :hover .jp-icon2-hover[fill] {
  fill: var(--jp-inverse-layout-color2);
}
.jp-icon-hover :hover .jp-icon3-hover[fill] {
  fill: var(--jp-inverse-layout-color3);
}
.jp-icon-hover :hover .jp-icon4-hover[fill] {
  fill: var(--jp-inverse-layout-color4);
}

.jp-icon-hover :hover .jp-icon0-hover[stroke] {
  stroke: var(--jp-inverse-layout-color0);
}
.jp-icon-hover :hover .jp-icon1-hover[stroke] {
  stroke: var(--jp-inverse-layout-color1);
}
.jp-icon-hover :hover .jp-icon2-hover[stroke] {
  stroke: var(--jp-inverse-layout-color2);
}
.jp-icon-hover :hover .jp-icon3-hover[stroke] {
  stroke: var(--jp-inverse-layout-color3);
}
.jp-icon-hover :hover .jp-icon4-hover[stroke] {
  stroke: var(--jp-inverse-layout-color4);
}

/* recolor the accent elements of an icon */
.jp-icon-hover :hover .jp-icon-accent0-hover[fill] {
  fill: var(--jp-layout-color0);
}
.jp-icon-hover :hover .jp-icon-accent1-hover[fill] {
  fill: var(--jp-layout-color1);
}
.jp-icon-hover :hover .jp-icon-accent2-hover[fill] {
  fill: var(--jp-layout-color2);
}
.jp-icon-hover :hover .jp-icon-accent3-hover[fill] {
  fill: var(--jp-layout-color3);
}
.jp-icon-hover :hover .jp-icon-accent4-hover[fill] {
  fill: var(--jp-layout-color4);
}

.jp-icon-hover :hover .jp-icon-accent0-hover[stroke] {
  stroke: var(--jp-layout-color0);
}
.jp-icon-hover :hover .jp-icon-accent1-hover[stroke] {
  stroke: var(--jp-layout-color1);
}
.jp-icon-hover :hover .jp-icon-accent2-hover[stroke] {
  stroke: var(--jp-layout-color2);
}
.jp-icon-hover :hover .jp-icon-accent3-hover[stroke] {
  stroke: var(--jp-layout-color3);
}
.jp-icon-hover :hover .jp-icon-accent4-hover[stroke] {
  stroke: var(--jp-layout-color4);
}

/* set the color of an icon to transparent */
.jp-icon-hover :hover .jp-icon-none-hover[fill] {
  fill: none;
}

.jp-icon-hover :hover .jp-icon-none-hover[stroke] {
  stroke: none;
}

/**
 * inverse colors
 */

/* inverse recolor the primary elements of an icon */
.jp-icon-hover.jp-icon-alt :hover .jp-icon0-hover[fill] {
  fill: var(--jp-layout-color0);
}
.jp-icon-hover.jp-icon-alt :hover .jp-icon1-hover[fill] {
  fill: var(--jp-layout-color1);
}
.jp-icon-hover.jp-icon-alt :hover .jp-icon2-hover[fill] {
  fill: var(--jp-layout-color2);
}
.jp-icon-hover.jp-icon-alt :hover .jp-icon3-hover[fill] {
  fill: var(--jp-layout-color3);
}
.jp-icon-hover.jp-icon-alt :hover .jp-icon4-hover[fill] {
  fill: var(--jp-layout-color4);
}

.jp-icon-hover.jp-icon-alt :hover .jp-icon0-hover[stroke] {
  stroke: var(--jp-layout-color0);
}
.jp-icon-hover.jp-icon-alt :hover .jp-icon1-hover[stroke] {
  stroke: var(--jp-layout-color1);
}
.jp-icon-hover.jp-icon-alt :hover .jp-icon2-hover[stroke] {
  stroke: var(--jp-layout-color2);
}
.jp-icon-hover.jp-icon-alt :hover .jp-icon3-hover[stroke] {
  stroke: var(--jp-layout-color3);
}
.jp-icon-hover.jp-icon-alt :hover .jp-icon4-hover[stroke] {
  stroke: var(--jp-layout-color4);
}

/* inverse recolor the accent elements of an icon */
.jp-icon-hover.jp-icon-alt :hover .jp-icon-accent0-hover[fill] {
  fill: var(--jp-inverse-layout-color0);
}
.jp-icon-hover.jp-icon-alt :hover .jp-icon-accent1-hover[fill] {
  fill: var(--jp-inverse-layout-color1);
}
.jp-icon-hover.jp-icon-alt :hover .jp-icon-accent2-hover[fill] {
  fill: var(--jp-inverse-layout-color2);
}
.jp-icon-hover.jp-icon-alt :hover .jp-icon-accent3-hover[fill] {
  fill: var(--jp-inverse-layout-color3);
}
.jp-icon-hover.jp-icon-alt :hover .jp-icon-accent4-hover[fill] {
  fill: var(--jp-inverse-layout-color4);
}

.jp-icon-hover.jp-icon-alt :hover .jp-icon-accent0-hover[stroke] {
  stroke: var(--jp-inverse-layout-color0);
}
.jp-icon-hover.jp-icon-alt :hover .jp-icon-accent1-hover[stroke] {
  stroke: var(--jp-inverse-layout-color1);
}
.jp-icon-hover.jp-icon-alt :hover .jp-icon-accent2-hover[stroke] {
  stroke: var(--jp-inverse-layout-color2);
}
.jp-icon-hover.jp-icon-alt :hover .jp-icon-accent3-hover[stroke] {
  stroke: var(--jp-inverse-layout-color3);
}
.jp-icon-hover.jp-icon-alt :hover .jp-icon-accent4-hover[stroke] {
  stroke: var(--jp-inverse-layout-color4);
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

.jp-switch {
  display: flex;
  align-items: center;
  padding-left: 4px;
  padding-right: 4px;
  font-size: var(--jp-ui-font-size1);
  background-color: transparent;
  color: var(--jp-ui-font-color1);
  border: none;
  height: 20px;
}

.jp-switch:hover {
  background-color: var(--jp-layout-color2);
}

.jp-switch-label {
  margin-right: 5px;
}

.jp-switch-track {
  cursor: pointer;
  background-color: var(--jp-border-color1);
  -webkit-transition: 0.4s;
  transition: 0.4s;
  border-radius: 34px;
  height: 16px;
  width: 35px;
  position: relative;
}

.jp-switch-track::before {
  content: '';
  position: absolute;
  height: 10px;
  width: 10px;
  margin: 3px;
  left: 0px;
  background-color: var(--jp-ui-inverse-font-color1);
  -webkit-transition: 0.4s;
  transition: 0.4s;
  border-radius: 50%;
}

.jp-switch[aria-checked='true'] .jp-switch-track {
  background-color: var(--jp-warn-color0);
}

.jp-switch[aria-checked='true'] .jp-switch-track::before {
  /* track width (35) - margins (3 + 3) - thumb width (10) */
  left: 19px;
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

/* Sibling imports */

/* Override Blueprint's _reset.scss styles */
html {
  box-sizing: unset;
}

*,
*::before,
*::after {
  box-sizing: unset;
}

body {
  color: unset;
  font-family: var(--jp-ui-font-family);
}

p {
  margin-top: unset;
  margin-bottom: unset;
}

small {
  font-size: unset;
}

strong {
  font-weight: unset;
}

/* Override Blueprint's _typography.scss styles */
a {
  text-decoration: unset;
  color: unset;
}
a:hover {
  text-decoration: unset;
  color: unset;
}

/* Override Blueprint's _accessibility.scss styles */
:focus {
  outline: unset;
  outline-offset: unset;
  -moz-outline-radius: unset;
}

/* Styles for ui-components */
.jp-Button {
  border-radius: var(--jp-border-radius);
  padding: 0px 12px;
  font-size: var(--jp-ui-font-size1);
}

/* Use our own theme for hover styles */
button.jp-Button.bp3-button.bp3-minimal:hover {
  background-color: var(--jp-layout-color2);
}
.jp-Button.minimal {
  color: unset !important;
}

.jp-Button.jp-ToolbarButtonComponent {
  text-transform: none;
}

.jp-InputGroup input {
  box-sizing: border-box;
  border-radius: 0;
  background-color: transparent;
  color: var(--jp-ui-font-color0);
  box-shadow: inset 0 0 0 var(--jp-border-width) var(--jp-input-border-color);
}

.jp-InputGroup input:focus {
  box-shadow: inset 0 0 0 var(--jp-border-width)
      var(--jp-input-active-box-shadow-color),
    inset 0 0 0 3px var(--jp-input-active-box-shadow-color);
}

.jp-InputGroup input::placeholder,
input::placeholder {
  color: var(--jp-ui-font-color3);
}

.jp-BPIcon {
  display: inline-block;
  vertical-align: middle;
  margin: auto;
}

/* Stop blueprint futzing with our icon fills */
.bp3-icon.jp-BPIcon > svg:not([fill]) {
  fill: var(--jp-inverse-layout-color3);
}

.jp-InputGroupAction {
  padding: 6px;
}

.jp-HTMLSelect.jp-DefaultStyle select {
  background-color: initial;
  border: none;
  border-radius: 0;
  box-shadow: none;
  color: var(--jp-ui-font-color0);
  display: block;
  font-size: var(--jp-ui-font-size1);
  height: 24px;
  line-height: 14px;
  padding: 0 25px 0 10px;
  text-align: left;
  -moz-appearance: none;
  -webkit-appearance: none;
}

/* Use our own theme for hover and option styles */
.jp-HTMLSelect.jp-DefaultStyle select:hover,
.jp-HTMLSelect.jp-DefaultStyle select > option {
  background-color: var(--jp-layout-color2);
  color: var(--jp-ui-font-color0);
}
select {
  box-sizing: border-box;
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

.jp-Collapse {
  display: flex;
  flex-direction: column;
  align-items: stretch;
  border-top: 1px solid var(--jp-border-color2);
  border-bottom: 1px solid var(--jp-border-color2);
}

.jp-Collapse-header {
  padding: 1px 12px;
  color: var(--jp-ui-font-color1);
  background-color: var(--jp-layout-color1);
  font-size: var(--jp-ui-font-size2);
}

.jp-Collapse-header:hover {
  background-color: var(--jp-layout-color2);
}

.jp-Collapse-contents {
  padding: 0px 12px 0px 12px;
  background-color: var(--jp-layout-color1);
  color: var(--jp-ui-font-color1);
  overflow: auto;
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

/*-----------------------------------------------------------------------------
| Variables
|----------------------------------------------------------------------------*/

:root {
  --jp-private-commandpalette-search-height: 28px;
}

/*-----------------------------------------------------------------------------
| Overall styles
|----------------------------------------------------------------------------*/

.lm-CommandPalette {
  padding-bottom: 0px;
  color: var(--jp-ui-font-color1);
  background: var(--jp-layout-color1);
  /* This is needed so that all font sizing of children done in ems is
   * relative to this base size */
  font-size: var(--jp-ui-font-size1);
}

/*-----------------------------------------------------------------------------
| Modal variant
|----------------------------------------------------------------------------*/

.jp-ModalCommandPalette {
  position: absolute;
  z-index: 10000;
  top: 38px;
  left: 30%;
  margin: 0;
  padding: 4px;
  width: 40%;
  box-shadow: var(--jp-elevation-z4);
  border-radius: 4px;
  background: var(--jp-layout-color0);
}

.jp-ModalCommandPalette .lm-CommandPalette {
  max-height: 40vh;
}

.jp-ModalCommandPalette .lm-CommandPalette .lm-close-icon::after {
  display: none;
}

.jp-ModalCommandPalette .lm-CommandPalette .lm-CommandPalette-header {
  display: none;
}

.jp-ModalCommandPalette .lm-CommandPalette .lm-CommandPalette-item {
  margin-left: 4px;
  margin-right: 4px;
}

.jp-ModalCommandPalette
  .lm-CommandPalette
  .lm-CommandPalette-item.lm-mod-disabled {
  display: none;
}

/*-----------------------------------------------------------------------------
| Search
|----------------------------------------------------------------------------*/

.lm-CommandPalette-search {
  padding: 4px;
  background-color: var(--jp-layout-color1);
  z-index: 2;
}

.lm-CommandPalette-wrapper {
  overflow: overlay;
  padding: 0px 9px;
  background-color: var(--jp-input-active-background);
  height: 30px;
  box-shadow: inset 0 0 0 var(--jp-border-width) var(--jp-input-border-color);
}

.lm-CommandPalette.lm-mod-focused .lm-CommandPalette-wrapper {
  box-shadow: inset 0 0 0 1px var(--jp-input-active-box-shadow-color),
    inset 0 0 0 3px var(--jp-input-active-box-shadow-color);
}

.jp-SearchIconGroup {
  color: white;
  background-color: var(--jp-brand-color1);
  position: absolute;
  top: 4px;
  right: 4px;
  padding: 5px 5px 1px 5px;
}

.jp-SearchIconGroup svg {
  height: 20px;
  width: 20px;
}

.jp-SearchIconGroup .jp-icon3[fill] {
  fill: var(--jp-layout-color0);
}

.lm-CommandPalette-input {
  background: transparent;
  width: calc(100% - 18px);
  float: left;
  border: none;
  outline: none;
  font-size: var(--jp-ui-font-size1);
  color: var(--jp-ui-font-color0);
  line-height: var(--jp-private-commandpalette-search-height);
}

.lm-CommandPalette-input::-webkit-input-placeholder,
.lm-CommandPalette-input::-moz-placeholder,
.lm-CommandPalette-input:-ms-input-placeholder {
  color: var(--jp-ui-font-color2);
  font-size: var(--jp-ui-font-size1);
}

/*-----------------------------------------------------------------------------
| Results
|----------------------------------------------------------------------------*/

.lm-CommandPalette-header:first-child {
  margin-top: 0px;
}

.lm-CommandPalette-header {
  border-bottom: solid var(--jp-border-width) var(--jp-border-color2);
  color: var(--jp-ui-font-color1);
  cursor: pointer;
  display: flex;
  font-size: var(--jp-ui-font-size0);
  font-weight: 600;
  letter-spacing: 1px;
  margin-top: 8px;
  padding: 8px 0 8px 12px;
  text-transform: uppercase;
}

.lm-CommandPalette-header.lm-mod-active {
  background: var(--jp-layout-color2);
}

.lm-CommandPalette-header > mark {
  background-color: transparent;
  font-weight: bold;
  color: var(--jp-ui-font-color1);
}

.lm-CommandPalette-item {
  padding: 4px 12px 4px 4px;
  color: var(--jp-ui-font-color1);
  font-size: var(--jp-ui-font-size1);
  font-weight: 400;
  display: flex;
}

.lm-CommandPalette-item.lm-mod-disabled {
  color: var(--jp-ui-font-color2);
}

.lm-CommandPalette-item.lm-mod-active {
  color: var(--jp-ui-inverse-font-color1);
  background: var(--jp-brand-color1);
}

.lm-CommandPalette-item.lm-mod-active .lm-CommandPalette-itemLabel > mark {
  color: var(--jp-ui-inverse-font-color0);
}

.lm-CommandPalette-item.lm-mod-active .jp-icon-selectable[fill] {
  fill: var(--jp-layout-color0);
}

.lm-CommandPalette-item.lm-mod-active .lm-CommandPalette-itemLabel > mark {
  color: var(--jp-ui-inverse-font-color0);
}

.lm-CommandPalette-item.lm-mod-active:hover:not(.lm-mod-disabled) {
  color: var(--jp-ui-inverse-font-color1);
  background: var(--jp-brand-color1);
}

.lm-CommandPalette-item:hover:not(.lm-mod-active):not(.lm-mod-disabled) {
  background: var(--jp-layout-color2);
}

.lm-CommandPalette-itemContent {
  overflow: hidden;
}

.lm-CommandPalette-itemLabel > mark {
  color: var(--jp-ui-font-color0);
  background-color: transparent;
  font-weight: bold;
}

.lm-CommandPalette-item.lm-mod-disabled mark {
  color: var(--jp-ui-font-color2);
}

.lm-CommandPalette-item .lm-CommandPalette-itemIcon {
  margin: 0 4px 0 0;
  position: relative;
  width: 16px;
  top: 2px;
  flex: 0 0 auto;
}

.lm-CommandPalette-item.lm-mod-disabled .lm-CommandPalette-itemIcon {
  opacity: 0.6;
}

.lm-CommandPalette-item .lm-CommandPalette-itemShortcut {
  flex: 0 0 auto;
}

.lm-CommandPalette-itemCaption {
  display: none;
}

.lm-CommandPalette-content {
  background-color: var(--jp-layout-color1);
}

.lm-CommandPalette-content:empty:after {
  content: 'No results';
  margin: auto;
  margin-top: 20px;
  width: 100px;
  display: block;
  font-size: var(--jp-ui-font-size2);
  font-family: var(--jp-ui-font-family);
  font-weight: lighter;
}

.lm-CommandPalette-emptyMessage {
  text-align: center;
  margin-top: 24px;
  line-height: 1.32;
  padding: 0px 8px;
  color: var(--jp-content-font-color3);
}

/*-----------------------------------------------------------------------------
| Copyright (c) 2014-2017, Jupyter Development Team.
|
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

.jp-Dialog {
  position: absolute;
  z-index: 10000;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  top: 0px;
  left: 0px;
  margin: 0;
  padding: 0;
  width: 100%;
  height: 100%;
  background: var(--jp-dialog-background);
}

.jp-Dialog-content {
  display: flex;
  flex-direction: column;
  margin-left: auto;
  margin-right: auto;
  background: var(--jp-layout-color1);
  padding: 24px;
  padding-bottom: 12px;
  min-width: 300px;
  min-height: 150px;
  max-width: 1000px;
  max-height: 500px;
  box-sizing: border-box;
  box-shadow: var(--jp-elevation-z20);
  word-wrap: break-word;
  border-radius: var(--jp-border-radius);
  /* This is needed so that all font sizing of children done in ems is
   * relative to this base size */
  font-size: var(--jp-ui-font-size1);
  color: var(--jp-ui-font-color1);
  resize: both;
}

.jp-Dialog-button {
  overflow: visible;
}

button.jp-Dialog-button:focus {
  outline: 1px solid var(--jp-brand-color1);
  outline-offset: 4px;
  -moz-outline-radius: 0px;
}

button.jp-Dialog-button:focus::-moz-focus-inner {
  border: 0;
}

button.jp-Dialog-close-button {
  padding: 0;
  height: 100%;
  min-width: unset;
  min-height: unset;
}

.jp-Dialog-header {
  display: flex;
  justify-content: space-between;
  flex: 0 0 auto;
  padding-bottom: 12px;
  font-size: var(--jp-ui-font-size3);
  font-weight: 400;
  color: var(--jp-ui-font-color0);
}

.jp-Dialog-body {
  display: flex;
  flex-direction: column;
  flex: 1 1 auto;
  font-size: var(--jp-ui-font-size1);
  background: var(--jp-layout-color1);
  overflow: auto;
}

.jp-Dialog-footer {
  display: flex;
  flex-direction: row;
  justify-content: flex-end;
  flex: 0 0 auto;
  margin-left: -12px;
  margin-right: -12px;
  padding: 12px;
}

.jp-Dialog-title {
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}

.jp-Dialog-body > .jp-select-wrapper {
  width: 100%;
}

.jp-Dialog-body > button {
  padding: 0px 16px;
}

.jp-Dialog-body > label {
  line-height: 1.4;
  color: var(--jp-ui-font-color0);
}

.jp-Dialog-button.jp-mod-styled:not(:last-child) {
  margin-right: 12px;
}

/*-----------------------------------------------------------------------------
| Copyright (c) 2014-2016, Jupyter Development Team.
|
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

.jp-HoverBox {
  position: fixed;
}

.jp-HoverBox.jp-mod-outofview {
  display: none;
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

.jp-IFrame {
  width: 100%;
  height: 100%;
}

.jp-IFrame > iframe {
  border: none;
}

/*
When drag events occur, `p-mod-override-cursor` is added to the body.
Because iframes steal all cursor events, the following two rules are necessary
to suppress pointer events while resize drags are occurring. There may be a
better solution to this problem.
*/
body.lm-mod-override-cursor .jp-IFrame {
  position: relative;
}

body.lm-mod-override-cursor .jp-IFrame:before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: transparent;
}

.jp-Input-Boolean-Dialog {
  flex-direction: row-reverse;
  align-items: end;
  width: 100%;
}

.jp-Input-Boolean-Dialog > label {
  flex: 1 1 auto;
}

/*-----------------------------------------------------------------------------
| Copyright (c) 2014-2016, Jupyter Development Team.
|
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

.jp-MainAreaWidget > :focus {
  outline: none;
}

/**
 * google-material-color v1.2.6
 * https://github.com/danlevan/google-material-color
 */
:root {
  --md-red-50: #ffebee;
  --md-red-100: #ffcdd2;
  --md-red-200: #ef9a9a;
  --md-red-300: #e57373;
  --md-red-400: #ef5350;
  --md-red-500: #f44336;
  --md-red-600: #e53935;
  --md-red-700: #d32f2f;
  --md-red-800: #c62828;
  --md-red-900: #b71c1c;
  --md-red-A100: #ff8a80;
  --md-red-A200: #ff5252;
  --md-red-A400: #ff1744;
  --md-red-A700: #d50000;

  --md-pink-50: #fce4ec;
  --md-pink-100: #f8bbd0;
  --md-pink-200: #f48fb1;
  --md-pink-300: #f06292;
  --md-pink-400: #ec407a;
  --md-pink-500: #e91e63;
  --md-pink-600: #d81b60;
  --md-pink-700: #c2185b;
  --md-pink-800: #ad1457;
  --md-pink-900: #880e4f;
  --md-pink-A100: #ff80ab;
  --md-pink-A200: #ff4081;
  --md-pink-A400: #f50057;
  --md-pink-A700: #c51162;

  --md-purple-50: #f3e5f5;
  --md-purple-100: #e1bee7;
  --md-purple-200: #ce93d8;
  --md-purple-300: #ba68c8;
  --md-purple-400: #ab47bc;
  --md-purple-500: #9c27b0;
  --md-purple-600: #8e24aa;
  --md-purple-700: #7b1fa2;
  --md-purple-800: #6a1b9a;
  --md-purple-900: #4a148c;
  --md-purple-A100: #ea80fc;
  --md-purple-A200: #e040fb;
  --md-purple-A400: #d500f9;
  --md-purple-A700: #aa00ff;

  --md-deep-purple-50: #ede7f6;
  --md-deep-purple-100: #d1c4e9;
  --md-deep-purple-200: #b39ddb;
  --md-deep-purple-300: #9575cd;
  --md-deep-purple-400: #7e57c2;
  --md-deep-purple-500: #673ab7;
  --md-deep-purple-600: #5e35b1;
  --md-deep-purple-700: #512da8;
  --md-deep-purple-800: #4527a0;
  --md-deep-purple-900: #311b92;
  --md-deep-purple-A100: #b388ff;
  --md-deep-purple-A200: #7c4dff;
  --md-deep-purple-A400: #651fff;
  --md-deep-purple-A700: #6200ea;

  --md-indigo-50: #e8eaf6;
  --md-indigo-100: #c5cae9;
  --md-indigo-200: #9fa8da;
  --md-indigo-300: #7986cb;
  --md-indigo-400: #5c6bc0;
  --md-indigo-500: #3f51b5;
  --md-indigo-600: #3949ab;
  --md-indigo-700: #303f9f;
  --md-indigo-800: #283593;
  --md-indigo-900: #1a237e;
  --md-indigo-A100: #8c9eff;
  --md-indigo-A200: #536dfe;
  --md-indigo-A400: #3d5afe;
  --md-indigo-A700: #304ffe;

  --md-blue-50: #e3f2fd;
  --md-blue-100: #bbdefb;
  --md-blue-200: #90caf9;
  --md-blue-300: #64b5f6;
  --md-blue-400: #42a5f5;
  --md-blue-500: #2196f3;
  --md-blue-600: #1e88e5;
  --md-blue-700: #1976d2;
  --md-blue-800: #1565c0;
  --md-blue-900: #0d47a1;
  --md-blue-A100: #82b1ff;
  --md-blue-A200: #448aff;
  --md-blue-A400: #2979ff;
  --md-blue-A700: #2962ff;

  --md-light-blue-50: #e1f5fe;
  --md-light-blue-100: #b3e5fc;
  --md-light-blue-200: #81d4fa;
  --md-light-blue-300: #4fc3f7;
  --md-light-blue-400: #29b6f6;
  --md-light-blue-500: #03a9f4;
  --md-light-blue-600: #039be5;
  --md-light-blue-700: #0288d1;
  --md-light-blue-800: #0277bd;
  --md-light-blue-900: #01579b;
  --md-light-blue-A100: #80d8ff;
  --md-light-blue-A200: #40c4ff;
  --md-light-blue-A400: #00b0ff;
  --md-light-blue-A700: #0091ea;

  --md-cyan-50: #e0f7fa;
  --md-cyan-100: #b2ebf2;
  --md-cyan-200: #80deea;
  --md-cyan-300: #4dd0e1;
  --md-cyan-400: #26c6da;
  --md-cyan-500: #00bcd4;
  --md-cyan-600: #00acc1;
  --md-cyan-700: #0097a7;
  --md-cyan-800: #00838f;
  --md-cyan-900: #006064;
  --md-cyan-A100: #84ffff;
  --md-cyan-A200: #18ffff;
  --md-cyan-A400: #00e5ff;
  --md-cyan-A700: #00b8d4;

  --md-teal-50: #e0f2f1;
  --md-teal-100: #b2dfdb;
  --md-teal-200: #80cbc4;
  --md-teal-300: #4db6ac;
  --md-teal-400: #26a69a;
  --md-teal-500: #009688;
  --md-teal-600: #00897b;
  --md-teal-700: #00796b;
  --md-teal-800: #00695c;
  --md-teal-900: #004d40;
  --md-teal-A100: #a7ffeb;
  --md-teal-A200: #64ffda;
  --md-teal-A400: #1de9b6;
  --md-teal-A700: #00bfa5;

  --md-green-50: #e8f5e9;
  --md-green-100: #c8e6c9;
  --md-green-200: #a5d6a7;
  --md-green-300: #81c784;
  --md-green-400: #66bb6a;
  --md-green-500: #4caf50;
  --md-green-600: #43a047;
  --md-green-700: #388e3c;
  --md-green-800: #2e7d32;
  --md-green-900: #1b5e20;
  --md-green-A100: #b9f6ca;
  --md-green-A200: #69f0ae;
  --md-green-A400: #00e676;
  --md-green-A700: #00c853;

  --md-light-green-50: #f1f8e9;
  --md-light-green-100: #dcedc8;
  --md-light-green-200: #c5e1a5;
  --md-light-green-300: #aed581;
  --md-light-green-400: #9ccc65;
  --md-light-green-500: #8bc34a;
  --md-light-green-600: #7cb342;
  --md-light-green-700: #689f38;
  --md-light-green-800: #558b2f;
  --md-light-green-900: #33691e;
  --md-light-green-A100: #ccff90;
  --md-light-green-A200: #b2ff59;
  --md-light-green-A400: #76ff03;
  --md-light-green-A700: #64dd17;

  --md-lime-50: #f9fbe7;
  --md-lime-100: #f0f4c3;
  --md-lime-200: #e6ee9c;
  --md-lime-300: #dce775;
  --md-lime-400: #d4e157;
  --md-lime-500: #cddc39;
  --md-lime-600: #c0ca33;
  --md-lime-700: #afb42b;
  --md-lime-800: #9e9d24;
  --md-lime-900: #827717;
  --md-lime-A100: #f4ff81;
  --md-lime-A200: #eeff41;
  --md-lime-A400: #c6ff00;
  --md-lime-A700: #aeea00;

  --md-yellow-50: #fffde7;
  --md-yellow-100: #fff9c4;
  --md-yellow-200: #fff59d;
  --md-yellow-300: #fff176;
  --md-yellow-400: #ffee58;
  --md-yellow-500: #ffeb3b;
  --md-yellow-600: #fdd835;
  --md-yellow-700: #fbc02d;
  --md-yellow-800: #f9a825;
  --md-yellow-900: #f57f17;
  --md-yellow-A100: #ffff8d;
  --md-yellow-A200: #ffff00;
  --md-yellow-A400: #ffea00;
  --md-yellow-A700: #ffd600;

  --md-amber-50: #fff8e1;
  --md-amber-100: #ffecb3;
  --md-amber-200: #ffe082;
  --md-amber-300: #ffd54f;
  --md-amber-400: #ffca28;
  --md-amber-500: #ffc107;
  --md-amber-600: #ffb300;
  --md-amber-700: #ffa000;
  --md-amber-800: #ff8f00;
  --md-amber-900: #ff6f00;
  --md-amber-A100: #ffe57f;
  --md-amber-A200: #ffd740;
  --md-amber-A400: #ffc400;
  --md-amber-A700: #ffab00;

  --md-orange-50: #fff3e0;
  --md-orange-100: #ffe0b2;
  --md-orange-200: #ffcc80;
  --md-orange-300: #ffb74d;
  --md-orange-400: #ffa726;
  --md-orange-500: #ff9800;
  --md-orange-600: #fb8c00;
  --md-orange-700: #f57c00;
  --md-orange-800: #ef6c00;
  --md-orange-900: #e65100;
  --md-orange-A100: #ffd180;
  --md-orange-A200: #ffab40;
  --md-orange-A400: #ff9100;
  --md-orange-A700: #ff6d00;

  --md-deep-orange-50: #fbe9e7;
  --md-deep-orange-100: #ffccbc;
  --md-deep-orange-200: #ffab91;
  --md-deep-orange-300: #ff8a65;
  --md-deep-orange-400: #ff7043;
  --md-deep-orange-500: #ff5722;
  --md-deep-orange-600: #f4511e;
  --md-deep-orange-700: #e64a19;
  --md-deep-orange-800: #d84315;
  --md-deep-orange-900: #bf360c;
  --md-deep-orange-A100: #ff9e80;
  --md-deep-orange-A200: #ff6e40;
  --md-deep-orange-A400: #ff3d00;
  --md-deep-orange-A700: #dd2c00;

  --md-brown-50: #efebe9;
  --md-brown-100: #d7ccc8;
  --md-brown-200: #bcaaa4;
  --md-brown-300: #a1887f;
  --md-brown-400: #8d6e63;
  --md-brown-500: #795548;
  --md-brown-600: #6d4c41;
  --md-brown-700: #5d4037;
  --md-brown-800: #4e342e;
  --md-brown-900: #3e2723;

  --md-grey-50: #fafafa;
  --md-grey-100: #f5f5f5;
  --md-grey-200: #eeeeee;
  --md-grey-300: #e0e0e0;
  --md-grey-400: #bdbdbd;
  --md-grey-500: #9e9e9e;
  --md-grey-600: #757575;
  --md-grey-700: #616161;
  --md-grey-800: #424242;
  --md-grey-900: #212121;

  --md-blue-grey-50: #eceff1;
  --md-blue-grey-100: #cfd8dc;
  --md-blue-grey-200: #b0bec5;
  --md-blue-grey-300: #90a4ae;
  --md-blue-grey-400: #78909c;
  --md-blue-grey-500: #607d8b;
  --md-blue-grey-600: #546e7a;
  --md-blue-grey-700: #455a64;
  --md-blue-grey-800: #37474f;
  --md-blue-grey-900: #263238;
}

/*-----------------------------------------------------------------------------
| Copyright (c) 2017, Jupyter Development Team.
|
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

.jp-Spinner {
  position: absolute;
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 10;
  left: 0;
  top: 0;
  width: 100%;
  height: 100%;
  background: var(--jp-layout-color0);
  outline: none;
}

.jp-SpinnerContent {
  font-size: 10px;
  margin: 50px auto;
  text-indent: -9999em;
  width: 3em;
  height: 3em;
  border-radius: 50%;
  background: var(--jp-brand-color3);
  background: linear-gradient(
    to right,
    #f37626 10%,
    rgba(255, 255, 255, 0) 42%
  );
  position: relative;
  animation: load3 1s infinite linear, fadeIn 1s;
}

.jp-SpinnerContent:before {
  width: 50%;
  height: 50%;
  background: #f37626;
  border-radius: 100% 0 0 0;
  position: absolute;
  top: 0;
  left: 0;
  content: '';
}

.jp-SpinnerContent:after {
  background: var(--jp-layout-color0);
  width: 75%;
  height: 75%;
  border-radius: 50%;
  content: '';
  margin: auto;
  position: absolute;
  top: 0;
  left: 0;
  bottom: 0;
  right: 0;
}

@keyframes fadeIn {
  0% {
    opacity: 0;
  }
  100% {
    opacity: 1;
  }
}

@keyframes load3 {
  0% {
    transform: rotate(0deg);
  }
  100% {
    transform: rotate(360deg);
  }
}

/*-----------------------------------------------------------------------------
| Copyright (c) 2014-2017, Jupyter Development Team.
|
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

button.jp-mod-styled {
  font-size: var(--jp-ui-font-size1);
  color: var(--jp-ui-font-color0);
  border: none;
  box-sizing: border-box;
  text-align: center;
  line-height: 32px;
  height: 32px;
  padding: 0px 12px;
  letter-spacing: 0.8px;
  outline: none;
  appearance: none;
  -webkit-appearance: none;
  -moz-appearance: none;
}

input.jp-mod-styled {
  background: var(--jp-input-background);
  height: 28px;
  box-sizing: border-box;
  border: var(--jp-border-width) solid var(--jp-border-color1);
  padding-left: 7px;
  padding-right: 7px;
  font-size: var(--jp-ui-font-size2);
  color: var(--jp-ui-font-color0);
  outline: none;
  appearance: none;
  -webkit-appearance: none;
  -moz-appearance: none;
}

input[type='checkbox'].jp-mod-styled {
  appearance: checkbox;
  -webkit-appearance: checkbox;
  -moz-appearance: checkbox;
  height: auto;
}

input.jp-mod-styled:focus {
  border: var(--jp-border-width) solid var(--md-blue-500);
  box-shadow: inset 0 0 4px var(--md-blue-300);
}

.jp-FileDialog-Checkbox {
  margin-top: 35px;
  display: flex;
  flex-direction: row;
  align-items: end;
  width: 100%;
}

.jp-FileDialog-Checkbox > label {
  flex: 1 1 auto;
}

.jp-select-wrapper {
  display: flex;
  position: relative;
  flex-direction: column;
  padding: 1px;
  background-color: var(--jp-layout-color1);
  height: 28px;
  box-sizing: border-box;
  margin-bottom: 12px;
}

.jp-select-wrapper.jp-mod-focused select.jp-mod-styled {
  border: var(--jp-border-width) solid var(--jp-input-active-border-color);
  box-shadow: var(--jp-input-box-shadow);
  background-color: var(--jp-input-active-background);
}

select.jp-mod-styled:hover {
  background-color: var(--jp-layout-color1);
  cursor: pointer;
  color: var(--jp-ui-font-color0);
  background-color: var(--jp-input-hover-background);
  box-shadow: inset 0 0px 1px rgba(0, 0, 0, 0.5);
}

select.jp-mod-styled {
  flex: 1 1 auto;
  height: 32px;
  width: 100%;
  font-size: var(--jp-ui-font-size2);
  background: var(--jp-input-background);
  color: var(--jp-ui-font-color0);
  padding: 0 25px 0 8px;
  border: var(--jp-border-width) solid var(--jp-input-border-color);
  border-radius: 0px;
  outline: none;
  appearance: none;
  -webkit-appearance: none;
  -moz-appearance: none;
}

/*-----------------------------------------------------------------------------
| Copyright (c) 2014-2016, Jupyter Development Team.
|
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

:root {
  --jp-private-toolbar-height: calc(
    28px + var(--jp-border-width)
  ); /* leave 28px for content */
}

.jp-Toolbar {
  color: var(--jp-ui-font-color1);
  flex: 0 0 auto;
  display: flex;
  flex-direction: row;
  border-bottom: var(--jp-border-width) solid var(--jp-toolbar-border-color);
  box-shadow: var(--jp-toolbar-box-shadow);
  background: var(--jp-toolbar-background);
  min-height: var(--jp-toolbar-micro-height);
  padding: 2px;
  z-index: 1;
  overflow-x: auto;
}

/* Toolbar items */

.jp-Toolbar > .jp-Toolbar-item.jp-Toolbar-spacer {
  flex-grow: 1;
  flex-shrink: 1;
}

.jp-Toolbar-item.jp-Toolbar-kernelStatus {
  display: inline-block;
  width: 32px;
  background-repeat: no-repeat;
  background-position: center;
  background-size: 16px;
}

.jp-Toolbar > .jp-Toolbar-item {
  flex: 0 0 auto;
  display: flex;
  padding-left: 1px;
  padding-right: 1px;
  font-size: var(--jp-ui-font-size1);
  line-height: var(--jp-private-toolbar-height);
  height: 100%;
}

/* Toolbar buttons */

/* This is the div we use to wrap the react component into a Widget */
div.jp-ToolbarButton {
  color: transparent;
  border: none;
  box-sizing: border-box;
  outline: none;
  appearance: none;
  -webkit-appearance: none;
  -moz-appearance: none;
  padding: 0px;
  margin: 0px;
}

button.jp-ToolbarButtonComponent {
  background: var(--jp-layout-color1);
  border: none;
  box-sizing: border-box;
  outline: none;
  appearance: none;
  -webkit-appearance: none;
  -moz-appearance: none;
  padding: 0px 6px;
  margin: 0px;
  height: 24px;
  border-radius: var(--jp-border-radius);
  display: flex;
  align-items: center;
  text-align: center;
  font-size: 14px;
  min-width: unset;
  min-height: unset;
}

button.jp-ToolbarButtonComponent:disabled {
  opacity: 0.4;
}

button.jp-ToolbarButtonComponent span {
  padding: 0px;
  flex: 0 0 auto;
}

button.jp-ToolbarButtonComponent .jp-ToolbarButtonComponent-label {
  font-size: var(--jp-ui-font-size1);
  line-height: 100%;
  padding-left: 2px;
  color: var(--jp-ui-font-color1);
}

#jp-main-dock-panel[data-mode='single-document']
  .jp-MainAreaWidget
  > .jp-Toolbar.jp-Toolbar-micro {
  padding: 0;
  min-height: 0;
}

#jp-main-dock-panel[data-mode='single-document']
  .jp-MainAreaWidget
  > .jp-Toolbar {
  border: none;
  box-shadow: none;
}

/*-----------------------------------------------------------------------------
| Copyright (c) 2014-2017, Jupyter Development Team.
|
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Copyright (c) 2014-2017, PhosphorJS Contributors
|
| Distributed under the terms of the BSD 3-Clause License.
|
| The full license is in the file LICENSE, distributed with this software.
|----------------------------------------------------------------------------*/


/* <DEPRECATED> */ body.p-mod-override-cursor *, /* </DEPRECATED> */
body.lm-mod-override-cursor * {
  cursor: inherit !important;
}

/*-----------------------------------------------------------------------------
| Copyright (c) 2014-2016, Jupyter Development Team.
|
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

.jp-JSONEditor {
  display: flex;
  flex-direction: column;
  width: 100%;
}

.jp-JSONEditor-host {
  flex: 1 1 auto;
  border: var(--jp-border-width) solid var(--jp-input-border-color);
  border-radius: 0px;
  background: var(--jp-layout-color0);
  min-height: 50px;
  padding: 1px;
}

.jp-JSONEditor.jp-mod-error .jp-JSONEditor-host {
  border-color: red;
  outline-color: red;
}

.jp-JSONEditor-header {
  display: flex;
  flex: 1 0 auto;
  padding: 0 0 0 12px;
}

.jp-JSONEditor-header label {
  flex: 0 0 auto;
}

.jp-JSONEditor-commitButton {
  height: 16px;
  width: 16px;
  background-size: 18px;
  background-repeat: no-repeat;
  background-position: center;
}

.jp-JSONEditor-host.jp-mod-focused {
  background-color: var(--jp-input-active-background);
  border: 1px solid var(--jp-input-active-border-color);
  box-shadow: var(--jp-input-box-shadow);
}

.jp-Editor.jp-mod-dropTarget {
  border: var(--jp-border-width) solid var(--jp-input-active-border-color);
  box-shadow: var(--jp-input-box-shadow);
}

/* BASICS */

.CodeMirror {
  /* Set height, width, borders, and global font properties here */
  font-family: monospace;
  height: 300px;
  color: black;
  direction: ltr;
}

/* PADDING */

.CodeMirror-lines {
  padding: 4px 0; /* Vertical padding around content */
}
.CodeMirror pre.CodeMirror-line,
.CodeMirror pre.CodeMirror-line-like {
  padding: 0 4px; /* Horizontal padding of content */
}

.CodeMirror-scrollbar-filler, .CodeMirror-gutter-filler {
  background-color: white; /* The little square between H and V scrollbars */
}

/* GUTTER */

.CodeMirror-gutters {
  border-right: 1px solid #ddd;
  background-color: #f7f7f7;
  white-space: nowrap;
}
.CodeMirror-linenumbers {}
.CodeMirror-linenumber {
  padding: 0 3px 0 5px;
  min-width: 20px;
  text-align: right;
  color: #999;
  white-space: nowrap;
}

.CodeMirror-guttermarker { color: black; }
.CodeMirror-guttermarker-subtle { color: #999; }

/* CURSOR */

.CodeMirror-cursor {
  border-left: 1px solid black;
  border-right: none;
  width: 0;
}
/* Shown when moving in bi-directional text */
.CodeMirror div.CodeMirror-secondarycursor {
  border-left: 1px solid silver;
}
.cm-fat-cursor .CodeMirror-cursor {
  width: auto;
  border: 0 !important;
  background: #7e7;
}
.cm-fat-cursor div.CodeMirror-cursors {
  z-index: 1;
}
.cm-fat-cursor-mark {
  background-color: rgba(20, 255, 20, 0.5);
  -webkit-animation: blink 1.06s steps(1) infinite;
  -moz-animation: blink 1.06s steps(1) infinite;
  animation: blink 1.06s steps(1) infinite;
}
.cm-animate-fat-cursor {
  width: auto;
  border: 0;
  -webkit-animation: blink 1.06s steps(1) infinite;
  -moz-animation: blink 1.06s steps(1) infinite;
  animation: blink 1.06s steps(1) infinite;
  background-color: #7e7;
}
@-moz-keyframes blink {
  0% {}
  50% { background-color: transparent; }
  100% {}
}
@-webkit-keyframes blink {
  0% {}
  50% { background-color: transparent; }
  100% {}
}
@keyframes blink {
  0% {}
  50% { background-color: transparent; }
  100% {}
}

/* Can style cursor different in overwrite (non-insert) mode */
.CodeMirror-overwrite .CodeMirror-cursor {}

.cm-tab { display: inline-block; text-decoration: inherit; }

.CodeMirror-rulers {
  position: absolute;
  left: 0; right: 0; top: -50px; bottom: 0;
  overflow: hidden;
}
.CodeMirror-ruler {
  border-left: 1px solid #ccc;
  top: 0; bottom: 0;
  position: absolute;
}

/* DEFAULT THEME */

.cm-s-default .cm-header {color: blue;}
.cm-s-default .cm-quote {color: #090;}
.cm-negative {color: #d44;}
.cm-positive {color: #292;}
.cm-header, .cm-strong {font-weight: bold;}
.cm-em {font-style: italic;}
.cm-link {text-decoration: underline;}
.cm-strikethrough {text-decoration: line-through;}

.cm-s-default .cm-keyword {color: #708;}
.cm-s-default .cm-atom {color: #219;}
.cm-s-default .cm-number {color: #164;}
.cm-s-default .cm-def {color: #00f;}
.cm-s-default .cm-variable,
.cm-s-default .cm-punctuation,
.cm-s-default .cm-property,
.cm-s-default .cm-operator {}
.cm-s-default .cm-variable-2 {color: #05a;}
.cm-s-default .cm-variable-3, .cm-s-default .cm-type {color: #085;}
.cm-s-default .cm-comment {color: #a50;}
.cm-s-default .cm-string {color: #a11;}
.cm-s-default .cm-string-2 {color: #f50;}
.cm-s-default .cm-meta {color: #555;}
.cm-s-default .cm-qualifier {color: #555;}
.cm-s-default .cm-builtin {color: #30a;}
.cm-s-default .cm-bracket {color: #997;}
.cm-s-default .cm-tag {color: #170;}
.cm-s-default .cm-attribute {color: #00c;}
.cm-s-default .cm-hr {color: #999;}
.cm-s-default .cm-link {color: #00c;}

.cm-s-default .cm-error {color: #f00;}
.cm-invalidchar {color: #f00;}

.CodeMirror-composing { border-bottom: 2px solid; }

/* Default styles for common addons */

div.CodeMirror span.CodeMirror-matchingbracket {color: #0b0;}
div.CodeMirror span.CodeMirror-nonmatchingbracket {color: #a22;}
.CodeMirror-matchingtag { background: rgba(255, 150, 0, .3); }
.CodeMirror-activeline-background {background: #e8f2ff;}

/* STOP */

/* The rest of this file contains styles related to the mechanics of
   the editor. You probably shouldn't touch them. */

.CodeMirror {
  position: relative;
  overflow: hidden;
  background: white;
}

.CodeMirror-scroll {
  overflow: scroll !important; /* Things will break if this is overridden */
  /* 50px is the magic margin used to hide the element's real scrollbars */
  /* See overflow: hidden in .CodeMirror */
  margin-bottom: -50px; margin-right: -50px;
  padding-bottom: 50px;
  height: 100%;
  outline: none; /* Prevent dragging from highlighting the element */
  position: relative;
}
.CodeMirror-sizer {
  position: relative;
  border-right: 50px solid transparent;
}

/* The fake, visible scrollbars. Used to force redraw during scrolling
   before actual scrolling happens, thus preventing shaking and
   flickering artifacts. */
.CodeMirror-vscrollbar, .CodeMirror-hscrollbar, .CodeMirror-scrollbar-filler, .CodeMirror-gutter-filler {
  position: absolute;
  z-index: 6;
  display: none;
  outline: none;
}
.CodeMirror-vscrollbar {
  right: 0; top: 0;
  overflow-x: hidden;
  overflow-y: scroll;
}
.CodeMirror-hscrollbar {
  bottom: 0; left: 0;
  overflow-y: hidden;
  overflow-x: scroll;
}
.CodeMirror-scrollbar-filler {
  right: 0; bottom: 0;
}
.CodeMirror-gutter-filler {
  left: 0; bottom: 0;
}

.CodeMirror-gutters {
  position: absolute; left: 0; top: 0;
  min-height: 100%;
  z-index: 3;
}
.CodeMirror-gutter {
  white-space: normal;
  height: 100%;
  display: inline-block;
  vertical-align: top;
  margin-bottom: -50px;
}
.CodeMirror-gutter-wrapper {
  position: absolute;
  z-index: 4;
  background: none !important;
  border: none !important;
}
.CodeMirror-gutter-background {
  position: absolute;
  top: 0; bottom: 0;
  z-index: 4;
}
.CodeMirror-gutter-elt {
  position: absolute;
  cursor: default;
  z-index: 4;
}
.CodeMirror-gutter-wrapper ::selection { background-color: transparent }
.CodeMirror-gutter-wrapper ::-moz-selection { background-color: transparent }

.CodeMirror-lines {
  cursor: text;
  min-height: 1px; /* prevents collapsing before first draw */
}
.CodeMirror pre.CodeMirror-line,
.CodeMirror pre.CodeMirror-line-like {
  /* Reset some styles that the rest of the page might have set */
  -moz-border-radius: 0; -webkit-border-radius: 0; border-radius: 0;
  border-width: 0;
  background: transparent;
  font-family: inherit;
  font-size: inherit;
  margin: 0;
  white-space: pre;
  word-wrap: normal;
  line-height: inherit;
  color: inherit;
  z-index: 2;
  position: relative;
  overflow: visible;
  -webkit-tap-highlight-color: transparent;
  -webkit-font-variant-ligatures: contextual;
  font-variant-ligatures: contextual;
}
.CodeMirror-wrap pre.CodeMirror-line,
.CodeMirror-wrap pre.CodeMirror-line-like {
  word-wrap: break-word;
  white-space: pre-wrap;
  word-break: normal;
}

.CodeMirror-linebackground {
  position: absolute;
  left: 0; right: 0; top: 0; bottom: 0;
  z-index: 0;
}

.CodeMirror-linewidget {
  position: relative;
  z-index: 2;
  padding: 0.1px; /* Force widget margins to stay inside of the container */
}

.CodeMirror-widget {}

.CodeMirror-rtl pre { direction: rtl; }

.CodeMirror-code {
  outline: none;
}

/* Force content-box sizing for the elements where we expect it */
.CodeMirror-scroll,
.CodeMirror-sizer,
.CodeMirror-gutter,
.CodeMirror-gutters,
.CodeMirror-linenumber {
  -moz-box-sizing: content-box;
  box-sizing: content-box;
}

.CodeMirror-measure {
  position: absolute;
  width: 100%;
  height: 0;
  overflow: hidden;
  visibility: hidden;
}

.CodeMirror-cursor {
  position: absolute;
  pointer-events: none;
}
.CodeMirror-measure pre { position: static; }

div.CodeMirror-cursors {
  visibility: hidden;
  position: relative;
  z-index: 3;
}
div.CodeMirror-dragcursors {
  visibility: visible;
}

.CodeMirror-focused div.CodeMirror-cursors {
  visibility: visible;
}

.CodeMirror-selected { background: #d9d9d9; }
.CodeMirror-focused .CodeMirror-selected { background: #d7d4f0; }
.CodeMirror-crosshair { cursor: crosshair; }
.CodeMirror-line::selection, .CodeMirror-line > span::selection, .CodeMirror-line > span > span::selection { background: #d7d4f0; }
.CodeMirror-line::-moz-selection, .CodeMirror-line > span::-moz-selection, .CodeMirror-line > span > span::-moz-selection { background: #d7d4f0; }

.cm-searching {
  background-color: #ffa;
  background-color: rgba(255, 255, 0, .4);
}

/* Used to force a border model for a node */
.cm-force-border { padding-right: .1px; }

@media print {
  /* Hide the cursor when printing */
  .CodeMirror div.CodeMirror-cursors {
    visibility: hidden;
  }
}

/* See issue #2901 */
.cm-tab-wrap-hack:after { content: ''; }

/* Help users use markselection to safely style text background */
span.CodeMirror-selectedtext { background: none; }

.CodeMirror-dialog {
  position: absolute;
  left: 0; right: 0;
  background: inherit;
  z-index: 15;
  padding: .1em .8em;
  overflow: hidden;
  color: inherit;
}

.CodeMirror-dialog-top {
  border-bottom: 1px solid #eee;
  top: 0;
}

.CodeMirror-dialog-bottom {
  border-top: 1px solid #eee;
  bottom: 0;
}

.CodeMirror-dialog input {
  border: none;
  outline: none;
  background: transparent;
  width: 20em;
  color: inherit;
  font-family: monospace;
}

.CodeMirror-dialog button {
  font-size: 70%;
}

.CodeMirror-foldmarker {
  color: blue;
  text-shadow: #b9f 1px 1px 2px, #b9f -1px -1px 2px, #b9f 1px -1px 2px, #b9f -1px 1px 2px;
  font-family: arial;
  line-height: .3;
  cursor: pointer;
}
.CodeMirror-foldgutter {
  width: .7em;
}
.CodeMirror-foldgutter-open,
.CodeMirror-foldgutter-folded {
  cursor: pointer;
}
.CodeMirror-foldgutter-open:after {
  content: "\25BE";
}
.CodeMirror-foldgutter-folded:after {
  content: "\25B8";
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

.CodeMirror {
  line-height: var(--jp-code-line-height);
  font-size: var(--jp-code-font-size);
  font-family: var(--jp-code-font-family);
  border: 0;
  border-radius: 0;
  height: auto;
  /* Changed to auto to autogrow */
}

.CodeMirror pre {
  padding: 0 var(--jp-code-padding);
}

.jp-CodeMirrorEditor[data-type='inline'] .CodeMirror-dialog {
  background-color: var(--jp-layout-color0);
  color: var(--jp-content-font-color1);
}

/* This causes https://github.com/jupyter/jupyterlab/issues/522 */
/* May not cause it not because we changed it! */
.CodeMirror-lines {
  padding: var(--jp-code-padding) 0;
}

.CodeMirror-linenumber {
  padding: 0 8px;
}

.jp-CodeMirrorEditor {
  cursor: text;
}

.jp-CodeMirrorEditor[data-type='inline'] .CodeMirror-cursor {
  border-left: var(--jp-code-cursor-width0) solid var(--jp-editor-cursor-color);
}

/* When zoomed out 67% and 33% on a screen of 1440 width x 900 height */
@media screen and (min-width: 2138px) and (max-width: 4319px) {
  .jp-CodeMirrorEditor[data-type='inline'] .CodeMirror-cursor {
    border-left: var(--jp-code-cursor-width1) solid
      var(--jp-editor-cursor-color);
  }
}

/* When zoomed out less than 33% */
@media screen and (min-width: 4320px) {
  .jp-CodeMirrorEditor[data-type='inline'] .CodeMirror-cursor {
    border-left: var(--jp-code-cursor-width2) solid
      var(--jp-editor-cursor-color);
  }
}

.CodeMirror.jp-mod-readOnly .CodeMirror-cursor {
  display: none;
}

.CodeMirror-gutters {
  border-right: 1px solid var(--jp-border-color2);
  background-color: var(--jp-layout-color0);
}

.jp-CollaboratorCursor {
  border-left: 5px solid transparent;
  border-right: 5px solid transparent;
  border-top: none;
  border-bottom: 3px solid;
  background-clip: content-box;
  margin-left: -5px;
  margin-right: -5px;
}

.CodeMirror-selectedtext.cm-searching {
  background-color: var(--jp-search-selected-match-background-color) !important;
  color: var(--jp-search-selected-match-color) !important;
}

.cm-searching {
  background-color: var(
    --jp-search-unselected-match-background-color
  ) !important;
  color: var(--jp-search-unselected-match-color) !important;
}

.CodeMirror-focused .CodeMirror-selected {
  background-color: var(--jp-editor-selected-focused-background);
}

.CodeMirror-selected {
  background-color: var(--jp-editor-selected-background);
}

.jp-CollaboratorCursor-hover {
  position: absolute;
  z-index: 1;
  transform: translateX(-50%);
  color: white;
  border-radius: 3px;
  padding-left: 4px;
  padding-right: 4px;
  padding-top: 1px;
  padding-bottom: 1px;
  text-align: center;
  font-size: var(--jp-ui-font-size1);
  white-space: nowrap;
}

.jp-CodeMirror-ruler {
  border-left: 1px dashed var(--jp-border-color2);
}

/**
 * Here is our jupyter theme for CodeMirror syntax highlighting
 * This is used in our marked.js syntax highlighting and CodeMirror itself
 * The string "jupyter" is set in ../codemirror/widget.DEFAULT_CODEMIRROR_THEME
 * This came from the classic notebook, which came form highlight.js/GitHub
 */

/**
 * CodeMirror themes are handling the background/color in this way. This works
 * fine for CodeMirror editors outside the notebook, but the notebook styles
 * these things differently.
 */
.CodeMirror.cm-s-jupyter {
  background: var(--jp-layout-color0);
  color: var(--jp-content-font-color1);
}

/* In the notebook, we want this styling to be handled by its container */
.jp-CodeConsole .CodeMirror.cm-s-jupyter,
.jp-Notebook .CodeMirror.cm-s-jupyter {
  background: transparent;
}

.cm-s-jupyter .CodeMirror-cursor {
  border-left: var(--jp-code-cursor-width0) solid var(--jp-editor-cursor-color);
}
.cm-s-jupyter span.cm-keyword {
  color: var(--jp-mirror-editor-keyword-color);
  font-weight: bold;
}
.cm-s-jupyter span.cm-atom {
  color: var(--jp-mirror-editor-atom-color);
}
.cm-s-jupyter span.cm-number {
  color: var(--jp-mirror-editor-number-color);
}
.cm-s-jupyter span.cm-def {
  color: var(--jp-mirror-editor-def-color);
}
.cm-s-jupyter span.cm-variable {
  color: var(--jp-mirror-editor-variable-color);
}
.cm-s-jupyter span.cm-variable-2 {
  color: var(--jp-mirror-editor-variable-2-color);
}
.cm-s-jupyter span.cm-variable-3 {
  color: var(--jp-mirror-editor-variable-3-color);
}
.cm-s-jupyter span.cm-punctuation {
  color: var(--jp-mirror-editor-punctuation-color);
}
.cm-s-jupyter span.cm-property {
  color: var(--jp-mirror-editor-property-color);
}
.cm-s-jupyter span.cm-operator {
  color: var(--jp-mirror-editor-operator-color);
  font-weight: bold;
}
.cm-s-jupyter span.cm-comment {
  color: var(--jp-mirror-editor-comment-color);
  font-style: italic;
}
.cm-s-jupyter span.cm-string {
  color: var(--jp-mirror-editor-string-color);
}
.cm-s-jupyter span.cm-string-2 {
  color: var(--jp-mirror-editor-string-2-color);
}
.cm-s-jupyter span.cm-meta {
  color: var(--jp-mirror-editor-meta-color);
}
.cm-s-jupyter span.cm-qualifier {
  color: var(--jp-mirror-editor-qualifier-color);
}
.cm-s-jupyter span.cm-builtin {
  color: var(--jp-mirror-editor-builtin-color);
}
.cm-s-jupyter span.cm-bracket {
  color: var(--jp-mirror-editor-bracket-color);
}
.cm-s-jupyter span.cm-tag {
  color: var(--jp-mirror-editor-tag-color);
}
.cm-s-jupyter span.cm-attribute {
  color: var(--jp-mirror-editor-attribute-color);
}
.cm-s-jupyter span.cm-header {
  color: var(--jp-mirror-editor-header-color);
}
.cm-s-jupyter span.cm-quote {
  color: var(--jp-mirror-editor-quote-color);
}
.cm-s-jupyter span.cm-link {
  color: var(--jp-mirror-editor-link-color);
}
.cm-s-jupyter span.cm-error {
  color: var(--jp-mirror-editor-error-color);
}
.cm-s-jupyter span.cm-hr {
  color: #999;
}

.cm-s-jupyter span.cm-tab {
  background: url(data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAADAAAAAMCAYAAAAkuj5RAAAAAXNSR0IArs4c6QAAAGFJREFUSMft1LsRQFAQheHPowAKoACx3IgEKtaEHujDjORSgWTH/ZOdnZOcM/sgk/kFFWY0qV8foQwS4MKBCS3qR6ixBJvElOobYAtivseIE120FaowJPN75GMu8j/LfMwNjh4HUpwg4LUAAAAASUVORK5CYII=);
  background-position: right;
  background-repeat: no-repeat;
}

.cm-s-jupyter .CodeMirror-activeline-background,
.cm-s-jupyter .CodeMirror-gutter {
  background-color: var(--jp-layout-color2);
}

/* Styles for shared cursors (remote cursor locations and selected ranges) */
.jp-CodeMirrorEditor .remote-caret {
  position: relative;
  border-left: 2px solid black;
  margin-left: -1px;
  margin-right: -1px;
  box-sizing: border-box;
}

.jp-CodeMirrorEditor .remote-caret > div {
  white-space: nowrap;
  position: absolute;
  top: -1.15em;
  padding-bottom: 0.05em;
  left: -2px;
  font-size: 0.95em;
  background-color: rgb(250, 129, 0);
  font-family: var(--jp-ui-font-family);
  font-weight: bold;
  line-height: normal;
  user-select: none;
  color: white;
  padding-left: 2px;
  padding-right: 2px;
  z-index: 3;
  transition: opacity 0.3s ease-in-out;
}

.jp-CodeMirrorEditor .remote-caret.hide-name > div {
  transition-delay: 0.7s;
  opacity: 0;
}

.jp-CodeMirrorEditor .remote-caret:hover > div {
  opacity: 1;
  transition-delay: 0s;
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

/*-----------------------------------------------------------------------------
| RenderedText
|----------------------------------------------------------------------------*/

:root {
  /* This is the padding value to fill the gaps between lines containing spans with background color. */
  --jp-private-code-span-padding: calc(
    (var(--jp-code-line-height) - 1) * var(--jp-code-font-size) / 2
  );
}

.jp-RenderedText {
  text-align: left;
  padding-left: var(--jp-code-padding);
  line-height: var(--jp-code-line-height);
  font-family: var(--jp-code-font-family);
}

.jp-RenderedText pre,
.jp-RenderedJavaScript pre,
.jp-RenderedHTMLCommon pre {
  color: var(--jp-content-font-color1);
  font-size: var(--jp-code-font-size);
  border: none;
  margin: 0px;
  padding: 0px;
}

.jp-RenderedText pre a:link {
  text-decoration: none;
  color: var(--jp-content-link-color);
}
.jp-RenderedText pre a:hover {
  text-decoration: underline;
  color: var(--jp-content-link-color);
}
.jp-RenderedText pre a:visited {
  text-decoration: none;
  color: var(--jp-content-link-color);
}

/* console foregrounds and backgrounds */
.jp-RenderedText pre .ansi-black-fg {
  color: #3e424d;
}
.jp-RenderedText pre .ansi-red-fg {
  color: #e75c58;
}
.jp-RenderedText pre .ansi-green-fg {
  color: #00a250;
}
.jp-RenderedText pre .ansi-yellow-fg {
  color: #ddb62b;
}
.jp-RenderedText pre .ansi-blue-fg {
  color: #208ffb;
}
.jp-RenderedText pre .ansi-magenta-fg {
  color: #d160c4;
}
.jp-RenderedText pre .ansi-cyan-fg {
  color: #60c6c8;
}
.jp-RenderedText pre .ansi-white-fg {
  color: #c5c1b4;
}

.jp-RenderedText pre .ansi-black-bg {
  background-color: #3e424d;
  padding: var(--jp-private-code-span-padding) 0;
}
.jp-RenderedText pre .ansi-red-bg {
  background-color: #e75c58;
  padding: var(--jp-private-code-span-padding) 0;
}
.jp-RenderedText pre .ansi-green-bg {
  background-color: #00a250;
  padding: var(--jp-private-code-span-padding) 0;
}
.jp-RenderedText pre .ansi-yellow-bg {
  background-color: #ddb62b;
  padding: var(--jp-private-code-span-padding) 0;
}
.jp-RenderedText pre .ansi-blue-bg {
  background-color: #208ffb;
  padding: var(--jp-private-code-span-padding) 0;
}
.jp-RenderedText pre .ansi-magenta-bg {
  background-color: #d160c4;
  padding: var(--jp-private-code-span-padding) 0;
}
.jp-RenderedText pre .ansi-cyan-bg {
  background-color: #60c6c8;
  padding: var(--jp-private-code-span-padding) 0;
}
.jp-RenderedText pre .ansi-white-bg {
  background-color: #c5c1b4;
  padding: var(--jp-private-code-span-padding) 0;
}

.jp-RenderedText pre .ansi-black-intense-fg {
  color: #282c36;
}
.jp-RenderedText pre .ansi-red-intense-fg {
  color: #b22b31;
}
.jp-RenderedText pre .ansi-green-intense-fg {
  color: #007427;
}
.jp-RenderedText pre .ansi-yellow-intense-fg {
  color: #b27d12;
}
.jp-RenderedText pre .ansi-blue-intense-fg {
  color: #0065ca;
}
.jp-RenderedText pre .ansi-magenta-intense-fg {
  color: #a03196;
}
.jp-RenderedText pre .ansi-cyan-intense-fg {
  color: #258f8f;
}
.jp-RenderedText pre .ansi-white-intense-fg {
  color: #a1a6b2;
}

.jp-RenderedText pre .ansi-black-intense-bg {
  background-color: #282c36;
  padding: var(--jp-private-code-span-padding) 0;
}
.jp-RenderedText pre .ansi-red-intense-bg {
  background-color: #b22b31;
  padding: var(--jp-private-code-span-padding) 0;
}
.jp-RenderedText pre .ansi-green-intense-bg {
  background-color: #007427;
  padding: var(--jp-private-code-span-padding) 0;
}
.jp-RenderedText pre .ansi-yellow-intense-bg {
  background-color: #b27d12;
  padding: var(--jp-private-code-span-padding) 0;
}
.jp-RenderedText pre .ansi-blue-intense-bg {
  background-color: #0065ca;
  padding: var(--jp-private-code-span-padding) 0;
}
.jp-RenderedText pre .ansi-magenta-intense-bg {
  background-color: #a03196;
  padding: var(--jp-private-code-span-padding) 0;
}
.jp-RenderedText pre .ansi-cyan-intense-bg {
  background-color: #258f8f;
  padding: var(--jp-private-code-span-padding) 0;
}
.jp-RenderedText pre .ansi-white-intense-bg {
  background-color: #a1a6b2;
  padding: var(--jp-private-code-span-padding) 0;
}

.jp-RenderedText pre .ansi-default-inverse-fg {
  color: var(--jp-ui-inverse-font-color0);
}
.jp-RenderedText pre .ansi-default-inverse-bg {
  background-color: var(--jp-inverse-layout-color0);
  padding: var(--jp-private-code-span-padding) 0;
}

.jp-RenderedText pre .ansi-bold {
  font-weight: bold;
}
.jp-RenderedText pre .ansi-underline {
  text-decoration: underline;
}

.jp-RenderedText[data-mime-type='application/vnd.jupyter.stderr'] {
  background: var(--jp-rendermime-error-background);
  padding-top: var(--jp-code-padding);
}

/*-----------------------------------------------------------------------------
| RenderedLatex
|----------------------------------------------------------------------------*/

.jp-RenderedLatex {
  color: var(--jp-content-font-color1);
  font-size: var(--jp-content-font-size1);
  line-height: var(--jp-content-line-height);
}

/* Left-justify outputs.*/
.jp-OutputArea-output.jp-RenderedLatex {
  padding: var(--jp-code-padding);
  text-align: left;
}

/*-----------------------------------------------------------------------------
| RenderedHTML
|----------------------------------------------------------------------------*/

.jp-RenderedHTMLCommon {
  color: var(--jp-content-font-color1);
  font-family: var(--jp-content-font-family);
  font-size: var(--jp-content-font-size1);
  line-height: var(--jp-content-line-height);
  /* Give a bit more R padding on Markdown text to keep line lengths reasonable */
  padding-right: 20px;
}

.jp-RenderedHTMLCommon em {
  font-style: italic;
}

.jp-RenderedHTMLCommon strong {
  font-weight: bold;
}

.jp-RenderedHTMLCommon u {
  text-decoration: underline;
}

.jp-RenderedHTMLCommon a:link {
  text-decoration: none;
  color: var(--jp-content-link-color);
}

.jp-RenderedHTMLCommon a:hover {
  text-decoration: underline;
  color: var(--jp-content-link-color);
}

.jp-RenderedHTMLCommon a:visited {
  text-decoration: none;
  color: var(--jp-content-link-color);
}

/* Headings */

.jp-RenderedHTMLCommon h1,
.jp-RenderedHTMLCommon h2,
.jp-RenderedHTMLCommon h3,
.jp-RenderedHTMLCommon h4,
.jp-RenderedHTMLCommon h5,
.jp-RenderedHTMLCommon h6 {
  line-height: var(--jp-content-heading-line-height);
  font-weight: var(--jp-content-heading-font-weight);
  font-style: normal;
  margin: var(--jp-content-heading-margin-top) 0
    var(--jp-content-heading-margin-bottom) 0;
}

.jp-RenderedHTMLCommon h1:first-child,
.jp-RenderedHTMLCommon h2:first-child,
.jp-RenderedHTMLCommon h3:first-child,
.jp-RenderedHTMLCommon h4:first-child,
.jp-RenderedHTMLCommon h5:first-child,
.jp-RenderedHTMLCommon h6:first-child {
  margin-top: calc(0.5 * var(--jp-content-heading-margin-top));
}

.jp-RenderedHTMLCommon h1:last-child,
.jp-RenderedHTMLCommon h2:last-child,
.jp-RenderedHTMLCommon h3:last-child,
.jp-RenderedHTMLCommon h4:last-child,
.jp-RenderedHTMLCommon h5:last-child,
.jp-RenderedHTMLCommon h6:last-child {
  margin-bottom: calc(0.5 * var(--jp-content-heading-margin-bottom));
}

.jp-RenderedHTMLCommon h1 {
  font-size: var(--jp-content-font-size5);
}

.jp-RenderedHTMLCommon h2 {
  font-size: var(--jp-content-font-size4);
}

.jp-RenderedHTMLCommon h3 {
  font-size: var(--jp-content-font-size3);
}

.jp-RenderedHTMLCommon h4 {
  font-size: var(--jp-content-font-size2);
}

.jp-RenderedHTMLCommon h5 {
  font-size: var(--jp-content-font-size1);
}

.jp-RenderedHTMLCommon h6 {
  font-size: var(--jp-content-font-size0);
}

/* Lists */

.jp-RenderedHTMLCommon ul:not(.list-inline),
.jp-RenderedHTMLCommon ol:not(.list-inline) {
  padding-left: 2em;
}

.jp-RenderedHTMLCommon ul {
  list-style: disc;
}

.jp-RenderedHTMLCommon ul ul {
  list-style: square;
}

.jp-RenderedHTMLCommon ul ul ul {
  list-style: circle;
}

.jp-RenderedHTMLCommon ol {
  list-style: decimal;
}

.jp-RenderedHTMLCommon ol ol {
  list-style: upper-alpha;
}

.jp-RenderedHTMLCommon ol ol ol {
  list-style: lower-alpha;
}

.jp-RenderedHTMLCommon ol ol ol ol {
  list-style: lower-roman;
}

.jp-RenderedHTMLCommon ol ol ol ol ol {
  list-style: decimal;
}

.jp-RenderedHTMLCommon ol,
.jp-RenderedHTMLCommon ul {
  margin-bottom: 1em;
}

.jp-RenderedHTMLCommon ul ul,
.jp-RenderedHTMLCommon ul ol,
.jp-RenderedHTMLCommon ol ul,
.jp-RenderedHTMLCommon ol ol {
  margin-bottom: 0em;
}

.jp-RenderedHTMLCommon hr {
  color: var(--jp-border-color2);
  background-color: var(--jp-border-color1);
  margin-top: 1em;
  margin-bottom: 1em;
}

.jp-RenderedHTMLCommon > pre {
  margin: 1.5em 2em;
}

.jp-RenderedHTMLCommon pre,
.jp-RenderedHTMLCommon code {
  border: 0;
  background-color: var(--jp-layout-color0);
  color: var(--jp-content-font-color1);
  font-family: var(--jp-code-font-family);
  font-size: inherit;
  line-height: var(--jp-code-line-height);
  padding: 0;
  white-space: pre-wrap;
}

.jp-RenderedHTMLCommon :not(pre) > code {
  background-color: var(--jp-layout-color2);
  padding: 1px 5px;
}

/* Tables */

.jp-RenderedHTMLCommon table {
  border-collapse: collapse;
  border-spacing: 0;
  border: none;
  color: var(--jp-ui-font-color1);
  font-size: 12px;
  table-layout: fixed;
  margin-left: auto;
  margin-right: auto;
}

.jp-RenderedHTMLCommon thead {
  border-bottom: var(--jp-border-width) solid var(--jp-border-color1);
  vertical-align: bottom;
}

.jp-RenderedHTMLCommon td,
.jp-RenderedHTMLCommon th,
.jp-RenderedHTMLCommon tr {
  vertical-align: middle;
  padding: 0.5em 0.5em;
  line-height: normal;
  white-space: normal;
  max-width: none;
  border: none;
}

.jp-RenderedMarkdown.jp-RenderedHTMLCommon td,
.jp-RenderedMarkdown.jp-RenderedHTMLCommon th {
  max-width: none;
}

:not(.jp-RenderedMarkdown).jp-RenderedHTMLCommon td,
:not(.jp-RenderedMarkdown).jp-RenderedHTMLCommon th,
:not(.jp-RenderedMarkdown).jp-RenderedHTMLCommon tr {
  text-align: right;
}

.jp-RenderedHTMLCommon th {
  font-weight: bold;
}

.jp-RenderedHTMLCommon tbody tr:nth-child(odd) {
  background: var(--jp-layout-color0);
}

.jp-RenderedHTMLCommon tbody tr:nth-child(even) {
  background: var(--jp-rendermime-table-row-background);
}

.jp-RenderedHTMLCommon tbody tr:hover {
  background: var(--jp-rendermime-table-row-hover-background);
}

.jp-RenderedHTMLCommon table {
  margin-bottom: 1em;
}

.jp-RenderedHTMLCommon p {
  text-align: left;
  margin: 0px;
}

.jp-RenderedHTMLCommon p {
  margin-bottom: 1em;
}

.jp-RenderedHTMLCommon img {
  -moz-force-broken-image-icon: 1;
}

/* Restrict to direct children as other images could be nested in other content. */
.jp-RenderedHTMLCommon > img {
  display: block;
  margin-left: 0;
  margin-right: 0;
  margin-bottom: 1em;
}

/* Change color behind transparent images if they need it... */
[data-jp-theme-light='false'] .jp-RenderedImage img.jp-needs-light-background {
  background-color: var(--jp-inverse-layout-color1);
}
[data-jp-theme-light='true'] .jp-RenderedImage img.jp-needs-dark-background {
  background-color: var(--jp-inverse-layout-color1);
}
/* ...or leave it untouched if they don't */
[data-jp-theme-light='false'] .jp-RenderedImage img.jp-needs-dark-background {
}
[data-jp-theme-light='true'] .jp-RenderedImage img.jp-needs-light-background {
}

.jp-RenderedHTMLCommon img,
.jp-RenderedImage img,
.jp-RenderedHTMLCommon svg,
.jp-RenderedSVG svg {
  max-width: 100%;
  height: auto;
}

.jp-RenderedHTMLCommon img.jp-mod-unconfined,
.jp-RenderedImage img.jp-mod-unconfined,
.jp-RenderedHTMLCommon svg.jp-mod-unconfined,
.jp-RenderedSVG svg.jp-mod-unconfined {
  max-width: none;
}

.jp-RenderedHTMLCommon .alert {
  padding: var(--jp-notebook-padding);
  border: var(--jp-border-width) solid transparent;
  border-radius: var(--jp-border-radius);
  margin-bottom: 1em;
}

.jp-RenderedHTMLCommon .alert-info {
  color: var(--jp-info-color0);
  background-color: var(--jp-info-color3);
  border-color: var(--jp-info-color2);
}
.jp-RenderedHTMLCommon .alert-info hr {
  border-color: var(--jp-info-color3);
}
.jp-RenderedHTMLCommon .alert-info > p:last-child,
.jp-RenderedHTMLCommon .alert-info > ul:last-child {
  margin-bottom: 0;
}

.jp-RenderedHTMLCommon .alert-warning {
  color: var(--jp-warn-color0);
  background-color: var(--jp-warn-color3);
  border-color: var(--jp-warn-color2);
}
.jp-RenderedHTMLCommon .alert-warning hr {
  border-color: var(--jp-warn-color3);
}
.jp-RenderedHTMLCommon .alert-warning > p:last-child,
.jp-RenderedHTMLCommon .alert-warning > ul:last-child {
  margin-bottom: 0;
}

.jp-RenderedHTMLCommon .alert-success {
  color: var(--jp-success-color0);
  background-color: var(--jp-success-color3);
  border-color: var(--jp-success-color2);
}
.jp-RenderedHTMLCommon .alert-success hr {
  border-color: var(--jp-success-color3);
}
.jp-RenderedHTMLCommon .alert-success > p:last-child,
.jp-RenderedHTMLCommon .alert-success > ul:last-child {
  margin-bottom: 0;
}

.jp-RenderedHTMLCommon .alert-danger {
  color: var(--jp-error-color0);
  background-color: var(--jp-error-color3);
  border-color: var(--jp-error-color2);
}
.jp-RenderedHTMLCommon .alert-danger hr {
  border-color: var(--jp-error-color3);
}
.jp-RenderedHTMLCommon .alert-danger > p:last-child,
.jp-RenderedHTMLCommon .alert-danger > ul:last-child {
  margin-bottom: 0;
}

.jp-RenderedHTMLCommon blockquote {
  margin: 1em 2em;
  padding: 0 1em;
  border-left: 5px solid var(--jp-border-color2);
}

a.jp-InternalAnchorLink {
  visibility: hidden;
  margin-left: 8px;
  color: var(--md-blue-800);
}

h1:hover .jp-InternalAnchorLink,
h2:hover .jp-InternalAnchorLink,
h3:hover .jp-InternalAnchorLink,
h4:hover .jp-InternalAnchorLink,
h5:hover .jp-InternalAnchorLink,
h6:hover .jp-InternalAnchorLink {
  visibility: visible;
}

.jp-RenderedHTMLCommon kbd {
  background-color: var(--jp-rendermime-table-row-background);
  border: 1px solid var(--jp-border-color0);
  border-bottom-color: var(--jp-border-color2);
  border-radius: 3px;
  box-shadow: inset 0 -1px 0 rgba(0, 0, 0, 0.25);
  display: inline-block;
  font-size: 0.8em;
  line-height: 1em;
  padding: 0.2em 0.5em;
}

/* Most direct children of .jp-RenderedHTMLCommon have a margin-bottom of 1.0.
 * At the bottom of cells this is a bit too much as there is also spacing
 * between cells. Going all the way to 0 gets too tight between markdown and
 * code cells.
 */
.jp-RenderedHTMLCommon > *:last-child {
  margin-bottom: 0.5em;
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

.jp-MimeDocument {
  outline: none;
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

/*-----------------------------------------------------------------------------
| Variables
|----------------------------------------------------------------------------*/

:root {
  --jp-private-filebrowser-button-height: 28px;
  --jp-private-filebrowser-button-width: 48px;
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

.jp-FileBrowser {
  display: flex;
  flex-direction: column;
  color: var(--jp-ui-font-color1);
  background: var(--jp-layout-color1);
  /* This is needed so that all font sizing of children done in ems is
   * relative to this base size */
  font-size: var(--jp-ui-font-size1);
}

.jp-FileBrowser-toolbar.jp-Toolbar {
  border-bottom: none;
  height: auto;
  margin: var(--jp-toolbar-header-margin);
  box-shadow: none;
}

.jp-BreadCrumbs {
  flex: 0 0 auto;
  margin: 8px 12px 8px 12px;
}

.jp-BreadCrumbs-item {
  margin: 0px 2px;
  padding: 0px 2px;
  border-radius: var(--jp-border-radius);
  cursor: pointer;
}

.jp-BreadCrumbs-item:hover {
  background-color: var(--jp-layout-color2);
}

.jp-BreadCrumbs-item:first-child {
  margin-left: 0px;
}

.jp-BreadCrumbs-item.jp-mod-dropTarget {
  background-color: var(--jp-brand-color2);
  opacity: 0.7;
}

/*-----------------------------------------------------------------------------
| Buttons
|----------------------------------------------------------------------------*/

.jp-FileBrowser-toolbar.jp-Toolbar {
  padding: 0px;
  margin: 8px 12px 0px 12px;
}

.jp-FileBrowser-toolbar.jp-Toolbar {
  justify-content: flex-start;
}

.jp-FileBrowser-toolbar.jp-Toolbar .jp-Toolbar-item {
  flex: 0 0 auto;
  padding-left: 0px;
  padding-right: 2px;
}

.jp-FileBrowser-toolbar.jp-Toolbar .jp-ToolbarButtonComponent {
  width: 40px;
}

.jp-FileBrowser-toolbar.jp-Toolbar
  .jp-Toolbar-item:first-child
  .jp-ToolbarButtonComponent {
  width: 72px;
  background: var(--jp-brand-color1);
}

.jp-FileBrowser-toolbar.jp-Toolbar
  .jp-Toolbar-item:first-child
  .jp-ToolbarButtonComponent:focus-visible {
  background-color: var(--jp-brand-color0);
}

.jp-FileBrowser-toolbar.jp-Toolbar
  .jp-Toolbar-item:first-child
  .jp-ToolbarButtonComponent
  .jp-icon3 {
  fill: white;
}

/*-----------------------------------------------------------------------------
| Other styles
|----------------------------------------------------------------------------*/

.jp-FileDialog.jp-mod-conflict input {
  color: var(--jp-error-color1);
}

.jp-FileDialog .jp-new-name-title {
  margin-top: 12px;
}

.jp-LastModified-hidden {
  display: none;
}

.jp-FileBrowser-filterBox {
  padding: 0px;
  flex: 0 0 auto;
  margin: 8px 12px 0px 12px;
}

/*-----------------------------------------------------------------------------
| DirListing
|----------------------------------------------------------------------------*/

.jp-DirListing {
  flex: 1 1 auto;
  display: flex;
  flex-direction: column;
  outline: 0;
}

.jp-DirListing:focus-visible {
  border: 1px solid var(--jp-brand-color1);
}

.jp-DirListing-header {
  flex: 0 0 auto;
  display: flex;
  flex-direction: row;
  overflow: hidden;
  border-top: var(--jp-border-width) solid var(--jp-border-color2);
  border-bottom: var(--jp-border-width) solid var(--jp-border-color1);
  box-shadow: var(--jp-toolbar-box-shadow);
  z-index: 2;
}

.jp-DirListing-headerItem {
  padding: 4px 12px 2px 12px;
  font-weight: 500;
}

.jp-DirListing-headerItem:hover {
  background: var(--jp-layout-color2);
}

.jp-DirListing-headerItem.jp-id-name {
  flex: 1 0 84px;
}

.jp-DirListing-headerItem.jp-id-modified {
  flex: 0 0 112px;
  border-left: var(--jp-border-width) solid var(--jp-border-color2);
  text-align: right;
}

.jp-id-narrow {
  display: none;
  flex: 0 0 5px;
  padding: 4px 4px;
  border-left: var(--jp-border-width) solid var(--jp-border-color2);
  text-align: right;
  color: var(--jp-border-color2);
}

.jp-DirListing-narrow .jp-id-narrow {
  display: block;
}

.jp-DirListing-narrow .jp-id-modified,
.jp-DirListing-narrow .jp-DirListing-itemModified {
  display: none;
}

.jp-DirListing-headerItem.jp-mod-selected {
  font-weight: 600;
}

/* increase specificity to override bundled default */
.jp-DirListing-content {
  flex: 1 1 auto;
  margin: 0;
  padding: 0;
  list-style-type: none;
  overflow: auto;
  background-color: var(--jp-layout-color1);
}

.jp-DirListing-content mark {
  color: var(--jp-ui-font-color0);
  background-color: transparent;
  font-weight: bold;
}

.jp-DirListing-content .jp-DirListing-item.jp-mod-selected mark {
  color: var(--jp-ui-inverse-font-color0);
}

/* Style the directory listing content when a user drops a file to upload */
.jp-DirListing.jp-mod-native-drop .jp-DirListing-content {
  outline: 5px dashed rgba(128, 128, 128, 0.5);
  outline-offset: -10px;
  cursor: copy;
}

.jp-DirListing-item {
  display: flex;
  flex-direction: row;
  padding: 4px 12px;
  -webkit-user-select: none;
  -moz-user-select: none;
  -ms-user-select: none;
  user-select: none;
}

.jp-DirListing-item[data-is-dot] {
  opacity: 75%;
}

.jp-DirListing-item.jp-mod-selected {
  color: var(--jp-ui-inverse-font-color1);
  background: var(--jp-brand-color1);
}

.jp-DirListing-item.jp-mod-dropTarget {
  background: var(--jp-brand-color3);
}

.jp-DirListing-item:hover:not(.jp-mod-selected) {
  background: var(--jp-layout-color2);
}

.jp-DirListing-itemIcon {
  flex: 0 0 20px;
  margin-right: 4px;
}

.jp-DirListing-itemText {
  flex: 1 0 64px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  user-select: none;
}

.jp-DirListing-itemModified {
  flex: 0 0 125px;
  text-align: right;
}

.jp-DirListing-editor {
  flex: 1 0 64px;
  outline: none;
  border: none;
}

.jp-DirListing-item.jp-mod-running .jp-DirListing-itemIcon:before {
  color: var(--jp-success-color1);
  content: '\25CF';
  font-size: 8px;
  position: absolute;
  left: -8px;
}

.jp-DirListing-item.jp-mod-running.jp-mod-selected
  .jp-DirListing-itemIcon:before {
  color: var(--jp-ui-inverse-font-color1);
}

.jp-DirListing-item.lm-mod-drag-image,
.jp-DirListing-item.jp-mod-selected.lm-mod-drag-image {
  font-size: var(--jp-ui-font-size1);
  padding-left: 4px;
  margin-left: 4px;
  width: 160px;
  background-color: var(--jp-ui-inverse-font-color2);
  box-shadow: var(--jp-elevation-z2);
  border-radius: 0px;
  color: var(--jp-ui-font-color1);
  transform: translateX(-40%) translateY(-58%);
}

.jp-DirListing-deadSpace {
  flex: 1 1 auto;
  margin: 0;
  padding: 0;
  list-style-type: none;
  overflow: auto;
  background-color: var(--jp-layout-color1);
}

.jp-Document {
  min-width: 120px;
  min-height: 120px;
  outline: none;
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

/*-----------------------------------------------------------------------------
| Private CSS variables
|----------------------------------------------------------------------------*/

:root {
}

/*-----------------------------------------------------------------------------
| Main OutputArea
| OutputArea has a list of Outputs
|----------------------------------------------------------------------------*/

.jp-OutputArea {
  overflow-y: auto;
}

.jp-OutputArea-child {
  display: flex;
  flex-direction: row;
}

body[data-format='mobile'] .jp-OutputArea-child {
  flex-direction: column;
}

.jp-OutputPrompt {
  flex: 0 0 var(--jp-cell-prompt-width);
  color: var(--jp-cell-outprompt-font-color);
  font-family: var(--jp-cell-prompt-font-family);
  padding: var(--jp-code-padding);
  letter-spacing: var(--jp-cell-prompt-letter-spacing);
  line-height: var(--jp-code-line-height);
  font-size: var(--jp-code-font-size);
  border: var(--jp-border-width) solid transparent;
  opacity: var(--jp-cell-prompt-opacity);
  /* Right align prompt text, don't wrap to handle large prompt numbers */
  text-align: right;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  /* Disable text selection */
  -webkit-user-select: none;
  -moz-user-select: none;
  -ms-user-select: none;
  user-select: none;
}

body[data-format='mobile'] .jp-OutputPrompt {
  flex: 0 0 auto;
  text-align: left;
}

.jp-OutputArea-output {
  height: auto;
  overflow: auto;
  user-select: text;
  -moz-user-select: text;
  -webkit-user-select: text;
  -ms-user-select: text;
}

.jp-OutputArea-child .jp-OutputArea-output {
  flex-grow: 1;
  flex-shrink: 1;
}

body[data-format='mobile'] .jp-OutputArea-child .jp-OutputArea-output {
  margin-left: var(--jp-notebook-padding);
}

/**
 * Isolated output.
 */
.jp-OutputArea-output.jp-mod-isolated {
  width: 100%;
  display: block;
}

/*
When drag events occur, `p-mod-override-cursor` is added to the body.
Because iframes steal all cursor events, the following two rules are necessary
to suppress pointer events while resize drags are occurring. There may be a
better solution to this problem.
*/
body.lm-mod-override-cursor .jp-OutputArea-output.jp-mod-isolated {
  position: relative;
}

body.lm-mod-override-cursor .jp-OutputArea-output.jp-mod-isolated:before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: transparent;
}

/* pre */

.jp-OutputArea-output pre {
  border: none;
  margin: 0px;
  padding: 0px;
  overflow-x: auto;
  overflow-y: auto;
  word-break: break-all;
  word-wrap: break-word;
  white-space: pre-wrap;
}

/* tables */

.jp-OutputArea-output.jp-RenderedHTMLCommon table {
  margin-left: 0;
  margin-right: 0;
}

/* description lists */

.jp-OutputArea-output dl,
.jp-OutputArea-output dt,
.jp-OutputArea-output dd {
  display: block;
}

.jp-OutputArea-output dl {
  width: 100%;
  overflow: hidden;
  padding: 0;
  margin: 0;
}

.jp-OutputArea-output dt {
  font-weight: bold;
  float: left;
  width: 20%;
  padding: 0;
  margin: 0;
}

.jp-OutputArea-output dd {
  float: left;
  width: 80%;
  padding: 0;
  margin: 0;
}

/* Hide the gutter in case of
 *  - nested output areas (e.g. in the case of output widgets)
 *  - mirrored output areas
 */
.jp-OutputArea .jp-OutputArea .jp-OutputArea-prompt {
  display: none;
}

/*-----------------------------------------------------------------------------
| executeResult is added to any Output-result for the display of the object
| returned by a cell
|----------------------------------------------------------------------------*/

.jp-OutputArea-output.jp-OutputArea-executeResult {
  margin-left: 0px;
  flex: 1 1 auto;
}

/* Text output with the Out[] prompt needs a top padding to match the
 * alignment of the Out[] prompt itself.
 */
.jp-OutputArea-executeResult .jp-RenderedText.jp-OutputArea-output {
  padding-top: var(--jp-code-padding);
  border-top: var(--jp-border-width) solid transparent;
}

/*-----------------------------------------------------------------------------
| The Stdin output
|----------------------------------------------------------------------------*/

.jp-OutputArea-stdin {
  line-height: var(--jp-code-line-height);
  padding-top: var(--jp-code-padding);
  display: flex;
}

.jp-Stdin-prompt {
  color: var(--jp-content-font-color0);
  padding-right: var(--jp-code-padding);
  vertical-align: baseline;
  flex: 0 0 auto;
}

.jp-Stdin-input {
  font-family: var(--jp-code-font-family);
  font-size: inherit;
  color: inherit;
  background-color: inherit;
  width: 42%;
  min-width: 200px;
  /* make sure input baseline aligns with prompt */
  vertical-align: baseline;
  /* padding + margin = 0.5em between prompt and cursor */
  padding: 0em 0.25em;
  margin: 0em 0.25em;
  flex: 0 0 70%;
}

.jp-Stdin-input:focus {
  box-shadow: none;
}

/*-----------------------------------------------------------------------------
| Output Area View
|----------------------------------------------------------------------------*/

.jp-LinkedOutputView .jp-OutputArea {
  height: 100%;
  display: block;
}

.jp-LinkedOutputView .jp-OutputArea-output:only-child {
  height: 100%;
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

.jp-Collapser {
  flex: 0 0 var(--jp-cell-collapser-width);
  padding: 0px;
  margin: 0px;
  border: none;
  outline: none;
  background: transparent;
  border-radius: var(--jp-border-radius);
  opacity: 1;
}

.jp-Collapser-child {
  display: block;
  width: 100%;
  box-sizing: border-box;
  /* height: 100% doesn't work because the height of its parent is computed from content */
  position: absolute;
  top: 0px;
  bottom: 0px;
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

/*-----------------------------------------------------------------------------
| Header/Footer
|----------------------------------------------------------------------------*/

/* Hidden by zero height by default */
.jp-CellHeader,
.jp-CellFooter {
  height: 0px;
  width: 100%;
  padding: 0px;
  margin: 0px;
  border: none;
  outline: none;
  background: transparent;
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

/*-----------------------------------------------------------------------------
| Input
|----------------------------------------------------------------------------*/

/* All input areas */
.jp-InputArea {
  display: flex;
  flex-direction: row;
  overflow: hidden;
}

body[data-format='mobile'] .jp-InputArea {
  flex-direction: column;
}

.jp-InputArea-editor {
  flex: 1 1 auto;
  overflow: hidden;
}

.jp-InputArea-editor {
  /* This is the non-active, default styling */
  border: var(--jp-border-width) solid var(--jp-cell-editor-border-color);
  border-radius: 0px;
  background: var(--jp-cell-editor-background);
}

body[data-format='mobile'] .jp-InputArea-editor {
  margin-left: var(--jp-notebook-padding);
}

.jp-InputPrompt {
  flex: 0 0 var(--jp-cell-prompt-width);
  color: var(--jp-cell-inprompt-font-color);
  font-family: var(--jp-cell-prompt-font-family);
  padding: var(--jp-code-padding);
  letter-spacing: var(--jp-cell-prompt-letter-spacing);
  opacity: var(--jp-cell-prompt-opacity);
  line-height: var(--jp-code-line-height);
  font-size: var(--jp-code-font-size);
  border: var(--jp-border-width) solid transparent;
  opacity: var(--jp-cell-prompt-opacity);
  /* Right align prompt text, don't wrap to handle large prompt numbers */
  text-align: right;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  /* Disable text selection */
  -webkit-user-select: none;
  -moz-user-select: none;
  -ms-user-select: none;
  user-select: none;
}

body[data-format='mobile'] .jp-InputPrompt {
  flex: 0 0 auto;
  text-align: left;
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

/*-----------------------------------------------------------------------------
| Placeholder
|----------------------------------------------------------------------------*/

.jp-Placeholder {
  display: flex;
  flex-direction: row;
  flex: 1 1 auto;
}

.jp-Placeholder-prompt {
  box-sizing: border-box;
}

.jp-Placeholder-content {
  flex: 1 1 auto;
  border: none;
  background: transparent;
  height: 20px;
  box-sizing: border-box;
}

.jp-Placeholder-content .jp-MoreHorizIcon {
  width: 32px;
  height: 16px;
  border: 1px solid transparent;
  border-radius: var(--jp-border-radius);
}

.jp-Placeholder-content .jp-MoreHorizIcon:hover {
  border: 1px solid var(--jp-border-color1);
  box-shadow: 0px 0px 2px 0px rgba(0, 0, 0, 0.25);
  background-color: var(--jp-layout-color0);
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

/*-----------------------------------------------------------------------------
| Private CSS variables
|----------------------------------------------------------------------------*/

:root {
  --jp-private-cell-scrolling-output-offset: 5px;
}

/*-----------------------------------------------------------------------------
| Cell
|----------------------------------------------------------------------------*/

.jp-Cell {
  padding: var(--jp-cell-padding);
  margin: 0px;
  border: none;
  outline: none;
  background: transparent;
}

/*-----------------------------------------------------------------------------
| Common input/output
|----------------------------------------------------------------------------*/

.jp-Cell-inputWrapper,
.jp-Cell-outputWrapper {
  display: flex;
  flex-direction: row;
  padding: 0px;
  margin: 0px;
  /* Added to reveal the box-shadow on the input and output collapsers. */
  overflow: visible;
}

/* Only input/output areas inside cells */
.jp-Cell-inputArea,
.jp-Cell-outputArea {
  flex: 1 1 auto;
}

/*-----------------------------------------------------------------------------
| Collapser
|----------------------------------------------------------------------------*/

/* Make the output collapser disappear when there is not output, but do so
 * in a manner that leaves it in the layout and preserves its width.
 */
.jp-Cell.jp-mod-noOutputs .jp-Cell-outputCollapser {
  border: none !important;
  background: transparent !important;
}

.jp-Cell:not(.jp-mod-noOutputs) .jp-Cell-outputCollapser {
  min-height: var(--jp-cell-collapser-min-height);
}

/*-----------------------------------------------------------------------------
| Output
|----------------------------------------------------------------------------*/

/* Put a space between input and output when there IS output */
.jp-Cell:not(.jp-mod-noOutputs) .jp-Cell-outputWrapper {
  margin-top: 5px;
}

.jp-CodeCell.jp-mod-outputsScrolled .jp-Cell-outputArea {
  overflow-y: auto;
  max-height: 200px;
  box-shadow: inset 0 0 6px 2px rgba(0, 0, 0, 0.3);
  margin-left: var(--jp-private-cell-scrolling-output-offset);
}

.jp-CodeCell.jp-mod-outputsScrolled .jp-OutputArea-prompt {
  flex: 0 0
    calc(
      var(--jp-cell-prompt-width) -
        var(--jp-private-cell-scrolling-output-offset)
    );
}

/*-----------------------------------------------------------------------------
| CodeCell
|----------------------------------------------------------------------------*/

/*-----------------------------------------------------------------------------
| MarkdownCell
|----------------------------------------------------------------------------*/

.jp-MarkdownOutput {
  flex: 1 1 auto;
  margin-top: 0;
  margin-bottom: 0;
  padding-left: var(--jp-code-padding);
}

.jp-MarkdownOutput.jp-RenderedHTMLCommon {
  overflow: auto;
}

.jp-showHiddenCellsButton {
  margin-left: calc(var(--jp-cell-prompt-width) + 2 * var(--jp-code-padding));
  margin-top: var(--jp-code-padding);
  border: 1px solid var(--jp-border-color2);
  background-color: var(--jp-border-color3) !important;
  color: var(--jp-content-font-color0) !important;
}

.jp-showHiddenCellsButton:hover {
  background-color: var(--jp-border-color2) !important;
}

.jp-collapseHeadingButton {
  display: none;
}

.jp-MarkdownCell:hover .jp-collapseHeadingButton {
  display: flex;
  min-height: var(--jp-cell-collapser-min-height);
  position: absolute;
  right: 0;
  top: 0;
  bottom: 0;
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

/*-----------------------------------------------------------------------------
| Variables
|----------------------------------------------------------------------------*/

/*-----------------------------------------------------------------------------

/*-----------------------------------------------------------------------------
| Styles
|----------------------------------------------------------------------------*/

.jp-NotebookPanel-toolbar {
  padding: 2px;
}

.jp-Toolbar-item.jp-Notebook-toolbarCellType .jp-select-wrapper.jp-mod-focused {
  border: none;
  box-shadow: none;
}

.jp-Notebook-toolbarCellTypeDropdown select {
  height: 24px;
  font-size: var(--jp-ui-font-size1);
  line-height: 14px;
  border-radius: 0;
  display: block;
}

.jp-Notebook-toolbarCellTypeDropdown span {
  top: 5px !important;
}

/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

/*-----------------------------------------------------------------------------
| Private CSS variables
|----------------------------------------------------------------------------*/

:root {
  --jp-private-notebook-dragImage-width: 304px;
  --jp-private-notebook-dragImage-height: 36px;
  --jp-private-notebook-selected-color: var(--md-blue-400);
  --jp-private-notebook-active-color: var(--md-green-400);
}

/*-----------------------------------------------------------------------------
| Imports
|----------------------------------------------------------------------------*/

/*-----------------------------------------------------------------------------
| Notebook
|----------------------------------------------------------------------------*/

.jp-NotebookPanel {
  display: block;
  height: 100%;
}

.jp-NotebookPanel.jp-Document {
  min-width: 240px;
  min-height: 120px;
}

.jp-Notebook {
  padding: var(--jp-notebook-padding);
  outline: none;
  overflow: auto;
  background: var(--jp-layout-color0);
}

.jp-Notebook.jp-mod-scrollPastEnd::after {
  display: block;
  content: '';
  min-height: var(--jp-notebook-scroll-padding);
}

.jp-MainAreaWidget-ContainStrict .jp-Notebook * {
  contain: strict;
}

.jp-Notebook-render * {
  contain: none !important;
}

.jp-Notebook .jp-Cell {
  overflow: visible;
}

.jp-Notebook .jp-Cell .jp-InputPrompt {
  cursor: move;
  float: left;
}

/*-----------------------------------------------------------------------------
| Notebook state related styling
|
| The notebook and cells each have states, here are the possibilities:
|
| - Notebook
|   - Command
|   - Edit
| - Cell
|   - None
|   - Active (only one can be active)
|   - Selected (the cells actions are applied to)
|   - Multiselected (when multiple selected, the cursor)
|   - No outputs
|----------------------------------------------------------------------------*/

/* Command or edit modes */

.jp-Notebook .jp-Cell:not(.jp-mod-active) .jp-InputPrompt {
  opacity: var(--jp-cell-prompt-not-active-opacity);
  color: var(--jp-cell-prompt-not-active-font-color);
}

.jp-Notebook .jp-Cell:not(.jp-mod-active) .jp-OutputPrompt {
  opacity: var(--jp-cell-prompt-not-active-opacity);
  color: var(--jp-cell-prompt-not-active-font-color);
}

/* cell is active */
.jp-Notebook .jp-Cell.jp-mod-active .jp-Collapser {
  background: var(--jp-brand-color1);
}

/* cell is dirty */
.jp-Notebook .jp-Cell.jp-mod-dirty .jp-InputPrompt {
  color: var(--jp-warn-color1);
}
.jp-Notebook .jp-Cell.jp-mod-dirty .jp-InputPrompt:before {
  color: var(--jp-warn-color1);
  content: '•';
}

.jp-Notebook .jp-Cell.jp-mod-active.jp-mod-dirty .jp-Collapser {
  background: var(--jp-warn-color1);
}

/* collapser is hovered */
.jp-Notebook .jp-Cell .jp-Collapser:hover {
  box-shadow: var(--jp-elevation-z2);
  background: var(--jp-brand-color1);
  opacity: var(--jp-cell-collapser-not-active-hover-opacity);
}

/* cell is active and collapser is hovered */
.jp-Notebook .jp-Cell.jp-mod-active .jp-Collapser:hover {
  background: var(--jp-brand-color0);
  opacity: 1;
}

/* Command mode */

.jp-Notebook.jp-mod-commandMode .jp-Cell.jp-mod-selected {
  background: var(--jp-notebook-multiselected-color);
}

.jp-Notebook.jp-mod-commandMode
  .jp-Cell.jp-mod-active.jp-mod-selected:not(.jp-mod-multiSelected) {
  background: transparent;
}

/* Edit mode */

.jp-Notebook.jp-mod-editMode .jp-Cell.jp-mod-active .jp-InputArea-editor {
  border: var(--jp-border-width) solid var(--jp-cell-editor-active-border-color);
  box-shadow: var(--jp-input-box-shadow);
  background-color: var(--jp-cell-editor-active-background);
}

/*-----------------------------------------------------------------------------
| Notebook drag and drop
|----------------------------------------------------------------------------*/

.jp-Notebook-cell.jp-mod-dropSource {
  opacity: 0.5;
}

.jp-Notebook-cell.jp-mod-dropTarget,
.jp-Notebook.jp-mod-commandMode
  .jp-Notebook-cell.jp-mod-active.jp-mod-selected.jp-mod-dropTarget {
  border-top-color: var(--jp-private-notebook-selected-color);
  border-top-style: solid;
  border-top-width: 2px;
}

.jp-dragImage {
  display: block;
  flex-direction: row;
  width: var(--jp-private-notebook-dragImage-width);
  height: var(--jp-private-notebook-dragImage-height);
  border: var(--jp-border-width) solid var(--jp-cell-editor-border-color);
  background: var(--jp-cell-editor-background);
  overflow: visible;
}

.jp-dragImage-singlePrompt {
  box-shadow: 2px 2px 4px 0px rgba(0, 0, 0, 0.12);
}

.jp-dragImage .jp-dragImage-content {
  flex: 1 1 auto;
  z-index: 2;
  font-size: var(--jp-code-font-size);
  font-family: var(--jp-code-font-family);
  line-height: var(--jp-code-line-height);
  padding: var(--jp-code-padding);
  border: var(--jp-border-width) solid var(--jp-cell-editor-border-color);
  background: var(--jp-cell-editor-background-color);
  color: var(--jp-content-font-color3);
  text-align: left;
  margin: 4px 4px 4px 0px;
}

.jp-dragImage .jp-dragImage-prompt {
  flex: 0 0 auto;
  min-width: 36px;
  color: var(--jp-cell-inprompt-font-color);
  padding: var(--jp-code-padding);
  padding-left: 12px;
  font-family: var(--jp-cell-prompt-font-family);
  letter-spacing: var(--jp-cell-prompt-letter-spacing);
  line-height: 1.9;
  font-size: var(--jp-code-font-size);
  border: var(--jp-border-width) solid transparent;
}

.jp-dragImage-multipleBack {
  z-index: -1;
  position: absolute;
  height: 32px;
  width: 300px;
  top: 8px;
  left: 8px;
  background: var(--jp-layout-color2);
  border: var(--jp-border-width) solid var(--jp-input-border-color);
  box-shadow: 2px 2px 4px 0px rgba(0, 0, 0, 0.12);
}

/*-----------------------------------------------------------------------------
| Cell toolbar
|----------------------------------------------------------------------------*/

.jp-NotebookTools {
  display: block;
  min-width: var(--jp-sidebar-min-width);
  color: var(--jp-ui-font-color1);
  background: var(--jp-layout-color1);
  /* This is needed so that all font sizing of children done in ems is
    * relative to this base size */
  font-size: var(--jp-ui-font-size1);
  overflow: auto;
}

.jp-NotebookTools-tool {
  padding: 0px 12px 0 12px;
}

.jp-ActiveCellTool {
  padding: 12px;
  background-color: var(--jp-layout-color1);
  border-top: none !important;
}

.jp-ActiveCellTool .jp-InputArea-prompt {
  flex: 0 0 auto;
  padding-left: 0px;
}

.jp-ActiveCellTool .jp-InputArea-editor {
  flex: 1 1 auto;
  background: var(--jp-cell-editor-background);
  border-color: var(--jp-cell-editor-border-color);
}

.jp-ActiveCellTool .jp-InputArea-editor .CodeMirror {
  background: transparent;
}

.jp-MetadataEditorTool {
  flex-direction: column;
  padding: 12px 0px 12px 0px;
}

.jp-RankedPanel > :not(:first-child) {
  margin-top: 12px;
}

.jp-KeySelector select.jp-mod-styled {
  font-size: var(--jp-ui-font-size1);
  color: var(--jp-ui-font-color0);
  border: var(--jp-border-width) solid var(--jp-border-color1);
}

.jp-KeySelector label,
.jp-MetadataEditorTool label {
  line-height: 1.4;
}

.jp-NotebookTools .jp-select-wrapper {
  margin-top: 4px;
  margin-bottom: 0px;
}

.jp-NotebookTools .jp-Collapse {
  margin-top: 16px;
}

/*-----------------------------------------------------------------------------
| Presentation Mode (.jp-mod-presentationMode)
|----------------------------------------------------------------------------*/

.jp-mod-presentationMode .jp-Notebook {
  --jp-content-font-size1: var(--jp-content-presentation-font-size1);
  --jp-code-font-size: var(--jp-code-presentation-font-size);
}

.jp-mod-presentationMode .jp-Notebook .jp-Cell .jp-InputPrompt,
.jp-mod-presentationMode .jp-Notebook .jp-Cell .jp-OutputPrompt {
  flex: 0 0 110px;
}

/*-----------------------------------------------------------------------------
| Placeholder
|----------------------------------------------------------------------------*/

.jp-Cell-Placeholder {
  padding-left: 55px;
}

.jp-Cell-Placeholder-wrapper {
  background: #fff;
  border: 1px solid;
  border-color: #e5e6e9 #dfe0e4 #d0d1d5;
  border-radius: 4px;
  -webkit-border-radius: 4px;
  margin: 10px 15px;
}

.jp-Cell-Placeholder-wrapper-inner {
  padding: 15px;
  position: relative;
}

.jp-Cell-Placeholder-wrapper-body {
  background-repeat: repeat;
  background-size: 50% auto;
}

.jp-Cell-Placeholder-wrapper-body div {
  background: #f6f7f8;
  background-image: -webkit-linear-gradient(
    left,
    #f6f7f8 0%,
    #edeef1 20%,
    #f6f7f8 40%,
    #f6f7f8 100%
  );
  background-repeat: no-repeat;
  background-size: 800px 104px;
  height: 104px;
  position: relative;
}

.jp-Cell-Placeholder-wrapper-body div {
  position: absolute;
  right: 15px;
  left: 15px;
  top: 15px;
}

div.jp-Cell-Placeholder-h1 {
  top: 20px;
  height: 20px;
  left: 15px;
  width: 150px;
}

div.jp-Cell-Placeholder-h2 {
  left: 15px;
  top: 50px;
  height: 10px;
  width: 100px;
}

div.jp-Cell-Placeholder-content-1,
div.jp-Cell-Placeholder-content-2,
div.jp-Cell-Placeholder-content-3 {
  left: 15px;
  right: 15px;
  height: 10px;
}

div.jp-Cell-Placeholder-content-1 {
  top: 100px;
}

div.jp-Cell-Placeholder-content-2 {
  top: 120px;
}

div.jp-Cell-Placeholder-content-3 {
  top: 140px;
}

</style>

    <style type="text/css">
/*-----------------------------------------------------------------------------
| Copyright (c) Jupyter Development Team.
| Distributed under the terms of the Modified BSD License.
|----------------------------------------------------------------------------*/

/*
The following CSS variables define the main, public API for styling JupyterLab.
These variables should be used by all plugins wherever possible. In other
words, plugins should not define custom colors, sizes, etc unless absolutely
necessary. This enables users to change the visual theme of JupyterLab
by changing these variables.

Many variables appear in an ordered sequence (0,1,2,3). These sequences
are designed to work well together, so for example, `--jp-border-color1` should
be used with `--jp-layout-color1`. The numbers have the following meanings:

* 0: super-primary, reserved for special emphasis
* 1: primary, most important under normal situations
* 2: secondary, next most important under normal situations
* 3: tertiary, next most important under normal situations

Throughout JupyterLab, we are mostly following principles from Google's
Material Design when selecting colors. We are not, however, following
all of MD as it is not optimized for dense, information rich UIs.
*/

:root {
  /* Elevation
   *
   * We style box-shadows using Material Design's idea of elevation. These particular numbers are taken from here:
   *
   * https://github.com/material-components/material-components-web
   * https://material-components-web.appspot.com/elevation.html
   */

  --jp-shadow-base-lightness: 0;
  --jp-shadow-umbra-color: rgba(
    var(--jp-shadow-base-lightness),
    var(--jp-shadow-base-lightness),
    var(--jp-shadow-base-lightness),
    0.2
  );
  --jp-shadow-penumbra-color: rgba(
    var(--jp-shadow-base-lightness),
    var(--jp-shadow-base-lightness),
    var(--jp-shadow-base-lightness),
    0.14
  );
  --jp-shadow-ambient-color: rgba(
    var(--jp-shadow-base-lightness),
    var(--jp-shadow-base-lightness),
    var(--jp-shadow-base-lightness),
    0.12
  );
  --jp-elevation-z0: none;
  --jp-elevation-z1: 0px 2px 1px -1px var(--jp-shadow-umbra-color),
    0px 1px 1px 0px var(--jp-shadow-penumbra-color),
    0px 1px 3px 0px var(--jp-shadow-ambient-color);
  --jp-elevation-z2: 0px 3px 1px -2px var(--jp-shadow-umbra-color),
    0px 2px 2px 0px var(--jp-shadow-penumbra-color),
    0px 1px 5px 0px var(--jp-shadow-ambient-color);
  --jp-elevation-z4: 0px 2px 4px -1px var(--jp-shadow-umbra-color),
    0px 4px 5px 0px var(--jp-shadow-penumbra-color),
    0px 1px 10px 0px var(--jp-shadow-ambient-color);
  --jp-elevation-z6: 0px 3px 5px -1px var(--jp-shadow-umbra-color),
    0px 6px 10px 0px var(--jp-shadow-penumbra-color),
    0px 1px 18px 0px var(--jp-shadow-ambient-color);
  --jp-elevation-z8: 0px 5px 5px -3px var(--jp-shadow-umbra-color),
    0px 8px 10px 1px var(--jp-shadow-penumbra-color),
    0px 3px 14px 2px var(--jp-shadow-ambient-color);
  --jp-elevation-z12: 0px 7px 8px -4px var(--jp-shadow-umbra-color),
    0px 12px 17px 2px var(--jp-shadow-penumbra-color),
    0px 5px 22px 4px var(--jp-shadow-ambient-color);
  --jp-elevation-z16: 0px 8px 10px -5px var(--jp-shadow-umbra-color),
    0px 16px 24px 2px var(--jp-shadow-penumbra-color),
    0px 6px 30px 5px var(--jp-shadow-ambient-color);
  --jp-elevation-z20: 0px 10px 13px -6px var(--jp-shadow-umbra-color),
    0px 20px 31px 3px var(--jp-shadow-penumbra-color),
    0px 8px 38px 7px var(--jp-shadow-ambient-color);
  --jp-elevation-z24: 0px 11px 15px -7px var(--jp-shadow-umbra-color),
    0px 24px 38px 3px var(--jp-shadow-penumbra-color),
    0px 9px 46px 8px var(--jp-shadow-ambient-color);

  /* Borders
   *
   * The following variables, specify the visual styling of borders in JupyterLab.
   */

  --jp-border-width: 1px;
  --jp-border-color0: var(--md-grey-400);
  --jp-border-color1: var(--md-grey-400);
  --jp-border-color2: var(--md-grey-300);
  --jp-border-color3: var(--md-grey-200);
  --jp-border-radius: 2px;

  /* UI Fonts
   *
   * The UI font CSS variables are used for the typography all of the JupyterLab
   * user interface elements that are not directly user generated content.
   *
   * The font sizing here is done assuming that the body font size of --jp-ui-font-size1
   * is applied to a parent element. When children elements, such as headings, are sized
   * in em all things will be computed relative to that body size.
   */

  --jp-ui-font-scale-factor: 1.2;
  --jp-ui-font-size0: 0.83333em;
  --jp-ui-font-size1: 13px; /* Base font size */
  --jp-ui-font-size2: 1.2em;
  --jp-ui-font-size3: 1.44em;

  --jp-ui-font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica,
    Arial, sans-serif, 'Apple Color Emoji', 'Segoe UI Emoji', 'Segoe UI Symbol';

  /*
   * Use these font colors against the corresponding main layout colors.
   * In a light theme, these go from dark to light.
   */

  /* Defaults use Material Design specification */
  --jp-ui-font-color0: rgba(0, 0, 0, 1);
  --jp-ui-font-color1: rgba(0, 0, 0, 0.87);
  --jp-ui-font-color2: rgba(0, 0, 0, 0.54);
  --jp-ui-font-color3: rgba(0, 0, 0, 0.38);

  /*
   * Use these against the brand/accent/warn/error colors.
   * These will typically go from light to darker, in both a dark and light theme.
   */

  --jp-ui-inverse-font-color0: rgba(255, 255, 255, 1);
  --jp-ui-inverse-font-color1: rgba(255, 255, 255, 1);
  --jp-ui-inverse-font-color2: rgba(255, 255, 255, 0.7);
  --jp-ui-inverse-font-color3: rgba(255, 255, 255, 0.5);

  /* Content Fonts
   *
   * Content font variables are used for typography of user generated content.
   *
   * The font sizing here is done assuming that the body font size of --jp-content-font-size1
   * is applied to a parent element. When children elements, such as headings, are sized
   * in em all things will be computed relative to that body size.
   */

  --jp-content-line-height: 1.6;
  --jp-content-font-scale-factor: 1.2;
  --jp-content-font-size0: 0.83333em;
  --jp-content-font-size1: 14px; /* Base font size */
  --jp-content-font-size2: 1.2em;
  --jp-content-font-size3: 1.44em;
  --jp-content-font-size4: 1.728em;
  --jp-content-font-size5: 2.0736em;

  /* This gives a magnification of about 125% in presentation mode over normal. */
  --jp-content-presentation-font-size1: 17px;

  --jp-content-heading-line-height: 1;
  --jp-content-heading-margin-top: 1.2em;
  --jp-content-heading-margin-bottom: 0.8em;
  --jp-content-heading-font-weight: 500;

  /* Defaults use Material Design specification */
  --jp-content-font-color0: rgba(0, 0, 0, 1);
  --jp-content-font-color1: rgba(0, 0, 0, 0.87);
  --jp-content-font-color2: rgba(0, 0, 0, 0.54);
  --jp-content-font-color3: rgba(0, 0, 0, 0.38);

  --jp-content-link-color: var(--md-blue-700);

  --jp-content-font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI',
    Helvetica, Arial, sans-serif, 'Apple Color Emoji', 'Segoe UI Emoji',
    'Segoe UI Symbol';

  /*
   * Code Fonts
   *
   * Code font variables are used for typography of code and other monospaces content.
   */

  --jp-code-font-size: 13px;
  --jp-code-line-height: 1.3077; /* 17px for 13px base */
  --jp-code-padding: 5px; /* 5px for 13px base, codemirror highlighting needs integer px value */
  --jp-code-font-family-default: Menlo, Consolas, 'DejaVu Sans Mono', monospace;
  --jp-code-font-family: var(--jp-code-font-family-default);

  /* This gives a magnification of about 125% in presentation mode over normal. */
  --jp-code-presentation-font-size: 16px;

  /* may need to tweak cursor width if you change font size */
  --jp-code-cursor-width0: 1.4px;
  --jp-code-cursor-width1: 2px;
  --jp-code-cursor-width2: 4px;

  /* Layout
   *
   * The following are the main layout colors use in JupyterLab. In a light
   * theme these would go from light to dark.
   */

  --jp-layout-color0: white;
  --jp-layout-color1: white;
  --jp-layout-color2: var(--md-grey-200);
  --jp-layout-color3: var(--md-grey-400);
  --jp-layout-color4: var(--md-grey-600);

  /* Inverse Layout
   *
   * The following are the inverse layout colors use in JupyterLab. In a light
   * theme these would go from dark to light.
   */

  --jp-inverse-layout-color0: #111111;
  --jp-inverse-layout-color1: var(--md-grey-900);
  --jp-inverse-layout-color2: var(--md-grey-800);
  --jp-inverse-layout-color3: var(--md-grey-700);
  --jp-inverse-layout-color4: var(--md-grey-600);

  /* Brand/accent */

  --jp-brand-color0: var(--md-blue-900);
  --jp-brand-color1: var(--md-blue-700);
  --jp-brand-color2: var(--md-blue-300);
  --jp-brand-color3: var(--md-blue-100);
  --jp-brand-color4: var(--md-blue-50);

  --jp-accent-color0: var(--md-green-900);
  --jp-accent-color1: var(--md-green-700);
  --jp-accent-color2: var(--md-green-300);
  --jp-accent-color3: var(--md-green-100);

  /* State colors (warn, error, success, info) */

  --jp-warn-color0: var(--md-orange-900);
  --jp-warn-color1: var(--md-orange-700);
  --jp-warn-color2: var(--md-orange-300);
  --jp-warn-color3: var(--md-orange-100);

  --jp-error-color0: var(--md-red-900);
  --jp-error-color1: var(--md-red-700);
  --jp-error-color2: var(--md-red-300);
  --jp-error-color3: var(--md-red-100);

  --jp-success-color0: var(--md-green-900);
  --jp-success-color1: var(--md-green-700);
  --jp-success-color2: var(--md-green-300);
  --jp-success-color3: var(--md-green-100);

  --jp-info-color0: var(--md-cyan-900);
  --jp-info-color1: var(--md-cyan-700);
  --jp-info-color2: var(--md-cyan-300);
  --jp-info-color3: var(--md-cyan-100);

  /* Cell specific styles */

  --jp-cell-padding: 5px;

  --jp-cell-collapser-width: 8px;
  --jp-cell-collapser-min-height: 20px;
  --jp-cell-collapser-not-active-hover-opacity: 0.6;

  --jp-cell-editor-background: var(--md-grey-100);
  --jp-cell-editor-border-color: var(--md-grey-300);
  --jp-cell-editor-box-shadow: inset 0 0 2px var(--md-blue-300);
  --jp-cell-editor-active-background: var(--jp-layout-color0);
  --jp-cell-editor-active-border-color: var(--jp-brand-color1);

  --jp-cell-prompt-width: 64px;
  --jp-cell-prompt-font-family: var(--jp-code-font-family-default);
  --jp-cell-prompt-letter-spacing: 0px;
  --jp-cell-prompt-opacity: 1;
  --jp-cell-prompt-not-active-opacity: 0.5;
  --jp-cell-prompt-not-active-font-color: var(--md-grey-700);
  /* A custom blend of MD grey and blue 600
   * See https://meyerweb.com/eric/tools/color-blend/#546E7A:1E88E5:5:hex */
  --jp-cell-inprompt-font-color: #307fc1;
  /* A custom blend of MD grey and orange 600
   * https://meyerweb.com/eric/tools/color-blend/#546E7A:F4511E:5:hex */
  --jp-cell-outprompt-font-color: #bf5b3d;

  /* Notebook specific styles */

  --jp-notebook-padding: 10px;
  --jp-notebook-select-background: var(--jp-layout-color1);
  --jp-notebook-multiselected-color: var(--md-blue-50);

  /* The scroll padding is calculated to fill enough space at the bottom of the
  notebook to show one single-line cell (with appropriate padding) at the top
  when the notebook is scrolled all the way to the bottom. We also subtract one
  pixel so that no scrollbar appears if we have just one single-line cell in the
  notebook. This padding is to enable a 'scroll past end' feature in a notebook.
  */
  --jp-notebook-scroll-padding: calc(
    100% - var(--jp-code-font-size) * var(--jp-code-line-height) -
      var(--jp-code-padding) - var(--jp-cell-padding) - 1px
  );

  /* Rendermime styles */

  --jp-rendermime-error-background: #fdd;
  --jp-rendermime-table-row-background: var(--md-grey-100);
  --jp-rendermime-table-row-hover-background: var(--md-light-blue-50);

  /* Dialog specific styles */

  --jp-dialog-background: rgba(0, 0, 0, 0.25);

  /* Console specific styles */

  --jp-console-padding: 10px;

  /* Toolbar specific styles */

  --jp-toolbar-border-color: var(--jp-border-color1);
  --jp-toolbar-micro-height: 8px;
  --jp-toolbar-background: var(--jp-layout-color1);
  --jp-toolbar-box-shadow: 0px 0px 2px 0px rgba(0, 0, 0, 0.24);
  --jp-toolbar-header-margin: 4px 4px 0px 4px;
  --jp-toolbar-active-background: var(--md-grey-300);

  /* Statusbar specific styles */

  --jp-statusbar-height: 24px;

  /* Input field styles */

  --jp-input-box-shadow: inset 0 0 2px var(--md-blue-300);
  --jp-input-active-background: var(--jp-layout-color1);
  --jp-input-hover-background: var(--jp-layout-color1);
  --jp-input-background: var(--md-grey-100);
  --jp-input-border-color: var(--jp-border-color1);
  --jp-input-active-border-color: var(--jp-brand-color1);
  --jp-input-active-box-shadow-color: rgba(19, 124, 189, 0.3);

  /* General editor styles */

  --jp-editor-selected-background: #d9d9d9;
  --jp-editor-selected-focused-background: #d7d4f0;
  --jp-editor-cursor-color: var(--jp-ui-font-color0);

  /* Code mirror specific styles */

  --jp-mirror-editor-keyword-color: #008000;
  --jp-mirror-editor-atom-color: #88f;
  --jp-mirror-editor-number-color: #080;
  --jp-mirror-editor-def-color: #00f;
  --jp-mirror-editor-variable-color: var(--md-grey-900);
  --jp-mirror-editor-variable-2-color: #05a;
  --jp-mirror-editor-variable-3-color: #085;
  --jp-mirror-editor-punctuation-color: #05a;
  --jp-mirror-editor-property-color: #05a;
  --jp-mirror-editor-operator-color: #aa22ff;
  --jp-mirror-editor-comment-color: #408080;
  --jp-mirror-editor-string-color: #ba2121;
  --jp-mirror-editor-string-2-color: #708;
  --jp-mirror-editor-meta-color: #aa22ff;
  --jp-mirror-editor-qualifier-color: #555;
  --jp-mirror-editor-builtin-color: #008000;
  --jp-mirror-editor-bracket-color: #997;
  --jp-mirror-editor-tag-color: #170;
  --jp-mirror-editor-attribute-color: #00c;
  --jp-mirror-editor-header-color: blue;
  --jp-mirror-editor-quote-color: #090;
  --jp-mirror-editor-link-color: #00c;
  --jp-mirror-editor-error-color: #f00;
  --jp-mirror-editor-hr-color: #999;

  /* Vega extension styles */

  --jp-vega-background: white;

  /* Sidebar-related styles */

  --jp-sidebar-min-width: 250px;

  /* Search-related styles */

  --jp-search-toggle-off-opacity: 0.5;
  --jp-search-toggle-hover-opacity: 0.8;
  --jp-search-toggle-on-opacity: 1;
  --jp-search-selected-match-background-color: rgb(245, 200, 0);
  --jp-search-selected-match-color: black;
  --jp-search-unselected-match-background-color: var(
    --jp-inverse-layout-color0
  );
  --jp-search-unselected-match-color: var(--jp-ui-inverse-font-color0);

  /* Icon colors that work well with light or dark backgrounds */
  --jp-icon-contrast-color0: var(--md-purple-600);
  --jp-icon-contrast-color1: var(--md-green-600);
  --jp-icon-contrast-color2: var(--md-pink-600);
  --jp-icon-contrast-color3: var(--md-blue-600);
}
</style>

<style type="text/css">
/* Force rendering true colors when outputing to pdf */
* {
  -webkit-print-color-adjust: exact;
}

/* Misc */
a.anchor-link {
  display: none;
}

.highlight  {
  margin: 0.4em;
}

/* Input area styling */
.jp-InputArea {
  overflow: hidden;
}

.jp-InputArea-editor {
  overflow: hidden;
}

.CodeMirror pre {
  margin: 0;
  padding: 0;
}

/* Using table instead of flexbox so that we can use break-inside property */
/* CSS rules under this comment should not be required anymore after we move to the JupyterLab 4.0 CSS */


.jp-CodeCell.jp-mod-outputsScrolled .jp-OutputArea-prompt {
  min-width: calc(
    var(--jp-cell-prompt-width) - var(--jp-private-cell-scrolling-output-offset)
  );
}

.jp-OutputArea-child {
  display: table;
  width: 100%;
}

.jp-OutputPrompt {
  display: table-cell;
  vertical-align: top;
  min-width: var(--jp-cell-prompt-width);
}

body[data-format='mobile'] .jp-OutputPrompt {
  display: table-row;
}

.jp-OutputArea-output {
  display: table-cell;
  width: 100%;
}

body[data-format='mobile'] .jp-OutputArea-child .jp-OutputArea-output {
  display: table-row;
}

.jp-OutputArea-output.jp-OutputArea-executeResult {
  width: 100%;
}

/* Hiding the collapser by default */
.jp-Collapser {
  display: none;
}

@media print {
  .jp-Cell-inputWrapper,
  .jp-Cell-outputWrapper {
    display: block;
  }

  .jp-OutputArea-child {
    break-inside: avoid-page;
  }
}
</style>

<!-- Load mathjax -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/mathjax/2.7.7/latest.js?config=TeX-AMS_CHTML-full,Safe"> </script>
    <!-- MathJax configuration -->
    <script type="text/x-mathjax-config">
    init_mathjax = function() {
        if (window.MathJax) {
        // MathJax loaded
            MathJax.Hub.Config({
                TeX: {
                    equationNumbers: {
                    autoNumber: "AMS",
                    useLabelIds: true
                    }
                },
                tex2jax: {
                    inlineMath: [ ['$','$'], ["\\(","\\)"] ],
                    displayMath: [ ['$$','$$'], ["\\[","\\]"] ],
                    processEscapes: true,
                    processEnvironments: true
                },
                displayAlign: 'center',
                CommonHTML: {
                    linebreaks: {
                    automatic: true
                    }
                }
            });

            MathJax.Hub.Queue(["Typeset", MathJax.Hub]);
        }
    }
    init_mathjax();
    </script>
    <!-- End of mathjax configuration --></head>
<body class="jp-Notebook" data-jp-theme-light="true" data-jp-theme-name="JupyterLab Light">
<div class="jp-Cell jp-CodeCell jp-Notebook-cell jp-mod-noOutputs  ">
<div class="jp-Cell-inputWrapper">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea">
<div class="jp-InputPrompt jp-InputArea-prompt">In&nbsp;[1]:</div>
<div class="jp-CodeMirrorEditor jp-Editor jp-InputArea-editor" data-type="inline">
     <div class="CodeMirror cm-s-jupyter">
<div class=" highlight hl-ipython3"><pre><span></span><span class="kn">import</span> <span class="nn">sys</span>
<span class="kn">from</span> <span class="nn">ReST</span> <span class="kn">import</span> <span class="n">ReST</span>
<span class="kn">import</span> <span class="nn">numpy</span> <span class="k">as</span> <span class="nn">np</span>
<span class="kn">from</span> <span class="nn">matplotlib</span> <span class="kn">import</span> <span class="n">pyplot</span> <span class="k">as</span> <span class="n">plt</span>
<span class="kn">import</span> <span class="nn">pandas</span> <span class="k">as</span> <span class="nn">pd</span>
<span class="kn">import</span> <span class="nn">seaborn</span> <span class="k">as</span> <span class="nn">sns</span>
<span class="kn">import</span> <span class="nn">warnings</span>
<span class="n">warnings</span><span class="o">.</span><span class="n">filterwarnings</span><span class="p">(</span><span class="s1">&#39;ignore&#39;</span><span class="p">)</span>
</pre></div>

     </div>
</div>
</div>
</div>

</div>
<div class="jp-Cell jp-MarkdownCell jp-Notebook-cell">
<div class="jp-Cell-inputWrapper">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea"><div class="jp-InputPrompt jp-InputArea-prompt">
</div><div class="jp-RenderedHTMLCommon jp-RenderedMarkdown jp-MarkdownOutput " data-mime-type="text/markdown">
<h2 id="CASE-1:-MELANOMA-SAMPLE-with-CSV-data-type">CASE 1: MELANOMA SAMPLE with CSV data type<a class="anchor-link" href="#CASE-1:-MELANOMA-SAMPLE-with-CSV-data-type">&#182;</a></h2>
</div>
</div>
</div>
</div><div class="jp-Cell jp-CodeCell jp-Notebook-cell jp-mod-noOutputs  ">
<div class="jp-Cell-inputWrapper">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea">
<div class="jp-InputPrompt jp-InputArea-prompt">In&nbsp;[2]:</div>
<div class="jp-CodeMirrorEditor jp-Editor jp-InputArea-editor" data-type="inline">
     <div class="CodeMirror cm-s-jupyter">
<div class=" highlight hl-ipython3"><pre><span></span><span class="c1">## Load the data with a CSV input type, index is the XxY coordinate, columns are the gene symbols</span>
<span class="c1">## This block generate:</span>
<span class="c1">### a CPM normalized expression data, </span>
<span class="c1">### a observation data frame contains the X, Y coordinates,</span>
<span class="c1">### a var data frame contains the meta information of the genes</span>
<span class="c1">## The abovementioned three inputs will be used to generate a ReST object</span>

<span class="n">df</span> <span class="o">=</span> <span class="n">pd</span><span class="o">.</span><span class="n">read_csv</span><span class="p">(</span><span class="s2">&quot;test_data/raw.csv&quot;</span><span class="p">,</span> <span class="n">index_col</span><span class="o">=</span><span class="mi">0</span><span class="p">)</span>
<span class="n">df</span><span class="o">.</span><span class="n">columns</span> <span class="o">=</span> <span class="p">[</span><span class="n">c</span><span class="o">.</span><span class="n">split</span><span class="p">()[</span><span class="mi">0</span><span class="p">]</span> <span class="k">for</span> <span class="n">c</span> <span class="ow">in</span> <span class="n">df</span><span class="o">.</span><span class="n">columns</span><span class="p">]</span>
<span class="n">xs</span><span class="p">,</span> <span class="n">ys</span> <span class="o">=</span> <span class="p">[],[]</span>
<span class="k">for</span> <span class="n">ind</span> <span class="ow">in</span> <span class="n">df</span><span class="o">.</span><span class="n">index</span><span class="o">.</span><span class="n">tolist</span><span class="p">():</span>
    <span class="n">xs</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="nb">int</span><span class="p">(</span><span class="n">ind</span><span class="o">.</span><span class="n">split</span><span class="p">(</span><span class="s1">&#39;x&#39;</span><span class="p">)[</span><span class="mi">0</span><span class="p">]))</span>
    <span class="n">ys</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="nb">int</span><span class="p">(</span><span class="n">ind</span><span class="o">.</span><span class="n">split</span><span class="p">(</span><span class="s1">&#39;x&#39;</span><span class="p">)[</span><span class="mi">1</span><span class="p">]))</span>
<span class="n">meta_df</span> <span class="o">=</span> <span class="n">pd</span><span class="o">.</span><span class="n">DataFrame</span><span class="p">({</span><span class="s1">&#39;array_col&#39;</span><span class="p">:</span> <span class="n">xs</span><span class="p">,</span> <span class="s2">&quot;array_row&quot;</span><span class="p">:</span> <span class="n">ys</span><span class="p">},</span> <span class="n">index</span> <span class="o">=</span> <span class="n">df</span><span class="o">.</span><span class="n">index</span><span class="p">)</span>
<span class="n">gene_df</span> <span class="o">=</span> <span class="n">pd</span><span class="o">.</span><span class="n">DataFrame</span><span class="p">({</span><span class="s1">&#39;gene&#39;</span><span class="p">:</span> <span class="n">df</span><span class="o">.</span><span class="n">columns</span><span class="o">.</span><span class="n">tolist</span><span class="p">()},</span> <span class="n">index</span><span class="o">=</span><span class="n">df</span><span class="o">.</span><span class="n">columns</span><span class="p">)</span>
</pre></div>

     </div>
</div>
</div>
</div>

</div><div class="jp-Cell jp-CodeCell jp-Notebook-cell   ">
<div class="jp-Cell-inputWrapper">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea">
<div class="jp-InputPrompt jp-InputArea-prompt">In&nbsp;[3]:</div>
<div class="jp-CodeMirrorEditor jp-Editor jp-InputArea-editor" data-type="inline">
     <div class="CodeMirror cm-s-jupyter">
<div class=" highlight hl-ipython3"><pre><span></span><span class="c1">## Data construction, QC, and preprocessing</span>
<span class="n">rd</span> <span class="o">=</span> <span class="n">ReST</span><span class="p">(</span><span class="n">counts</span><span class="o">=</span><span class="n">df</span><span class="p">,</span> <span class="n">coordinates</span><span class="o">=</span><span class="n">meta_df</span><span class="p">,</span> <span class="n">gene_df</span><span class="o">=</span><span class="n">gene_df</span><span class="p">)</span>
<span class="n">rd</span><span class="o">.</span><span class="n">preprocess</span><span class="p">(</span><span class="n">species</span><span class="o">=</span><span class="s1">&#39;Human&#39;</span><span class="p">,</span> <span class="n">hvg_prop</span><span class="o">=</span><span class="mf">0.8</span><span class="p">,</span>
              <span class="n">n_pcs</span><span class="o">=</span><span class="mi">10</span><span class="p">,</span> <span class="n">filter_spot</span><span class="o">=</span><span class="kc">True</span><span class="p">)</span>
</pre></div>

     </div>
</div>
</div>
</div>

<div class="jp-Cell-outputWrapper">
<div class="jp-Collapser jp-OutputCollapser jp-Cell-outputCollapser">
</div>


<div class="jp-OutputArea jp-Cell-outputArea">

<div class="jp-OutputArea-child">

    
    <div class="jp-OutputPrompt jp-OutputArea-prompt"></div>


<div class="jp-RenderedText jp-OutputArea-output" data-mime-type="text/plain">
<pre>Before QC: 293 observations and 16148 genes.
</pre>
</div>
</div>

<div class="jp-OutputArea-child">

    
    <div class="jp-OutputPrompt jp-OutputArea-prompt"></div>


<div class="jp-RenderedText jp-OutputArea-output" data-mime-type="application/vnd.jupyter.stderr">
<pre>OMP: Info #273: omp_set_nested routine deprecated, please use omp_set_max_active_levels instead.
</pre>
</div>
</div>

<div class="jp-OutputArea-child">

    
    <div class="jp-OutputPrompt jp-OutputArea-prompt"></div>


<div class="jp-RenderedText jp-OutputArea-output" data-mime-type="text/plain">
<pre>Filtering spots with less than 1500 UMIs.
After QC: 269 observations and 10975 genes.
</pre>
</div>
</div>

</div>

</div>

</div><div class="jp-Cell jp-CodeCell jp-Notebook-cell   ">
<div class="jp-Cell-inputWrapper">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea">
<div class="jp-InputPrompt jp-InputArea-prompt">In&nbsp;[4]:</div>
<div class="jp-CodeMirrorEditor jp-Editor jp-InputArea-editor" data-type="inline">
     <div class="CodeMirror cm-s-jupyter">
<div class=" highlight hl-ipython3"><pre><span></span><span class="c1">## Region extraction through parameter optimization and graph algorithms</span>
<span class="n">rd</span><span class="o">.</span><span class="n">extract_regions</span><span class="p">(</span><span class="n">min_sim</span> <span class="o">=</span> <span class="mf">0.1</span><span class="p">,</span> <span class="n">min_region</span><span class="o">=</span><span class="mi">20</span><span class="p">,</span> <span class="n">gap</span><span class="o">=</span><span class="mf">0.02</span><span class="p">)</span>
</pre></div>

     </div>
</div>
</div>
</div>

<div class="jp-Cell-outputWrapper">
<div class="jp-Collapser jp-OutputCollapser jp-Cell-outputCollapser">
</div>


<div class="jp-OutputArea jp-Cell-outputArea">

<div class="jp-OutputArea-child">

    
    <div class="jp-OutputPrompt jp-OutputArea-prompt"></div>


<div class="jp-RenderedText jp-OutputArea-output" data-mime-type="text/plain">
<pre>MIST Data created in 0.58 seconds.
</pre>
</div>
</div>

<div class="jp-OutputArea-child">

    
    <div class="jp-OutputPrompt jp-OutputArea-prompt"></div>


<div class="jp-RenderedText jp-OutputArea-output" data-mime-type="application/vnd.jupyter.stderr">
<pre>100%|██████████████████████████████████████████████████████████████████████████████████████████████████████| 41/41 [00:05&lt;00:00,  7.74it/s]
</pre>
</div>
</div>

<div class="jp-OutputArea-child">

    
    <div class="jp-OutputPrompt jp-OutputArea-prompt"></div>


<div class="jp-RenderedText jp-OutputArea-output" data-mime-type="text/plain">
<pre>Epsilon 0.740 is selected in 5.51 seconds.
</pre>
</div>
</div>

<div class="jp-OutputArea-child">

    
    <div class="jp-OutputPrompt jp-OutputArea-prompt"></div>




<div class="jp-RenderedImage jp-OutputArea-output ">
<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAYIAAAEvCAYAAABIeMa5AAAAOXRFWHRTb2Z0d2FyZQBNYXRwbG90bGliIHZlcnNpb24zLjUuMSwgaHR0cHM6Ly9tYXRwbG90bGliLm9yZy/YYfK9AAAACXBIWXMAAAsTAAALEwEAmpwYAAAkeUlEQVR4nO3de5zcdX3v8dd7ZnZnuYgg4R4iHA0qegB1i0V8PAoHYkMKjVSOoBXR2sYbPcViBa1aqx7L8dJyeriZWgq2VWpBNGKQSyqi4IWgIYRLIEZrQlISQEEFdjM7n/PH/GYz2ewmM/O7zGz2/Xw8xvnN7zK/z+NLnM9+b7+vIgIzM5u5Sr0OwMzMesuJwMxshnMiMDOb4ZwIzMxmOCcCM7MZzonAzGyGq/Q6gG7MmjUrDjvssF6HYWY2rdx9992PRcR+E/dPy0Rw2GGHsXz58l6HYWY2rUj6z8n2u2nIzGyGcyIwM5vhnAjMzGY4JwIzsxnOicDMbIZzIjAzm+EySQSSrpS0SdKqKY5L0t9LWiNppaRXtBybL2l1cuzCLOIxM7P2ZVUjuAqYv4PjpwBzk9ci4HIASWXg0uT4kcAbJR2ZUUxmZtaGTBJBRNwOPLGDUxYCX4iG7wN7SzoIOBZYExFrI2IUuCY518zMClLUzOJDgHUtn9cn+ybb/6q8grht9Sbu2/BUXl9vNiO9YL89mf+yA3sdxjY2PfUs1/3oEeq74AqMpx51EM/fd49Mv7OoRKBJ9sUO9m//BdIiGs1KzJkzp6sglj2wiX/+/qQzrM2sS4OVEg994pTib3zCCY33227b7tC/372eT9+0utBwivLSg/eatolgPXBoy+fZwAZgcIr924mIxcBigOHh4a7S/F+ddiQfPtVdEGZZueRba/j7ZQ9TG6tTKRc8CPENb5jy0NOjNcol8cDHdtR1OT1VSpP9/ZzyOzP/xsktAc6VdA2Npp8nI2KjpM3AXEmHA48AZwFvyiuIwv+hmu3i9hgsAzDai0Tw7ndPeWhkS52hSonBiv8/345MEoGkLwEnALMkrQf+ChgAiIgrgKXAAmAN8DTwtuRYTdK5wE1AGbgyIu7LIiYzy181+aF9dkud3QcLvvnTTzfed999u0MjtTrVgXLBAU1fmSSCiHjjTo4H8J4pji2lkSjMbJpp/tiO1MaKv/mCBY33SfoIRmpj40nKds4lZWZdGxpo/ISMbKn3OJJtjdTqTgQdcEmZWdeqlUaN4Nle1Ah2YGRLfTw22zknAjPrWvOv7v6rEYy5o7gDLikz69rQeB9BvyUCNw11YlquWWxm/WHrqKEeNA299a1THhqt1akOOBG0y4nAzLrWbIfvSY1gB4lgpFZnr90GiotlmnPKNLOuNUcN9aRG8NhjjdckPHy0M64RmFnXelojOOOMxvuk8wjcR9AJl5SZda3ZDt+TCWU74OGjnXEiMLOuDTXnEfTh8FF3FrfPJWVmXevbGkGtzqAfMtk2l5SZda35Y9t/E8o8fLQT7iw2s66VSmKwUurNIybe9a5Jd9fG6ozVw30EHXAiMLNUqpVSb2oEZ5456e7RsUYsHjXUPpeUmaVSrZR7M3x03brGa4JmUnIiaJ9rBGaWytBAiZFeTCg7++zG+4R5BM2k5IVp2ueUaWapVCulvnroXHMEk2sE7XNJmVkqQwPlvho+Ol4jcGdx25wIzCyVaqXUVxPKmn0EXo+gfS4pM0ul0VncTzUCNw11yp3FZpbK0ECJx39TK/7G558/6e6tTUNOBO1yIjCzVKqVcm8eQ33aaZPuHvWooY5lkjIlzZe0WtIaSRdOcvwvJK1IXqskjUl6XnLsZ5LuTY4tzyIeMytOdaBHo4ZWr268JnDTUOdS1wgklYFLgXnAeuAuSUsi4v7mORHxaeDTyfmnAe+NiCdavubEiJh8hQkz62tDlXJvZha/4x2N96nmETgRtC2LkjoWWBMRayNiFLgGWLiD898IfCmD+5pZH6gO9OhZQ1MYn1nspqG2ZZEIDgFa53mvT/ZtR9LuwHzgupbdAdws6W5JizKIx8wK1LNnDU3BTUOdy6KzWJPsiynOPQ24Y0Kz0PERsUHS/sAtkh6MiNu3u0kjSSwCmDNnTtqYzSwjzQllEYE02c9Bsdw01LksSmo9cGjL59nAhinOPYsJzUIRsSF53wRcT6OpaTsRsTgihiNieL/99ksdtJllo1opUQ/YMjbV33/FaiYCTyhrXxY1gruAuZIOBx6h8WP/poknSXou8DvAm1v27QGUIuJXyfZrgY9lEJOZFWTrAvZjxf74fuhDk+5uPgDPK5S1L3UiiIiapHOBm4AycGVE3CfpncnxK5JTTwdujojftFx+AHB9Up2sAF+MiG+mjcnMijM0vlxlnecUeeOTT55098hYnWql1BfNVNNFJhPKImIpsHTCvismfL4KuGrCvrXA0VnEYGa9UR1fwL7gkUMrVjTejzlmm90jW+ruH+iQZxabWSrVlhpBoc47r/E+yTwCDx3tjNOmmaUy3kfQJ0NIR2pjrhF0yKVlZqk0awT9MqlspOamoU65tMwsleaPbt/UCLbUvShNh5wIzCyVoYGtw0f7QeHDWHcB7iw2s1SaNYLCVyn75Ccn3e2moc45EZhZKq0Tygr16ldPunu0Vmev3QaKjWWac9o0s1SGejV89M47G68JXCPonGsEZpbK1uGjBdcIPvjBxvt28wg8fLRTLi0zS6VnE8qm4FFDnXMiMLNUhsb7CPokEdTq48nJ2uPSMrNUBspC6sGzhqbgpqHOubTMLBVJjVXK+qhG4HkEnXFnsZmlNjRQLr6z+OKLt9sVEYzW3EfQKScCM0utWikVP6FswuOnAUbHvExlN1xaZpZatVIufkLZrbc2Xi28XnF3XCMws9SGBnrQR/CJTzTeW1Yqaz74zusRdMZp08xSq1bKfTFqqFkrcY2gMy4tM0utX0YNuWmoOy4tM0ttaKBPagTNpiGPGuqIE4GZpdY/NQI3DXXDncVmllq1F53Fn/vcdrvcNNSdTEpL0nxJqyWtkXThJMdPkPSkpBXJ6yPtXmtm/W+oF53FL3pR49ViPBH4WUMdSV0jkFQGLgXmAeuBuyQtiYj7J5z6nYg4tctrzayP9aRG8PWvN95PO21812jNfQTdyKJp6FhgTUSsBZB0DbAQaOfHPM21ZtYnqpUePGLis59tvLckAvcRdCeL0joEWNfyeX2yb6LjJN0j6UZJL+3wWjPrY9WBEs/2Q2exRw11JYsagSbZFxM+/wh4fkT8WtIC4KvA3DavbdxEWgQsApgzZ07XwZpZ9qqVMqO1OhGBNNn/rYvhPoLuZFFa64FDWz7PBja0nhART0XEr5PtpcCApFntXNvyHYsjYjgihvfbb78MwjazrPRs3eIJ3DTUnSxK6y5grqTDJQ0CZwFLWk+QdKCSPxMkHZvc9/F2rjWz/rd13eJeJ4LG/b0eQWdSNw1FRE3SucBNQBm4MiLuk/TO5PgVwBnAuyTVgGeAsyIigEmvTRuTmRWr+Rd44y/ygWJu+s//vN2uZiIaLDsRdCKTCWVJc8/SCfuuaNm+BLik3WvNbHoZGujBusWHHrrdrpHaGJWSqDgRdMSlZWapNWsEhU4q+7d/a7xaNFYn889ap/yICTNLbWvTUIE1gssvb7yfeeb4rpFa3WsRdMGp08xS29o01NsnkI7Uxlwj6IJLzMxS29o01PtRQ04EnXOJmVlq1X6pEWype1ZxF5wIzCy18QllPa8RjHkOQRfcWWxmqTX/Cn+2yBrBtddut8tNQ91xIjCz1MZHDRVZI5g1a7tdI7X6eO3E2ucSM7PUejKh7KqrGq8WjXkE7iPolBOBmaXWkwllkyQCDx/tjkvMzFLryYSySbiPoDsuMTNLrVIuUSnJw0enKScCM8tEtVLqgwllY16UpgsuMTPLRHWg3PsagZuGuuLho2aWiaFKqdjho0u3f3r9SK3uCWVdcCIws0xUB8rFLmC/++7bfKyN1Rmrh/sIuuDUaWaZqFZKjBQ5fPSyyxqvxOhYfTwO64xLzMwy0egjKLBG8OUvN16JZrOUE0HnXGJmlonGqKHedRY3k5AXpumcE4GZZaJaKfV0QllzxJJrBJ1ziZlZJoaKbhqaYLxG4M7ijjkRmFkmCu8snsB9BN3LpMQkzZe0WtIaSRdOcvwPJa1MXndKOrrl2M8k3StphaTlWcRjZsWrVgquEdx2W+OVaDYNeR5B51LPI5BUBi4F5gHrgbskLYmI+1tO+ynwOxHxC0mnAIuBV7UcPzEiHksbi5n1ztBAqaczi7c2DTkRdCqLEjsWWBMRayNiFLgGWNh6QkTcGRG/SD5+H5idwX3NrI9UK+VinzX0mc80XonxzmKPGupYFongEGBdy+f1yb6pvB24seVzADdLulvSoqkukrRI0nJJyzdv3pwqYDPLXrXoGsENNzReiVHXCLqWxSMmNMm+mPRE6UQaieA1LbuPj4gNkvYHbpH0YETcvt0XRiym0aTE8PDwpN9vZr0zVCmzZSwYqwfl0mQ/C/ly01D3siix9cChLZ9nAxsmniTpKODzwMKIeLy5PyI2JO+bgOtpNDWZ2TTTfPxzr/oJxkcNuWmoY1kkgruAuZIOlzQInAUsaT1B0hzgK8DZEfFQy/49JD2nuQ28FliVQUxmVrChXixg38ITyrqXumkoImqSzgVuAsrAlRFxn6R3JsevAD4C7AtcJgmgFhHDwAHA9cm+CvDFiPhm2pjMrHjNv8SfLapGsNtu23x001D3MnkMdUQsBZZO2HdFy/YfA388yXVrgaMn7jez6adadI3gxhu3+dhMBJ5H0DmXmJllYiipEfTqMRPNWc2DZf+sdcolZmaZaNYICnsC6cc/3nglmstUJk3N1gEnAjPLRPNhb4XVCJYta7wSXq+4ey41M8vEUK+Hj9bqHjraJScCM8tEs0ZQ6GMmWozUxlwj6JJLzcwy0fMJZW4a6lomw0fNzIaafQRF1Qj23XebjyNb6l6UpktOBGaWiWaNoLAJZdddt83HkdqY5xB0yaVmZpkofELZBG4a6p5LzcwyUfiEsg98oPFKeNRQ99w0ZGaZaM7oLWxC2fe+t83HUdcIuuZSM7NMlEpisFzq3SMmPHy0ay41M8tM4auUtfCooe45EZhZZgpft7hFo4/AP2ndcB+BmWWmWimwRjB79jYf3TTUPScCM8vM0ECBfQT/8i/bfByp1T2PoEsuNTPLTLVSHl8XoEgRkYwach9BN5wIzCwz1SJrBOed13jhZSrTctOQmWVmqFIubmbxihXjm6NjTgRpuNTMLDPVgVJxzxpq0Uw+nlncHScCM8tMtVLqybOGmiOVXCPoTialJmm+pNWS1ki6cJLjkvT3yfGVkl7R7rVmNn0MDZR7MqHMfQTppO4jkFQGLgXmAeuBuyQtiYj7W047BZibvF4FXA68qs1rzWyaqFZKxU0oO+KI8c3xpiGPGupKFp3FxwJrImItgKRrgIVA64/5QuALERHA9yXtLekg4LA2rjWzaaJaKbBGsHjx+KabhtLJotQOAda1fF6f7GvnnHauNbNpotAJZS3cNJROFqWmSfZFm+e0c23jC6RFkpZLWr558+YOQzSzIjSeNTRGo/Kfs0WLGi9aEoGfNdSVLJqG1gOHtnyeDWxo85zBNq4FICIWA4sBhoeHC/hXZmadqlZK1ANq9WCgPNnfeRl66KHxzeZsZvcRdCeL9HkXMFfS4ZIGgbOAJRPOWQK8JRk99NvAkxGxsc1rzWyaKHyVsoQnlKWTukYQETVJ5wI3AWXgyoi4T9I7k+NXAEuBBcAa4GngbTu6Nm1MZtYb4wvYbxljz2pxDy7wqKF0MvkvFRFLafzYt+67omU7gPe0e62ZTU/jC9gXXCNwH0E6ftaQmWVmvGmoiCeQHnPM+KaHj6bjRGBmmWn+EBcyqezii8c3tw4fddNQN5w+zSwz1fHO4mIfM9HsI/DCNN1xqZlZZgrtI3jzmxsvGomnUhLlUs5DVndRbhoys8w0m2aeLaKPYP368c2RWt39Aym45MwsM0MDvRk1NFqrey2CFJwIzCwzzRpB8cNHx1wjSMElZ2aZ2TpqqODOYjcNpeI+AjPLTKGPmDjuuPHNkS11Dx1NwYnAzDLTnNlbyISyv/mb8c2R2phnFafgkjOzzPTyERODZf+cdcslZ2aZGSyXkAqqEbz+9Y0XSR+BawRdc9OQmWVGUmPd4iJqBI8/Pr45UhvjubsN5H/PXZRTqJllqlopF1MjaDHqUUOpuOTMLFO9WLfYw0fTccmZWaaa6xYXycNH03EfgZllqlopqEZw0knjmx4+mo4TgZllamigXEwi+PCHxzfdNJSOS87MMlWtlHryiAmvRdA9l5yZZapaVGfxKafAKadQG6szVg/3EaTgpiEzy9RQpcyTz2zJ/0bPPAO0LlPpv2u75ZIzs0xVB0rFrFmcGHUiSC1VyUl6nqRbJD2cvO8zyTmHSvqWpAck3Sfpz1qOfVTSI5JWJK8FaeIxs96rVsqFrlk8XiPwwjRdS5tCLwSWRcRcYFnyeaIacH5EvAT4beA9ko5sOf53EXFM8lqaMh4z67GhgdL4YvJFaCYd1wi6l7aPYCFwQrJ9NXAbcEHrCRGxEdiYbP9K0gPAIcD9Ke9tZn2osAllp54KtPYRuEbQrbSJ4IDkh56I2Chp/x2dLOkw4OXAD1p2nyvpLcByGjWHX6SMycx6qLAJZe97HwAj658cv691Z6clJ+lWSasmeS3s5EaS9gSuA86LiKeS3ZcDLwCOoVFr+OwOrl8kabmk5Zs3b+7k1mZWoGoyoSwiCrlfs2nI8wi6t9MaQUScPNUxSY9KOiipDRwEbJrivAEaSeBfI+IrLd/9aMs5/wDcsIM4FgOLAYaHh4v5F2ZmHWtdnGYozw7cE05o3Ofz125zX+tc2pJbApyTbJ8DfG3iCZIE/CPwQET87YRjB7V8PB1YlTIeM+uxolcpG+8s9qihrqVNBBcB8yQ9DMxLPiPpYEnNEUDHA2cD/2OSYaKfknSvpJXAicB7U8ZjZj22dQH7YoaQNkcouUbQvVSdxRHxOHDSJPs3AAuS7e8CmuL6s9Pc38z6z3iNoKAhpKNjTgRpueTMLFPVXtUI3DTUNT9ryMwyNZT8ZZ77Yybe8AbAE8qy4ERgZpkqrEbw7nc37vOdtY37OhF0zYnAzDJVWB/B00837pOMTvI8gu655MwsU1tHDeWcCBYsgAULGEkeZzFY9s9Zt1xyZpap6ngfQUGdxckylY0pS9YNJwIzy1RhNYKE1ytOz6VnZpnaOrO4wBqBh46m4kRgZpmqFjV8NDFSG3ONICWPGjKzTBX2iIm3vjW5j5uG0nIiMLNMFTZ8tJkIrl7uRWlSciIws0xVyiXKJfFs3jWCxx4DGjUPzyFIx6VnZpkbqhSwbvEZZ8AZZ7hpKAMuPTPLXHOVsiJ41FB6TgRmlrlqpVTchLItHjWUlkvPzDI3VGCNYHTMTUNpufTMLHPVSqnQ9Qg8aigdjxoys8w1moZyrhG8610AjDxcpzrgv2nTcOmZWeYancU51wjOPBPOPNMzizPgGoGZZa5aKfHrkVq+N1m3DmiMGvI8gnRcemaWuWqlnH/T0NlnE2efzWjNfQRpORGYWeaGBorpLI4IwMtUppWq9CQ9T9Itkh5O3veZ4ryfSbpX0gpJyzu93syml2qlnP/MYqAezfs5EaSRtvQuBJZFxFxgWfJ5KidGxDERMdzl9WY2TVQLqhHUmzUCzyxOJW0iWAhcnWxfDbyu4OvNrA8NFVQjCNcIMpF21NABEbERICI2Stp/ivMCuFlSAJ+LiMUdXo+kRcAigDlz5qQM28zyVB0o5f/00fPP54knn4FVTgRp7TQRSLoVOHCSQ3/ZwX2Oj4gNyQ/9LZIejIjbO7ieJHksBhgeHo5OrjWzYlUrJbaMBWP1oFzKaVH5007jFxueglXf8aihlHaaCCLi5KmOSXpU0kHJX/MHAZum+I4NyfsmSdcDxwK3A21db2bTS3OVstFand0Gc/qRXr0aNjwJ4JnFKaUtvSXAOcn2OcDXJp4gaQ9Jz2luA68FVrV7vZlNP1vXLc6xeegd72D2B97buF/ZiSCNtKV3ETBP0sPAvOQzkg6WtDQ55wDgu5LuAX4IfCMivrmj681sems21eT9BNLx4aOuEaSSqrM4Ih4HTppk/wZgQbK9Fji6k+vNbHobSn6Y8x5CWq83J5S5jyANp1Ezy1zzhznvx0x4Qlk2XHpmlrnmD3PeNYKtj5hwjSANP33UzDLXHDWUax/Bhz7Eygc2wSPuI0jLpWdmmWv+MOc6aujkk/n5K45r3M9NQ6m4RmBmmRtvGsqzj2DFCvZ8YB1QctNQSk4EZpa5QpqGzjuP437xDJzyES9Mk5JLz8wyV8iEMhpPH62UlN9jLGYIJwIzy1yRE8rcP5CeS9DMMlfUhLKI8FoEGXAiMLPMFTehLFwjyIA7i80sc4VMKPvkJ1ly60NOBBlwIjCzzJVKYrBcyreP4NWvZvVPqlQf+01+95ghnErNLBfVSinfUUN33smhD/7Ys4oz4BI0s1xUB8r51gg++EFOv/YyBr0WQWouQTPLRbVSyn0B+3r4OUNZcAmaWS6KWMA+Ivx4iQw4EZhZLoYq5QJqBB4+mgWXoJnlojpQyn+FMs8szoSHj5pZLnLvI7j4Yv728z/gYDcNpeZUama5GBoo51sjOOYYVu1/uDuLM+ASNLNcVCs5Tyi79VZe8dDdbhrKQKoSlPQ8SbdIejh532eSc14kaUXL6ylJ5yXHPirpkZZjC9LEY2b9o1op5zuh7BOf4E++8yWvRZCBtCV4IbAsIuYCy5LP24iI1RFxTEQcA7wSeBq4vuWUv2sej4ilKeMxsz4xNJBvjSCi8T8ePppe2kSwELg62b4aeN1Ozj8J+ElE/GfK+5pZn6tW8p1ZXI9I7uMaQVppS/CAiNgIkLzvv5PzzwK+NGHfuZJWSrpysqYlM5ue8n7WUD223sfS2WkJSrpV0qpJXgs7uZGkQeD3gX9v2X058ALgGGAj8NkdXL9I0nJJyzdv3tzJrc2sB4ZyftZQNGsEXpgmtZ3OI4iIk6c6JulRSQdFxEZJBwGbdvBVpwA/iohHW757fFvSPwA37CCOxcBigOHh4dhZ3GbWW9VKibF6UBurU8nhwXCbP/N/+eA//pBzXSNILW0JLgHOSbbPAb62g3PfyIRmoSR5NJ0OrEoZj5n1ieb4/mdzqhX85vAXsnbf2e4szkDaRHARME/Sw8C85DOSDpY0PgJI0u7J8a9MuP5Tku6VtBI4EXhvynjMrE8MJU02Izn1Ewwu/QYnrfmB+wgykOoRExHxOI2RQBP3bwAWtHx+Gth3kvPOTnN/M+tfW5erzKdGsO/nLuFPNjzJaOVPc/n+mcSp1MxysXUB+3xqBB4+mh2XoJnlYmgg3xpB3aOGMuNEYGa5aNYI8ksEzfv4Zywtl6CZ5aL5A51X01C4aSgzLkEzy0WzySavGsH3Pnox7z31fDcNZcAL05hZLvKuEfxy3wPYuNdjrhFkwCVoZrnIu7P4kJuWcOoDtzsRZMAlaGa5GO8szqlG8KKv/itv/vFSr0eQAZegmeUi70dMNIePDubwHKOZxiVoZrnIu0ZQD5CEpFy+fyZxIjCzXOTdRxARlJwDMuFEYGa5aDbZ5FkjKLk2kAkPHzWzXEiiWslv3eJ/Ou9T/Ojnv+QbuXz7zOIagZnlZo9qhW8/tJl71v0y8+9+Yvfn8uxzvbptFpwIzCw3Hz71JTz61LMsvPQOFn1hOQ/+11OZffcr/+Nr/N7dN2f2fTOZms/rmE6Gh4dj+fLlvQ7DzNrw65EaV373p/zD7Wv59WiN0446mPfOO4LDZ+2R6nsfeNErGIvgZQ/9OKNId32S7o6I4Yn7XSMws1ztWa3wv06ay3cuOJF3/s4LuOX+Rzn5b7/NBdeu5JFfPtP199YDhDuLs+BEYGaF2Hv3QS6Y/2K+/f4TOPu3n8/1P36EEz9zGzfeu7Gr76tHUPL40Uw4EZhZofZ/zhAf/f2X8q2/OIGXHbwX7/nij/jy8nUdf08EnkeQEScCM+uJQ/bejX/541dx/Atn8f5rV3Lld3/a0fX1CM8jyIgTgZn1zO6DFT5/zjDzX3ogH7vhfi6+9SHaHcDy5+d8kn/8wCU5RzgzOBGYWU9VK2UuedPLOeOVs7n41of52A33U6/vPBk8VRqktGe6kUfWkCoRSPqfku6TVJe03ZCklvPmS1otaY2kC1v2P0/SLZIeTt49O8RsBqqUS3zq9UfxtuMP45/u+Bnvv24ltbEdz0h+3fe+yvE3f7mgCHdtaWsEq4A/AG6f6gRJZeBS4BTgSOCNko5MDl8ILIuIucCy5LOZzUClkvjIqUdy3slzufbu9Zz7xR8zUpv6OUXzVt3Of7/jpgIj3HWlSgQR8UBErN7JaccCayJibUSMAtcAC5NjC4Grk+2rgdelicfMpjdJnHfyEXz41CP55n3/xcJL7uCf7vgpm3717DbnRQQR4UdQZ6SIh84dArSODVsPvCrZPiAiNgJExEZJ+xcQj5n1ube/5nAO2KvKZd/6CX/99fv5+A33c/wLZ3Ha0Qcz/2UHjj/Z1MNHs7HTRCDpVuDASQ79ZUR8rY17TPafquPnWkhaBCwCmDNnTqeXm9k0c+pRB3PqUQfz8KO/Ysk9G/jaig28/9qVfOirq3jNC2exCD+GOis7TQQRcXLKe6wHDm35PBvYkGw/KumgpDZwELBpB3EsBhZD41lDKWMys2li7gHP4fzXvog/n3cEK9b9kiX3bODr9zRmI1fKTgRZKKJp6C5grqTDgUeAs4A3JceWAOcAFyXv7dQwzGwGksTL5+zDy+fsw18ueAkP/dEd7H3Anr0Oa5eQdvjo6ZLWA8cB35B0U7L/YElLASKiBpwL3AQ8AHw5Iu5LvuIiYJ6kh4F5yWczsx2qlEscefBeDHjh+kz4MdRmZjOEH0NtZmaTciIwM5vhnAjMzGY4JwIzsxnOicDMbIZzIjAzm+GcCMzMZjgnAjOzGc6JwMxshpuWM4slbQb+s8vLZwGPZRhOVhxXZxxXZxxXZ/o1LkgX2/MjYr+JO6dlIkhD0vLJplj3muPqjOPqjOPqTL/GBfnE5qYhM7MZzonAzGyGm4mJYHGvA5iC4+qM4+qM4+pMv8YFOcQ24/oIzMxsWzOxRmBmZi122UQgab6k1ZLWSLpwkuMvlvQ9SSOS3tdHcf2hpJXJ605JR/dJXAuTmFZIWi7pNf0QV8t5vyVpTNIZ/RCXpBMkPZmU1wpJH+mHuFpiWyHpPknf7oe4JP1FS1mtSv5bPq8P4nqupK9Luicpr7flHVObce0j6frk/5M/lPSyVDeMiF3uBZSBnwD/DRgE7gGOnHDO/sBvAf8beF8fxfVqYJ9k+xTgB30S155sbUo8CniwH+JqOe8/gKXAGf0QF3ACcEMR/646jGtv4H5gTvJ5/36Ia8L5pwH/0Q9xAR8E/k+yvR/wBDDYB3F9GvirZPvFwLI099xVawTHAmsiYm1EjALXAAtbT4iITRFxF7Clz+K6MyJ+kXz8PjC7T+L6dST/6oA9gCI6l3YaV+JPgeuATQXE1ElcRWsnrjcBX4mIn0Pj/wd9ElerNwJf6pO4AniOJNH4Y+gJoNYHcR0JLAOIiAeBwyQd0O0Nd9VEcAiwruXz+mRfr3Ua19uBG3ONqKGtuCSdLulB4BvAH/VDXJIOAU4HriggnrbjShyXNCncKOmlfRLXEcA+km6TdLekt/RJXABI2h2YTyOx90NclwAvATYA9wJ/FhH1PojrHuAPACQdCzyfFH807qqJQJPs64fhUW3HJelEGongglwjSm43yb7t4oqI6yPixcDrgI/nHRTtxXUxcEFEjOUfzrh24voRjen8RwP/D/hq3kHRXlwV4JXA7wG/C3xY0hF9EFfTacAdEfFEjvE0tRPX7wIrgIOBY4BLJO2Vb1htxXURjYS+gkaN+MekqKlUur2wz60HDm35PJtGRu+1tuKSdBTweeCUiHi8X+JqiojbJb1A0qyIyPN5LO3ENQxc06i5MwtYIKkWEV/tZVwR8VTL9lJJl/VJea0HHouI3wC/kXQ7cDTwUI/jajqLYpqFoL243gZclDSLrpH0Uxpt8j/sZVzJv6+3ASTNVj9NXt3Ju0OmFy8aCW4tcDhbO1teOsW5H6W4zuKdxgXMAdYAr+6n8gJeyNbO4lcAjzQ/98N/x+T8qyims7id8jqwpbyOBX7eD+VFo5ljWXLu7sAq4GW9jis577k02uD3yPu/YQfldTnw0WT7gOTf/aw+iGtvkk5r4E+AL6S55y5ZI4iImqRzgZto9MBfGRH3SXpncvwKSQcCy4G9gLqk82j0zD811fcWERfwEWBf4LLkr9xa5Pzwqzbjej3wFklbgGeAMyP5V9jjuArXZlxnAO+SVKNRXmf1Q3lFxAOSvgmsBOrA5yNiVa/jSk49Hbg5GrWV3LUZ18eBqyTdS6PJ5oLIt1bXblwvAb4gaYzGKLC3p7mnZxabmc1wu2pnsZmZtcmJwMxshnMiMDOb4ZwIzMxmOCcCM7MZzonAzGyGcyIwM5vhnAjMzGa4/w/M19G9dJLUDAAAAABJRU5ErkJggg==
"
class="
jp-needs-light-background
"
>
</div>

</div>

</div>

</div>

</div><div class="jp-Cell jp-CodeCell jp-Notebook-cell   ">
<div class="jp-Cell-inputWrapper">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea">
<div class="jp-InputPrompt jp-InputArea-prompt">In&nbsp;[5]:</div>
<div class="jp-CodeMirrorEditor jp-Editor jp-InputArea-editor" data-type="inline">
     <div class="CodeMirror cm-s-jupyter">
<div class=" highlight hl-ipython3"><pre><span></span><span class="c1"># Plot region boundaries</span>
<span class="n">rd</span><span class="o">.</span><span class="n">assign_region_colors</span><span class="p">(</span><span class="n">region_colors</span><span class="o">=</span><span class="p">{</span><span class="s1">&#39;0&#39;</span><span class="p">:</span><span class="s1">&#39;black&#39;</span><span class="p">,</span> <span class="s1">&#39;1&#39;</span><span class="p">:</span><span class="s1">&#39;red&#39;</span><span class="p">,</span> <span class="s1">&#39;2&#39;</span><span class="p">:</span><span class="s1">&#39;darkorange&#39;</span><span class="p">})</span>
<span class="n">rd</span><span class="o">.</span><span class="n">plot_region_boundaries</span><span class="p">()</span>
</pre></div>

     </div>
</div>
</div>
</div>

<div class="jp-Cell-outputWrapper">
<div class="jp-Collapser jp-OutputCollapser jp-Cell-outputCollapser">
</div>


<div class="jp-OutputArea jp-Cell-outputArea">

<div class="jp-OutputArea-child">

    
    <div class="jp-OutputPrompt jp-OutputArea-prompt">Out[5]:</div>




<div class="jp-RenderedImage jp-OutputArea-output jp-OutputArea-executeResult">
<img src="data:image/png;base64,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
"
class="
"
>
</div>

</div>

</div>

</div>

</div><div class="jp-Cell jp-CodeCell jp-Notebook-cell   ">
<div class="jp-Cell-inputWrapper">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea">
<div class="jp-InputPrompt jp-InputArea-prompt">In&nbsp;[6]:</div>
<div class="jp-CodeMirrorEditor jp-Editor jp-InputArea-editor" data-type="inline">
     <div class="CodeMirror cm-s-jupyter">
<div class=" highlight hl-ipython3"><pre><span></span><span class="c1">## Functional annotation of the regions</span>
<span class="n">rd</span><span class="o">.</span><span class="n">extract_regional_markers</span><span class="p">(</span><span class="n">mode</span><span class="o">=</span><span class="s1">&#39;all&#39;</span><span class="p">)</span>
<span class="n">rd</span><span class="o">.</span><span class="n">plot_region_volcano</span><span class="p">()</span>
</pre></div>

     </div>
</div>
</div>
</div>

<div class="jp-Cell-outputWrapper">
<div class="jp-Collapser jp-OutputCollapser jp-Cell-outputCollapser">
</div>


<div class="jp-OutputArea jp-Cell-outputArea">

<div class="jp-OutputArea-child">

    
    <div class="jp-OutputPrompt jp-OutputArea-prompt"></div>


<div class="jp-RenderedText jp-OutputArea-output" data-mime-type="application/vnd.jupyter.stderr">
<pre>100%|████████████████████████████████████████████████████████████████████████████████████████████████████████| 3/3 [00:06&lt;00:00,  2.10s/it]
</pre>
</div>
</div>

<div class="jp-OutputArea-child">

    
    <div class="jp-OutputPrompt jp-OutputArea-prompt">Out[6]:</div>




<div class="jp-RenderedImage jp-OutputArea-output jp-OutputArea-executeResult">
<img src="data:image/png;base64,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
"
class="
"
>
</div>

</div>

</div>

</div>

</div><div class="jp-Cell jp-CodeCell jp-Notebook-cell   ">
<div class="jp-Cell-inputWrapper">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea">
<div class="jp-InputPrompt jp-InputArea-prompt">In&nbsp;[7]:</div>
<div class="jp-CodeMirrorEditor jp-Editor jp-InputArea-editor" data-type="inline">
     <div class="CodeMirror cm-s-jupyter">
<div class=" highlight hl-ipython3"><pre><span></span><span class="c1">## Visualize gene expression heatmap with the boundaries</span>
<span class="n">gene</span> <span class="o">=</span> <span class="s1">&#39;SERPINE2&#39;</span>
<span class="n">rd</span><span class="o">.</span><span class="n">visualize_gene_expr</span><span class="p">(</span><span class="n">gene</span><span class="p">)</span>
</pre></div>

     </div>
</div>
</div>
</div>

<div class="jp-Cell-outputWrapper">
<div class="jp-Collapser jp-OutputCollapser jp-Cell-outputCollapser">
</div>


<div class="jp-OutputArea jp-Cell-outputArea">

<div class="jp-OutputArea-child">

    
    <div class="jp-OutputPrompt jp-OutputArea-prompt">Out[7]:</div>




<div class="jp-RenderedImage jp-OutputArea-output jp-OutputArea-executeResult">
<img src="data:image/png;base64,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
"
class="
"
>
</div>

</div>

</div>

</div>

</div><div class="jp-Cell jp-CodeCell jp-Notebook-cell   ">
<div class="jp-Cell-inputWrapper">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea">
<div class="jp-InputPrompt jp-InputArea-prompt">In&nbsp;[8]:</div>
<div class="jp-CodeMirrorEditor jp-Editor jp-InputArea-editor" data-type="inline">
     <div class="CodeMirror cm-s-jupyter">
<div class=" highlight hl-ipython3"><pre><span></span><span class="n">rd</span><span class="o">.</span><span class="n">runGSEA</span><span class="p">(</span><span class="n">mode</span><span class="o">=</span><span class="s1">&#39;all&#39;</span><span class="p">,</span> <span class="n">species</span><span class="o">=</span><span class="s1">&#39;Human&#39;</span><span class="p">,</span> <span class="n">gene_sets</span><span class="o">=</span><span class="s2">&quot;GO_Biological_Process_2021&quot;</span><span class="p">)</span>
</pre></div>

     </div>
</div>
</div>
</div>

<div class="jp-Cell-outputWrapper">
<div class="jp-Collapser jp-OutputCollapser jp-Cell-outputCollapser">
</div>


<div class="jp-OutputArea jp-Cell-outputArea">

<div class="jp-OutputArea-child">

    
    <div class="jp-OutputPrompt jp-OutputArea-prompt"></div>


<div class="jp-RenderedText jp-OutputArea-output" data-mime-type="text/plain">
<pre>Running GSEA on mode all for species Human.
</pre>
</div>
</div>

</div>

</div>

</div><div class="jp-Cell jp-CodeCell jp-Notebook-cell   ">
<div class="jp-Cell-inputWrapper">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea">
<div class="jp-InputPrompt jp-InputArea-prompt">In&nbsp;[9]:</div>
<div class="jp-CodeMirrorEditor jp-Editor jp-InputArea-editor" data-type="inline">
     <div class="CodeMirror cm-s-jupyter">
<div class=" highlight hl-ipython3"><pre><span></span><span class="n">rd</span><span class="o">.</span><span class="n">plot_region_enrichment</span><span class="p">(</span><span class="n">top</span><span class="o">=</span><span class="mi">5</span><span class="p">,</span> <span class="n">flavor</span><span class="o">=</span><span class="s1">&#39;default&#39;</span><span class="p">)</span>
</pre></div>

     </div>
</div>
</div>
</div>

<div class="jp-Cell-outputWrapper">
<div class="jp-Collapser jp-OutputCollapser jp-Cell-outputCollapser">
</div>


<div class="jp-OutputArea jp-Cell-outputArea">

<div class="jp-OutputArea-child">

    
    <div class="jp-OutputPrompt jp-OutputArea-prompt">Out[9]:</div>




<div class="jp-RenderedText jp-OutputArea-output jp-OutputArea-executeResult" data-mime-type="text/plain">
<pre>&lt;Figure size 720x360 with 0 Axes&gt;</pre>
</div>

</div>

<div class="jp-OutputArea-child">

    
    <div class="jp-OutputPrompt jp-OutputArea-prompt"></div>




<div class="jp-RenderedText jp-OutputArea-output " data-mime-type="text/plain">
<pre>&lt;Figure size 720x360 with 0 Axes&gt;</pre>
</div>

</div>

<div class="jp-OutputArea-child">

    
    <div class="jp-OutputPrompt jp-OutputArea-prompt"></div>




<div class="jp-RenderedImage jp-OutputArea-output ">
<img src="data:image/png;base64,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
"
class="
jp-needs-light-background
"
>
</div>

</div>

</div>

</div>

</div><div class="jp-Cell jp-CodeCell jp-Notebook-cell   ">
<div class="jp-Cell-inputWrapper">
<div class="jp-Collapser jp-InputCollapser jp-Cell-inputCollapser">
</div>
<div class="jp-InputArea jp-Cell-inputArea">
<div class="jp-InputPrompt jp-InputArea-prompt">In&nbsp;[10]:</div>
<div class="jp-CodeMirrorEditor jp-Editor jp-InputArea-editor" data-type="inline">
     <div class="CodeMirror cm-s-jupyter">
<div class=" highlight hl-ipython3"><pre><span></span><span class="c1">## Run imputation</span>
<span class="n">imputed</span> <span class="o">=</span> <span class="n">rd</span><span class="o">.</span><span class="n">impute</span><span class="p">(</span><span class="n">method</span><span class="o">=</span><span class="s1">&#39;MIST&#39;</span><span class="p">,</span> <span class="n">ncores</span><span class="o">=</span><span class="mi">1</span><span class="p">,</span> <span class="n">nExperts</span><span class="o">=</span><span class="mi">3</span><span class="p">)</span>
</pre></div>

     </div>
</div>
</div>
</div>

<div class="jp-Cell-outputWrapper">
<div class="jp-Collapser jp-OutputCollapser jp-Cell-outputCollapser">
</div>


<div class="jp-OutputArea jp-Cell-outputArea">

<div class="jp-OutputArea-child">

    
    <div class="jp-OutputPrompt jp-OutputArea-prompt"></div>


<div class="jp-RenderedText jp-OutputArea-output" data-mime-type="text/plain">
<pre>[Start][Region] 0 / 3 | [Spots] 24 | 24 / 176.
[0 / 0] imputation started with 112 observations and 11001 varaibles.
[0 / 0] imputation completed in 13.1 seconds.
[0 / 1] imputation started with 112 observations and 11001 varaibles.
[0 / 1] imputation completed in 8.5 seconds.
[0 / 2] imputation started with 111 observations and 11001 varaibles.
[0 / 2] imputation completed in 6.7 seconds.
[End][Region] 0 / 3 | [Elapsed] 74.3 seconds.
[Start][Region] 1 / 3 | [Spots] 55 | 79 / 176.
[1 / 0] imputation started with 133 observations and 11001 varaibles.
[1 / 0] imputation completed in 9.4 seconds.
[1 / 1] imputation started with 132 observations and 11001 varaibles.
[1 / 1] imputation completed in 10.6 seconds.
[1 / 2] imputation started with 132 observations and 11001 varaibles.
[1 / 2] imputation completed in 11.3 seconds.
[End][Region] 1 / 3 | [Elapsed] 39.2 seconds.
[Start][Region] 2 / 3 | [Spots] 97 | 176 / 176.
[2 / 0] imputation started with 161 observations and 11001 varaibles.
[2 / 0] imputation completed in 15.8 seconds.
[2 / 1] imputation started with 160 observations and 11001 varaibles.
[2 / 1] imputation completed in 15.0 seconds.
[2 / 2] imputation started with 160 observations and 11001 varaibles.
[2 / 2] imputation completed in 13.2 seconds.
[End][Region] 2 / 3 | [Elapsed] 51.2 seconds.
</pre>
</div>
</div>

</div>

</div>

</div>
</body>







</html>
