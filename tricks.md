# tricks

## 裏技

### Pre-releaseバージョンを確認し更新する

21.11.15以降で有効

Type

`JScript`

Options
```js
OpenHttpRequest("https://api.github.com/repos/tablacus/TablacusExplorer/releases", "http", "CheckUpdate2");
```
Pre-releaseはやらかしたりすることがあるのでお勧めしません。

----

### rundll32で実行する

21.11.6以降で有効

展開したフォルダから
```cmd
rundll32 ./lib/te64.dll,RunDLL
```
dllをフルパスで指定すればカレントフォルダはどこでもOKです。32ビットの場合は`te32.dll`です。
