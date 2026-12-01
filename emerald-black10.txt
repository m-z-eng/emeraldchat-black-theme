// ==UserScript==
// @name         Emerald Pure Black
// @description  Pure black backgrounds on emeraldchat.com, green highlights, white text, violet divider lines. Moon button = on/off.
// @match        *://emeraldchat.com/*
// @match        *://*.emeraldchat.com/*
// @run-at       document-idle
// @grant        none
// ==/UserScript==
(function () {
  'use strict';
  var KEY = 'mia-pureblack-on';
  var on = true;
  try { if (localStorage.getItem(KEY) === '0') on = false; } catch (e) {}

  var seen = new WeakMap(); // element -> last bg we judged

  function parse(c) {
    var m = c && c.match(/rgba?\(([^)]+)\)/);
    if (!m) return null;
    var p = m[1].split(',').map(function (x) { return parseFloat(x); });
    return { r: p[0], g: p[1], b: p[2], a: p.length > 3 ? p[3] : 1 };
  }

  function fix(el) {
    if (!el || el.id === 'mia-pb-btn' || el.nodeType !== 1 || skipped(el)) return;
    var tag = el.tagName;
    if (tag === 'IMG' || tag === 'VIDEO' || tag === 'CANVAS' || tag === 'SVG' || tag === 'SCRIPT' || tag === 'STYLE') return;
    var cs = getComputedStyle(el);
    var bg = cs.backgroundColor;
    if (seen.get(el) === bg) return;
    var c = parse(bg);
    seen.set(el, bg);
    if (!el.__miaOrig) el.__miaOrig = bg;
    var rowish = el.getBoundingClientRect();
    var isRow = rowish.height >= 28 && rowish.height <= 90 && rowish.width >= 120;
    var gc = parse(bg);
    var greenBg = gc && gc.a > 0.3 && gc.g > gc.r + 25 && gc.g > gc.b + 25;
    var greenGrad = false;
    if (cs.backgroundImage && cs.backgroundImage.indexOf('gradient') !== -1) {
      var mm = cs.backgroundImage.match(/rgba?\([^)]+\)/g) || [];
      mm.forEach(function (x) { var q = parse(x); if (q && q.a > 0.3 && q.g > q.r + 25 && q.g > q.b + 25) greenGrad = true; });
    }
    if (isRow && (greenBg || greenGrad) && !isRed(bg)) { el.classList.add('mia-active'); }
    if (el.classList.contains('mia-active')) { return; }
    if (cs.backgroundImage && cs.backgroundImage.indexOf('gradient') !== -1) { el.style.setProperty('background-image', 'none', 'important'); }
    var tc = parse(cs.color);
    if (tc && tc.a > 0.2 && Math.max(tc.r, tc.g, tc.b) < 120 && el.children.length === 0 || (tc && Math.max(tc.r, tc.g, tc.b) < 90 && (tag === 'INPUT' || tag === 'BUTTON' || tag === 'A' || tag === 'SPAN'))) { el.style.setProperty('color', '#fff', 'important'); }
    if (!c || c.a < 0.08) return;
    var max = Math.max(c.r, c.g, c.b), min = Math.min(c.r, c.g, c.b);
    // dark and not colorful (grey / blue-grey / navy) -> pure black
    if (max < 175 && (max - min) < 70 && !(c.g > c.r + 25 && c.g > c.b + 25)) {
      el.style.setProperty('background-color', '#000', 'important');
      seen.set(el, 'rgb(0, 0, 0)');
    }
  }

  try {
    var st = document.createElement('style');
    st.textContent = ''+'.mia-active, .mia-active * { background-color: #14532d !important; background-image: none !important; } .mia-active { border-radius: 6px !important; box-shadow: inset 4px 0 0 #3ddc84 !important; } .mia-active * { color: #fff !important; } '+'input::placeholder, textarea::placeholder { color: #cfcfcf !important; opacity: 1 !important; } input, textarea { color: #fff !important; } button, [role=button] { color: #fff !important; }';
    document.head.appendChild(st);
  } catch (e) {}
  var VIOLET = '#9b30ff';
  function lines(el, cs) {
    var sides = ['Top', 'Right', 'Bottom', 'Left'];
    for (var i = 0; i < 4; i++) {
      var w = parseFloat(cs['border' + sides[i] + 'Width']);
      var st = cs['border' + sides[i] + 'Style'];
      if (w > 0 && st !== 'none' && st !== 'hidden') {
        var bc = parse(cs['border' + sides[i] + 'Color']);
        // leave green / red borders alone, recolor grey-ish ones
        if (!bc || bc.a === 0) continue;
        var mx = Math.max(bc.r, bc.g, bc.b), mn = Math.min(bc.r, bc.g, bc.b);
        if (mx - mn < 90) el.style.setProperty('border-' + sides[i].toLowerCase() + '-color', VIOLET, 'important');
      }
    }
  }
  var DARKV = '#5a189a';
  function dividers() {
    // any list: a parent with 3+ similar row-like children gets a dark violet line under each row
    var parents = document.querySelectorAll('body *');
    for (var i = 0; i < parents.length; i++) {
      var p = parents[i];
      if (p.id === 'mia-pb-btn' || p.children.length < 3 || skipped(p)) continue;
      var kids = [], k;
      for (k = 0; k < p.children.length; k++) {
        var c = p.children[k], r = c.getBoundingClientRect();
        if (r.height >= 22 && r.height <= 110 && r.width >= 120 && c.id !== 'mia-pb-btn') kids.push(c);
      }
      if (kids.length < 3) continue;
      var h0 = kids[0].getBoundingClientRect().width;
      var same = kids.filter(function (x) { return Math.abs(x.getBoundingClientRect().width - h0) < 30; });
      if (same.length < 3) continue;
      for (k = 0; k < same.length - 1; k++) {
        var rw = same[k], rh = rw.getBoundingClientRect().height;
        if (rh < 40 && !rw.querySelector('img')) { continue; } // single text lines inside a user's message block: no line
        rw.style.setProperty('border-bottom', '1px solid ' + DARKV, 'important');
      }
    }
  }

  function origOf(row) {
    var best = row.__miaOrig || '';
    var d = row.querySelectorAll('*');
    for (var i = 0; i < d.length && i < 6; i++) { if (d[i].__miaOrig && parse(d[i].__miaOrig) && parse(d[i].__miaOrig).a > 0.1) { return d[i].__miaOrig; } }
    return best;
  }
  function isRed(o) { var c = parse(o); return c && c.a > 0.3 && c.r > 150 && c.g < 110 && c.b < 110; }
  var GREEN = '#14532d';
  function activeChannel() {
    var parents = document.querySelectorAll('body *');
    for (var i = 0; i < parents.length; i++) {
      var p = parents[i];
      if (p.children.length < 3 || p.id === 'mia-pb-btn') continue;
      var rows = [], k;
      for (k = 0; k < p.children.length; k++) {
        var r = p.children[k], b = r.getBoundingClientRect();
        if (b.height >= 28 && b.height <= 90 && b.width >= 120) rows.push(r);
      }
      if (rows.length < 3) continue;
      // channel list = rows with an unread badge (red) somewhere
      var hasBadge = rows.some(function (r) {
        var d = r.querySelectorAll('*');
        for (var j = 0; j < d.length; j++) { if (d[j].__miaOrig && isRed(d[j].__miaOrig)) return true; if (isRed(getComputedStyle(d[j]).backgroundColor)) return true; }
        return false;
      });
      if (!hasBadge) continue;
      var act = null;
      rows.forEach(function (r) {
        var cls = r.className + ' ' + Array.prototype.map.call(r.querySelectorAll('*'), function (x) { return typeof x.className === 'string' ? x.className : ''; }).join(' ');
        if (!act && (/active|selected|current|highlight/i.test(cls) || r.getAttribute('aria-current') || r.getAttribute('aria-selected') === 'true')) act = r;
      });
      if (!act) {
        var counts = {};
        var vals = rows.map(function (r) {
          var o = r.__miaOrig || getComputedStyle(r).backgroundColor, c = parse(o);
          var key = (c && c.a > 0.1) ? o : 'none';
          counts[key] = (counts[key] || 0) + 1; return key;
        });
        rows.forEach(function (r, ix) { if (!act && vals[ix] !== 'none' && counts[vals[ix]] === 1) act = r; });
      }
      if (!act) {
        var fw = {};
        rows.forEach(function (r) { var w = getComputedStyle(r).fontWeight; fw[w] = (fw[w] || 0) + 1; });
        rows.forEach(function (r) { if (!act && fw[getComputedStyle(r).fontWeight] === 1) act = r; });
      }
      if (act) {
        act.style.setProperty('background-color', GREEN, 'important');
        act.style.setProperty('border-radius', '6px', 'important');
        act.style.setProperty('box-shadow', 'inset 4px 0 0 #3ddc84', 'important');
        var ch = act.querySelectorAll('*');
        for (var j = 0; j < ch.length; j++) { if (!isRed(getComputedStyle(ch[j]).backgroundColor)) ch[j].style.setProperty('color', '#fff', 'important'); }
      }
    }
  }

  function noMsgLines() {
    var els = document.querySelectorAll('body *');
    for (var i = 0; i < els.length; i++) {
      var e = els[i];
      if (e.id === 'mia-pb-btn' || e.children.length > 3 || skipped(e)) continue;
      var r = e.getBoundingClientRect();
      if (r.height > 0 && r.height < 40 && r.width > 120 && !e.querySelector('img') && e.tagName !== 'INPUT' && e.tagName !== 'BUTTON' && !e.closest('[class*="channel"]')) {
        e.style.setProperty('border-bottom', 'none', 'important');
        e.style.setProperty('border-top', 'none', 'important');
      }
    }
  }

  function markSkip() {
    try {
      var w = document.createTreeWalker(document.body, NodeFilter.SHOW_TEXT, null), n;
      while ((n = w.nextNode())) {
        if (/^\s*(Channels|Create your own channel)\s*$/i.test(n.nodeValue)) {
          var el = n.parentElement, hops = 0;
          while (el && el.parentElement && el !== document.body && hops < 8) {
            if (el.getBoundingClientRect().height > 180 && el.querySelectorAll('*').length > 15) { el.setAttribute('data-mia-skip', '1'); break; }
            el = el.parentElement; hops++;
          }
        }
      }
    } catch (e) {}
  }
  function skipped(el) { return el.closest && el.closest('[data-mia-skip]'); }

  function sweep() {
    if (!on) return;
    markSkip();
    var all = document.querySelectorAll('body, body *');
    for (var i = 0; i < all.length; i++) { fix(all[i]); if (all[i].id !== 'mia-pb-btn' && !skipped(all[i])) lines(all[i], getComputedStyle(all[i])); }
    dividers();
    noMsgLines();
    document.documentElement.style.setProperty('background-color', '#000', 'important');
  }

  function addButton() {
    if (document.getElementById('mia-pb-btn') || !document.body) return;
    var b = document.createElement('button');
    b.id = 'mia-pb-btn';
    b.textContent = '\u{1F319}';
    b.title = 'Pure black on/off';
    b.style.cssText = 'position:fixed;right:14px;bottom:14px;z-index:2147483647;width:40px;height:40px;border-radius:50%;border:1px solid #2fa84f;cursor:pointer;font-size:20px;background:#000;color:#fff;';
    b.onclick = function () {
      try { localStorage.setItem(KEY, on ? '0' : '1'); } catch (e) {}
      location.reload();
    };
    document.body.appendChild(b);
  }

  addButton();
  sweep();
  setInterval(function () { addButton(); sweep(); }, 800);
})();
