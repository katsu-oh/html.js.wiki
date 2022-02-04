## HTML(\[*target*\])

## HTML.prototype.$*\<TAG-NAME\>*
>**Function names :**  
$A, $ABBR, $ACRONYM, $ADDRESS, $APPLET, $AREA, $ARTICLE, $ASIDE, $AUDIO, $B, $BASE, $BASEFONT, $BDI, $BDO, $BIG, $BLOCKQUOTE, $BODY, $BR, $BUTTON, $CANVAS, $CAPTION, $CENTER, $CITE, $CODE, $COL, $COLGROUP, $COMMAND, $DATA, $DATALIST, $DD, $DEL, $DETAILS, $DFN, $DIR, $DIV, $DL, $DT, $EM, $EMBED, $FIELDSET, $FIGCAPTION, $FIGURE, $FONT, $FOOTER, $FORM, $FRAME, $FRAMESET, $H1, $H2, $H3, $H4, $H5, $H6, $HEAD, $HEADER, $HGROUP, $HR, $HTML, $I, $IFRAME, $IMG, $INPUT, $INS, $ISINDEX, $KBD, $KEYGEN, $LABEL, $LEGEND, $LI, $LINK, $LISTING, $MAIN, $MAP, $MARK, $MARQUEE, $MENU, $MENUITEM, $META, $METER, $NAV, $NOBR, $NOEMBED, $NOFRAMES, $NOSCRIPT, $OBJECT, $OL, $OPTGROUP, $OPTION, $OUTPUT, $P, $PARAM, $PICTURE, $PLAINTEXT, $PRE, $PROGRESS, $Q, $RB, $RP, $RT, $RTC, $RUBY, $S, $SAMP, $SCRIPT, $SECTION, $SELECT, $SMALL, $SOURCE, $SPACER, $SPAN, $STRIKE, $STRONG, $STYLE, $SUB, $SUMMARY, $SUP, $TABLE, $TBODY, $TD, $TEMPLATE, $TEXTAREA, $TFOOT, $TH, $THEAD, $TIME, $TITLE, $TR, $TRACK, $TT, $U, $UL, $VAR, $VIDEO, $WBR, $XMP

## HTML.prototype.$

## HTML.prototype.*\<attribute-name\>*(*value*)
>**Function names :**  
abbr, accept, acceptCharset, accesskey, action, align, alink, allow, allowfullscreen, alt, archive, as, async, autocapitalize, autocomplete, autofocus, autoplay, axis, Background, bgcolor, Border, cellpadding, cellspacing, char, charoff, charset, checked, cite, class, classid, Clear, code, codebase, codetype, Color, cols, colspan, compact, content, contenteditable, controls, coords, crossorigin, data, datetime, declare, decoding, default, defer, dir, dirname, disabled, download, draggable, enctype, enterkeyhint, face, for, form, formaction, formenctype, formmethod, formnovalidate, formtarget, frame, frameborder, headers, Height, hidden, high, href, hreflang, hspace, httpEquiv, id, imagesizes, imagesrcset, inputmode, integrity, is, ismap, itemid, itemprop, itemref, itemscope, itemtype, kind, label, lang, language, link, list, loading, longdesc, loop, low, marginheight, marginwidth, max, maxlength, media, method, min, minlength, multiple, muted, name, nohref, nomodule, nonce, noresize, noshade, novalidate, nowrap, object, open, optimum, pattern, ping, placeholder, playsinline, poster, preload, profile, prompt, readonly, referrerpolicy, rel, required, rev, reversed, rows, rowspan, rules, sandbox, scheme, scope, scrolling, selected, shape, size, sizes, slot, span, spellcheck, src, srcdoc, srclang, srcset, standby, start, step, style, summary, tabindex, target, text, title, translate, type, usemap, valign, value, valuetype, version, vlink, vspace, Width, wrap  
*\*1. 'Background', 'Border', 'Clear', 'Color', 'Height' and 'Width' attributes are upper camel case, because styles with the same names exist.*  
*\*2. Styles with hyphen separated names are implemented in functions with lower camel case names.*  
*\*3. Custom data attributes (data-\*) are available by 'data_(name, value)' function.*  

