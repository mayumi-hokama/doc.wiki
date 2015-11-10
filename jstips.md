# TIPS

#### iframeで読み込んだ要素の高さを渡す（クロスドメイン）

```
[親]

<script type="text/javascript">
	window.addEventListener("message", receiveSize, false);
	function receiveSize(e) {
		if (e.origin === "https://local.tp.gloverhr.com:49102") // for security: set this to the domain of the iframe - use e.uri if you need more specificity
			document.getElementById("entryform").style.height = e.data + "px";
	}
</script>
```

```
[iframeで読み込まれたhtml]

<script type="text/javascript">
    window.addEventListener("load", postSize, false);
    function postSize(e){
        var target = parent.postMessage ? parent : (parent.document.postMessage ? parent.document : undefined);
        if (typeof target != "undefined" && document.body.scrollHeight) {
            target.postMessage(document.body.scrollHeight, "*");
        }
    }
</script>
```
