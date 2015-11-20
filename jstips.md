# TIPS

#### iframeで読み込んだ要素の高さを渡す（クロスドメイン複数パターン）

 - 親のフレーム.html
```
window.addEventListener("message", receiveSize, false);
function receiveSize(e) {
	var data = e.data.split('_');
	if (e.origin === "https:<?= URL_CUSTOM_FORM ?>" && (data.length == 1) && (0 == data[0].indexOf("height"))  ) {
		document.getElementById("entryform").style.height = parseInt(e.data.replace('height', '')) + "px";
	} else if (e.origin === "https:<?= URL_CUSTOM_FORM ?>" && (data.length > 1)) {
		if (0 == data[0].indexOf("height")) {
			document.getElementById("entryform").style.height = parseInt(data[0].replace('height', '')) + "px";
		}
		if (0 == data[1].indexOf("top")) {
			document.body.scrollTop = parseInt(data[0].replace('top', '')) + "px";
		}
	}
}
```

 - iframeで読み込まれた.html

```
// イベントリスナーで
window.addEventListener("load", postSize, false);
function postSize(e){
    var target = parent.postMessage ? parent : (parent.document.postMessage ? parent.document : undefined);
    if (typeof target != "undefined" && document.body.scrollHeight) {
        target.postMessage(document.body.scrollHeight, "*");
    }
}

// 各イベントで
function doEntry() {
	var target = parent.postMessage ? parent : (parent.document.postMessage ? parent.document : undefined);
  if(typeof target != "undefined"){
      target.postMessage("height"+document.getElementById('entryResult').scrollHeight+"_top0", "*");
  }
}
```