## HTML.prototype.data_(*name*, *value*)

## HTML.prototype.*\<style-name\>*(*value*)
>**Function names :**  
azimuth, background, backgroundAttachment, backgroundColor, backgroundImage, backgroundPosition, backgroundRepeat, border, borderBottom, borderBottomColor, borderBottomStyle, borderBottomWidth, borderCollapse, borderColor, borderLeft, borderLeftColor, borderLeftStyle, borderLeftWidth, borderRight, borderRightColor, borderRightStyle, borderRightWidth, borderSpacing, borderStyle, borderTop, borderTopColor, borderTopStyle, borderTopWidth, borderWidth, bottom, captionSide, clear, clip, color, Content, counterIncrement, counterReset, cue, cueAfter, cueBefore, cursor, direction, display, elevation, emptyCells, float, font, fontFamily, fontSize, fontStyle, fontVariant, fontWeight, height, left, letterSpacing, lineHeight, listStyle, listStyleImage, listStylePosition, listStyleType, margin, marginBottom, marginLeft, marginRight, marginTop, maxHeight, maxWidth, minHeight, minWidth, orphans, outline, outlineColor, outlineStyle, outlineWidth, overflow, padding, paddingBottom, paddingLeft, paddingRight, paddingTop, pageBreakAfter, pageBreakBefore, pageBreakInside, pause, pauseAfter, pauseBefore, pitch, pitchRange, playDuring, position, quotes, richness, right, speak, speakHeader, speakNumeral, speakPunctuation, speechRate, stress, tableLayout, textAlign, textDecoration, textIndent, textTransform, top, unicodeBidi, verticalAlign, visibility, voiceFamily, volume, whiteSpace, widows, width, wordSpacing, zIndex  
*\*1. 'Content' style is upper camel case, because an attribute with the same name exists.*  
*\*2. Attirubtes with hyphen separated names are implemented in functions with lower camel case names.*  

## HTML.prototype.on.*\<event-type\>*(*listener*, \[*options*\])
>**Function names :**  
abort, afterprint, afterscriptexecute, animationcancel, animationend, animationiteration, animationstart, appinstalled, auxclick, beforeinput, beforeprint, beforescriptexecute, beforeunload, blur, cancel, canplay, canplaythrough, change, click, close, compositionend, compositionstart, compositionupdate, contextmenu, copy, cuechange, cut, dblclick, devicemotion, deviceorientation, DOMActivate, DOMContentLoaded, DOMMouseScroll, drag, dragend, dragenter, dragleave, dragover, dragstart, drop, durationchange, emptied, ended, enterpictureinpicture, error, focus, focusin, focusout, formdata, fullscreenchange, fullscreenerror, gamepadconnected, gamepaddisconnected, gotpointercapture, hashchange, input, invalid, keydown, keypress, keyup, languagechange, leavepictureinpicture, load, loadeddata, loadedmetadata, loadstart, lostpointercapture, message, messageerror, mousedown, mouseenter, mouseleave, mousemove, mouseout, mouseover, mouseup, mousewheel, offline, online, orientationchange, overflow, pagehide, pageshow, paste, pause, play, playing, pointercancel, pointerdown, pointerenter, pointerleave, pointerlockchange, pointerlockerror, pointermove, pointerout, pointerover, pointerup, popstate, progress, ratechange, readystatechange, rejectionhandled, reset, resize, scroll, search, seeked, seeking, select, selectionchange, selectstart, show, slotchange, stalled, storage, submit, suspend, timeupdate, toggle, touchcancel, touchend, touchmove, touchstart, transitioncancel, transitionend, transitionrun, transitionstart, underflow, unhandledrejection, unload, visibilitychange, volumechange, waiting, webglcontextcreationerror, webglcontextlost, webglcontextrestored, wheel

## HTML.prototype.T(*text*)

## HTML.prototype.HTML(*html*)

## HTML.prototype.publish(\[*removeTarget*\])

## HTML.prototype.toString()

## E(*id*)
