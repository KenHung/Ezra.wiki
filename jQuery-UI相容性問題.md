Ezra需要使用jQuery和jQuery UI，如果你的網站已經使用了jQuery和jQuery UI，安裝Ezra時無需要再加入jQuery，否則就有機會無法正常顯示。

如果您的網站使用了jQuery和jQuery UI，請使用以下HTML就可以了：
```
<script src="https://cdn.rawgit.com/KenHung/Ezra/0.3/ezra.js"></script>
<link href="https://cdn.rawgit.com/KenHung/Ezra/0.3/ezra-style.css" rel="stylesheet" type="text/css" />
<script>
  ezraLinkifier.linkify(document.body);
</script>
```

如果您的網站使用了jQuery，卻沒有jQuery UI，請使用以下HTML：
```
<!--以下只有在沒有jQuery UI的情況下才需要-->
<script src="https://code.jquery.com/ui/1.12.1/jquery-ui.min.js" integrity="sha256-VazP97ZCwtekAsvgPBSUwPFKdrwD3unUfSGVYrahUqU="
  crossorigin="anonymous"></script>
<link rel="stylesheet" href="https://code.jquery.com/ui/1.12.1/themes/base/jquery-ui.css" />

<!--Ezra的主要代碼-->
<script src="https://cdn.rawgit.com/KenHung/Ezra/0.3/ezra.js"></script>
<link href="https://cdn.rawgit.com/KenHung/Ezra/0.3/ezra-style.css" rel="stylesheet" type="text/css" />
<script>
  ezraLinkifier.linkify(document.body);
</script>
```

如果您的網站沒有jQuery，也沒有jQuery UI，請使用以下HTML：
```
<!--以下只有在沒有jQuery的情況下才需要-->
<script src="https://code.jquery.com/jquery-1.12.4.min.js" integrity="sha256-ZosEbRLbNQzLpnKIkEdrPv7lOy9C27hHQ+Xp8a4MxAQ="
  crossorigin="anonymous"></script>

<!--以下只有在沒有jQuery UI的情況下才需要-->
<script src="https://code.jquery.com/ui/1.12.1/jquery-ui.min.js" integrity="sha256-VazP97ZCwtekAsvgPBSUwPFKdrwD3unUfSGVYrahUqU="
  crossorigin="anonymous"></script>
<link rel="stylesheet" href="https://code.jquery.com/ui/1.12.1/themes/base/jquery-ui.css" />

<!--Ezra的主要代碼-->
<script src="https://cdn.rawgit.com/KenHung/Ezra/0.3/ezra.js"></script>
<link href="https://cdn.rawgit.com/KenHung/Ezra/0.3/ezra-style.css" rel="stylesheet" type="text/css" />
<script>
  ezraLinkifier.linkify(document.body);
</script>
```
如果您不知道您的網站有沒有用什麼jQuery UI，不好意思，請逐個方法嘗試！未來我會想方法把這個過程自動化。

如果還是安裝不了，請回報問題。