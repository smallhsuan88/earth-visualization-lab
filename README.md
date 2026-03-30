# earth-visualization-lab

## Timezones Globe

此專案已將原本 `「地球」視覺化/` 內的網頁展示檔案移到儲存庫根目錄（main）下，方便直接部署與展示。

來源 Observable notebook：
https://observablehq.com/d/cece76db53c3d6c1@397

### 本機預覽

在專案根目錄啟動靜態伺服器，例如：

```sh
npx http-server
```

### 以 Observable Runtime 匯入

```sh
npm install @observablehq/runtime@5
npm install https://api.observablehq.com/d/cece76db53c3d6c1@397.tgz?v=3
```

```js
import {Runtime, Inspector} from "@observablehq/runtime";
import define from "cece76db53c3d6c1";

const runtime = new Runtime();
const main = runtime.module(define);
main.value("foo").then(value => console.log(value));
```
