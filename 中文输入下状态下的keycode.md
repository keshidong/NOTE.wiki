IE 9以下（不包括IE 9），中文输入法状态下的keydown和keyup的event.keycode都为229.

IE 9+（包括IE 9）中文输入法的keydown的event.keycode为229，keyup的event.keycode与英文输入情况下一致。

firefox 在中文输入法不触发keydown和keyup事件。

chrome 中文输入法状态下的keydown和keyup的event.keycode都为229.